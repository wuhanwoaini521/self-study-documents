# 技能分析：systematic-debugging

## 1. 技能定位

这个技能用于所有技术问题出现时：

- test failure
- bug
- build failure
- unexpected behavior
- performance problem

它的铁律是：

> 在没有完成根因调查前，不准提修复方案。

---

## 2. 它是如何工作的

技能把调试分成四个阶段：

1. Root Cause Investigation
2. Pattern Analysis
3. Hypothesis and Testing
4. Implementation

它还配了 supporting techniques：

- `root-cause-tracing.md`
- `condition-based-waiting.md`
- `defense-in-depth.md`

说明这不是一条口号，而是一个有辅助手册的调试方法包。

---

## 3. 实现思想拆解

### 3.1 先找根因，再谈 fix

这点看起来理所当然，但很多 AI 调试行为实际是：

- 读到报错
- 马上给一串可能修复

而这个技能强制改成：

- 先读错误
- 复现
- 看最近改动
- 在多组件边界处加诊断
- 追踪数据流来源

这非常符合科学方法。

### 3.2 它特别重视多组件系统中的证据采集

文档对多层系统给出的建议非常有价值：

- 每一层记录输入输出
- 验证配置和状态是否正确传递
- 先找出是在哪一层断掉

这对 CI、构建、签名、API 链路等问题尤其重要。

### 3.3 它要求形成单一假设并做最小验证

不是一次改很多，而是：

- 明确写出“我认为 X 是根因，因为 Y”
- 做最小变更验证
- 如果失败，重新分析

这能大幅降低“补丁叠补丁”的灾难。

### 3.4 三次失败后要质疑架构

这是极其成熟的一条规则。  
当你连续多次修复失败，说明问题可能不在局部，而在设计本身。

这比无限 retry 更有工程价值。

---

## 4. supporting files 的意义

### `root-cause-tracing.md`

用于深调用链问题，核心思想是沿着坏值逆向追踪来源，而不是在报错点直接补丁。

### `condition-based-waiting.md`

用于替换脆弱的固定 sleep / timeout，强调等待条件成立，而不是盲等时间。

### `defense-in-depth.md`

从命名可推断它强调多层防护，而不是把系统安全性或鲁棒性寄托在单一检查点。

虽然 supporting files 很短，但它们说明作者把调试技能进一步拆成可复用小技巧。

---

## 5. 亮点

- 用四阶段模型结构化调试。
- 把“证据采集”写得比“修复建议”更具体。
- 明确限制连续失败后的继续尝试。
- 支持多组件系统的数据流追踪。

---

## 6. 可学习的地方

- 调试首先是调查，不是修改。
- 最有价值的调试动作，往往是加证据，而不是加代码。
- 多组件问题必须分层定位。
- 当修补不断扩散时，应怀疑架构而不是继续赌下去。

---

## 7. 可进化的地方

### 7.1 可以加入不同故障类型的专用分支

例如：

- flaky test debugging
- performance regression debugging
- distributed tracing debugging

### 7.2 可以把 supporting techniques 做成独立 skills

特别是 `condition-based-waiting` 这类，已经接近独立可复用模式。

### 7.3 可以增加调试证据模板

例如统一输出：

- symptom
- reproduction
- evidence
- hypothesis
- minimal test
- fix
