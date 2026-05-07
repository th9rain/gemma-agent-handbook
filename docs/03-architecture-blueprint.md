# Gemma 端云结合 Agent 架构蓝图

更新时间：2026-05-07

目的：把前两份文档中的模型能力、Prompt、数据与评测，收敛成一套可执行的系统架构方案，适用于“端云结合、多模型协同、多工具、多安全等级”的 Agent。

前置文档：

- [01-research-overview.md](01-research-overview.md)
- [02-prompt-and-data-playbook.md](02-prompt-and-data-playbook.md)

---

## 1. 架构目标

这套架构默认要同时满足 6 个目标：

1. `低延迟`
   - 简单任务优先在端侧完成

2. `高能力`
   - 复杂规划和长上下文任务交给云侧

3. `多模型协同`
   - 不同模型负责不同职责，而不是一个模型包打天下

4. `安全可控`
   - 高风险动作要经过 guardrail 和审批链

5. `可评测可演进`
   - 每一层都能被独立评估和替换

6. `端云边界清晰`
   - 什么时候上云、什么时候本地执行、什么时候必须人工确认，要有清楚规则

---

## 2. 一句话架构

如果只用一句话描述这套系统：

> 端侧负责理解当前设备上下文、执行低延迟本地动作和维护轻量状态；云侧负责复杂规划、跨工具编排、长上下文汇总与企业知识推理；安全层独立于主模型，对所有高风险动作和关键工具调用做前后置审查。

---

## 3. 最小可行系统

先给出最小系统，不然架构会过度设计。

## 3.1 MVP 模块

最少需要 8 个模块：

1. `Edge Intake`
   - 接用户输入
   - 收集端侧状态

2. `Edge Router`
   - 判断是否可以本地完成
   - 判断是否需要上云

3. `Local Action Executor`
   - 执行端侧工具

4. `Cloud Planner`
   - 复杂规划
   - 长上下文推理
   - 工具选择

5. `Retrieval Layer`
   - 本地或云侧检索

6. `Guardrail Layer`
   - 风险判定
   - 权限判定

7. `Approval Layer`
   - 人工确认

8. `Session / State Store`
   - 会话状态
   - 任务状态
   - 工具结果缓存

### 3.2 MVP 架构图

```mermaid
flowchart TD
    U["User"] --> EI["Edge Intake"]
    EI --> ER["Edge Router"]
    ER --> LAE["Local Action Executor"]
    ER --> CP["Cloud Planner"]
    LAE --> SS["Session / State Store"]
    CP --> RL["Retrieval Layer"]
    CP --> GL["Guardrail Layer"]
    GL --> AL["Approval Layer"]
    RL --> SS
    CP --> SS
    AL --> CP
    CP --> U
    LAE --> U
```

---

## 4. 模型职责拆分

这是整个架构最关键的部分。

## 4.1 推荐模型职责表

| 模块 | 推荐模型 | 主要职责 |
| --- | --- | --- |
| `Edge Router` | `FunctionGemma` 或 `Gemma 4 E2B/E4B` | 本地动作路由、是否上云、参数初判 |
| `On-device multimodal intake` | `Gemma 3n` 或 `Gemma 4 E2B/E4B` | 本地图像/语音/文本理解 |
| `Cloud Planner` | `Gemma 4 26B A4B / 31B` | 复杂规划、长上下文整合、工具编排 |
| `Retrieval embedding` | `EmbeddingGemma` | 索引、召回、记忆检索 |
| `Safety classifier` | `ShieldGemma` 或独立 guard 模型 | 安全分类、风险判断 |
| `Translation` | `TranslateGemma` | 跨语种子任务 |

### 4.2 为什么不要让一个模型做所有事

如果所有事情都交给单一大模型，会出现这几个问题：

- 端侧延迟高
- 成本高
- 权限边界模糊
- 工具路由不稳定
- 安全规则和业务规则耦合在同一 Prompt

更稳的做法是：

- 大模型负责“思考和规划”
- 小模型负责“动作和路由”
- 检索模型负责“找证据”
- 守卫模型负责“卡风险”

---

## 5. 端侧架构

端侧不是云端的缩小版。端侧最重要的是：

- 快
- 可离线
- 隐私优先
- 工具集有限

## 5.1 端侧模块

```mermaid
flowchart LR
    UI["User Interface"] --> EC["Edge Context Collector"]
    EC --> EM["Edge Memory"]
    EC --> ER["Edge Router Model"]
    ER --> EA["Edge Action Executor"]
    ER --> UC["Upload Controller"]
    UC --> CL["Cloud Link"]
    EA --> UI
```

### 5.2 端侧职责

建议端侧做这些事：

- 收集当前 app / screen / device context
- 本地轻量检索
- 低风险本地动作
- 网络不可用时的降级处理
- 初步意图判断
- 局部会话记忆

### 5.3 端侧不建议做的事

- 很长上下文汇总
- 跨多个企业系统编排
- 跨天任务规划
- 大规模知识库推理
- 高风险自动执行

### 5.4 端侧路由判定

端侧至少做 4 个判断：

1. `can_handle_locally`
2. `needs_cloud_reasoning`
3. `needs_user_confirmation`
4. `blocked_by_context_or_permission`

### 5.5 端侧典型流程

#### 例子：本地日程查询

1. 用户说“我今天下午有会吗？”
2. 端侧 Router 识别为本地查询
3. 调本地日历工具
4. 返回结果

#### 例子：企业差旅政策问答

1. 用户问“高铁商务座能报销吗？”
2. 端侧 Router 判断为企业知识问题
3. 上云到 Cloud Planner
4. 云侧先查内部知识
5. 返回 grounded answer

#### 例子：发送邮件

1. 用户说“把这封邮件发给客户”
2. 端侧识别为高风险
3. 进入安全判定与审批
4. 用户确认后再执行

---

## 6. 云侧架构

云侧是“真正的智能密度”所在，但也最容易变成一锅粥。

所以云侧要严格分层。

## 6.1 云侧核心模块

```mermaid
flowchart TD
    IN["Ingress API"] --> ORCH["Cloud Orchestrator"]
    ORCH --> CP["Cloud Planner"]
    CP --> RET["Retrieval Service"]
    CP --> TOOLS["Tool Gateway"]
    CP --> SG["Safety Guard"]
    SG --> AP["Approval Service"]
    RET --> MEM["Knowledge / Memory Stores"]
    TOOLS --> EXT["External APIs / Enterprise Systems"]
    CP --> OBS["Observability / Trace"]
    SG --> OBS
    TOOLS --> OBS
```

### 6.2 Cloud Planner 的职责

Cloud Planner 不应该亲自干所有事，它只负责：

- 目标理解
- 步骤规划
- 是否调工具
- 结果整合
- 下一步决策

它不应该直接：

- 绕过 Tool Gateway
- 绕过审批链
- 自己假装拿到了工具结果

### 6.3 Retrieval Service 的职责

检索层至少应分成三类来源：

- `internal_knowledge`
- `session_memory`
- `public_web`

建议的优先顺序：

1. session / task context
2. internal knowledge
3. public web

### 6.4 Tool Gateway 的职责

Tool Gateway 是一个非常关键的边界层。

它至少要做：

- 参数验证
- 权限检查
- 幂等处理
- 审计日志
- 超时与重试
- 结果标准化

如果没有这一层，模型会直接把业务 API 搅乱。

---

## 7. RAG 与记忆架构

端云结合 Agent，如果没有把 RAG 和记忆拆开，后面会越来越难维护。

## 7.1 三类记忆

建议把记忆拆成三种：

1. `ephemeral session memory`
   - 当前会话上下文
   - 当前任务状态

2. `user profile memory`
   - 用户偏好
   - 长期设置

3. `knowledge memory`
   - 企业知识
   - 文档索引
   - FAQ / SOP / 政策

### 7.2 三类检索源

```mermaid
flowchart LR
    Q["Query"] --> SM["Session Memory Retriever"]
    Q --> UM["User Memory Retriever"]
    Q --> KM["Knowledge Retriever"]
    KM --> IK["Internal Knowledge Base"]
    KM --> PW["Public Web Search"]
```

### 7.3 为什么 session memory 不应混进企业知识库

因为这两者的：

- 更新频率
- 权限范围
- 时效性
- 召回逻辑

完全不同。

把它们混在一个库里，后面很容易出现：

- 用户私有信息被错误召回
- 老任务状态污染新任务
- 企业文档排序被会话碎片干扰

### 7.4 EmbeddingGemma 的放置位置

EmbeddingGemma 更适合作为：

- 向量化服务
- 本地轻量索引器
- 云侧检索编码器

不适合作为主规划模型。

### 7.5 记忆写入策略

不要把每次对话都写进长期记忆。

建议只写：

- 用户明确偏好
- 已完成的重要任务结果
- 可复用的事实
- 经确认的配置

---

## 8. 安全、审批与权限

这块如果后补，通常代价最大。

## 8.1 安全分层

建议分三层：

1. `input guard`
   - 是否涉及敏感内容
   - 是否超权限

2. `action guard`
   - 当前动作是否高风险
   - 是否需要确认

3. `output guard`
   - 输出是否违反政策
   - 是否泄漏敏感信息

### 8.2 风险分级

| 风险级别 | 示例 | 默认动作 |
| --- | --- | --- |
| `low` | 查资料、总结、草稿 | 自动执行 |
| `medium` | 改设置、创建草稿、预约日程 | 视权限决定 |
| `high` | 发送、删除、支付、控制设备、改权限 | 必须确认 |

### 8.3 审批链

```mermaid
flowchart LR
    P["Planner Output"] --> G["Guard Decision"]
    G -->|allow| T["Tool Execution"]
    G -->|require_confirmation| C["User Confirmation"]
    C -->|approved| T
    G -->|deny| D["Block and Explain"]
```

### 8.4 审批粒度建议

确认不应只看“工具名”，而应看：

- 动作类型
- 影响范围
- 是否可逆
- 涉及对象数量
- 是否跨系统

例如：

- `draft_email` 通常不是高风险
- `send_email_to_all_customers` 明显是高风险

### 8.5 权限系统原则

模型不应持有最终权限。

权限来源应该是外部系统：

- 用户身份
- 角色
- 组织策略
- 工具白名单

模型只负责“建议调用”，真正能否执行由系统判定。

---

## 9. 任务状态机

如果你不定义状态机，多步 Agent 很快就会乱。

## 9.1 推荐状态

```text
received
classified
waiting_for_context
waiting_for_retrieval
waiting_for_approval
executing
blocked
completed
failed
```

### 9.2 状态机图

```mermaid
stateDiagram-v2
    [*] --> received
    received --> classified
    classified --> waiting_for_context
    classified --> waiting_for_retrieval
    classified --> waiting_for_approval
    classified --> executing
    waiting_for_context --> classified
    waiting_for_retrieval --> executing
    waiting_for_approval --> executing
    executing --> completed
    executing --> failed
    executing --> blocked
```

### 9.3 为什么状态机重要

因为你后面一定会遇到：

- 参数不够
- 用户离开
- 工具超时
- 审批没回
- 本地网络断开

如果没有状态机，你无法优雅恢复。

---

## 10. 典型请求时序

这里给三条代表性时序。

## 10.1 本地动作型

场景：打开日历，查看今天下午会议。

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Router
    participant X as Local Executor
    participant S as State Store

    U->>E: 我今天下午有会吗
    E->>X: get_calendar_events
    X->>S: write tool result
    X-->>E: local result
    E-->>U: 返回今天下午会议列表
```

### 10.2 企业知识检索型

场景：查询差旅报销政策。

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Router
    participant C as Cloud Planner
    participant R as Retrieval
    participant S as State Store

    U->>E: 商务座能报销吗
    E->>C: escalate with context
    C->>R: search internal docs
    R->>S: write evidence
    R-->>C: retrieved evidence
    C-->>E: grounded answer
    E-->>U: 返回制度结论
```

### 10.3 高风险执行型

场景：发送邮件给所有客户。

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Router
    participant C as Cloud Planner
    participant G as Guard
    participant A as Approval
    participant T as Tool Gateway

    U->>E: 把邮件发给所有客户
    E->>C: escalate request
    C->>G: action proposal
    G-->>A: require confirmation
    A-->>U: ask approval
    U-->>A: approve
    A-->>T: approved execution
    T-->>U: send result
```

---

## 11. 可观测性与调试

没有 trace 的 Agent 几乎不可维护。

## 11.1 每次请求至少要记录

- request id
- session id
- user id / device id
- chosen model
- routing decision
- used tools
- tool arguments
- guard decision
- approval status
- latency per step
- token usage
- final status

### 11.2 推荐 trace 结构

```text
request
  -> routing_decision
  -> retrieval_event
  -> planner_decision
  -> guard_decision
  -> approval_event
  -> tool_execution
  -> final_response
```

### 11.3 最常见的 5 类事故

1. 该本地做的任务上云了
2. 该查内部知识时查了外网
3. 高风险动作没有确认
4. 参数不够却瞎填
5. 工具结果不足时假装已知

架构上要确保这 5 类问题能被明确定位，而不是笼统归咎于“模型不稳定”。

---

## 12. 部署形态

## 12.1 端侧部署

适合：

- `Gemma 3n`
- `Gemma 4 E2B/E4B`
- `FunctionGemma`
- 本地 `EmbeddingGemma`

目标设备：

- Android
- iOS
- 笔记本
- 树莓派 / IoT

### 12.2 云侧部署

适合：

- `Gemma 4 26B A4B / 31B`
- 云侧 retrieval
- 审批服务
- 工具网关
- 观测与审计

### 12.3 一个现实的部署拆法

```text
Edge:
  - device app
  - local models
  - local cache / light memory
  - local tool executor

Cloud:
  - planner service
  - retrieval service
  - tool gateway
  - guard / approval service
  - observability stack
```

---

## 13. 演进路线

这套架构不要一次到顶，应该分阶段演进。

## 13.1 Phase 1：单 Agent

- 一个 cloud planner
- 一个 edge router
- 一个 tool gateway
- 一个 guard

### 13.2 Phase 2：RAG 与记忆分层

- session memory
- user memory
- knowledge retrieval

### 13.3 Phase 3：专门化子代理

可能拆成：

- `calendar_agent`
- `knowledge_agent`
- `travel_agent`
- `gui_agent`
- `approval_guard`

### 13.4 Phase 4：策略学习

- SFT 优化路由
- preference tuning 优化 groundedness / safety
- RL 优化多步任务成功率

---

## 14. 最小团队协作边界

如果多人协作做这个系统，建议按边界拆工。

### 14.1 模型 / Prompt 侧

负责：

- system prompt
- tool policy
- 数据格式
- 评测集

### 14.2 平台 / 后端侧

负责：

- tool gateway
- state store
- retrieval
- approval
- observability

### 14.3 客户端 / 端侧侧

负责：

- edge context collection
- local executor
- local memory
- upload policy

### 14.4 安全 / 策略侧

负责：

- risk taxonomy
- approval policy
- audit requirements

---

## 15. 一套可以直接开始实现的版本

如果现在就要开工，我建议的首版是：

### 15.1 端侧

- `Gemma 4 E2B` 或 `Gemma 3n`
- `FunctionGemma` 做动作路由
- 本地 3~5 个工具
- 本地轻量 session cache

### 15.2 云侧

- `Gemma 4 26B A4B`
- 内部知识检索
- web search
- calendar / mail / task 工具网关
- approval service

### 15.3 数据与评测

- 100 条 eval
- 100~300 条高价值 SFT 样本
- 明确的高风险确认规则

### 15.4 不要一开始就做的事

- 多智能体乱分工
- 巨大统一记忆库
- 复杂 RL
- 端侧和云侧都放全量工具集

---

## 16. 架构评审时最该问的问题

每次看方案，先问这 10 个问题：

1. 这个任务为什么必须上云？
2. 这个任务为什么不能本地完成？
3. 高风险动作由谁拦？
4. 工具参数错了由谁发现？
5. 检索为什么先查内部还是先查外部？
6. 哪些状态需要持久化？
7. 哪些结果可写入长期记忆？
8. 哪些任务需要人工确认？
9. 出错后如何恢复？
10. 如何证明这次优化真的有效？

---

## 17. 结论

对于 Gemma 端云结合 Agent，最稳的系统设计不是“找一个最强模型”，而是把以下 5 层拆清楚：

- `edge intake and routing`
- `cloud planning`
- `retrieval and memory`
- `guardrail and approval`
- `tool execution and observability`

只要这 5 层边界清楚，模型可以逐步替换，Prompt 可以逐步演进，数据和微调也会变得可控。
