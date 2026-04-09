# Agent 分析：Reality Checker

## 1. 角色定位

如果说 `Evidence Collector` 是 QA 检查员，`Reality Checker` 更像：

> 最终集成验收和生产就绪性把关者。

它的核心立场更强硬：

- 默认 `NEEDS WORK`
- 需要压倒性的证据才能通过
- 专门打击 fantasy approvals

---

## 2. 它是如何设计出来的

它和 `Evidence Collector` 有相似点：

- 都重证据
- 都重截图
- 都重现实对照

但 `Reality Checker` 增加了两层：

1. cross-validate QA findings
2. 做 end-to-end integration readiness 评估

所以它是更高层级的 gatekeeper。

---

## 3. 它的核心设计点

### 3.1 从“发现问题”升级到“认证把关”

它的输出不是一般 QA 报告，而是：

- realistic quality certification
- deployment readiness assessment

这意味着它承担的是 release gate 角色。

### 3.2 把“规格 vs 实现”对比做得更明确

它要求：

- quote original spec
- 对照 automated screenshots
- 对照 performance evidence
- 做 gap analysis

这比一般 QA 更接近验收审计。

### 3.3 默认评分偏保守

它直接写：

- C+/B- is normal
- production ready requires demonstrated excellence

这是非常鲜明的质量门控设计。

### 3.4 与 `Evidence Collector` 形成层级关系

`Evidence Collector` 更像 task-level QA。  
`Reality Checker` 更像 system-level integration certifier。  
这个角色分层设计很有意思。

---

## 4. 亮点

- 定位清晰，是个 release gate agent。
- 强调 cross-validation，不盲信前一个 QA。
- 很适合放在多 agent 流水线最后一关。
- 报告结构明显比普通 QA 更偏验收与认证。

---

## 5. 值得学习的地方

- agent 体系里，不能只有“执行者”和“检查者”，还需要“最终批准者”。
- 系统级验收与任务级 QA 应该分层。
- release readiness 需要比 bug list 更高层的判断框架。

---

## 6. 不足和可进化的地方

### 6.1 和 `Evidence Collector` 有一定重复

两者都依赖相近的截图证据和命令。  
未来可以进一步区分：

- `Evidence Collector`: task QA
- `Reality Checker`: integration + release gate

并压缩重叠部分。

### 6.2 偏前端/页面式系统

它的检查协议非常适合：

- 网站
- dashboard
- 页面交互型应用

但对于纯 API、数据平台、CLI 工具，适配度一般。

### 6.3 仍然偏截图驱动

作为 integration certifier，未来还可纳入：

- logs
- metrics
- tracing
- error budgets

这样会更完整。

---

## 7. 我对它的判断

这是一个很适合和 `Agents Orchestrator` 搭配的高等级验收 agent。  
它的价值不是发现更多 bug，而是阻止系统在“看起来差不多”的状态下被错误放行。
