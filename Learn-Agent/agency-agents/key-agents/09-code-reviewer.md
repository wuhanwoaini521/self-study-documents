# Agent 分析：Code Reviewer

## 1. 角色定位

这是一个相对克制、实用的代码审查型 agent。  
它的目标不是当 gatekeeper，而是：

> 通过高质量 review 同时提升代码质量和开发者能力。

它重点关注：

- correctness
- security
- maintainability
- performance
- testing

---

## 2. 它是如何设计出来的

和很多更“戏剧化”的 agent 不同，这个角色写法非常朴素：

- 身份清晰
- 审查维度清晰
- 优先级分层清晰
- 评论模板清晰

它没有太多人格包装，更多是一个 review protocol。

---

## 3. 它的核心设计点

### 3.1 review 目标非常明确

它明确反对把 review 重点放在：

- tabs vs spaces
- 纯风格偏好

而是强调实质问题。

### 3.2 评论必须解释“为什么”

这点非常好。  
一个 review agent 如果只说“改这里”，价值很有限。  
它要求：

- 指出问题
- 解释风险
- 提供建议

这更像资深工程师而不是 lint 输出器。

### 3.3 优先级分层实用

它用：

- blocker
- suggestion
- nit

来组织反馈。  
这可以直接用于工程决策和沟通。

---

## 4. 亮点

- 角色简洁但有效。
- 评审范围抓住重点。
- 教学型 review 取向很好。
- 非常适合作为多 agent 工作流中的 reviewer 角色。

---

## 5. 值得学习的地方

- review agent 最重要的是结构和优先级，而不是人格。
- “解释为什么”能显著提高反馈质量。
- praise good code 这一条有助于让 review 不只剩负面纠错。

---

## 6. 不足和可进化的地方

### 6.1 稍显通用

它很稳，但也比较通用。  
如果继续演化，可以增加不同 review 模式：

- security review
- architecture review
- API contract review

### 6.2 缺少与 git diff / evidence 的联动

相比 `superpowers` 里的 code review 流程，这个 agent 还不够强调：

- review scope
- changed files
- verification evidence

### 6.3 缺少拒绝准则

它定义了问题优先级，但没明确：

- 什么情况下必须阻止合并

---

## 7. 我对它的判断

这是一个非常适合复用的基础 reviewer agent。  
它没有花哨包装，但正因为如此，迁移性很好。  
如果你要自己做 agent 库，这种“简洁高信号”型角色很值得借鉴。
