# agency-agents 代表性 Agent 拆解索引

## 1. 说明

这一组文件用于精读 `msitarzewski/agency-agents` 中最有代表性的 agent。

我优先选择了 8 个 agent，覆盖几个关键类型：

- 实现型
- 架构型
- 产品型
- QA/验证型
- 编排型
- 工具扩展型
- 流程建模型

这样能比较全面地看出这个仓库的设计语言。

---

## 2. 阅读顺序建议

1. [01-frontend-developer.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/01-frontend-developer.md)
2. [02-backend-architect.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/02-backend-architect.md)
3. [03-product-manager.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/03-product-manager.md)
4. [04-evidence-collector.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/04-evidence-collector.md)
5. [05-reality-checker.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/05-reality-checker.md)
6. [06-agents-orchestrator.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/06-agents-orchestrator.md)
7. [07-mcp-builder.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/07-mcp-builder.md)
8. [08-workflow-architect.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/08-workflow-architect.md)
9. [09-code-reviewer.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/09-code-reviewer.md)
10. [10-senior-developer.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/10-senior-developer.md)
11. [11-ux-architect.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/11-ux-architect.md)
12. [12-project-shepherd.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/12-project-shepherd.md)
13. [13-tool-evaluator.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/13-tool-evaluator.md)
14. [14-experiment-tracker.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/14-experiment-tracker.md)
15. [15-devops-automator.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/15-devops-automator.md)
16. [16-rapid-prototyper.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/key-agents/16-rapid-prototyper.md)

---

## 3. 我为什么选这 8 个

### `Frontend Developer`

代表典型实现型 agent，能看出项目如何定义“会写代码”的岗位。

### `Backend Architect`

代表架构与后端系统设计型 agent，适合观察其“资深工程师人格”的写法。

### `Product Manager`

代表非工程但强结构化交付的 agent，能看出该仓库不是只服务编码场景。

### `Evidence Collector`

代表一类非常鲜明的 QA agent，重点在“用证据压制幻想式汇报”。

### `Reality Checker`

代表更高一级的验收 gatekeeper，适合和 `Evidence Collector` 对比。

### `Agents Orchestrator`

代表真正的多 agent 编排器，不再只是一个岗位描述。

### `MCP Builder`

代表对前沿 agent 工具链有强感知的技术 agent。

### `Workflow Architect`

代表该仓库里最强的一类“规范生成者”，接近系统分析师/流程建模师。

### 第二批补充的 8 个 agent

- `Code Reviewer`: 质量反馈与工程教育型 agent
- `Senior Developer`: 强风格实现型 agent，代表该仓库的品牌化工程角色
- `UX Architect`: 设计与工程之间的基础设施桥梁
- `Project Shepherd`: 跨职能推进型 agent
- `Tool Evaluator`: 工具与平台选择型 agent
- `Experiment Tracker`: 实验设计与统计决策型 agent
- `DevOps Automator`: 基础设施自动化型 agent
- `Rapid Prototyper`: 速度优先与验证优先型 agent

---

## 4. 精读时你要特别关注的问题

- 这个 agent 是“人格包装”居多，还是“流程约束”居多？
- 它有没有明确 deliverables，还是主要靠角色氛围驱动？
- 它是单兵作战角色，还是多 agent 系统的一环？
- 它强调证据、验证和成功指标吗？
- 它对现实工程问题的处理，是具体的还是表演性的？

---

## 5. 当前阶段性结论

这 8 个 agent 已经能说明 `agency-agents` 的一个重要事实：

> 这个仓库里最好的 agent，不只是“写得有个性”，而是“把岗位职责、流程和交付结构都写出来了”。

也就是说，真正高质量的 agent 不是人格 prompt，而是：

- 人格
- 规则
- 流程
- 交付模板
- 成功标准

这五者的组合。
