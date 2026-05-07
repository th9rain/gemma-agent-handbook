# Gemma Agent 调研笔记（官方导向）

更新时间：2026-05-06

目的：面向“端云结合、多模型协同”的 Agent 方案，整理 Gemma 家族当前官方已经明确支持的原生能力、推荐用法、Prompt 写法、微调路径、强化学习路径，以及做工程选型时最关键的边界。

文档原则：

- 以 Google 官方文档、Google Developers Blog、Gemma Cookbook 为主。
- 明确区分“模型原生能力”和“需要你自己补的 Agent runtime 能力”。
- 明确区分“官方明确说过的”与“工程上合理建议”。

---

## 1. 先说结论

如果你要做的是一个端云结合的 Agent，Gemma 不应该被看成“一个模型”，而应该被看成一个模型家族和能力组合：

- `Gemma 4`：当前通用主力模型，负责推理、规划、多模态理解、原生 function calling。
- `Gemma 3n`：更偏端侧多模态入口，适合手机、平板、笔记本。
- `FunctionGemma`：更偏动作路由器 / tool router，适合本地、低延迟、固定工具集。
- `EmbeddingGemma`：负责检索、RAG、记忆。
- `ShieldGemma`：负责安全分类和安全护栏。
- `TranslateGemma`：负责跨语种翻译。

对“端云结合 Agent”最实用的理解方式不是按参数量分，而是按职责分：

1. 端侧：低延迟、隐私优先、固定动作、轻量检索、设备状态理解。
2. 云侧：长上下文、复杂规划、多步推理、跨工具编排、全局记忆。
3. 安全层：工具校验、审批、人类确认、输入输出审查。

---

## 2. Gemma 家族里和 Agent 最相关的原生能力

### 2.1 能力矩阵

| 模型 / 家族 | 官方明确能力 | 更适合的 Agent 角色 | 备注 |
| --- | --- | --- | --- |
| `Gemma 4 E2B / E4B` | reasoning、thinking、native system role、built-in function calling、多模态、128K context | 端侧主代理、边缘规划器、轻量视觉 Agent | 小模型原生支持 audio/video；偏 mobile / edge |
| `Gemma 4 26B A4B / 31B` | reasoning、thinking、native system role、built-in function calling、多模态、256K context | 云侧主规划器、复杂任务拆解器、主对话代理 | 更适合复杂多步规划和长上下文 |
| `Gemma 3n` | 面向手机/笔记本/平板优化；PLE caching、MatFormer；多模态 | 端侧多模态入口、本地陪跑 Agent | 更偏设备优先设计 |
| `FunctionGemma` | 专门为 function calling 训练；结构化工具调用控制 token | 本地动作路由、OS/API 调用器、语音助手动作层 | 不是聊天主模型，官方更推荐继续微调 |
| `EmbeddingGemma` | multilingual text embedding；retrieval、semantic similarity、classification、clustering | RAG、记忆、召回、索引 | 308M，适合端侧或轻量服务 |
| `ShieldGemma` / `ShieldGemma 2` | 文本/图像安全分类 | 输入输出审核、安全策略执行 | 作为护栏层，不是主生成模型 |
| `TranslateGemma` | 55 语言翻译 | 多语言翻译链路 | 适合翻译子任务，不适合做总控代理 |

### 2.2 对 Agent 最关键的“Gemma 4 原生能力”

Gemma 4 这代和 Agent 最相关的官方能力有：

- `configurable thinking`
- `native system prompt support`
- `built-in function-calling support`
- 多模态输入
- 长上下文
- 编码与推理能力提升

注意：这些是“模型内能力”。它们不等于已经给你一个完整 Agent 系统。

### 2.3 什么叫“原生 Agent 操作”

从工程视角，可以把 Gemma 的“原生 Agent 操作”分成 5 类：

1. `理解`
   - 文本理解
   - 图像理解
   - OCR
   - 目标定位 / bounding boxes
   - 多图推理

2. `思考`
   - 多步推理
   - 计划下一步
   - 判断是否需要工具

3. `决定动作`
   - 选择函数
   - 生成结构化参数
   - 输出下一步动作建议

4. `结构化输出`
   - function call
   - JSON/结构化文本
   - 工具结果读回后的总结

5. `多模态对话`
   - 图像 + 文本联合推理
   - 小模型上的音频/视频处理

### 2.4 哪些能力不是模型原生，而是系统要补的

下面这些不属于 Gemma 模型本身，需要你自己的 Agent runtime 来做：

- 真正执行工具 / API / 设备动作
- 风险动作审批
- 用户权限控制
- 记忆管理
- 多模型路由
- 失败重试
- 观察日志与可追溯性
- 成本控制
- 工具白名单 / 参数校验
- 人工兜底

这一点很重要：Gemma 4 的 function calling 是“会生成工具调用”，不是“会替你安全地调用工具”。

---

## 3. 官方已经给出的典型使用方向

### 3.1 Gemma 4：主规划器 / 通用 Agent 核心

官方把 Gemma 4 定位成：

- advanced reasoning
- agentic workflows
- mobile-first 到 workstation/server 的完整覆盖

如果你的 Agent 是端云结合、多模型协同，Gemma 4 更像总控模型。

适合它做的事：

- 任务拆解
- 工具选择
- 多步计划
- 复杂问答
- 代码与结构化输出
- 云侧长上下文汇总

### 3.2 Gemma 3n：端侧多模态入口

Gemma 3n 的官方定位非常明确：就是 everyday devices，包括 phones、laptops、tablets。

更适合它做的事：

- 本地语音 / 图像 / 文本入口
- 端侧第一跳理解
- 本地摘要
- 本地轻规划
- 隐私敏感场景下的前置决策

### 3.3 FunctionGemma：动作层，不是聊天层

FunctionGemma 不是“更小的 Gemma 4 聊天模型”，而是一个专门为 tool use 训练的小模型。

官方给出的定位是：

- 快
- 便宜
- 本地
- 隐私优先
- 适合作为 further training 的底座

更适合它做的事：

- 手机动作路由
- OS intent / app action 触发
- 固定函数集调用
- 语音助手命令解释

不太适合它单独做的事：

- 长上下文复杂规划
- 多轮复杂推理
- 大量开放域知识问答

### 3.4 EmbeddingGemma：RAG 和记忆层

EmbeddingGemma 是做向量表示的，不是做生成的。

更适合它做的事：

- 知识库索引
- 会话记忆召回
- 语义搜索
- 文档聚类
- 分类前置特征

端云结合时，一个很自然的设计是：

- 端侧用 EmbeddingGemma 做本地知识 / 历史片段召回
- 云侧做更大规模向量库和跨用户知识检索

### 3.5 ShieldGemma：安全护栏层

如果你的 Agent 会：

- 调工具
- 看图
- 回答用户
- 操作设备

那就不要把安全只留给主模型。ShieldGemma 更适合作为独立的安全分类器。

---

## 4. 官方材料里最重要的使用建议

## 4.1 Prompt 第一原则：尽量走官方 chat template，不要手搓格式

Gemma 4 从这一代开始有自己的 control tokens、system role、thinking / tool use 格式。

实际开发里，优先顺序应该是：

1. 先用官方 SDK / `transformers` 的 `apply_chat_template()`
2. 只在必要时才手工处理 token
3. 不要混用 Gemma 3 老格式和 Gemma 4 新格式

### 4.2 Function calling 的官方用法

Gemma 4 的 function calling 官方流程非常标准：

1. 定义工具 schema
2. 把工具定义传给模型
3. 模型输出 `tool_call`
4. 应用解析并校验
5. 应用执行工具
6. 把结果作为 `tool_response` 回灌模型
7. 模型生成最终回答

开发时要把“工具定义”和“工具执行”分开：

- 模型负责“该不该调”和“参数怎么填”
- 应用负责“能不能调”和“怎么安全地调”

### 4.3 Tool schema 的写法建议

Gemma 4 官方 function calling 文档给了两个关键建议：

- 可以直接传 JSON schema
- 也可以直接传 Python 函数，让系统自动根据类型标注和 docstring 生成 schema

官方还特别强调：如果你传 Python 函数，`docstring` 最好遵循 Google Python Style Guide。

这意味着一个简单的规则：

- 函数名要清楚
- 描述要短而具体
- 参数类型要准确
- 参数说明不要含糊

坏例子：

```text
run_tool(x)
```

好例子：

```text
search_knowledge_base(query: str, domain: str | None = None)
```

### 4.4 Visual prompt 的官方建议

视觉任务里，官方建议很朴素，但很重要：

- 要具体
- 要给足上下文
- 要说明约束
- 根据任务选 token budget

如果你要做 GUI / screen 型 Agent，可以直接采用下面的写法思路：

- 不要问：“这张图是什么？”
- 要问：“基于截图判断当前页面处于什么状态，并给出下一步唯一动作。”

### 4.5 Thinking 的官方建议

Gemma 4 的 thinking 不是“让你自己硬写 chain-of-thought 模板”，而是模型原生能力。

官方给出的几个要点：

- 在 Hugging Face 本地推理里，用 `enable_thinking=True`
- 在 Gemini API 里，Gemma 4 目前本质上是 `ON/OFF`，通过 `thinking_level="high"` 打开
- thinking 输出应该和最终 answer 分开解析
- 对于较大的 Gemma 4 模型，thinking 关闭时偶尔仍可能出现 ghost thought channel，官方通过空 thinking token 稳定这一行为

### 4.6 关于“怎么控制 thinking”

这里要区分两件事：

1. `官方明确支持的控制`
   - 开
   - 关

2. `工程上可行的调节`
   - 在 system prompt 里要求多想一步或少想一步
   - 对不同任务动态切换 thinking

官方文档明确提醒：Gemma 4 并没有被专门训练成接受任意格式的“手工注入思维链”。所以不要把一大段伪 chain-of-thought 当成稳定接口。

---

## 5. Prompt 模板建议

下面这些模板分为两类：

- `官方对齐写法`：遵循 Gemma 4 的 system / user / tool 结构
- `工程建议`：不是官方原句，但符合官方推荐的能力使用方式

### 5.1 云侧主规划器 Prompt

用途：Gemma 4 26B A4B / 31B

```text
You are the cloud planner of a hybrid edge-cloud agent.

Your job is to:
1. understand the user goal,
2. decide whether local context is sufficient,
3. call tools only when necessary,
4. minimize cost and latency,
5. return a concise final answer for the user.

Rules:
- Prefer internal knowledge tools over external tools when both may answer the question.
- For risky or irreversible actions, do not proceed without confirmation.
- If a tool is required, produce exactly one valid tool call at a time.
- If the task can be answered from provided context, do not call any tool.
- Do not expose internal reasoning.
```

### 5.2 端侧动作路由 Prompt

用途：FunctionGemma 或 Gemma 4 E2B/E4B

```text
You are an on-device action router.

Available actions are limited to the provided tools.
Choose the most appropriate tool only when the user request maps clearly to a supported action.

Rules:
- If the request is ambiguous, ask a clarifying question.
- If no available tool matches the request, do not invent one.
- Fill only parameters that are explicitly grounded in the user input or current device context.
- Do not explain; return the tool call or a short clarification.
```

### 5.3 RAG / 企业知识路由 Prompt

用途：解决“查内部知识库还是查外部搜索”的歧义

```text
You are an enterprise knowledge agent.

Tool policy:
- Use search_knowledge_base for internal policies, SOPs, travel rules, pricing rules, and company documents.
- Use web_search only for public facts not covered by internal documentation.

Rules:
- Prefer internal sources whenever the request may involve company policy.
- If both are needed, search internal sources first.
- If retrieved context is insufficient, then use external search.
```

### 5.4 GUI / Screenshot 下一步动作 Prompt

用途：屏幕型 Agent。这里是工程建议，不是官方现成模板。

```text
You are a screenshot-driven UI agent.

Given the current screenshot and the task goal:
1. identify the current page state,
2. decide the next best single action,
3. return exactly one action.

Available actions:
- click(x, y)
- type(text)
- scroll(dx, dy)
- press(key)
- wait()
- ask_user(question)

Rules:
- Never output more than one action.
- If the next target is uncertain, ask the user or wait.
- Prefer reversible actions before irreversible actions.
- Base your decision only on the screenshot, task goal, and supplied state.
```

### 5.5 什么时候开 thinking

建议打开：

- 多步规划
- 工具选择
- 参数填充容易出错的 function calling
- OCR 后推理
- 多图比较
- 复杂代码 / 算法题

建议关闭：

- 分类
- 关键词抽取
- 模板改写
- 固定格式转换
- 非复杂单步问答

---

## 6. 端云结合 Agent 的推荐分工

下面这个分工更贴近 Gemma 官方材料的实际边界。

```mermaid
flowchart LR
    U["User"] --> E["Edge Orchestrator"]
    E --> L1["Gemma 3n / Gemma 4 E2B-E4B"]
    E --> L2["FunctionGemma"]
    E --> L3["EmbeddingGemma (local index)"]
    E --> S["Safety Layer / ShieldGemma"]
    E --> C["Cloud Orchestrator"]
    C --> G1["Gemma 4 26B A4B / 31B"]
    C --> G2["Vector DB / RAG"]
    C --> G3["Tool Executor / APIs"]
    C --> G4["Human Approval / Audit"]
```

### 6.1 端侧建议做什么

- 语音 / 图像 / 文本入口理解
- 轻量会话记忆召回
- 固定动作映射
- 低延迟本地反馈
- 离线可用的基础操作

### 6.2 云侧建议做什么

- 长上下文汇总
- 跨工具编排
- 复杂多步规划
- 企业知识库 / 互联网检索
- 日志审计
- 审批与人类确认

### 6.3 哪些任务适合模型路由

| 任务类型 | 优先模型 |
| --- | --- |
| 本地设备动作 | `FunctionGemma` 或 `Gemma 4 E2B/E4B` |
| 本地多模态理解 | `Gemma 3n` 或 `Gemma 4 E2B/E4B` |
| 复杂规划 / 长上下文 | `Gemma 4 26B A4B / 31B` |
| RAG 召回 | `EmbeddingGemma` |
| 图像 / 文本安全 | `ShieldGemma` |
| 翻译 | `TranslateGemma` |

---

## 7. 官方给出的案例，分别能学到什么

### 7.1 AI Edge Gallery 的 Agent Skills

官方在 Google AI Edge Gallery 里展示了 Gemma 4 的 Agent Skills，重点不在“某个具体 app”，而在于这些模式：

- 查询外部知识源
- 生成图表 / 闪卡等交互内容
- 和其他模型组合
- 在设备上运行多步工作流

对你有价值的点：

- 这说明 Gemma 4 适合作为端侧 agent kernel
- 但实际技能仍然是外部程序提供的

### 7.2 FunctionGemma Mobile Actions

这条线最值得看，因为它直接对应“端侧动作代理”。

它告诉你：

- 小模型也能做 function calling
- 端侧动作集最好是固定且结构清晰的
- FunctionGemma 更适合通过微调贴合你自己的动作 schema

### 7.3 Agentic RAG

Cookbook 里有 Gemma 4 + ADK + Qdrant + Google Search 的 Agentic RAG 示例。

它展示的是：

- 不是所有问题都先检索
- 让模型自己决定什么时候调 RAG
- RAG 不够时再退到外部搜索

这非常适合你的“端云结合、多模型、多任务”思路。

### 7.4 HDP Agentic Security

这个示例非常关键，因为它把“函数调用安全”讲得很明确：

- 模型会生成 tool call
- 但是否执行，要有授权链
- 人类授权、审计、追踪，不应该由模型一笔带过

如果你的 Agent 将来会涉及：

- 发消息
- 发邮件
- 下单
- 修改系统状态
- 设备控制

这类安全链最好一开始就设计进去。

### 7.5 Business Email Assistant / Spoken Language Tasks

这两个项目的价值不在“业务本身”，而在于它们说明：

- 任务型调优不一定需要大量数据
- 20 个左右高质量样本就可能改变模型行为
- 领域任务的关键是样本质量和覆盖面，不是文档数量本身

---

## 8. 微调：官方到底建议你准备多少数据

## 8.1 官方明确说了什么

Gemma 官方微调总览给出的原则很直接：

- 数据一般是 `input -> expected response` 对
- 先从小数据集开始
- 调参数、看效果，不够再加数据
- 一些任务型应用，少到 `20` 组 prompt/response 就能影响模型行为

官方给出的两个非常具体的例子：

- Business Email Assistant：`10 ~ 20` 个示例
- Spoken Language Tasks：约 `20` 个示例

### 8.2 “要准备多少个文档”这个问法，最好改成“要准备多少个训练样本”

对 SFT / LoRA 来说，核心不是“多少个文档”，而是“多少个高质量训练样本”。

一个长文档可能只产生：

- 1 个差样本

也可能产生：

- 50 个好样本

所以你应该按下面这个方式想数据：

1. `文档`：知识来源
2. `样本`：训练单元
3. `评测集`：验证模型是不是学到了你要的行为

### 8.3 实操上建议准备多少样本

下面这部分是工程建议，不是 Google 官方硬指标。

| 目标 | 推荐起步样本量 | 说明 |
| --- | --- | --- |
| 改输出格式 / 语气 / 风格 | `20 ~ 100` | 官方案例已经证明 20 左右也可能有效 |
| 固定任务型问答 | `50 ~ 300` | 要覆盖不同说法和边界情况 |
| 工具选择歧义 / 路由规则 | `100 ~ 500` | 尤其要放“容易选错工具”的对照样本 |
| 专有 API / 非标准 schema | `200 ~ 1000+` | FunctionGemma 场景更常见 |
| 宽领域任务能力迁移 | `1000 ~ 10000+` | 这时已经不再是轻量修行为，而是实质性适配 |

### 8.4 不同模型的数据准备重点

#### Gemma 4 主代理

准备：

- 用户请求
- 正确的回答形态
- 什么时候该调用工具
- 什么时候不该调用工具
- 风险动作需要确认

重点：

- 任务拆解
- 回答质量
- 不乱调工具

#### FunctionGemma

准备：

- 用户请求
- 目标函数名
- 参数
- 不该调工具时的行为

重点：

- 工具选择准确率
- 参数填充准确率
- 多轮上下文中的动作延续性

#### EmbeddingGemma

它主要是 embedding 模型，不是你做 SFT 的首选对象。对它更现实的工作是：

- 语料清洗
- chunk 策略
- 向量维度 / 索引配置
- 检索评测

#### ShieldGemma

不是主代理微调首选，通常作为独立安全分类器使用。

### 8.5 数据设计要点

无论你调哪个模型，训练集至少要包含：

- 常见正例
- 容易混淆的近邻样本
- 拒答 / 澄清样本
- 不该调工具的样本
- 需要确认的高风险样本
- 参数缺失样本
- 错别字 / 口语 / 省略表达

如果是端云结合 Agent，还应该额外准备：

- 本地可完成 vs 必须上云 的分流样本
- 内部知识库 vs 外部搜索 的路由样本
- 低电量 / 离线 / 无权限时的退化样本

---

## 9. 微调方法：官方优先顺序怎么选

### 9.1 LoRA / QLoRA / PEFT

这是大多数团队的第一选择。

优点：

- 资源更省
- 训练更快
- 权重更小
- 更适合快速迭代

官方 Keras LoRA 文档明确指出：

- 全量微调成本高
- LoRA 更快、更省内存
- 产出的附加权重通常只有几百 MB

### 9.2 Full fine-tuning

适合：

- 你真的需要较深的行为改写
- 你有更强算力
- 你要针对很小模型做更激进适配

但要意识到：

- 成本高
- 对数据质量更敏感
- 更容易过拟合

### 9.3 分布式微调

当模型更大，或者要做 full precision / full tuning 时，官方给了分布式路径：

- Keras distributed tuning
- Google Cloud GKE
- Vertex AI
- MaxText / Tunix

### 9.4 一个实用判断

如果你现在还在调研阶段，建议顺序是：

1. Prompt
2. Eval
3. LoRA / QLoRA
4. Preference tuning
5. RL
6. Full fine-tuning

不要一上来就走 RL。

---

## 10. 强化学习 / 偏好优化：官方现状和建议

## 10.1 官方现在的重心仍然是 SFT

就 Gemma 官方文档本身而言，现在最成熟、最直接的材料还是：

- SFT
- LoRA / QLoRA
- FunctionGemma 的工具调用微调

也就是说，如果你想“按官方路线先搞起来”，优先级还是 SFT。

### 10.2 官方支持 RL 吗

支持，但更偏 Google 的 post-training 栈，而不是 Gemma 首页教程。

目前能看到的官方路径主要是：

- `Tunix`
  - 支持 SFT
  - PEFT
  - preference tuning
  - reinforcement learning
  - distillation
- `MaxText`
  - 单机 TPU 上支持 SFT 和 RL
  - 官方举了 GRPO 这类算法

### 10.3 那么 RL 什么时候值得上

工程建议：

只有在下面这些任务里，RL 才比较值：

- 有明确可验证 reward
- 多步规划质量差异大
- 数学 / 代码 / 逻辑类任务
- 工具调用成功率可以自动打分
- 长链路任务最终成功 / 失败可判断

如果你的问题只是：

- 输出格式不稳定
- 工具选错
- 术语不贴业务

那优先做：

- 更好的 SFT 数据
- 更强的评测
- 再考虑 preference tuning

### 10.4 一个官方优先的 post-training 路线

建议顺序：

1. `SFT`
   - 先把行为和格式拉正
2. `Preference tuning`
   - 当你想做“这个回答比那个更好”的优化
3. `RL`
   - 当你有自动 reward，且任务确实是长期规划型
4. `Distillation`
   - 用大模型合成数据，把流程蒸馏到小模型

### 10.5 做 Agent 时可定义的 reward

这一部分是工程建议：

- 工具是否选对
- 参数是否填对
- 是否触发了不该触发的工具
- 是否违反审批规则
- 最终任务是否成功
- 延迟 / token 成本是否超预算

如果你以后真做 RL，reward 一定要尽量可程序化验证。

---

## 11. 一个更现实的官方优先路线图

如果我是现在给这个项目排路线，会这样走：

### 阶段 1：能力盘点

- 定义端侧任务
- 定义云侧任务
- 定义工具清单
- 定义安全等级

### 阶段 2：最小系统

- 端侧：`Gemma 3n` 或 `Gemma 4 E2B/E4B`
- 动作路由：`FunctionGemma`
- 云侧主规划：`Gemma 4 26B A4B / 31B`
- 检索：`EmbeddingGemma`
- 安全：`ShieldGemma`

### 阶段 3：Prompt + Eval

- 先不微调
- 先把 system prompt、tool contract、eval 跑通
- 找到最常见失败模式

### 阶段 4：小规模 SFT

- 从 `20 ~ 100` 个高价值样本开始
- 只调你最关键的行为

### 阶段 5：扩数据

- 加入歧义样本
- 加入错误恢复样本
- 加入审批 / 拒答 / 澄清样本

### 阶段 6：Preference / RL（可选）

- 只有在自动 reward 足够清晰时再上

---

## 12. 你接下来最该补的 3 类数据

如果你真要做端云结合 Agent，我建议你最先整理的不是“海量文档”，而是下面三类数据。

### 12.1 工具路由数据

格式：

- 用户意图
- 应该选哪个工具
- 参数应该是什么
- 什么情况下不该调工具

### 12.2 任务拆解数据

格式：

- 用户目标
- 正确的步骤序列
- 每一步是否需要上云 / 下沉端侧

### 12.3 安全与审批数据

格式：

- 哪类动作必须确认
- 哪类动作必须拒绝
- 哪类动作可自动执行

这三类数据对 Agent 的价值，通常高于单纯堆知识文档。

---

## 13. 待验证 / 待继续研究的问题

下面这些问题官方没有给出统一标准答案，后面需要自己实验：

- 端侧到底是 `Gemma 3n` 还是 `Gemma 4 E2B/E4B` 更适合你的设备形态
- 云侧主模型是 `26B A4B` 还是 `31B`
- FunctionGemma 是否单独作为动作层，还是由 Gemma 4 统一负责 tool use
- 本地 RAG 和云侧 RAG 的分工边界
- thinking 开关在你的业务延迟预算下到底值不值
- 是否真的需要 RL，还是 SFT + preference tuning 就够了

---

## 14. 官方资料清单

### 核心文档

- Gemma 4 model overview  
  https://ai.google.dev/gemma/docs/core

- Gemma 4 model card  
  https://ai.google.dev/gemma/docs/core/model_card_4

- Gemma 4 prompt formatting  
  https://ai.google.dev/gemma/docs/core/prompt-formatting-gemma4

- Thinking mode in Gemma  
  https://ai.google.dev/gemma/docs/capabilities/thinking

- Function calling with Gemma 4  
  https://ai.google.dev/gemma/docs/capabilities/text/function-calling-gemma4

- Vision understanding  
  https://ai.google.dev/gemma/docs/capabilities/vision

- Image understanding  
  https://ai.google.dev/gemma/docs/capabilities/vision/image

### 专项模型

- Gemma 3n  
  https://ai.google.dev/gemma/docs/gemma-3n

- FunctionGemma overview  
  https://ai.google.dev/gemma/docs/functiongemma

- FunctionGemma formatting and best practices  
  https://ai.google.dev/gemma/docs/functiongemma/formatting-and-best-practices

- Fine-tuning with FunctionGemma  
  https://ai.google.dev/gemma/docs/functiongemma/finetuning-with-functiongemma

- Full function calling sequence with FunctionGemma  
  https://ai.google.dev/gemma/docs/functiongemma/full-function-calling-sequence-with-functiongemma

- EmbeddingGemma  
  https://ai.google.dev/gemma/docs/embeddinggemma

- ShieldGemma  
  https://ai.google.dev/gemma/docs/shieldgemma

### 运行与部署

- Get started with Gemma models  
  https://ai.google.dev/gemma/docs/get_started

- Run Gemma  
  https://ai.google.dev/gemma/docs/run

- Run Gemma with the Gemini API  
  https://ai.google.dev/gemma/docs/core/gemma_on_gemini_api

- Deploy Gemma with Google Cloud  
  https://ai.google.dev/gemma/docs/integrations/google-cloud

### 微调

- Gemma model fine-tuning  
  https://ai.google.dev/gemma/docs/tune

- Fine-tune Gemma in Keras using LoRA  
  https://ai.google.dev/gemma/docs/core/lora_tuning

- Full model fine-tune using Hugging Face Transformers  
  https://ai.google.dev/gemma/docs/core/huggingface_text_full_finetune

### 例子 / Cookbook

- Gemma Cookbook  
  https://github.com/google-gemma/cookbook

- Agentic RAG  
  https://github.com/google-gemma/cookbook/blob/main/tutorials/Agentic_RAG.ipynb

- Gemma 4 HDP Agentic Security  
  https://github.com/google-gemma/cookbook/tree/main/apps/Gemma_4_HDP_Agentic_Security

- Business email assistant  
  https://ai.google.dev/gemma/docs/business-email-assistant

- Tasks in spoken languages with Gemma  
  https://ai.google.dev/gemma/docs/spoken-language/task-specific-tuning

### 官方博客

- Gemma 4 launch blog  
  https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

- Bring state-of-the-art agentic skills to the edge with Gemma 4  
  https://developers.googleblog.com/en/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/

- FunctionGemma launch blog  
  https://blog.google/innovation-and-ai/technology/developers-tools/functiongemma/

- A Guide to Fine-Tuning FunctionGemma  
  https://developers.googleblog.com/en/a-guide-to-fine-tuning-functiongemma/

- Easy FunctionGemma finetuning with Tunix on Google TPUs  
  https://developers.googleblog.com/en/easy-functiongemma-finetuning-with-tunix-on-google-tpus/

- Introducing Tunix: A JAX-Native Library for LLM Post-Training  
  https://developers.googleblog.com/en/introducing-tunix-a-jax-native-library-for-llm-post-training/

- MaxText Expands Post-Training Capabilities: Introducing SFT and RL on Single-Host TPUs  
  https://developers.googleblog.com/maxtext-expands-post-training-capabilities-introducing-sft-and-rl-on-single-host-tpus/

---

## 15. 目前最重要的工程判断

如果只保留一句话：

> Gemma 4 给了你“会思考、会看图、会调工具”的模型内核；FunctionGemma 给了你“低成本动作路由”的边缘子模型；但真正的 Agent 产品能力，仍然来自你在 runtime、RAG、安全、审批、路由和评测上的系统设计。

---

## 16. 下一版文档建议

如果继续往下做，下一版最值得补的是：

1. 端云分层架构图（按你自己的业务来）
2. Prompt 模板库（按任务分类）
3. 工具 schema 设计规范
4. 微调数据模板
5. 评测指标与 benchmark 表

