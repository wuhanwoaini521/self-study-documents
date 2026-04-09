# page-agent 代码导向学习指南

## 1. 说明

这份文档是对前面 `page-agent` 学习笔记的补充。  
前面的笔记偏：

- 架构理解
- 技术路线
- 研究视角

这一份改成：

- 每个核心知识点都给一个代码化理解入口
- 用简化代码示例解释模块职责
- 帮你把“概念”直接连接到“实现方式”

说明：

- 下面的代码示例多数是我根据仓库公开源码做的“教学化改写”或“简化伪实现”。
- 它们的目标是帮助你理解设计，而不是逐字复刻仓库源码。

---

## 2. 知识点一：`PageAgent` 是总装入口，不是核心智能本体

前面文档里提到：

- `PageAgent` 负责组合 core、controller、ui

你可以先用下面这个简化结构理解：

```ts
class PageAgent extends PageAgentCore {
  constructor(options) {
    const controller = new PageController(options);
    super({
      ...options,
      pageController: controller,
    });

    this.controller = controller;
    this.panel = new Panel(this);
  }
}
```

你要抓住的点：

- `PageAgentCore` 才是 runtime
- `PageController` 才是页面抽象与动作执行层
- `Panel` 是用户可见 UI

也就是说，`PageAgent` 更像装配层。

---

## 3. 知识点二：GUI Agent 的第一步不是“推理”，而是“读页面状态”

这是 `page-agent` 非常核心的思想。  
它不是先问模型“怎么办”，而是先从页面构造一个文本化状态。

你可以用下面的简化代码理解：

```ts
async function observePage(pageController: PageController) {
  const browserState = await pageController.getBrowserState();

  return {
    url: browserState.url,
    title: browserState.title,
    content: browserState.content,
    interactiveElements: browserState.interactiveElements,
  };
}
```

重点：

- agent 读的不是 screenshot
- agent 读的是 `browserState`

---

## 4. 知识点三：`PageController` 的核心是把 DOM 变成 LLM 能读懂的文本环境

教学化理解可以写成这样：

```ts
class PageController {
  async getBrowserState() {
    const domTree = this.captureDomTree();
    const flatTree = this.flatten(domTree);
    const simplified = this.dehydrate(flatTree);
    const indexed = this.indexInteractiveElements(simplified);

    return {
      header: this.buildHeader(),
      content: indexed.content,
      footer: this.buildFooter(),
      interactiveElements: indexed.elements,
    };
  }
}
```

这段代码对应的知识点：

- `captureDomTree()`：拿 live DOM
- `flatten()`：把层次结构整理成便于处理的平面表示
- `dehydrate()`：去掉太多噪声
- `indexInteractiveElements()`：给可交互元素编号

这就是它的 DOM-based 路线核心。

---

## 5. 知识点四：交互元素编号是可执行性的关键

如果没有编号，模型只能说：

- “点击右上角那个按钮”

这种话对程序执行没意义。  
编号后就能变成：

```ts
const interactiveElements = [
  { index: 1, role: "button", text: "Login" },
  { index: 2, role: "input", label: "Email" },
  { index: 3, role: "input", label: "Password" },
];
```

然后动作就能写成：

```ts
await controller.click(1);
await controller.type(2, "alice@example.com");
await controller.type(3, "secret");
```

你要抓住的点：

- LLM 决策对象必须可引用
- 索引化比自由文本描述更稳定

---

## 6. 知识点五：`PageAgentCore` 不是单次调用，而是 step loop

这是 runtime 的灵魂。

教学化版本可以写成：

```ts
async function executeTask(task: string) {
  let done = false;

  while (!done) {
    const observation = await pageController.getBrowserState();
    const prompt = buildPrompt(task, history, observation);
    const result = await llm.call(prompt, tools);

    await runAction(result.action);
    history.push({
      observation,
      result,
    });

    done = result.action.type === "done";
  }
}
```

这段代码对应几个关键概念：

- `observation`
- `prompt`
- `llm.call`
- `runAction`
- `history`
- `done`

这比普通聊天系统复杂得多，因为它是任务执行循环。

---

## 7. 知识点六：`history` 不是日志，而是工作记忆

很多初学者会把 history 当成“打印给人看的日志”。  
在 agent 里不是这样。

更接近下面这个思路：

```ts
history.push({
  step: 3,
  evaluation_previous_goal: "Login form is now visible",
  memory: "Need to fill email first, then password",
  next_goal: "Type into email input",
  action: { type: "type", element: 2, value: "alice@example.com" },
});
```

这里的 `history` 有两个作用：

- 给下一步推理提供上下文
- 给人类调试提供轨迹

这就是为什么项目非常重视 traceability。

---

## 8. 知识点七：MacroTool 把“思考”和“执行”绑在一个结构里

这是 `page-agent` 最值得你记住的实现点之一。

教学化表示如下：

```ts
const macroToolSchema = {
  evaluation_previous_goal: "string",
  memory: "string",
  next_goal: "string",
  action: {
    type: "click | type | scroll | done",
    params: "object",
  },
};
```

模型每一步都要按这个结构给结果。

伪代码理解：

```ts
const result = await llm.call(prompt, [macroTool]);

console.log(result.evaluation_previous_goal);
console.log(result.memory);
console.log(result.next_goal);
console.log(result.action);
```

这样做的好处：

- 模型不能只给一句模糊结论
- 每一步都带 reasoning trace
- action 能直接执行

---

## 9. 知识点八：prompt 在这里更像“协议说明书”

不是普通的“你是一个智能助手”，而是：

- 告诉模型页面状态长什么样
- 告诉模型元素编号怎么理解
- 告诉模型什么情况必须停
- 告诉模型输出结构必须是什么

可以把它抽象成：

```ts
const systemPrompt = `
You are a browser agent.
Current page is represented as structured text.
Interactive elements are indexed.
You must:
1. Evaluate previous goal
2. Update memory
3. Decide next goal
4. Choose one action
`;
```

如果想理解这个项目，必须意识到：

- prompt 在这里是 agent protocol，不是人设文案

---

## 10. 知识点九：动作不是随便写字符串，而是工具合同

教学化理解：

```ts
const tools = {
  click: async ({ elementIndex }) => controller.click(elementIndex),
  type: async ({ elementIndex, value }) => controller.type(elementIndex, value),
  scroll: async ({ direction }) => controller.scroll(direction),
  done: async ({ success, reason }) => ({ success, reason }),
};
```

然后 LLM 不能直接“说要点击”，而是必须形成：

```ts
{
  action: {
    type: "click",
    params: { elementIndex: 1 }
  }
}
```

这对 agent 很关键，因为：

- 文本意图必须转成可执行动作

---

## 11. 知识点十：`done()` 是任务边界，不只是结束语

很多 agent 容易出现的问题是：

- 明明没完成，却说完成了

所以 `done()` 不是一个礼貌收尾动作，而是任务状态声明。

你可以这样理解：

```ts
if (taskFinished) {
  return {
    action: {
      type: "done",
      params: {
        success: true,
        reason: "Search result page reached successfully",
      },
    },
  };
}
```

或者失败：

```ts
return {
  action: {
    type: "done",
    params: {
      success: false,
      reason: "Encountered captcha; cannot continue safely",
    },
  },
};
```

重点：

- `done(false)` 也是合理结果
- 边界清晰比盲目继续更重要

---

## 12. 知识点十一：UI 层依赖 activity stream，不应该直接窥探核心推理

你可以用下面的简化结构理解：

```ts
agent.on("activity", (event) => {
  panel.render(event);
});

agent.on("history", (event) => {
  storeForReasoning(event);
});
```

这意味着：

- `activity` 给用户看
- `history` 给 agent 和记忆系统用

这是很成熟的工程分层。

---

## 13. 知识点十二：MCP 和 Extension 说明它正在从库变成能力平台

可以抽象理解成：

```ts
class BrowserCapabilityServer {
  async handleTask(task: string) {
    const agent = new PageAgent(config);
    return await agent.execute(task);
  }
}
```

也就是说，未来别人可以不直接操作页面，而是：

- 通过标准接口调用页面能力

这说明 `page-agent` 正在从：

- in-page library

向：

- browser capability provider

演化。

---

## 14. 你应该怎么用这份代码导向文档

最好的方式不是从头背，而是这样看：

1. 先看一个知识点
2. 理解对应的简化代码
3. 再回到前面的模块文档
4. 问自己：
   - 这段代码解决的是什么问题？
   - 如果没有这一层，系统会怎么坏？

---

## 15. 我建议你接下来重点盯着看的代码知识点

如果你时间有限，先盯住这 5 个：

1. `getBrowserState()` 背后的状态表示思想
2. DOM -> FlatDomTree -> simplified text 的抽象链
3. `PageAgentCore` 的 step loop
4. MacroTool 的结构化输出
5. `history` 和 `activity` 的分层

只要把这 5 个看懂，你对 `page-agent` 的理解就已经超过“会用 demo”的层次了。
