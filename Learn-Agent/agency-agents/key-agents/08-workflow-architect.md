# Agent 分析：Workflow Architect

## 1. 角色定位

这是整个仓库里我认为最强、也最值得软件研究生深挖的 agent 之一。

它的定位不是程序员，也不是产品经理，而是：

> 在编码前把系统中所有 workflow、分支、失败路径、状态和 handoff 契约全部建模出来的人。

这几乎接近：

- 系统分析师
- 流程建模师
- 规格架构师

---

## 2. 它是如何设计出来的

它的表达方式非常鲜明：

- 你思考的是树，不是 prose
- 你输出的是 structured specifications
- 你不写代码，不做 UI 决策
- 你设计的是 code 和 QA 都能依赖的 workflow specs

它的正文包含：

- workflow discovery 方法
- workflow registry 设计
- 4 个 cross-referenced views
- critical rules
- handoff contract 规范
- workflow spec 模板

这已经不是普通 agent 提示，而是一整套 workflow specification methodology。

---

## 3. 它的核心设计点

### 3.1 先发现 workflow，再设计 workflow

它要求先读：

- route files
- worker/job files
- migrations
- orchestration config
- IaC
- config/env
- ADR 和设计文档

然后问：

- 什么触发它
- 接下来发生什么
- 失败怎么办
- 谁来清理

这一步极其成熟。  
它知道很多 workflow 并不会在产品文档里显式出现，而是藏在代码和基础设施里。

### 3.2 workflow registry 非常强

它设计了 4 个视图：

1. By Workflow
2. By Component
3. By User Journey
4. By State

这是整份 agent 文档里最让我觉得“接近系统方法论”的部分。  
因为它不是一份说明书，而是一个多视角 workflow knowledge model。

### 3.3 非 happy path 导向

它明确规定每个 workflow 必须覆盖：

- happy path
- input validation failures
- timeout
- transient failure
- permanent failure
- partial failure
- concurrent conflict

这几乎就是在把分布式系统和复杂业务系统的痛点系统化。

### 3.4 handoff contract 明确化

它要求每次 handoff 都写：

- payload
- success response
- failure response
- timeout
- recovery action

这对多系统协作和多 agent 协作都极有价值。

### 3.5 规格必须和代码持续比对

它强调：

- code 和 spec 很容易漂移
- 要始终检查两者是否一致
- 漂移不是正常现象，而是 bug 或文档债务

这是一种非常强的工程治理观。

---

## 4. 亮点

- 这是一个接近“方法论级”的 agent。
- 不只是会分析流程，而是提供流程建模框架。
- 对 failure path、state、handoff 的重视非常专业。
- 对大型系统、分布式系统、复杂业务流程特别有价值。

---

## 5. 值得学习的地方

- 很多 bug 不是代码写错，而是 workflow 没被显式建模。
- 编码前的路径建模，能明显降低后续返工和隐藏分支缺陷。
- registry 思维比单篇 spec 更适合复杂系统。
- 系统边界的契约化，是软件工程高级能力。

---

## 6. 不足和可进化的地方

### 6.1 成本很高

这种 workflow 建模方式非常强，但也很重。  
对于：

- 小型应用
- 快速原型
- 一次性脚本

可能成本过高。

### 6.2 需要较强的宿主执行能力

这个 agent 要想发挥作用，往往需要：

- 读很多文件
- 写很多文档
- 长上下文支持

所以不同平台上的效果会差异很大。

### 6.3 若缺乏后续执行联动，文档可能沉重

它非常强，但前提是：

- Backend Architect 会按 spec 落地
- QA 会按 spec 设计测试
- Orchestrator 会持续维护 registry

否则它可能沦为高质量但没人执行的文档资产。

---

## 7. 我对它的判断

如果你是软件工程方向研究生，这个 agent 很值得重点学习。  
因为它触及了几个真正高级的问题：

- workflow discovery
- workflow formalization
- state modeling
- contract definition
- spec/code drift governance

它已经超出了 prompt engineering，开始接近：

- knowledge engineering
- systems analysis
- software process design
