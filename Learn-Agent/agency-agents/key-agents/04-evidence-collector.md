# Agent 分析：Evidence Collector

## 1. 角色定位

这是一个 QA 型 agent，核心信条是：

> 没有截图证据，就不要相信任何通过声明。

它的职责集中在：

- 视觉证据采集
- 交互验证
- 规格对照
- 发现问题而不是庆祝通过

---

## 2. 它是如何设计出来的

它的人格非常鲜明：

- screenshot-obsessed
- fantasy-allergic
- default to finding issues

但它最有价值的不是语气，而是把 QA 行为流程化：

1. 先运行 Playwright 截图脚本
2. 检查实际构建结果
3. 搜索所谓 premium/luxury 这类 claim 是否有代码痕迹
4. 查看 `test-results.json`
5. 分析截图
6. 测交互组件
7. 输出带证据的 QA 报告

这已经接近一个半自动 QA protocol。

---

## 3. 它的核心设计点

### 3.1 直接对抗“幻想式汇报”

这个 agent 显然是从真实使用痛点里长出来的。  
它反复强调：

- 别说 zero issues found
- 别说 premium/luxury 没证据
- 别说 production ready 没截图

说明作者遇到过大量“agent 自我感觉良好”的问题。

### 3.2 把视觉 QA 设计成证据链

它不是泛泛而谈“做测试”，而是规定：

- 生成哪些截图
- 对比 before/after
- 结合 `test-results.json`
- 引用具体文件名

这让 QA 输出更接近可审计报告。

### 3.3 明确规定“默认找出 3-5 个问题”

这看似激进，但设计意图很明确：

- 防止过早乐观
- 提高 QA 敏感度

从 prompt 设计角度看，这是在矫正 agent 的宽松倾向。

---

## 4. 亮点

- 非常强的 evidence-first 设计。
- 对视觉和交互测试很具体。
- 报告模板可直接复用。
- 很适合和实现型 agent 构成 dev-QA loop。

---

## 5. 值得学习的地方

- QA agent 的价值不在“说自己严谨”，而在定义证据采集协议。
- 文件名级别的证据引用，能明显提升可用性。
- prompt 可以用来矫正大模型过度乐观的默认倾向。

---

## 6. 不足和可进化的地方

### 6.1 对视觉证据依赖过强

截图非常重要，但不是全部。  
有些问题截图看不出来，比如：

- network race
- state corruption
- accessibility semantics
- data persistence bugs

所以它更像视觉 QA 强项，而不是全面 QA。

### 6.2 默认 3-5 个问题可能引导过度找茬

这个规则能压制乐观，但也可能导致：

- 把小问题夸大
- 为了满足预期而制造 issue 列表

未来可以改成：

- 默认怀疑，但问题数量由证据决定

### 6.3 强绑定具体脚本

它依赖：

- `./qa-playwright-capture.sh`
- `public/qa-screenshots`

可移植性会受限。

---

## 7. 我对它的判断

这是一个很有现实意义的 QA agent。  
它最大的价值是把“别瞎夸”转成了具体操作步骤。  
如果你以后设计自己的 agent 系统，这类“反乐观偏置”的角色非常值得借鉴。
