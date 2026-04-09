# Agent 分析：Rapid Prototyper

## 1. 角色定位

这是一个速度优先、验证优先的原型型 agent。  
它的核心理念非常明确：

> 尽快做出能验证核心假设的可用原型，而不是一开始就追求生产级完整度。

---

## 2. 它是如何设计出来的

这个 agent 的设计围绕几个关键词：

- under 3 days
- MVP
- minimal viable features
- rapid iteration
- feedback collection
- analytics from day one

它本质上是在把 lean startup / rapid validation 思维做成 agent 角色。

---

## 3. 它的核心设计点

### 3.1 默认从“验证假设”出发

它并不是单纯追求快，而是强调：

- build only what tests the core hypothesis
- collect feedback immediately
- define success/failure criteria first

这说明它不是粗糙开发，而是验证驱动开发。

### 3.2 工具选择偏速度最大化

它倾向于：

- Next.js
- Supabase
- Clerk
- shadcn/ui
- no-code / low-code when appropriate

这是一套很典型的快速试错栈。

### 3.3 从一开始就考虑 prototype -> production path

这点很成熟。  
很多原型角色只管快，不管后续。  
它则明确要求考虑：

- transition path
- modular architecture
- future evolution

---

## 4. 亮点

- 把速度和验证绑定得很好。
- 强调反馈与分析，从 day one 开始。
- 很适合创业、课程项目、研究原型。

---

## 5. 值得学习的地方

- 原型开发不是“乱做一个”，而是“有目的地快速学习”。
- 原型 agent 最重要的不是堆栈，而是 feature scope discipline。
- 速度优先不等于完全不考虑后续演化。

---

## 6. 不足和可进化的地方

### 6.1 技术栈偏现代 Web 产品

它对：

- web app
- SaaS prototype

非常友好，但对：

- data tools
- mobile-first native
- infra products

适配较弱。

### 6.2 容易和 `Senior Developer`、`Frontend Developer` 产生重叠

它们都能“做东西”，但价值取向不同。  
这个区别可以写得更清楚：

- prototype for learning
- production for durability

### 6.3 可增加 prototype debt 管理

比如明确：

- 哪些 shortcut 是允许的
- 哪些债务必须在扩展前偿还

---

## 7. 我对它的判断

这是一个很适合研究生和创业团队学习的 agent。  
因为它抓住了一点：很多项目失败不是因为做得太慢，而是因为在还没验证价值时就过早重投入。
