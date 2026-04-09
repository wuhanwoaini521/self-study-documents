# page-agent 模块拆解索引

## 1. 说明

这一组文件把 `alibaba/page-agent` 最值得深入的核心模块拆开分析。

我优先拆了四块：

1. 页面状态表示与 DOM 抽象
2. Agent loop 与运行时
3. Prompt / Tool Contract / 历史记忆
4. 产品化扩展层

这四块基本覆盖了：

- 它为什么能工作
- 它为什么和其他 browser agent 不同
- 它为什么不仅是 demo，而在朝产品演化

---

## 2. 推荐阅读顺序

1. [01-page-controller.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/01-page-controller.md)
2. [02-page-agent-core.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/02-page-agent-core.md)
3. [03-prompt-and-tool-contract.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/03-prompt-and-tool-contract.md)
4. [04-productization-layers.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/modules/04-productization-layers.md)

补充阅读：

- [04-code-oriented-study-guide.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/04-code-oriented-study-guide.md)
- [05-visual-architecture-guide.md](/home/hans/self-github/self-study-documents/Learn-Agent/page-agent/05-visual-architecture-guide.md)

---

## 3. 你看这些模块时要抓住什么

- 页面怎么被“文本化”给 LLM
- Agent 每一步的状态机是什么
- LLM 被约束到了什么程度
- 这套系统为什么强调可追踪而不是盲目追求成功率
- 它怎么从一个核心 runtime 演化出 extension、MCP、UI 这些能力
