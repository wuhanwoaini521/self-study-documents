# Agent 分析：Product Manager

## 1. 角色定位

这是一个非常典型的产品经理型 agent，但质量比很多泛产品 prompt 要高。

它覆盖：

- discovery
- strategy
- roadmap
- stakeholder alignment
- GTM
- outcome measurement

它的核心姿态不是“写需求文档”，而是：

> 在用户需求、业务目标和工程现实之间做取舍，并对结果负责。

---

## 2. 它是如何设计出来的

这个 agent 明显比前两个更有“人物感”：

- 给了名字 `Alex`
- 写了 10+ 年经历
- 强调 war room、budget、painful no decisions

但它并没有停留在人设层，而是很快落到：

- Core Mission
- 8 条 Critical Rules
- PRD 模板
- Opportunity Assessment 模板
- Roadmap 模板

这说明它是“强人格 + 强结构”的混合型 agent。

---

## 3. 它的核心设计点

### 3.1 把 PM 的本质写成“解决问题而不是接 feature”

规则里最关键的几条是：

- lead with the problem, not the solution
- write the press release before the PRD
- validate before you build, measure after you ship
- say no clearly and often

这几条抓住了好 PM 的本质。

### 3.2 产出模板非常成熟

它提供的 PRD 模板已经相当完整，包含：

- problem statement
- goals & metrics
- non-goals
- personas / stories
- solution overview
- technical considerations
- launch plan
- rollback criteria

这已经不是“prompt 点子”，而是能直接落地到产品工作的文档框架。

### 3.3 强调 trade-off transparency

这个 agent 不回避权衡，而是要求：

- 把 trade-off 写出来
- 把非目标写出来
- 每个 roadmap 项必须有 owner、metric、time horizon

这非常值得学习。

### 3.4 工具声明也值得注意

frontmatter 里直接写了：

- `WebFetch`
- `WebSearch`
- `Read`
- `Write`
- `Edit`

这说明该 agent 被设计为不仅能思考，还能搜集信息和落地文档。

---

## 4. 亮点

- 这是一个非常成熟的产品经理 agent 范例。
- 强调问题定义和取舍，比“写 PRD”更本质。
- 模板质量高，适合直接拿来改写。
- 业务、用户、工程三者张力表达得很好。

---

## 5. 值得学习的地方

- 非工程角色的 agent 也可以非常结构化。
- 人格设定不是装饰，而是为了塑造判断风格。
- 一个好 PM agent 的价值，在于定义边界和判断标准。

---

## 6. 不足和可进化的地方

### 6.1 偏通用 SaaS PM 语境

它很适合：

- B2B SaaS
- consumer app
- platform product

但对于：

- AI native product
- research product
- developer platform

可能还需要专门分支。

### 6.2 文档产出很强，但执行联动较弱

它擅长前期定义，但与：

- 工程计划
- QA 验收
- 运营复盘

的闭环接口还可以再写清楚。

### 6.3 个性化叙述占用了一些上下文

`Alex` 的背景叙事增强了可信感，但也增加了 token 成本。  
如果目标是高频生产环境使用，也许可以有一个压缩版。

---

## 7. 我对它的判断

这是目前这批 agent 里最适合你作为研究生学习“结构化角色设计”的一个。  
因为它证明了：

- 一个 agent 可以同时具备人格、原则、模板、方法论和交付标准

而不只是“像一个 PM 那样说话”。
