# page-agent 图解学习指南

## 1. 说明

这份文档专门补图。

前面的笔记已经有：

- 总览理解
- 模块拆解
- 代码导向讲解

这一份的目标是：

- 用 Mermaid 流程图和结构图帮你建立整体脑图
- 让你在看源码前先知道“这个系统的形状”

---

## 2. 总体架构图

先看整个项目最核心的分层。

```mermaid
flowchart TB
    User[User Natural Language Task]
    PA[PageAgent]
    Core[PageAgentCore]
    PC[PageController]
    LLM[LLM Client Layer]
    UI[Panel / UI]
    EXT[Browser Extension]
    MCP[MCP Server]
    WEB[Docs / Website / Demo]
    DOM[Live DOM]

    User --> PA
    PA --> Core
    PA --> UI
    Core --> PC
    Core --> LLM
    PC --> DOM

    EXT --> PA
    MCP --> PA
    WEB --> PA
```

怎么理解：

- `PageAgent` 是装配层
- `PageAgentCore` 是 runtime
- `PageController` 连接真实页面
- `LLM` 负责模型调用
- `UI / Extension / MCP` 是产品化扩展层

---

## 3. 页面状态抽象流程图

这是 `page-agent` 最核心的一条链。

```mermaid
flowchart LR
    A[Live DOM] --> B[Capture DOM Tree]
    B --> C[Flatten to FlatDomTree]
    C --> D[Dehydrate / Simplify]
    D --> E[Index Interactive Elements]
    E --> F[Browser State Text]
    F --> G[LLM Reasoning Input]
```

这一张图对应的核心问题是：

- 页面如何从“浏览器对象”变成“LLM 可读状态”

你可以把 `PageController` 理解成整条链的执行者。

---

## 4. `getBrowserState()` 的输出结构图

前面的文档里反复提到 browser state，这里用图固定一下。

```mermaid
flowchart TD
    BS[Browser State]
    H[Header]
    C[Content]
    F[Footer]
    IE[Interactive Elements]

    BS --> H
    BS --> C
    BS --> F
    BS --> IE

    H --> H1[URL]
    H --> H2[Page Title]
    H --> H3[Viewport Info]

    C --> C1[Simplified Page Text]
    C --> C2[Visible Structure]

    F --> F1[Scroll Position]
    F --> F2[Remaining Page Hint]

    IE --> IE1[Indexed Buttons]
    IE --> IE2[Indexed Inputs]
    IE --> IE3[Indexed Selects / Links]
```

这个结构很重要，因为它说明：

- agent 不是“看整页”
- agent 是“看一个被工程化整理过的页面状态对象”

---

## 5. Agent Loop 流程图

这是 `PageAgentCore` 最值得你掌握的运行机制。

```mermaid
flowchart TD
    Start[Start Task] --> Observe[Observe Page State]
    Observe --> Prompt[Assemble Prompt]
    Prompt --> Call[Call LLM with MacroTool]
    Call --> Parse[Parse Structured Result]
    Parse --> Action[Execute Action]
    Action --> History[Write History / Activity]
    History --> Check{Action = done?}
    Check -- No --> Observe
    Check -- Yes --> End[Finish Task]
```

这就是一个典型的：

- observe
- reason
- act
- remember
- loop

agent runtime。

---

## 6. MacroTool 结构图

这是整个系统最聪明的约束设计之一。

```mermaid
flowchart TD
    MT[MacroTool Output]
    E[evaluation_previous_goal]
    M[memory]
    N[next_goal]
    A[action]

    MT --> E
    MT --> M
    MT --> N
    MT --> A

    A --> A1[click]
    A --> A2[type]
    A --> A3[scroll]
    A --> A4[select]
    A --> A5[done]
```

这张图的意义是：

- 每一步不是随便输出文本
- 每一步都必须同时给出评估、记忆、下一目标和动作

这就是为什么它的 traceability 很强。

---

## 7. 历史与活动事件分层图

很多人第一次看 agent 系统会把所有事件混在一起。  
`page-agent` 的成熟点之一就是把它们分开。

```mermaid
flowchart LR
    Step[One Agent Step] --> Hist[History Events]
    Step --> Actv[Activity Events]

    Hist --> H1[Observation Memory]
    Hist --> H2[Reasoning Trace]
    Hist --> H3[Action Record]
    Hist --> H4[Retry / Error Context]

    Actv --> A1[UI Feedback]
    Actv --> A2[Live Status]
    Actv --> A3[Human Readable Progress]
```

理解重点：

- `history` 偏 agent memory
- `activity` 偏用户界面反馈

---

## 8. 动作执行模型图

```mermaid
sequenceDiagram
    participant U as User Task
    participant Core as PageAgentCore
    participant L as LLM
    participant Ctrl as PageController
    participant Page as Web Page

    U->>Core: "Click login and fill form"
    Core->>Ctrl: getBrowserState()
    Ctrl->>Page: read DOM
    Ctrl-->>Core: browser state text
    Core->>L: prompt + MacroTool schema
    L-->>Core: action(click element #1)
    Core->>Ctrl: click(1)
    Ctrl->>Page: dispatch click
    Page-->>Ctrl: DOM updated
    Ctrl-->>Core: updated observation
```

这个时序图能帮助你理解：

- LLM 不直接操作页面
- 页面操作总是经过 `PageController`
- `PageAgentCore` 是调度中枢

---

## 9. 单页能力与扩展能力关系图

```mermaid
flowchart TB
    SP[Single Page Core Capability]
    EXT[Extension for Multi-Page Tasks]
    MCP[MCP for External Agents]
    UI[Panel for End Users]

    SP --> UI
    SP --> EXT
    SP --> MCP
```

这图想说明：

- 单页能力是内核
- 其它能力是围绕内核往外扩

这是一种很健康的产品演化方式。

---

## 10. 三条 GUI Agent 路线对比图

这张图最适合帮你建立领域坐标。

```mermaid
flowchart LR
    A[Browser Automation Route]
    B[Vision-based GUI Route]
    C[DOM-based In-page Route]

    A --> A1[External Control]
    A --> A2[Selectors / Browser Protocol]
    A --> A3[Strong Multi-Page Capability]

    B --> B1[Screenshots / OCR / VLM]
    B --> B2[General GUI Coverage]
    B --> B3[Higher Cost]

    C --> C1[In-page JavaScript]
    C --> C2[DOM Text Abstraction]
    C --> C3[Lightweight / Product-friendly]
```

`page-agent` 的位置就在第三条。

---

## 11. 你读源码时可以怎么配合这些图

建议这样看：

1. 先看这份图解文档
2. 再看 [04-code-oriented-study-guide.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/04-code-oriented-study-guide.md)
3. 再看模块拆解
4. 最后回头看源码

最推荐的对照顺序：

- 图 2 + `PageController`
- 图 5、6、7 + `PageAgentCore`
- 图 8 + action tool contract
- 图 9、10 + 领域理解

---

## 12. 你下一步最值得画的图

如果你准备自己做实验，我建议你接下来自己补两张图：

### 图 A：Failure Taxonomy 图

例如：

- 状态抽取失败
- 动作定位失败
- 页面变化理解失败
- 边界条件失败

### 图 B：实验记录流程图

例如：

- 任务输入
- 页面类型
- agent 轨迹
- 结果
- 失败标注
- 指标统计

这两张图会直接帮助你做研究。
