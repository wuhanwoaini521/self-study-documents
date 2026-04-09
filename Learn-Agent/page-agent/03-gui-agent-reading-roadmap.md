# GUI Agent 领域阅读路线图

## 1. 这份路线图的目标

这份路线图不是简单列一堆资料，而是给你一个：

- 适合软件方向研究生
- 能围绕 `page-agent` 深挖
- 能逐步建立领域坐标系

的学习路径。

目标不是“一次看完所有东西”，而是：

> 让你在 GUI Agent / Browser Agent 方向建立可持续的知识框架。

---

## 2. 我建议的总体学习顺序

建议分 5 个阶段。

1. 先把 `page-agent` 吃透
2. 再理解 browser automation 基础
3. 再比较 vision route 和 DOM route
4. 再进入 tool-using agent / runtime / evaluation
5. 最后形成自己的研究问题

---

## 3. 第一阶段：把 `page-agent` 真正吃透

这一步你已经开始了，但还要有意识地反复回看。

### 重点材料

- [00-overview-learning-notes.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/00-overview-learning-notes.md)
- [01-field-landscape-and-research-directions.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/01-field-landscape-and-research-directions.md)
- [01-page-controller.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/01-page-controller.md)
- [02-page-agent-core.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/02-page-agent-core.md)
- [03-prompt-and-tool-contract.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/03-prompt-and-tool-contract.md)

### 你要回答的问题

- DOM-based route 的核心假设是什么？
- 页面状态是怎么表示的？
- action contract 为什么有效？
- traceability 为什么被放在成功率之前？

### 学习目标

做到：

- 你能不看代码，自己把 `page-agent` 架构讲明白

---

## 4. 第二阶段：补齐 Browser Automation 基础

你要理解 `page-agent`，必须知道它不是从真空里来的。  
它是在替代或重构一部分传统 browser automation 的问题。

### 建议学习主题

- Playwright 的页面控制模型
- Puppeteer 的元素定位与操作模型
- Selenium 的历史路线

### 重点不在 API 细节，而在概念

你要看的是：

- 页面如何被外部程序控制
- selector / locator 是怎么工作的
- 多页面 / 多 tab / 等待机制怎么处理
- 为什么传统自动化强但不够“agent 化”

### 学习目标

做到：

- 你能清楚说出 `page-agent` 和传统自动化系统的结构差异

---

## 5. 第三阶段：理解 Vision Route 与 DOM Route 的分化

这是 GUI Agent 方向最重要的分叉之一。

### 你要重点比较的维度

- 状态表示
- 动作定位
- token 成本
- 失败模式
- 可解释性
- 多样 UI 适应性

### 你不一定非要把所有视觉 agent 都读深

更重要的是建立对比框架：

- 为什么 vision 更通用
- 为什么 DOM 更轻更准
- 为什么 hybrid 可能是未来方向

### 学习目标

做到：

- 你能解释不同 GUI Agent 路线各自适合什么问题

---

## 6. 第四阶段：补 Tool-Using Agent 与 Runtime 知识

`page-agent` 虽然是 GUI Agent，但它本质上也是 tool-using agent。

你要补的不是“网页知识”，而是 agent 系统知识。

### 建议重点主题

- ReAct 风格 agent loop
- Tool calling / function calling
- Structured output
- Memory / trajectory / trace
- Error recovery
- Human-in-the-loop

### 结合 `page-agent` 看

尤其关注：

- MacroTool 为什么比自由输出更稳
- history / activity 两类事件为什么要分开
- 什么样的 runtime 才适合产品系统

### 学习目标

做到：

- 你能把 `page-agent` 同时看成 GUI Agent 和通用 agent runtime 的一个实例

---

## 7. 第五阶段：进入 Evaluation 与 Failure Analysis

很多人学到这里就停在“原理懂了”。  
但真正进入研究，下一步一定是：

- 怎么评估
- 怎么分类失败
- 怎么做改进实验

### 建议重点主题

- success rate 之外的指标
- trajectory quality
- action precision
- token efficiency
- recovery ability
- safety / misoperation risk

### 学习目标

做到：

- 你不只会看 demo 成功没成功，而会设计一套合理评估体系

---

## 8. 你现在最适合读什么类型的材料

我建议不要一开始就疯狂追论文和项目名。  
更合理的是按“材料类型”读。

## A 类：系统源码与文档

目的：

- 理解真实工程系统怎么搭

代表：

- `page-agent` 这类项目的 README、架构文档、核心类

## B 类：自动化工具文档

目的：

- 理解传统浏览器控制的边界和能力

代表：

- Playwright / Puppeteer 官方文档

## C 类：Agent 系统方法论

目的：

- 理解 loop、memory、tool contract、traceability

代表：

- ReAct / tool-use / function-calling 相关资料

## D 类：评估与失败分析材料

目的：

- 学会怎么真正做研究和比较

代表：

- benchmark 思路
- ablation 思路
- failure case analysis

---

## 9. 一个 4 周阅读与实验结合路线

如果你想务实推进，我建议按下面节奏。

## 第 1 周：系统理解周

任务：

- 精读 `page-agent`
- 画出自己的架构图
- 写出自己的 GUI Agent 三路线对比表

产出：

- 一页架构图
- 一页路线比较表

## 第 2 周：自动化与对比周

任务：

- 理解 Playwright / Puppeteer 的基本控制范式
- 对比 `page-agent` 的页面内路线

产出：

- “DOM route vs browser automation route” 比较表

## 第 3 周：Agent runtime 周

任务：

- 把 `page-agent` 看成 tool-using agent
- 重点看 MacroTool、history、done 机制

产出：

- 一页 runtime 设计总结

## 第 4 周：评估与问题发现周

任务：

- 设计 failure taxonomy
- 设计最小实验

产出：

- 一页实验计划
- 一页 failure taxonomy 草稿

---

## 10. 你读资料时必须反复问自己的 10 个问题

以后你看任何 GUI Agent 项目，都建议用下面这 10 个问题审视。

1. 页面状态怎么表示？
2. 动作如何定位？
3. 动作空间有多大？
4. memory 如何保存？
5. 错误怎么恢复？
6. 成功怎么定义？
7. 边界条件写清楚了吗？
8. 它最适合哪种页面？
9. 它最怕哪种页面？
10. 它更像研究原型还是产品系统？

---

## 11. 如果你想更快进入研究状态

我建议你把阅读目标从“我还要多看几个项目”改成：

- 我能不能自己提出 3 个靠谱研究问题

例如：

1. DOM 压缩策略如何影响任务成功率？
2. 哪些失败来自状态表示，哪些失败来自动作规划？
3. DOM-only 在什么场景下必须升级为 hybrid？

当你能稳定提出这类问题时，说明你已经开始进入研究状态了。

---

## 12. 最后的建议

不要把 GUI Agent 这个方向学成“项目收藏”。  
更好的方式是：

> 以 `page-agent` 为中心，建立你自己的比较框架、失败分类框架和实验问题框架。

这样你之后再看任何新项目，都不会只是“感觉这个很厉害”，而会知道：

- 它走的是哪条路
- 它解决了什么
- 它牺牲了什么
- 你能从中学到什么
