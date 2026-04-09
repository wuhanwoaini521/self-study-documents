# 核心机制总析

## 1. 这一层在解决什么问题

`superpowers` 的真正核心不是某个单独 skill，而是“技能如何被发现、如何被触发、如何形成工作流链路”。

它要解决的问题是：

- AI 明明会很多东西，但经常不按正确流程做
- 模型知道 TDD、review、debugging，但不会稳定主动使用
- 复杂任务需要一套方法链，而不是一个孤立提示词

所以它设计的是一个“技能化的流程控制层”。

---

## 2. 核心机制有哪些

### 2.1 Skill 作为最小能力单元

仓库把每个技能都放在独立目录中，以 `SKILL.md` 为入口。

这意味着：

- 一个技能就是一个可检索、可加载、可复用的知识单元
- 触发条件、核心流程、禁忌事项、集成关系都放在一个地方
- 能被不同平台以相近方式发现

这是一种非常轻量但高可移植的设计。

### 2.2 `description` 驱动的自动触发

从 `writing-skills` 和 `README.codex.md` 可以看出，技能发现依赖 `SKILL.md` frontmatter，尤其是：

- `name`
- `description`

这里最关键的设计点是：

> `description` 只描述“什么时候该用”，不描述技能的执行流程。

原因是作者发现，如果 `description` 直接概括流程，模型可能只看摘要而不认真读正文，导致流程被简化甚至走样。

这是整个仓库最值得学习的 prompt engineering 经验之一。

### 2.3 `using-superpowers` 作为总入口

它要求代理在“任何响应之前”先检查技能是否适用，甚至 clarifying question 之前也要先看 skill。

这相当于给整个系统加了一层 meta-rule：

- 不要先行动
- 先判断该用什么流程

这个入口技能是全仓库能稳定工作的关键。

### 2.4 技能之间形成调用链

这个仓库不是平铺的技能列表，而是有明显的编排关系：

- `brainstorming` -> `writing-plans`
- `writing-plans` -> `subagent-driven-development` 或 `executing-plans`
- `subagent-driven-development` -> `requesting-code-review` -> `finishing-a-development-branch`
- `systematic-debugging` -> `test-driven-development`
- `using-git-worktrees` 为执行类技能提供隔离环境

也就是说，它不是“工具箱”，更像“受约束的流程图”。

---

## 3. 这个机制为什么有效

### 3.1 它限制了 AI 最危险的自由度

大模型最容易出问题的地方通常不是不会写代码，而是：

- 提前下结论
- 跳步骤
- 省略验证
- 同时做太多事
- 为了显得高效而不做必要检查

`superpowers` 的写法几乎都在压制这些倾向。

### 3.2 它把“行为规范”放在比“任务内容”更前面

传统 prompt 多半是：

- 你要做什么

而这里更强调：

- 你必须按什么方式做

这代表它认为 agent 可靠性的关键，在于过程约束，而不只在于需求表达。

### 3.3 它适合复用和演化

每个技能是独立文件，带来几个好处：

- 好维护
- 好测试
- 好替换
- 好迁移

如果以后新增更细技能，比如 `schema-migration` 或 `secure-implementation`，完全可以按同一模式扩展。

---

## 4. 亮点

- 把“何时触发”和“如何执行”分离，降低模型偷懒概率。
- 用技能链表达工作流，而不是靠用户每次手动提醒。
- 把验证、review、worktree 这些通常被当成附属步骤的内容，提升为一级技能。
- 强调 skill body 才是完整协议，description 只是检索入口。

---

## 5. 你可以学习什么

- 如何把 prompt 从“一段要求”升级成“可触发流程单元”
- 如何设计技能之间的依赖关系
- 如何在 AI 系统里实现工程治理
- 如何把“人类专家经验”做成半结构化规则库

---

## 6. 可以进化的方向

### 6.1 技能依赖图可以更形式化

现在主要靠文档说明调用关系。未来可以加：

- machine-readable dependency graph
- skill priority schema
- workflow state machine

这样更适合自动编排和评估。

### 6.2 增加技能遵循度评估

目前主要依赖代理“自觉遵守”。未来可增加：

- 是否真的先调用了 skill
- 是否真的跑了验证命令
- 是否按规定执行了两阶段 review

这会让系统从“规范建议”走向“行为审计”。

### 6.3 可以抽象成更通用的 Agent Workflow DSL

如果把这些技能进一步形式化，未来甚至可以表达为：

- 触发条件
- 前置技能
- 必经步骤
- 退出条件
- 失败回滚策略

那就不只是技能文档，而会变成真正的 agent workflow language。
