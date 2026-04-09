# 技能分析：subagent-driven-development

## 1. 技能定位

这是整个仓库里最有“agent系统设计”味道的技能之一。

适用场景：

- 已有实现计划
- 任务之间大多独立
- 想在当前 session 内推进
- 平台支持子代理

它的核心公式可以概括为：

> 每个任务一个新子代理 + 每个任务两阶段 review + 主代理负责协调和集成。

---

## 2. 它是如何工作的

文档描述的流程很完整：

1. 主代理读计划并提取全部任务
2. 创建 Todo 跟踪
3. 为某个任务派发 implementer 子代理
4. 子代理如需上下文，可以先提问
5. implementer 实现、测试、提交并自审
6. 再派发 spec reviewer 检查是否符合计划
7. 若不符，implementer 修正并重审
8. spec 通过后，再派发 code quality reviewer
9. 若质量不过，implementer 修正并重审
10. task 完成后进入下一个任务
11. 全部完成后做整体 code review
12. 最后进入 `finishing-a-development-branch`

这是一个典型的 controller-worker-reviewer 编排。

---

## 3. 实现思想拆解

### 3.1 上下文隔离是核心

它明确强调：

- 子代理不应继承主会话完整历史
- 主代理应精准构造上下文

这其实是在解决 agent 系统里很常见的问题：

- 上下文污染
- 无关历史干扰
- 注意力分散

### 3.2 review 分成两层

它最有意思的地方是 review 顺序：

1. 先检查 spec compliance
2. 再检查 code quality

这很像现实工程中的先验收“有没有做对”，再看“做得好不好”。

这比只做单轮 review 更成熟。

### 3.3 主代理负责升级策略

如果 implementer 返回：

- `NEEDS_CONTEXT`
- `BLOCKED`

主代理要判断：

- 是补上下文
- 升模型
- 拆任务
- 还是请示人类

说明作者已经把 agent orchestration 看成一个动态控制过程，而不是一次性调用。

### 3.4 任务粒度、模型粒度、角色粒度三层拆分

该技能同时在三个层面做了分工：

- 任务拆分
- 角色拆分
- 模型能力分层

这很接近真实多 agent 系统的设计思路。

---

## 4. 亮点

- fresh subagent per task，显著降低上下文污染。
- 两阶段 review 的顺序设计非常好。
- implementer 的状态机定义得很清楚。
- 主代理不是执行者，而是协调者和质量门禁。
- 显式考虑成本与模型选型，不只是功能正确性。

---

## 5. 可学习的地方

- 多 agent 系统设计不能只讲“并行”，更要讲边界、上下文和回路。
- review 是流程的一部分，不是结束后补一刀。
- 子代理返回状态应结构化，这样主代理才能作出理性调度。
- “spec correctness”和“code quality”是两个不同维度。

---

## 6. 可进化的地方

### 6.1 reviewer 输出可以进一步结构化

例如要求 reviewer 明确输出：

- blocking
- non-blocking
- spec mismatch
- scope creep

这样更利于自动处理。

### 6.2 可加入冲突预测

在派发任务前自动标记：

- 共享文件
- 共享接口
- 高冲突风险区域

### 6.3 可加入任务后验学习

比如记录：

- 哪类任务常返回 `NEEDS_CONTEXT`
- 哪类任务常需要升模型

这样可以反向优化计划写法和子代理 prompt。
