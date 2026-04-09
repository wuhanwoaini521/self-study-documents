# obra/superpowers 技能拆解总览

## 1. 说明

本目录把 `obra/superpowers` 仓库中的核心能力拆成独立笔记，方便逐个学习。

分析对象主要包括两类：

1. `skills/` 目录下的核心技能
2. 支撑这些技能运行的平台机制与功能模块

我采用的分析模板基本一致：

- 这个技能/功能解决什么问题
- 它是如何工作的
- 它的亮点在哪里
- 你可以学习什么
- 如果继续演化，可以改什么

说明：

- 本目录中的“实现方式”是基于仓库文档结构、技能流程和安装说明做出的工程化分析，并不等同于项目作者的官方设计说明。
- 某些技能会引用其他 supporting files，我在相关文件中一并说明。

---

## 2. 推荐阅读顺序

如果你第一次系统学习这个仓库，建议按下面顺序读：

1. [01-core-mechanisms.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/01-core-mechanisms.md)
2. [02-using-superpowers.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/02-using-superpowers.md)
3. [03-brainstorming.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/03-brainstorming.md)
4. [04-writing-plans.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/04-writing-plans.md)
5. [05-executing-plans.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/05-executing-plans.md)
6. [06-subagent-driven-development.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/06-subagent-driven-development.md)
7. [07-test-driven-development.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/07-test-driven-development.md)
8. [08-systematic-debugging.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/08-systematic-debugging.md)
9. [09-verification-before-completion.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/09-verification-before-completion.md)
10. [10-requesting-code-review.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/10-requesting-code-review.md)
11. [11-receiving-code-review.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/11-receiving-code-review.md)
12. [12-dispatching-parallel-agents.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/12-dispatching-parallel-agents.md)
13. [13-using-git-worktrees.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/13-using-git-worktrees.md)
14. [14-finishing-a-development-branch.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/14-finishing-a-development-branch.md)
15. [15-writing-skills.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/15-writing-skills.md)
16. [16-platform-functions.md](/home/hans/self-github/self-study-documents/Learn-Agent/obra-superpowers-skills/16-platform-functions.md)

---

## 3. 技能清单

当前我确认到的核心 skills 包括：

- `using-superpowers`
- `brainstorming`
- `writing-plans`
- `executing-plans`
- `subagent-driven-development`
- `test-driven-development`
- `systematic-debugging`
- `verification-before-completion`
- `requesting-code-review`
- `receiving-code-review`
- `dispatching-parallel-agents`
- `using-git-worktrees`
- `finishing-a-development-branch`
- `writing-skills`

---

## 4. 我对整个仓库的总判断

如果只抽象成一句话：

> 这个仓库的核心不是“给 AI 更多知识”，而是“把软件工程的流程纪律做成可触发的技能单元”。

它的价值主要来自四点：

1. 把高水平工程师的隐性经验显式化。
2. 把大模型的自由生成，改造成受流程约束的执行。
3. 强调验证、 review、计划、调试、分工这些真正影响质量的环节。
4. 尝试让不同 agent 平台共享同一套方法论。

---

## 5. 最值得你重点学习的主题

如果你是软件方向研究生，优先关注：

- 技能触发机制是怎么设计的
- 为什么 `description` 字段只写“何时使用”而不是“怎么做”
- 为什么它大量使用强约束语言
- 为什么流程技能之间有明确调用顺序
- 为什么它把 review、验证、工作树隔离也做成技能

这几个点基本体现了它最成熟的方法论。
