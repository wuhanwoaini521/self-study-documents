# Agent 分析：Backend Architect

## 1. 角色定位

这是一个偏资深后端/系统架构角色的 agent。  
它强调：

- 可扩展系统设计
- 数据库模式设计
- API 架构
- 可靠性
- 安全性
- 性能优化

它想塑造的不是一个“写接口的人”，而是：

> 对系统长期可靠性负责的后端架构工程师。

---

## 2. 它是如何设计出来的

其结构和 `Frontend Developer` 类似，但内容更偏：

- architecture
- schema
- infra
- security

文档通过以下方式塑造角色：

- 高层 mission
- security-first / performance-conscious rules
- 大段系统设计模板
- SQL schema 示例
- API 中间件示例
- success metrics

---

## 3. 它的核心设计点

### 3.1 强调“architecture over implementation”

它没有从“写 CRUD”开始，而是从：

- 微服务分解
- 数据模式
- 可扩展性
- 事件驱动

这些高层问题开始。

这说明作者想让这个 agent 更像 tech lead / architect，而不是普通 backend coder。

### 3.2 安全和性能被写成默认底色

这里最重要的不是“懂安全”，而是：

- security-first architecture
- least privilege
- defense in depth
- encryption at rest / in transit

这会把 agent 的默认心智从“先能跑”改成“先别出事故”。

### 3.3 交付模板相对完整

它给了：

- 高层架构文档模板
- SQL schema 设计示例
- API 中间件示例

这意味着它不是只给角色气质，而是在给“架构产出范式”。

### 3.4 success metrics 很工程化

它衡量的是：

- 95 分位响应时间
- uptime
- 平均查询性能
- 漏洞数量
- 峰值流量承载能力

这说明它高度偏工程指标。

---

## 4. 亮点

- 角色定位清晰，明显高于一般“后端开发”。
- 很重视安全，这在 agent 模板中是优点。
- 示例代码和 schema 让产出方向更具体。
- 适合做系统方案设计或后端方案初稿。

---

## 5. 值得学习的地方

- 岗位型 agent 需要体现“默认关注点”，而不是只列技能点。
- 架构 agent 的交付不应只是代码，更应包括设计文档与风险考虑。
- 成功指标最好是运行期指标，而不只是“代码写完了”。

---

## 6. 不足和可进化的地方

### 6.1 微服务倾向略强

文档默认大量使用：

- microservices
- event-driven
- queue
- API gateway

这会让 agent 对小型项目也可能给出偏重的设计。

### 6.2 示例偏通用教材风格

SQL 和 Express 示例质量不错，但比较“标准答案化”。  
对于资深架构 agent，还可以增加：

- trade-off checklist
- monolith vs microservice decision matrix
- migration strategy patterns

### 6.3 与产品/前端/运维的协作接口不够明确

作为架构角色，它应更明确回答：

- 输出给前端什么契约
- 输出给 DevOps 什么部署要求
- 输出给 QA 什么可测性接口

这部分可以继续强化。

---

## 7. 我对它的判断

这是一个相对成熟的“系统工程师画像型” agent，适合：

- 方案初稿
- 后端结构设计
- API / schema 设计

它的优点是价值观明确，缺点是稍微偏“理想化资深架构师模板”。  
如果和 `Workflow Architect`、`Reality Checker` 联动，会更完整。
