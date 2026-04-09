# GitHub 项目学习笔记：msitarzewski/agency-agents

## 1. 项目基本信息

- 项目地址：https://github.com/msitarzewski/agency-agents
- 项目名称：`agency-agents`
- 我整理笔记的时间：2026-04-09
- 项目一句话定位：

> 一个“可直接拿来激活”的 AI 专家团队仓库，把大量不同领域的 agent 角色按部门组织起来，并提供跨工具安装与使用方式。

从 README 的表述看，它更接近：

- Agent 人才库
- 角色化 prompt/agent 系统
- 多领域专家模板集合
- 面向 Claude Code 及其他 AI coding/chat 工具的 agent 目录

它和前一个 `obra/superpowers` 的差异很大：

- `superpowers` 更像“流程纪律库”
- `agency-agents` 更像“专家角色库”

---

## 2. 这个项目是做什么的

README 的核心卖点很明确：

- 提供一整套专业化 AI agents
- 每个 agent 都不是简单的 prompt，而是有：
  - 身份设定
  - 个性风格
  - 核心任务
  - 关键规则
  - 工作流程
  - 交付物
  - 成功指标

项目作者想表达的不是：

- “给你一些提示词”

而是：

- “给你一整支虚拟 agency 团队”

这也是项目命名 `The Agency` 的来源。

---

## 3. 它整体怎么用

## 3.1 最直接的用法

README 给出的首选方式是用于 Claude Code：

```bash
cp -r agency-agents/* ~/.claude/agents/
```

然后在对话中直接激活某个 agent，例如：

- `activate Frontend Developer mode`
- `activate Backend Architect mode`

也就是说，它的基本使用单位是“单个 agent 文件”。

## 3.2 作为参考资料使用

即使不直接安装，也可以把每个 agent 文件当成高质量角色模板来阅读或改写。

每个 agent 通常包含：

- Identity & personality
- Core mission
- Critical rules
- Deliverables
- Workflow process
- Success metrics

这说明它既是运行时资产，也是学习材料。

## 3.3 多工具集成

README 还提供了：

```bash
./scripts/convert.sh
./scripts/install.sh
```

并声称支持多种工具环境，例如：

- Cursor
- Copilot
- Aider
- Windsurf
- Kimi
- OpenCode

所以这个项目不只服务 Claude Code，而是在尝试做跨 agent 平台分发。

---

## 4. 项目结构的第一印象

从仓库根目录可以看到它按“业务部门”组织：

- `engineering`
- `design`
- `marketing`
- `paid-media`
- `sales`
- `product`
- `project-management`
- `testing`
- `support`
- `spatial-computing`
- `specialized`
- `game-development`
- `academic`

这是一个很鲜明的组织方式。  
它不是按技术功能分类，而是按现实 agency / company 的“部门建制”分类。

这背后传达的设计思想是：

> 让用户像调用现实团队一样调用 AI agents。

这会让项目非常容易理解，也很有产品感。

---

## 5. 和 `superpowers` 的核心差异

这部分很重要，因为你已经看过前一个项目。

### `superpowers` 的核心

- 强调流程纪律
- 强调何时用什么 skill
- 强调 plan、TDD、review、verification
- 更像 agent workflow 操作系统

### `agency-agents` 的核心

- 强调角色分工
- 强调领域专家人格
- 强调产出风格和岗位职责
- 更像 agent 组织结构与人才市场

简单说：

- `superpowers` 在解决“怎么做更可靠”
- `agency-agents` 在解决“由谁来做更专业”

如果把两个项目结合看，会非常有意思：

- 一个提供流程纪律
- 一个提供角色专家

这其实可以组合成一个更完整的 agent operating model。

---

## 6. 我目前观察到的设计亮点

## 6.1 用“Division + Agent”模拟真实组织

这是这个项目最大的产品亮点之一。  
相比随机堆 prompt，它把 agent 放进：

- Engineering Division
- Design Division
- Testing Division
- Specialized Division

这种组织结构非常容易让用户产生直觉：

- 需求来了，该找哪个部门
- 一个项目需要哪些岗位协作

这是一种把 AI 能力“组织学化”的做法。

## 6.2 每个 agent 都有明确岗位边界

从 README 的 roster 看，很多 agent 的定义很细：

- `Frontend Developer`
- `Backend Architect`
- `Reality Checker`
- `Evidence Collector`
- `Agents Orchestrator`
- `MCP Builder`
- `Workflow Architect`

这种细分意味着它不是泛泛的“工程师 agent”，而是在尝试还原团队中的职能差异。

## 6.3 强调 personality + process + deliverables

这是它区别于普通 prompt 库的关键。  
README 明确说每个 agent 不只是模板，而是带：

- personality
- workflow
- deliverables
- success metrics

说明作者认为：

> 高质量 agent 不是“会说某个领域术语”，而是“像该岗位一样工作”。

## 6.4 有真实使用场景示例

README 里直接给了多种 team composition 示例，例如：

- Startup MVP
- Marketing campaign launch
- Enterprise feature development
- Paid media takeover

这使项目从“agent 清单”提升到“团队搭配手册”。

---

## 7. 这个项目最值得学习的地方

## 7.1 角色工程（Role Engineering）

这个项目最值得研究的不是某一条 prompt，而是：

- 如何定义一个岗位 agent
- 如何让 agent 既有个性，又不偏离任务
- 如何把岗位职责、产出要求、成功标准统一写进一个 agent 文件

这可以叫做：

> Role Engineering

这是 prompt engineering 的一个更高级变体。

## 7.2 组织化 agent 设计

它不是只设计单 agent，而是在设计：

- team roster
- 部门边界
- 多 agent 协作场景
- 编排入口

这意味着它已经从单体 prompt 进入了“agent organization design”的层次。

## 7.3 角色与交付物的绑定

很多 prompt 库强调“你是某某专家”，但没有严格定义产出。  
这个项目从 README 看，特别强调 deliverables 和 success metrics。

这说明它不是只追求角色沉浸感，而是追求：

- 角色是否真的带来不同质量的输出

---

## 8. 一个典型文件透露出的设计方式

我抽看了 `specialized/agents-orchestrator.md`，它非常能代表这个项目的风格。

这个 agent 的 frontmatter 和正文包含：

- `name`
- `description`
- `color`
- `emoji`
- `vibe`
- Agent personality
- Identity & Memory
- Core Mission
- Critical Rules
- Workflow phases

其中一个非常值得注意的点是：

它不仅描述“角色设定”，还直接内嵌了完整的 pipeline phase，例如：

- 先验证 spec 文件是否存在
- 调 project-manager-senior 做 task list
- 再调 ArchitectUX 做架构
- 再进入 dev ↔ QA 循环

这说明该项目里最强的一些 agent，已经不是静态角色，而是：

> 带流程编排能力的 operational agent

这和单纯“人格 prompt”完全不同。

---

## 9. 对研究生来说你能学到什么

## 9.1 学到如何设计“岗位型 agent”

你可以学习：

- 一个岗位的边界如何定义
- 一个岗位的语言风格是否重要
- 一个岗位的工作步骤如何表达
- 一个岗位的成功指标怎么设定

## 9.2 学到如何把组织结构搬进 AI 系统

这个项目不是抽象谈 multi-agent，而是直接用现实组织结构组织 AI。  
这是很强的产品和系统设计启发。

## 9.3 学到 prompt 不只是“指令”，还可以是“制度”

虽然这个项目比 `superpowers` 更偏角色，但强 agent 文件里也包含：

- rules
- workflow
- gating
- escalation

这说明 prompt 也可以承担制度化作用。

## 9.4 学到如何做 agent 产品化

这个仓库之所以传播快，不只是因为 agent 多，而是因为它做了三件产品化工作：

1. 有组织结构
2. 有清晰命名
3. 有安装与集成脚本

这比单纯发布 prompt 文本成熟很多。

---

## 10. 我初步看到的局限性

## 10.1 agent 数量很多，质量可能不均匀

这是这种大型 agent 库的自然风险。  
agent 一旦很多，就会出现：

- 有些定义非常成熟
- 有些可能只是初级模板

所以真正学习时，不能默认每个 agent 质量一样高。

## 10.2 角色多，不等于协作机制成熟

README 很擅长展示 roster，但从总览看，项目主要优势在角色设计。  
至于多 agent 的冲突解决、状态同步、验证闭环，未必像 `superpowers` 那么系统化。

## 10.3 personality 可能带来风格收益，也可能带来噪声

强人格让输出更鲜明，但也可能：

- 增加 token 成本
- 稀释任务重点
- 让某些 agent 过度表演化

这取决于每个 agent 文件是否把 personality 和 deliverable 平衡好。

---

## 11. 我给你的学习建议

如果你准备系统学习这个项目，我建议分三层：

### 第一层：看整体设计

重点看：

- 仓库如何分 division
- README 怎么定义“一个 agent”
- quick start 与多工具集成方式

### 第二层：挑代表性 agent 精读

我建议优先看这几类：

1. `Frontend Developer`
2. `Backend Architect`
3. `Agents Orchestrator`
4. `Reality Checker`
5. `Evidence Collector`
6. `Product Manager`
7. `MCP Builder`

因为它们能代表：

- 实现型 agent
- 架构型 agent
- 编排型 agent
- 验证型 agent
- 产品型 agent
- 工具型 agent

### 第三层：研究“可迁移模式”

你要问自己：

- 一个好 agent 文件的最小结构是什么
- 什么部分是人格包装，什么部分是真正有效的行为约束
- 哪些 agent 可以组合成稳定工作流
- 哪些地方还缺少验证机制

---

## 12. 我对这个项目的阶段性判断

如果用一句话概括：

> `agency-agents` 是一个高度产品化的“AI 专家组织库”，强项在角色设计、岗位细分和多领域覆盖，特别适合学习 role engineering 与 agent organization design。

它和 `superpowers` 代表了两种不同但互补的方向：

- `superpowers`：流程治理
- `agency-agents`：角色组织

如果未来你想做自己的 agent 系统，最值得借鉴的组合方式可能是：

- 用 `agency-agents` 设计角色
- 用 `superpowers` 约束流程

---

## 13. 下一步适合怎么继续

如果你继续研究这个项目，我建议下一轮直接做下面这件事：

> 把这个仓库里最关键的 8 到 12 个 agent 拆成独立 Markdown 笔记，分析它们的角色结构、工作流设计、亮点、可学习点和可改进点。

尤其值得先拆的文件：

- `specialized/agents-orchestrator.md`
- `testing/reality-checker.md`
- `testing/evidence-collector.md`
- `engineering/frontend-developer.md`
- `engineering/backend-architect.md`
- `product/product-manager.md`
- `specialized/mcp-builder.md`
- `specialized/workflow-architect.md`

---

## 14. 参考来源

本笔记基于我在 2026-04-09 查阅到的公开仓库页面整理：

- 仓库主页 README：https://github.com/msitarzewski/agency-agents
- 根目录结构：GitHub 仓库首页目录树
- 代表性 agent 文件：
  - `specialized/agents-orchestrator.md`

说明：

- 上述“亮点分析”“局限性”“与 superpowers 的比较”等内容是我基于仓库公开材料做出的分析性总结，不是仓库原文表述。
