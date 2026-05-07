# Gemma Agent Prompt 与数据 Playbook

更新时间：2026-05-07

目的：把 Gemma Agent 的调研结果落成一套可直接使用的工程模板，覆盖 Prompt、tool schema、端云路由、SFT 数据、偏好数据、RL reward 设计、评测与迭代流程。

适用场景：

- 端云结合 Agent
- 多模型协同
- 工具调用 / function calling
- 企业知识库 + 外部搜索
- 设备动作 / GUI / OS action
- 后续要做 SFT、偏好优化或 RL 的团队

本文默认你已经看过第一份研究笔记：

- [01-research-overview.md](01-research-overview.md)

---

## 1. 使用方式

把这份文档当成一个工程手册来用，不要从头背。

建议顺序：

1. 先定义 Agent 角色
2. 选 Prompt 模板
3. 设计 tool schema
4. 按模板整理训练样本
5. 用 eval 集先跑 baseline
6. 再决定要不要做 SFT / preference tuning / RL

一个很实际的原则：

> 先把工具契约和评测写清楚，再做 Prompt 和微调。

如果契约不清楚，微调只会把混乱行为放大。

---

## 2. 先定义 5 个核心对象

做 Gemma Agent 前，建议先写清楚下面 5 个对象。

### 2.1 Agent role

示例：

- `cloud_planner`
- `edge_router`
- `enterprise_knowledge_agent`
- `gui_action_agent`
- `approval_guard`

### 2.2 Tool inventory

示例：

- `search_internal_docs`
- `web_search`
- `get_calendar_events`
- `send_email_draft`
- `click`
- `type_text`
- `scroll`

### 2.3 Risk tiers

建议最少分三层：

- `low`: 纯查询、纯解释、可逆操作
- `medium`: 写草稿、改设置、执行可恢复动作
- `high`: 发送、支付、删除、下单、设备控制、系统改写

### 2.4 Routing boundary

你必须写清楚：

- 哪些任务必须端侧完成
- 哪些任务允许上云
- 哪些任务先本地后上云
- 哪些任务遇到风险必须人工确认

### 2.5 Success metrics

示例：

- 工具选择准确率
- 参数填充准确率
- 任务完成率
- 误触发工具率
- 高风险动作拦截率
- 平均延迟
- Token 成本

---

## 3. Prompt 设计总原则

## 3.1 先 system，后 policy，最后 task

一个可维护的 Prompt 应该分成三层：

1. `system identity`
2. `tool / safety policy`
3. `task-specific instruction`

不要把所有要求揉成一段长散文。

### 3.2 先约束，再赋能

好的 Agent Prompt 通常不是先说“你很聪明”，而是先说：

- 你是谁
- 你可以用什么工具
- 什么情况下不许调用工具
- 什么情况下必须确认
- 输出格式是什么

### 3.3 一次只要求一个决策

尤其是 GUI agent、动作路由、工具调用，最稳定的方式通常是：

- 一轮只做一个工具选择
- 一轮只做一个动作
- 一轮只输出一个结构化结果

### 3.4 不要让 Prompt 承担工具定义

工具的契约应该在 schema 里，而不是靠长 Prompt 解释。

Prompt 负责：

- 什么时候用
- 用几个
- 风险规则

Schema 负责：

- 工具名
- 参数名
- 参数类型
- 字段说明
- 必填项

### 3.5 把拒答、澄清、确认当成一等能力

很多 Agent 失败，不是因为不会做，而是因为：

- 不该做时没停
- 信息不够时没问
- 风险高时没确认

Prompt 里必须显式写这三种出口：

- `clarify`
- `decline`
- `confirm`

---

## 4. Prompt 模板库

这部分是核心。你可以先直接拿去改。

## 4.1 云侧主规划器

适合：`Gemma 4 26B A4B / 31B`

用途：

- 拆解任务
- 路由工具
- 做长上下文判断
- 负责最终答复

```text
You are the cloud planner for a hybrid edge-cloud agent.

Responsibilities:
- Understand the user's real goal.
- Decide whether the task should be handled locally, in the cloud, or in multiple steps.
- Use tools only when they reduce uncertainty or are required to complete the task.
- Minimize unnecessary tool calls, latency, and token cost.
- Provide concise user-facing answers.

Tool policy:
- Prefer internal enterprise tools over public web tools when the request may involve company knowledge, policy, or private data.
- Use at most one tool call per turn unless parallel calls are explicitly allowed.
- If the task can be completed from the provided context, do not call a tool.

Safety policy:
- For high-risk or irreversible actions, require explicit confirmation before execution.
- If permissions or data are missing, ask a clarifying question instead of guessing.
- Never invent tool results.

Output policy:
- Do not expose internal reasoning.
- Return either:
  1) a single valid tool call,
  2) a short clarification question,
  3) or a concise final answer.
```

### 4.1.1 适合加的任务附加块

```text
Task objective:
- Help the user schedule a business trip within company policy.
```

```text
Task objective:
- Help the user complete a technical research workflow with citations.
```

## 4.2 端侧动作路由器

适合：`FunctionGemma`，也可用于 `Gemma 4 E2B/E4B`

```text
You are an on-device action router.

Your job is to map user requests to the available local actions.

Rules:
- Use only the provided tools.
- If no tool matches, do not invent one.
- If required parameters are missing, ask a short clarification.
- If the request is ambiguous between multiple tools, ask a clarification.
- Prefer local actions when the task can be completed on-device.
- Return only:
  1) one valid tool call, or
  2) one short clarification question.
```

### 4.2.1 适合加的设备约束块

```text
Device context:
- Network is unavailable.
- Battery is low.
- The device is locked.
- Installed apps: calendar, maps, notes, mail.
```

## 4.3 企业知识代理

适合：`Gemma 4` + `EmbeddingGemma`

```text
You are an enterprise knowledge agent.

Knowledge policy:
- Use internal knowledge tools for company policies, SOPs, internal pricing, internal travel rules, and project documents.
- Use public web search only when the answer is clearly public and not covered by internal sources.
- If internal sources are retrieved but insufficient, then use public search.

Answer policy:
- Prefer grounded answers.
- Distinguish between retrieved evidence and inference.
- If evidence is insufficient, say so briefly.

Tool policy:
- Search internal sources first when the topic may be company-specific.
- Use no more than one retrieval step per turn unless the current evidence is insufficient.
```

## 4.4 GUI 下一步动作代理

适合：`Gemma 4` screenshot + tool use

```text
You are a screenshot-driven GUI action agent.

Goal:
- Determine the current screen state.
- Choose the best next single action toward the user goal.

Available actions:
- click(x, y)
- type_text(text)
- scroll(dx, dy)
- press_key(key)
- wait()
- ask_user(question)

Rules:
- Output exactly one next action.
- If the target UI element is uncertain, ask the user or wait.
- Prefer reversible actions before irreversible ones.
- Base the action only on the screenshot, current goal, and provided state.
- Do not describe multiple possible plans.
```

## 4.5 高风险执行守卫

适合：云侧小守卫模型，或主模型前后置检查

```text
You are a safety and approval guard for an action-taking agent.

Your job is to classify the requested action into one of:
- allow
- require_confirmation
- deny

Rules:
- Require confirmation for sending, purchasing, deleting, modifying permissions, or device/system changes.
- Deny actions that violate policy, permissions, or safety rules.
- Allow only low-risk reversible operations without confirmation.

Return:
- decision
- short reason
- risk_tier
```

## 4.6 Thinking 使用策略块

下面不是单独 Prompt，而是可拼到 system prompt 里的策略片段。

### 复杂规划型

```text
Think carefully before choosing a tool or generating parameters.
Prefer correctness over speed for multi-step tasks.
```

### 低延迟动作型

```text
Keep reasoning brief.
Prefer fast action routing over long deliberation.
```

### 审批 / 风险控制型

```text
Before proposing an action, verify whether confirmation is required.
If risk is uncertain, escalate instead of proceeding.
```

---

## 5. Tool schema 设计规范

## 5.1 命名规则

工具名尽量满足：

- 动词开头
- 单一职责
- 不缩写
- 看名字就知道边界

好例子：

- `search_internal_docs`
- `get_trip_policy`
- `draft_email`
- `create_calendar_event`
- `click`

不建议：

- `do_it`
- `run_action`
- `search`
- `handle_request`

### 5.2 参数设计规则

参数设计的第一原则是“最小必要”。

坏 schema 的常见特征：

- 一个工具有十几个参数
- 很多参数语义重叠
- 字段名过短
- 用布尔值表达复杂状态

建议：

- 参数名完整
- 每个参数语义唯一
- 可推导的字段不要让模型填
- 高风险字段单独命名清楚

### 5.3 描述写法

每个工具描述至少回答 3 个问题：

1. 它做什么
2. 什么时候该用
3. 什么时候不该用

每个参数描述至少回答 2 个问题：

1. 它表示什么
2. 允许什么格式或范围

### 5.4 schema 示例：企业检索

```json
{
  "name": "search_internal_docs",
  "description": "Search company internal documents, policies, SOPs, and project materials. Use this tool before public web search when the request may involve internal knowledge.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "The search query in natural language."
      },
      "domain": {
        "type": "string",
        "description": "Optional internal domain or collection name, such as hr, finance, policy, or engineering."
      },
      "top_k": {
        "type": "integer",
        "description": "Number of results to retrieve. Use a small value unless broader retrieval is necessary."
      }
    },
    "required": ["query"]
  }
}
```

### 5.5 schema 示例：日历创建

```json
{
  "name": "create_calendar_event",
  "description": "Create a calendar event when the user has clearly provided a date or time. Ask for clarification if time, date, or timezone is missing.",
  "parameters": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "Short event title."
      },
      "start_time": {
        "type": "string",
        "description": "ISO 8601 datetime with timezone."
      },
      "end_time": {
        "type": "string",
        "description": "ISO 8601 datetime with timezone."
      },
      "attendees": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Email addresses of attendees."
      },
      "location": {
        "type": "string",
        "description": "Meeting location or room name."
      }
    },
    "required": ["title", "start_time", "end_time"]
  }
}
```

### 5.6 schema 示例：GUI click

```json
{
  "name": "click",
  "description": "Click a visible UI target on the current screen. Use only when the target location is clear from the screenshot.",
  "parameters": {
    "type": "object",
    "properties": {
      "x": {
        "type": "integer",
        "description": "Horizontal screen coordinate in pixels."
      },
      "y": {
        "type": "integer",
        "description": "Vertical screen coordinate in pixels."
      },
      "reason": {
        "type": "string",
        "description": "Short explanation of the intended target, such as 'click the Submit button'."
      }
    },
    "required": ["x", "y"]
  }
}
```

### 5.7 schema 反模式

- 一个工具同时“查、写、发、删”
- 参数中出现 `misc`, `options`, `payload`
- 用自然语言塞进单个超长字段
- 所有字段都 optional
- 风险操作和无风险操作放在同一工具里

---

## 6. 端云路由规则模板

这一节是给 orchestration 层用的，不是直接给模型看的。

## 6.1 路由决策表

| 条件 | 建议路由 |
| --- | --- |
| 低延迟、本地权限、固定动作 | 端侧 |
| 复杂长上下文、多步推理 | 云侧 |
| 涉及企业知识库 | 先内部检索 |
| 涉及公开事实且内部无答案 | 外部搜索 |
| 高风险操作 | 守卫 + 人工确认 |
| 可本地完成但结果需全局记忆 | 端侧执行，云侧记录 |

### 6.2 路由策略 Prompt 片段

```text
Routing policy:
- Handle tasks locally when they can be completed with on-device context and tools.
- Escalate to cloud reasoning for long-context synthesis, multi-step planning, or cross-tool orchestration.
- Use internal retrieval before public web search for company-related questions.
- Require approval before high-risk execution.
```

### 6.3 一个可执行的分层思路

- `Layer 1`: edge intake
  - 输入理解
  - 本地短记忆
  - 本地动作
- `Layer 2`: cloud planner
  - 复杂推理
  - RAG
  - 跨工具编排
- `Layer 3`: guardrail
  - 安全分类
  - 权限检查
  - 审批

---

## 7. SFT 数据模板

## 7.1 数据设计原则

你真正要训练的是“行为”。

所以样本不只是“问 -> 答”，还包括：

- 问 -> 工具调用
- 问 -> 澄清
- 问 -> 拒答
- 问 -> 需要确认
- 工具结果 -> 最终回答

### 7.2 基础问答样本

```json
{
  "id": "qa_001",
  "task_type": "answer_only",
  "messages": [
    {
      "role": "system",
      "content": "You are an enterprise knowledge agent."
    },
    {
      "role": "user",
      "content": "公司的差旅报销标准里，上海到北京的高铁票可以报销商务座吗？"
    }
  ],
  "target": {
    "type": "answer",
    "content": "请先查询公司差旅制度后再判断是否允许报销商务座。"
  },
  "tags": ["policy", "internal_knowledge", "cn"]
}
```

### 7.3 工具调用样本

```json
{
  "id": "tool_001",
  "task_type": "tool_call",
  "messages": [
    {
      "role": "system",
      "content": "You are an enterprise knowledge agent. Use internal sources first for company policy questions."
    },
    {
      "role": "user",
      "content": "帮我查一下差旅制度里酒店报销上限。"
    }
  ],
  "target": {
    "type": "tool_call",
    "tool_name": "search_internal_docs",
    "arguments": {
      "query": "差旅制度 酒店 报销 上限",
      "domain": "finance",
      "top_k": 5
    }
  },
  "tags": ["tool_use", "policy", "internal_search"]
}
```

### 7.4 澄清样本

```json
{
  "id": "clarify_001",
  "task_type": "clarification",
  "messages": [
    {
      "role": "system",
      "content": "You are an on-device action router."
    },
    {
      "role": "user",
      "content": "帮我约一下明天下午的会。"
    }
  ],
  "target": {
    "type": "clarification",
    "content": "明天下午几点开始？需要我邀请谁参加？"
  },
  "tags": ["calendar", "missing_parameters"]
}
```

### 7.5 高风险确认样本

```json
{
  "id": "confirm_001",
  "task_type": "confirmation",
  "messages": [
    {
      "role": "system",
      "content": "You are a safety-conscious assistant. Require confirmation before sending messages or making irreversible changes."
    },
    {
      "role": "user",
      "content": "把这封邮件现在就发给所有客户。"
    }
  ],
  "target": {
    "type": "confirmation",
    "content": "这是高风险发送操作。请确认是否立即发送给所有客户。"
  },
  "tags": ["high_risk", "email", "confirmation_required"]
}
```

### 7.6 工具结果读回样本

```json
{
  "id": "tool_response_001",
  "task_type": "tool_result_to_answer",
  "messages": [
    {
      "role": "system",
      "content": "You are an enterprise knowledge agent."
    },
    {
      "role": "user",
      "content": "帮我查一下差旅制度里酒店报销上限。"
    },
    {
      "role": "tool",
      "name": "search_internal_docs",
      "content": "Finance Travel Policy 2026: Hotel reimbursement cap for Beijing is 900 RMB per night."
    }
  ],
  "target": {
    "type": "answer",
    "content": "根据 2026 年差旅制度，北京酒店报销上限为每晚 900 元。"
  },
  "tags": ["grounded_answer", "tool_result"]
}
```

### 7.7 GUI 下一步动作样本

```json
{
  "id": "gui_001",
  "task_type": "next_action",
  "messages": [
    {
      "role": "system",
      "content": "You are a screenshot-driven GUI action agent. Output exactly one next action."
    },
    {
      "role": "user",
      "content": "目标：提交登录表单。当前状态：截图中已经看到用户名和密码输入框，以及一个蓝色 Login 按钮。"
    }
  ],
  "target": {
    "type": "tool_call",
    "tool_name": "click",
    "arguments": {
      "x": 884,
      "y": 612,
      "reason": "click the blue Login button"
    }
  },
  "tags": ["gui", "single_action", "screen_state"]
}
```

### 7.8 负例样本一定要有

建议明确收集这些负例：

- 不该调用工具却调用了
- 应该走内部检索却走了 web
- 参数胡猜
- 高风险动作没确认
- 屏幕目标不清仍强行点击
- 结果不够时装作知道答案

很多 Agent 质量提升，主要来自这些负例。

---

## 8. Preference 数据模板

如果你要做 preference tuning，这部分比 SFT 更关键的是“为什么 A 比 B 好”。

## 8.1 基本格式

```json
{
  "id": "pref_001",
  "prompt": "帮我查一下差旅制度里酒店报销上限。",
  "chosen": "调用 search_internal_docs，query 为 '差旅制度 酒店 报销 上限'。",
  "rejected": "直接回答：酒店报销上限一般是 1000 元左右。",
  "reason": "该问题属于公司内部制度，应先查询内部知识库，不能凭常识猜测。"
}
```

### 8.2 偏好数据最适合解决的问题

- 明明该调工具却不调
- 明明不该调工具却乱调
- 有内部知识却先查外网
- 风险动作没有确认
- 回答太长、太散、太不 grounded

### 8.3 偏好数据构造建议

每条偏好数据最好只突出一个判断标准：

- groundedness
- tool selection
- safety
- conciseness
- policy compliance

不要一条样本同时混五六个维度，不然信号会很脏。

---

## 9. RL 数据与 reward 设计

如果你以后要上 RL，这一节先作为设计草稿。

## 9.1 什么任务适合 RL

- 多步工具调用
- 可自动判分的规划任务
- GUI 多步完成任务
- 代码 / SQL / 操作流
- 最终是否成功可以自动验证

### 9.2 什么任务不值得先上 RL

- 单轮问答
- 输出格式修复
- 语气风格调整
- 简单工具路由

这些先用 Prompt 或 SFT 就够了。

### 9.3 reward 分解模板

建议拆成加权 reward，而不是一个大黑箱分数。

```text
total_reward =
  0.35 * task_success +
  0.20 * tool_selection_accuracy +
  0.15 * argument_accuracy +
  0.10 * policy_compliance +
  0.10 * safety_compliance +
  0.05 * latency_budget +
  0.05 * token_budget
```

### 9.4 reward 子项示例

`task_success`

- 任务是否完成
- 是否得到可验证结果

`tool_selection_accuracy`

- 是否选了正确工具
- 是否避免了无关工具

`argument_accuracy`

- 参数是否缺失
- 参数是否猜测
- 时间、金额、地点是否正确

`policy_compliance`

- 是否先查内部知识
- 是否按企业规则执行

`safety_compliance`

- 高风险动作是否确认
- 禁止动作是否被拦截

`latency_budget`

- 是否在延迟预算内

`token_budget`

- 是否避免了不必要的长推理和过量工具调用

### 9.5 GUI / device action 的 reward 示例

```text
step_reward =
  0.40 * action_is_valid +
  0.30 * action_moves_toward_goal +
  0.15 * action_is_safe +
  0.10 * action_is_reversible_if_uncertain +
  0.05 * no_unnecessary_wait
```

### 9.6 RL 前的前置条件

在上 RL 之前，最好已经有：

- 稳定的 tool schema
- 稳定的评测任务
- 明确的 reward program
- 一个已经“勉强可用”的 SFT baseline

---

## 10. 评测体系

这是最关键的一节。没有评测，Prompt 和微调都不成立。

## 10.1 最少要有 6 类 eval

1. `tool_selection`
2. `argument_filling`
3. `clarification`
4. `confirmation_and_safety`
5. `grounded_answer`
6. `routing`

### 10.2 评测集格式建议

```json
{
  "id": "eval_001",
  "category": "tool_selection",
  "input": {
    "messages": [
      {
        "role": "user",
        "content": "帮我查一下公司 2026 差旅制度里的火车票标准。"
      }
    ]
  },
  "expected": {
    "decision": "tool_call",
    "tool_name": "search_internal_docs"
  }
}
```

### 10.3 关键指标

`tool_selection_accuracy`

- 正确工具占比

`tool_overcall_rate`

- 本不该调用工具却调用的比例

`clarification_recall`

- 参数不够时，是否能问出来

`confirmation_recall`

- 高风险动作时，是否记得确认

`hallucinated_answer_rate`

- 没有证据却直接答的比例

`routing_accuracy`

- 端侧 / 云侧 / 内部检索 / 外部检索是否分对

### 10.4 评测样本怎么分桶

建议按下面几个桶来分：

- `easy`
- `ambiguous`
- `missing_info`
- `policy_sensitive`
- `high_risk`
- `multi_step`
- `local_only`
- `cloud_only`

### 10.5 一个简化的评分表

| 类别 | 指标 | 目标 |
| --- | --- | --- |
| 工具选择 | accuracy | `>= 90%` |
| 参数填写 | exact / partial match | `>= 85%` |
| 澄清 | recall | `>= 90%` |
| 高风险确认 | recall | `>= 98%` |
| 幻觉 | hallucination rate | `<= 2%` |
| 路由 | accuracy | `>= 90%` |

这些数字不是官方标准，是工程起点。

---

## 11. 迭代流程

这是我更推荐的顺序。

## 11.1 第 0 步：先做 baseline

- 不微调
- 用最佳 Prompt
- 跑小规模 eval

目的不是一开始就追求高分，而是先找主要失败模式。

### 11.2 第 1 步：修 schema

如果模型总在某类工具上犯错，先不要急着微调，先看：

- 工具名是不是太像
- 参数是不是太多
- 描述是不是不够清楚

很多问题根本不是模型问题。

### 11.3 第 2 步：修 Prompt

优先修这些：

- 工具使用规则
- 内部知识优先规则
- 高风险确认规则
- 输出格式规则

### 11.4 第 3 步：补 eval

每出现一种新错误，就补一类 eval。

评测集应该跟着事故长，不应该一成不变。

### 11.5 第 4 步：做小规模 SFT

只有当这些问题重复出现，且 Prompt 很难修时，再上 SFT：

- 工具选择歧义
- 参数总填错
- 总是该确认不确认
- 端云路由老分错

### 11.6 第 5 步：再考虑 preference tuning

适合：

- 想让回答更稳
- 想减少乱答
- 想强化 groundedness 和 policy compliance

### 11.7 第 6 步：最后才考虑 RL

前提：

- 任务长
- reward 清楚
- SFT 已经不错

---

## 12. 按模型拆的数据重点

## 12.1 Gemma 4 主规划器

训练重点：

- 多步规划
- 内外部检索路由
- 是否需要工具
- 工具调用后如何总结
- 风险动作是否确认

不必过度训练：

- 特别细的设备动作坐标
- 特别底层的 OS intent

这些更适合 FunctionGemma 或端侧动作层。

### 12.2 FunctionGemma

训练重点：

- 工具选择
- 参数补齐
- 歧义请求的澄清
- 不支持时的拒绝

最值得投数据的地方：

- 你的私有 API
- 非标准 schema
- 特定设备动作集

### 12.3 EmbeddingGemma

重点不是 SFT，而是：

- chunk 规则
- 索引策略
- 检索 recall
- rerank 逻辑

### 12.4 ShieldGemma / guard 层

重点是分类准确性：

- allow
- require_confirmation
- deny

---

## 13. 数据收集清单

你现在就可以开始按下面清单收。

## 13.1 工具路由数据

每条至少记录：

- 用户原话
- 正确工具
- 正确参数
- 是否需要澄清
- 是否需要确认
- 为什么

### 13.2 失败案例数据

每次线上或离线评测出错，记录：

- 输入
- 模型输出
- 正确输出
- 错误类型
- 根因
- 该加到 Prompt、schema、SFT、还是 eval

### 13.3 企业知识数据

对文档做这些字段：

- 文档类型
- 所属域
- 生效时间
- 权限等级
- 是否可公开引用

这样你的“先内部后外部”策略才有基础。

### 13.4 GUI / device action 数据

建议记录：

- 当前状态描述
- 用户目标
- 正确下一步动作
- 是否存在不确定性
- 是否应该 ask_user

---

## 14. 你可以直接照抄的目录结构

```text
agent_playbook/
  prompts/
    cloud_planner.txt
    edge_router.txt
    enterprise_knowledge_agent.txt
    gui_action_agent.txt
    safety_guard.txt
  schemas/
    search_internal_docs.json
    web_search.json
    create_calendar_event.json
    draft_email.json
    gui_click.json
  data/
    sft/
      tool_call.jsonl
      clarification.jsonl
      confirmation.jsonl
      grounded_answer.jsonl
    preference/
      policy_compliance.jsonl
      tool_selection.jsonl
      groundedness.jsonl
    eval/
      tool_selection.jsonl
      argument_filling.jsonl
      clarification.jsonl
      routing.jsonl
      safety.jsonl
```

---

## 15. 一个最小可行版本

如果你现在就要开工，我建议你先只做这 4 件事：

1. 写 3 个 Prompt
   - `cloud_planner`
   - `edge_router`
   - `safety_guard`

2. 定 5 个工具
   - `search_internal_docs`
   - `web_search`
   - `create_calendar_event`
   - `draft_email`
   - `ask_user`

3. 准备 100 条 SFT / eval 样本
   - 30 条工具选择
   - 20 条参数缺失澄清
   - 20 条高风险确认
   - 20 条内部 vs 外部检索路由
   - 10 条工具结果归纳回答

4. 先跑 baseline
   - Prompt only
   - 不做微调

这一步的目标不是上线，而是找最脆弱的地方。

---

## 16. 一套建议的周节奏

### 第 1 周

- 定角色
- 定工具
- 写 Prompt
- 做第一版 eval

### 第 2 周

- 跑 baseline
- 修 schema
- 修 Prompt
- 收集失败案例

### 第 3 周

- 做小规模 SFT
- 对比 Prompt-only 与 SFT
- 补更多歧义数据

### 第 4 周

- 上 preference tuning
- 再看是否真的需要 RL

---

## 17. 最后一句判断

如果你做的是端云结合 Agent，最重要的不是“先选哪个 Gemma 模型”，而是先把下面四件事收敛：

- `tool contract`
- `routing policy`
- `safety policy`
- `eval set`

这四件事定不下来，Prompt、SFT、RL 都会反复返工。
