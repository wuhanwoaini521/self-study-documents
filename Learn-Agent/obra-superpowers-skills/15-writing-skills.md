# 技能分析：writing-skills

## 1. 技能定位

这是仓库中最“自反”的技能。  
它不是教你如何用 skill，而是教你如何创造新 skill。

它最重要的观点是：

> 写 skill，本质上是把 TDD 应用到过程文档。

---

## 2. 它是如何工作的

文档给出的核心流程是：

1. 先跑没有 skill 的 baseline 场景
2. 观察 agent 如何失败
3. 记录具体 rationalizations
4. 写 skill 去修正这些失败模式
5. 再验证有 skill 时 agent 是否遵循
6. 继续堵漏洞、做 refactor

这就是把 skill 当作“行为修复代码”来对待。

---

## 3. 实现思想拆解

### 3.1 skill 不是经验故事，而是可复用参考

文档明确区分：

- 技能是可复用技术、模式、工具、参考
- 技能不是你某次怎么做成了一件事的 narrative

这说明作者非常重视知识可迁移性。

### 3.2 它引入了“Claude Search Optimization”

这是整个仓库最有研究味道的部分之一。  
它发现：

- skill 能不能被正确触发，和 `description` 写法直接相关
- 如果 `description` 概括流程，模型可能跳过正文

所以它提出：

- `description` 只写 use when
- 不写 how

这其实是对模型检索和执行行为的经验建模。

### 3.3 把技能开发变成可测试过程

skill 不再是“我觉得这样写不错”，而是：

- baseline 是否真的失败
- 写 skill 后是否真的纠正行为

这非常像行为驱动的知识工程。

---

## 4. 亮点

- 将 TDD 扩展到文档和行为规范。
- 清楚地区分 skill 的触发信息和执行内容。
- 对 skill 命名、描述、结构都有清晰约束。
- 已经开始从“写提示词”走向“设计可检索知识单元”。

---

## 5. 可学习的地方

- 知识库设计也需要测试。
- prompt engineering 不应只看输出，还要看触发与检索。
- 一个 skill 的好坏，取决于是否真的改变了 agent 行为。

---

## 6. 可进化的地方

### 6.1 可以引入 skill benchmark

对每个 skill 定义一组 pressure scenarios，持续回归测试。

### 6.2 可以增加 skill versioning

便于比较：

- 哪个版本触发更准
- 哪个版本遵循度更高

### 6.3 可以将 CSO 扩展成跨平台 SSO

即 Skill Search Optimization，不只针对 Claude 风格行为，而是适配多个 agent 平台。
