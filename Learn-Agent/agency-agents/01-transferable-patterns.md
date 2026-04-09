# agency-agents 可迁移设计模式总结

## 1. 这一份文件回答什么问题

前面的笔记回答的是：

- 这个仓库是什么
- 关键 agent 分别怎么设计

这一份进一步回答：

> 如果你不是单纯想“读懂这个仓库”，而是想从中提炼方法，哪些模式最值得带走？

---

## 2. 我提炼出的 8 个可迁移模式

## 模式 1：岗位型 Agent = 人格 + 规则 + 交付 + 成功标准

`agency-agents` 里比较成熟的 agent，几乎都不是单纯的“Act as X”。

它们通常同时具备：

- 人格与语气
- 角色职责
- 关键规则
- 工作流程
- 交付模板
- 成功指标

这说明一个高质量 agent 不是只靠“像某个岗位说话”，而是要像那个岗位一样：

- 判断
- 产出
- 被验收

### 值得学习的地方

- 角色设定是入口，交付结构才是核心。

### 可改进的地方

- 某些 agent 仍然存在人格偏多、约束偏少的问题，可以继续压缩装饰性文字。

---

## 模式 2：部门化组织比平铺 agent 列表更有可用性

这个仓库按 division 分类：

- Engineering
- Design
- Testing
- Product
- Specialized

这比“100 个 prompt 并排放着”更容易让用户理解和调用。

### 值得学习的地方

- 用户会按组织直觉选 agent，而不是按文件名猜能力。

### 可改进的地方

- 可以增加更明确的跨 division 协作图，而不只是 roster。

---

## 模式 3：强 agent 不只描述能力，还定义默认价值观

例如：

- `Frontend Developer` 默认关注性能与无障碍
- `Backend Architect` 默认关注安全与可扩展性
- `Product Manager` 默认关注 problem-first 和 trade-off transparency
- `Reality Checker` 默认不相信通过声明

这说明高质量 agent 的关键之一是：

> 把“这个岗位默认重视什么”写出来。

### 值得学习的地方

- 能力列表很容易泛化，价值观决定输出风格和优先级。

### 可改进的地方

- 价值观应更明确和执行动作绑定，避免只停留在口号。

---

## 模式 4：交付模板能显著提升 agent 输出稳定性

最明显的例子：

- `Product Manager` 的 PRD / opportunity assessment / roadmap
- `Reality Checker` 的 reality-based report
- `Evidence Collector` 的 QA report

模板的作用是：

- 限制遗漏
- 固定输出结构
- 方便团队阅读
- 方便自动化处理

### 值得学习的地方

- 输出模板比“请给我详细结果”更稳定。

### 可改进的地方

- 未来可进一步结构化成 schema / JSON-compatible blocks。

---

## 模式 5：优秀 QA agent 会直接反制模型的乐观偏差

`Evidence Collector` 和 `Reality Checker` 都在做一件事：

- 阻止 agent 在没证据时自我认证

这种设计非常有现实价值。

### 值得学习的地方

- 好的 QA agent 不是“更礼貌”，而是“更不容易被骗”。

### 可改进的地方

- 反乐观偏差不能变成“默认挑刺”，需要更好的平衡机制。

---

## 模式 6：强 agent 会开始接近工作流节点，而不只是岗位画像

最典型的是：

- `Agents Orchestrator`
- `Workflow Architect`
- `MCP Builder`

这些 agent 已经不只是“某某专家”，而是：

- 负责流程阶段
- 负责方法规范
- 负责系统扩展接口

### 值得学习的地方

- agent 设计会自然从角色层走向流程层和系统层。

### 可改进的地方

- 一旦进入流程层，就需要更强的状态管理与验证机制。

---

## 模式 7：示例代码和文档模板本身是在训练 agent 的默认行为

例如：

- 前端 agent 的 React 示例
- 后端 agent 的 schema / API 示例
- MCP agent 的 TS/Python server 示例

这些内容不仅是“给人看的例子”，更是在告诉 agent：

- 你默认应该这样写
- 你默认应该这样组织产出

### 值得学习的地方

- 示例是隐性约束器。

### 可改进的地方

- 应避免示例过于“教材答案化”，否则 agent 会机械套用。

---

## 模式 8：真正高价值的 agent 要能回答“如何验收我”

很多低质量 agent 只有能力描述，没有 success metrics。  
这个仓库中较强的 agent 普遍补上了：

- metrics
- quality level
- readiness gate

这使 agent 从“创意人格”变成“可评价角色”。

### 值得学习的地方

- 任何岗位型 agent 都应回答：什么叫做做得好？

### 可改进的地方

- success metrics 若能与实际工具输出或 CI 信号绑定，会更强。

---

## 3. 我认为这个仓库最值得你复用的设计套路

如果你以后自己写 agent，我最建议复用下面的骨架：

1. `name + description + vibe`
2. `Identity & Memory`
3. `Core Mission`
4. `Critical Rules`
5. `Workflow Process`
6. `Deliverable Template`
7. `Success Metrics`
8. `Learning & Memory`

这个骨架已经被证明对可读性和角色完整性都很有帮助。

---

## 4. 如果你自己做一个类似仓库，我会怎么改

### 改进方向 1：给每个 agent 增加“适用边界”和“不适用边界”

很多 agent 写了自己擅长什么，但没充分说明：

- 哪些问题不该找它

### 改进方向 2：给 agent 增加 machine-readable metadata

例如：

- category
- dependencies
- preferred collaborators
- deliverable types
- evaluation mode

### 改进方向 3：把跨 agent 协作模式抽出来

当前协作主要散落在 README 用例和少数 orchestrator agent 中。  
未来可独立整理成：

- frontend + PM + QA flow
- backend + workflow architect + reality checker flow
- product discovery flow

### 改进方向 4：引入验证层

如果未来想更像“生产级 agent 系统”，需要：

- claim verification
- artifact checking
- task status tracking
- agent output linting

这方面正好可以结合 `superpowers` 的思路。

---

## 5. 和 `superpowers` 结合时最有价值的方式

这是我目前最明确的判断：

- `agency-agents` 负责“由谁做”
- `superpowers` 负责“怎么做”

组合示例：

- `Frontend Developer` + `test-driven-development`
- `Backend Architect` + `writing-plans`
- `Agents Orchestrator` + `verification-before-completion`
- `Workflow Architect` + `systematic-debugging`
- `Reality Checker` + `requesting-code-review`

也就是说，两者的组合方向是：

> 角色组织 + 流程治理

这会比单独使用任何一个仓库都更有力量。

---

## 6. 研究生视角下最值得继续研究的 5 个问题

1. 一个 agent 的人格设定是否真的能提高任务表现，还是只是提高可读性？
2. 交付模板和 success metrics 对 agent 输出稳定性有多大影响？
3. QA 型 agent 如何在“反乐观偏差”和“过度挑刺”之间平衡？
4. orchestration agent 何时需要从 prompt 规范升级成程序化状态机？
5. 角色型 agent 和流程型 skill 结合后，是否能显著提高多 agent 任务成功率？

---

## 7. 最后总结

`agency-agents` 最有价值的，不是 agent 数量多，而是它提供了一个很清晰的启发：

> AI agent 不只是工具，也可以被组织成岗位、团队、验收链和协作结构。

它最值得带走的经验包括：

- 角色工程
- 交付模板
- 成功标准
- QA 反偏差设计
- agent 组织化思维

如果你继续往下学，下一步最自然的方向就是：

- 按 division 继续做总览
- 或者开始设计你自己的个人/研究型 agent roster
