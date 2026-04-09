# agency-agents Division 级拆解索引

## 1. 说明

这一组文件按 division 对 `agency-agents` 做第二层拆解。  
如果前面的 `key-agents` 是精读单个角色，这里就是看：

- 每个 division 在整套组织里扮演什么角色
- 它内部的 agent 是怎么分工的
- 哪些设计模式最值得你复用
- 哪些地方还可以进化

---

## 2. 当前覆盖的 division

1. [01-engineering-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/01-engineering-division.md)
2. [02-testing-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/02-testing-division.md)
3. [03-specialized-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/03-specialized-division.md)
4. [04-product-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/04-product-division.md)
5. [05-design-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/05-design-division.md)
6. [06-project-management-division.md](/home/hans/self-github/self-study-documents/Learn-Agent/agency-agents/divisions/06-project-management-division.md)

---

## 3. 推荐阅读顺序

建议按交付链来看：

1. `product`
2. `design`
3. `project-management`
4. `engineering`
5. `testing`
6. `specialized`

如果你更关心 agent 系统设计，建议顺序改成：

1. `specialized`
2. `engineering`
3. `testing`
4. `product`
5. `design`
6. `project-management`

---

## 4. 一个总体观察

这个仓库按 division 组织不是装饰，而是一个很强的产品设计选择。

因为这会让用户自然按照现实组织逻辑去理解 agent：

- 谁负责定义问题
- 谁负责设计结构
- 谁负责推进执行
- 谁负责实现
- 谁负责验证
- 谁负责特殊能力和编排

这比平铺一大堆 agent 名称更接近真实工作方式。
