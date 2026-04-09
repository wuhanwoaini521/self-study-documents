# 技能分析：requesting-code-review

## 1. 技能定位

这个技能用于：

- 完成一个重要任务后
- 完成 major feature 后
- merge 前
- 或者复杂问题卡住时

它的作用不是泛泛地“请帮我看看”，而是：

> 构造一个上下文精准、范围明确、带 git 区间的 reviewer 调用。

---

## 2. 它是如何工作的

技能流程大致是：

1. 获取 `BASE_SHA` 和 `HEAD_SHA`
2. 用模板 `code-reviewer.md` 派发 reviewer 子代理
3. 给 reviewer 明确说明：
   - 实现了什么
   - 按什么计划/需求实现
   - 评审的 git 范围
4. 让 reviewer 按严重程度分类问题
5. 根据反馈修正

这说明它把 code review 视为结构化流程，而不是一句模糊请求。

---

## 3. `code-reviewer.md` 的设计意义

模板要求 reviewer 检查：

- code quality
- architecture
- testing
- requirements
- production readiness

并且必须输出：

- strengths
- critical
- important
- minor
- recommendations
- ready to merge assessment

这非常像一份正式评审协议。

---

## 4. 实现思想拆解

### 4.1 reviewer 只看工作产物，不看会话历史

这点很重要。  
作者强调 reviewer 不要继承主会话上下文，而是只拿必要事实。

优点是：

- 减少偏见
- 减少被前文思路污染
- 让 review 更像独立审查

### 4.2 review 不只是找 bug

模板中除了 correctness，还包含：

- 架构
- 可扩展性
- 测试质量
- 生产可用性

说明它把 review 看成质量网，而不只是错误捕捉器。

### 4.3 严重程度分层是关键

如果 review 没有 severity，所有问题都会混在一起。  
该技能要求 reviewer 分级，这很适合工程决策和自动化处理。

---

## 5. 亮点

- 用 git range 限定 review 边界，非常实用。
- 用模板统一 reviewer 输出结构。
- 既关注 requirements match，也关注 code quality。
- 适合嵌入 subagent-driven-development 的每任务闭环。

---

## 6. 可学习的地方

- 好的 code review 请求，必须明确范围、目标和标准。
- 评审上下文越精准，反馈通常越有质量。
- review 结果需要结构化，才能真的参与工程流程。

---

## 7. 可进化的地方

### 7.1 可以把 reviewer 输出改成更结构化格式

例如 JSON 或固定 schema，方便：

- 自动 gating
- issue 跟踪
- 指标统计

### 7.2 可以支持不同 review 模式

例如：

- security-first review
- performance-first review
- API compatibility review

### 7.3 可以记录 reviewer 准确率

用于研究：

- 哪类问题 reviewer 最常漏掉
- 哪类 false positive 最多
