# GitHub 项目学习笔记：alibaba/page-agent

## 1. 项目基本信息

- 项目地址：https://github.com/alibaba/page-agent
- 项目名称：`page-agent`
- 我整理笔记的时间：2026-04-09
- 我观察到的最新仓库版本：`v1.7.1`
- 项目一句话定位：

> 一个“运行在网页内部”的 JavaScript GUI Agent，用自然语言控制当前网页界面，不依赖截图、多模态模型、Python 或 headless browser。

这是一个非常值得深入研究的项目，因为它代表了一条和很多传统 browser agent 不同的技术路线。

---

## 2. 这个项目是做什么的

从 README 和源码结构看，`page-agent` 的目标很明确：

1. 让网页本身具备被自然语言操控的能力。
2. 让 agent 直接在页面中运行，而不是从浏览器外部遥控页面。
3. 用 DOM 文本抽象替代截图和多模态理解。
4. 以极低接入成本，把 GUI Agent 能力嵌入现有 Web 产品。

README 中最关键的几句话其实已经点明了路线：

- No need for browser extension / python / headless browser
- Just in-page javascript
- Text-based DOM manipulation
- No screenshots, no multi-modal LLMs

这意味着它不是在做：

- Selenium / Playwright 风格自动化
- 浏览器外部的 RPA
- 依赖视觉模型识别按钮的系统

它在做的是：

> 把当前网页转换成适合 LLM 理解的结构化文本环境，再让 LLM 基于索引调用动作。

---

## 3. 为什么这个项目很值得你深入

如果你对这个领域很好奇，这个项目恰好站在几个关键交叉点上：

- GUI Agent
- Browser Agent
- DOM-based agent
- Tool-using LLM
- In-page AI Copilot
- Accessibility / assistive interaction
- MCP + browser control

它值得深挖的原因，不只是“它很火”，而是它在回答一个非常关键的问题：

> 做 Web GUI Agent，到底必须依赖视觉截图和浏览器外部控制吗？

`page-agent` 给出的答案是：

> 不一定。只要网页本身能提供足够好的 DOM 抽象，纯文本 agent 也能工作。

这是一条很有研究和工程价值的路线。

---

## 4. 它整体怎么用

## 4.1 最简单的使用方式

README 提供了两种主要接入方式。

### 方式一：直接通过 script 注入

适合快速体验，尤其是 demo 场景。

### 方式二：NPM 集成

```js
import { PageAgent } from 'page-agent'

const agent = new PageAgent({
  model: 'qwen3.5-plus',
  baseURL: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
  apiKey: 'YOUR_API_KEY',
  language: 'en-US',
})

await agent.execute('Click the login button')
```

这说明它的使用方式非常产品化：

- 创建 agent 实例
- 提供 LLM 配置
- 给一个自然语言任务
- agent 在当前页面执行

## 4.2 扩展能力

README 和开发结构中还能看到两个重要扩展：

- Chrome extension：用于多页面任务
- MCP server（Beta）：允许外部 agent 客户端控制浏览器

这意味着它并不满足于“页面内单页自动化”，而是在往更大的 agent 生态扩展。

---

## 5. 它和很多 Browser Agent 的根本区别

这一节是理解它最重要的部分。

## 5.1 传统路线

很多 browser agent 依赖：

- 截图
- OCR
- 多模态模型
- 浏览器外部控制
- headless browser
- Python runtime

这类路线的优点是：

- 更接近人类看页面的方式
- 能处理非标准 DOM 或 canvas 型内容

但缺点也明显：

- 成本高
- 延迟高
- 依赖权限多
- 集成复杂
- 产品内嵌困难

## 5.2 `page-agent` 路线

`page-agent` 依赖：

- 页面内 JS 注入
- DOM 抽取
- 文本化页面状态
- 交互元素索引
- LLM 的工具调用

这条路线的优点是：

- 更轻量
- 更容易嵌入 SaaS 产品
- 不依赖视觉模型
- 对接现有前端系统更方便
- 成本通常更低

但它也有明显限制：

- 强依赖 DOM 可读性
- 对 canvas / 复杂自绘 UI 可能无能为力
- 只在当前页面里天然最强
- 很难像完整 browser automation 那样做全浏览器级流程

所以它不是更“高级”的替代，而是非常明确的一条：

> 面向 Web 产品内嵌和 DOM-rich 页面控制的 agent 路线。

---

## 6. 仓库结构与架构分层

这个项目是 monorepo。  
从根目录 `package.json` 和 `AGENTS.md` 看，工作区包括：

- `packages/page-controller`
- `packages/ui`
- `packages/llms`
- `packages/core`
- `packages/page-agent`
- `packages/mcp`
- `packages/extension`
- `packages/website`

开发指南中明确提到它的核心是 4 个主要包，但从当前仓库结构看，实际已经扩展成更完整的产品架构。

我建议把它理解成下面五层。

## 6.1 `page-agent`

主入口层。  
职责是：

- 组合 core + controller + UI
- 形成最终对外使用的 `PageAgent` 类

源码里可以看到：

- `PageAgent` 继承 `PageAgentCore`
- 内部创建 `PageController`
- 再挂一个 `Panel`

这说明：

- `page-agent` 是“完整产品入口”
- `core` 才是纯 agent logic

## 6.2 `core`

这是 headless agent logic 层。  
职责包括：

- agent loop
- prompt assembling
- macro tool packing
- history / status / activity event system
- step execution

`PageAgentCore.ts` 的注释直接写了它的 Re-act 式 loop：

- observe
- think
- reflection
- action
- act
- loop

这是整个项目最关键的智能控制层。

## 6.3 `page-controller`

这是 DOM 操作和页面状态抽取层。  
职责包括：

- DOM tree 抽取
- interactive elements indexing
- simplified HTML 生成
- click / input / scroll / select 等动作执行
- visual mask

这个包非常关键，因为它决定了：

> 页面能不能被成功“文本化”给 LLM 理解。

## 6.4 `llms`

这是模型接入层。  
职责包括：

- LLM client
- OpenAI-compatible API 接入
- tool calling contract
- retry logic

从 `AGENTS.md` 可以看到它的定位是：

- reflection-before-action mental model

也就是说，它不是简单调用 LLM，而是服务于 agent loop 的推理结构。

## 6.5 `ui / extension / mcp / website`

这几个包分别承担：

- `ui`: 面板与交互界面
- `extension`: 浏览器扩展，多页面能力
- `mcp`: 对外控制入口
- `website`: 文档、网站、demo

这说明 `page-agent` 已经不是单库实验，而是在往完整产品生态发展。

---

## 7. 核心运行机制：它到底怎么工作

这一节是最重要的技术理解部分。

## 7.1 PageController 先把页面转成“适合 LLM 的文本环境”

`PageController` 的一个核心方法是 `getBrowserState()`。

它会构造三部分：

- `header`
- `content`
- `footer`

其中包含：

- 当前 URL
- 页面标题
- 页面尺寸和滚动信息
- 当前 viewport 位置
- 当前可交互元素列表
- 上下方还剩多少页面可滚动

这一点非常关键，因为它说明：

> 页面不是以截图形式，而是以“结构化文本浏览器状态”形式喂给 LLM。

## 7.2 DOM 被抽成 FlatDomTree，再脱水成 simplified HTML

`AGENTS.md` 里明确写了 DOM pipeline：

1. Live DOM -> `FlatDomTree`
2. Dehydration -> simplified text
3. LLM processing
4. Indexed operations

这条 pipeline 非常值得学习。

它本质上是在做：

- DOM 结构压缩
- 只保留对 agent 有用的语义
- 把交互元素变成编号对象

这和普通“把整页 innerHTML 交给 LLM”完全不是一回事。

## 7.3 LLM 不直接调用一堆工具，而是每一步必须调用一个 MacroTool

`PageAgentCore` 中 `#packMacroTool()` 是整个设计里非常聪明的一步。

它不是让模型自由选择输出格式，而是把每一步统一封装成一个大工具：

- `evaluation_previous_goal`
- `memory`
- `next_goal`
- `action`

而 `action` 里再选择具体工具。

这意味着每一步推理结果都强制包含：

- 对上一步的评估
- 当前记忆
- 下一步目标
- 实际动作

这极大提高了 agent 行为的可追踪性。

## 7.4 历史事件流是 agent 的工作记忆

`PageAgentCore` 维护了 `history`，其中包括：

- step
- observation
- user takeover
- error
- retry

它还区分了：

- History events：进入 LLM 上下文的持久记忆
- Activity events：只给 UI 的实时反馈

这个设计非常成熟，因为它把：

- agent memory
- UI telemetry

分开了。

## 7.5 每一步都是“观察 -> 组 prompt -> 调 LLM -> 执行动作 -> 写历史”

从 `execute()` 流程可以看出，一个 step 大致是：

1. `pageController.getBrowserState()`
2. 处理 observations
3. 组装 system prompt + user prompt
4. 将所有工具打包成 MacroTool
5. 调用 LLM
6. 解析 LLM 输出
7. 执行 tool action
8. 将结果写回 history
9. 判断是否 `done`

这是一套很标准但做得很清晰的 agent runtime。

---

## 8. Prompt 设计上有什么值得学

我看了 `packages/core/src/prompts/system_prompt.md`，它有几个关键点。

## 8.1 明确规定浏览器状态的文本格式

Prompt 详细定义了：

- 当前 URL
- interactive elements 如何编号
- 缩进代表父子结构
- 哪些元素是新出现的

这实际上是在训练模型适应一种“文本 DOM 语言”。

## 8.2 明确规定失败和停下来的条件

例如：

- captcha 不能做
- 重复动作不要超过 3 次
- 不要盲目登录
- 做不到就 `done(false)`

这说明 prompt 的目标不是“硬做成功”，而是“可预测、少破坏”。

## 8.3 强调 single page app 边界

Prompt 中明确限制：

- 只能处理单页面
- 不要跳出当前页面
- 不要点会打开新标签页的链接

这说明作者非常清楚当前系统的边界。

## 8.4 输出结构高度固定

Prompt 末尾甚至给了理想输出样式：

- evaluation_previous_goal
- memory
- next_goal
- action

说明整个 prompt 不是“鼓励推理”，而是在塑造稳定 agent traces。

---

## 9. 我认为这个项目最厉害的地方

## 9.1 找到了一个非常工程化的“低成本 GUI Agent”路线

很多人一提 GUI Agent，默认想到：

- 截图
- 多模态
- 浏览器自动化

`page-agent` 证明了另一条路线是可行的：

- 基于 DOM 语义和文本抽象

这对产品落地非常重要。

## 9.2 架构分层很清晰

它把：

- 控制页面
- 运行 agent
- 调 LLM
- 做 UI

拆得很干净。  
这使得项目很容易扩展：

- 接不同 LLM
- 加 extension
- 加 MCP
- 换 UI

## 9.3 “Traceability and predictability is more important than success rate”

这是 `AGENTS.md` 里我认为最重要的一句。

它说明作者对 agent 的价值判断是：

- 可解释
- 可预期
- 可追踪

优先于单纯追求看起来更高的成功率。

这个理念非常成熟。

## 9.4 明确承认 bad case 不可能全部覆盖

维护者在 issue #349 中说得很清楚：

- 边界情况只能逐步收集
- 不可能为了少数特殊网站无限放宽 HTML 清洗
- 因为那会带来 token 成本上升，并伤害更标准的网站

这说明这个项目不是在追求“万能网页自动化”，而是在认真做：

- trade-off
- 语义抽象
- 产品可持续性

---

## 10. 它的局限性也很值得你学习

## 10.1 强依赖 DOM 质量

如果网页：

- 语义极差
- 自定义交互过多
- 大量 canvas / shadow / 非标准组件

那么这条路线会变弱。

## 10.2 当前单页能力最自然，多页能力靠 extension 扩展

README 和 prompt 都说明：

- 核心强项在当前页面
- 跨页要靠 extension

这意味着多页工作流不是它最原生的能力。

## 10.3 文本抽象和 token 预算存在天然张力

抽象太粗：

- 模型理解不足

抽象太细：

- token 开销大
- 上下文变重

这几乎是 DOM-based agent 的核心难题。

## 10.4 不是所有 GUI 问题都适合 DOM-based 方法

比如：

- 复杂图形编辑器
- 画布应用
- 游戏 UI
- 视频编辑器

这些往往仍然更需要视觉感知。

---

## 11. 你可以从中学到什么

如果你想深入这个领域，这个项目至少能让你学到下面几层东西。

## 11.1 GUI Agent 的一种关键技术路线

你会学到：

- GUI Agent 不一定等于多模态 agent
- 纯文本 DOM route 也是很强的路线

## 11.2 如何做“可给 LLM 吃”的页面抽象

这其实是最核心的工程问题之一。

你可以重点研究：

- DOM flattening
- simplification
- index mapping
- semantic retention
- token budget control

## 11.3 如何把 agent 运行时做得可追踪

项目里的：

- MacroTool
- history stream
- activity stream
- reflection fields

都很值得学。

## 11.4 如何把研究原型推进成产品

从 monorepo 结构看，它已经在处理：

- npm 包
- demo
- docs
- extension
- mcp

这说明它不是停留在论文 demo，而是在做真实开发者产品。

---

## 12. 如果你想深入这个方向，建议重点研究哪些问题

下面这些是我认为你最值得继续追问的问题。

## 12.1 DOM-based GUI Agent 的状态表示怎么设计最优

这是核心中的核心。

你可以研究：

- 保留哪些属性最有用
- 如何减少 token
- 如何保留语义结构
- 如何处理动态内容

## 12.2 什么时候该用 DOM 路线，什么时候该用视觉路线

这会是一个很好的研究题目。

可以做比较：

- DOM-only
- vision-only
- DOM + vision hybrid

## 12.3 单页 agent 如何扩展到多页和更大工作流

这里会碰到：

- tab state
- session state
- navigation memory
- page transition planning

## 12.4 GUI Agent 的失败分类体系如何建立

例如：

- 元素未抽到
- 元素抽到了但描述不对
- LLM 选错 index
- 点击后页面变化理解错误
- 工具成功但任务失败

如果你做研究，这一类 failure taxonomy 很值得做。

## 12.5 如何评估 GUI Agent 的真实质量

不能只看：

- 是否最终成功

还要看：

- token 成本
- 步数
- 误操作风险
- 可追踪性
- 回退能力
- 对用户的扰动

---

## 13. 一个研究生视角下的学习路线

如果你真想把这个方向学深，我建议这样走。

### 第一阶段：读懂架构

先重点读：

- README
- `AGENTS.md`
- `docs/developer-guide.md`
- `packages/core/src/PageAgentCore.ts`
- `packages/page-controller/src/PageController.ts`
- `packages/core/src/prompts/system_prompt.md`

目标：

- 搞清楚 agent loop
- 搞清楚 DOM pipeline
- 搞清楚包之间的边界

### 第二阶段：抽象它的核心设计问题

重点回答：

- 页面状态如何表示？
- 动作如何索引？
- LLM 如何被约束？
- history 如何设计？
- 页面变化如何检测？

### 第三阶段：和其它路线对比

拿它和下面几类系统比较：

- Playwright automation
- browser-use
- 多模态 browser agent
- accessibility tooling

目标：

- 看到路线差异
- 看到 trade-off

### 第四阶段：做一个小实验

你可以自己做：

1. 给一个中后台系统页面
2. 让 Page Agent 做表单填写
3. 观察它失败在哪里
4. 改进 DOM 抽取或 prompt
5. 记录前后差异

这会比只读文档收获大得多。

---

## 14. 我对这个项目的总体判断

如果只用一句话总结：

> `page-agent` 是一个很典型、很有代表性的 DOM-based in-page GUI Agent 项目，它真正有价值的地方，不只是“能自动点按钮”，而是提出了一条适合 Web 产品内嵌、低成本、可追踪的 GUI Agent 工程路线。

它最值得你深入学习的三件事是：

1. 页面状态文本化
2. agent loop 设计
3. 产品化架构分层

如果未来你想继续在这个领域深入，`page-agent` 很适合作为：

- 入门的真实代码样本
- 理解 GUI Agent 路线分化的案例
- 做 DOM-based agent 实验的起点

---

## 15. 参考来源

本笔记基于我在 2026-04-09 查阅到的公开材料整理：

- GitHub 仓库主页：https://github.com/alibaba/page-agent
- README：https://raw.githubusercontent.com/alibaba/page-agent/main/README.md
- Developer Guide：https://raw.githubusercontent.com/alibaba/page-agent/main/docs/developer-guide.md
- AGENTS 说明：https://raw.githubusercontent.com/alibaba/page-agent/main/AGENTS.md
- 根目录 `package.json`
- `packages/page-agent/package.json`
- `packages/core/package.json`
- `packages/llms/package.json`
- `packages/page-agent/src/PageAgent.ts`
- `packages/core/src/PageAgentCore.ts`
- `packages/page-controller/src/PageController.ts`
- `packages/core/src/prompts/system_prompt.md`
- 维护者说明 issue #349：https://github.com/alibaba/page-agent/issues/349

说明：

- 上面的“技术路线分析”“研究建议”“优势与局限”等内容是我基于公开材料做出的工程化和研究化总结，不等同于项目作者原文表述。
