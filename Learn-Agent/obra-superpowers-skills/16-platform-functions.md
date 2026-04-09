# 平台功能与支撑机制分析

## 1. 这一部分包含什么

除了 `skills/` 本身，`obra/superpowers` 还有几类关键功能：

- Codex 安装与发现机制
- OpenCode 插件安装机制
- session-start hook
- code reviewer 模板

这些内容虽然不是 skill，但决定了 skill 是否真正可用。

---

## 2. Codex 接入机制

从 `docs/README.codex.md` 和 `.codex/INSTALL.md` 可看出，Codex 侧的思路很简单：

1. clone 仓库到本地
2. 把 `skills/` 目录通过 symlink 暴露到 `~/.agents/skills/superpowers`
3. 重启 Codex

核心思想是：

- 不做复杂安装器
- 直接利用宿主的原生 skill discovery

### 亮点

- 结构简单，透明度高。
- 升级只需要 `git pull`。
- 通过软链接共享同一套技能目录，维护成本低。

### 可学习的地方

- 如果宿主平台已有原生发现机制，插件最好顺势而为，不重复造轮子。

### 可改进的地方

- 可以加一个安装验证脚本，自动检查 symlink、可见 skill 数量、frontmatter 合法性。

---

## 3. OpenCode 接入机制

OpenCode 通过 `opencode.json` 的 `plugin` 数组直接安装：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

这说明项目作者同时在维护“基于文件发现”的接入方式和“基于插件声明”的接入方式。

### 亮点

- 插件式安装对用户更友好。
- 明确给出工具映射：
  - `TodoWrite` -> `todowrite`
  - `Task` -> `@mention`
  - `Skill` -> `skill`

### 可学习的地方

- 好的跨平台技能库，不只是复制文件，还要映射宿主平台的工具语义。

### 可改进的地方

- 可以把这些 tool mapping 抽成独立、可维护的适配表，而不是散在文档里。

---

## 4. SessionStart Hook

`hooks/session-start.sh` 做的事情非常关键：

1. 找到插件根目录
2. 检查旧版目录是否存在
3. 读取 `using-superpowers/SKILL.md`
4. 将它转义后注入 session context

它的作用可以概括为：

> 在会话开始时，主动把“如何使用 superpowers”的元规则塞进上下文。

这解释了为什么 `using-superpowers` 能成为整个体系的入口。

### 亮点

- 不等待用户主动加载，开局就注入总入口 skill。
- 同时兼容不同 hook 输出格式。
- 还能对旧安装路径给出迁移警告。

### 可学习的地方

- agent 工作流里，“启动时注入最重要规则”非常关键。
- 启动 hook 不是附属功能，而是行为控制的起点。

### 可改进的地方

- 可以加入注入日志或版本号，便于排查“当前会话到底加载了哪个版本的 using-superpowers”。

---

## 5. Code Reviewer 模板

`skills/requesting-code-review/code-reviewer.md` 不是 skill，但作用非常大。  
它定义了 reviewer 子代理的输出协议。

主要内容包括：

- 评审范围
- git diff 区间
- 检查维度
- 输出结构
- 严重程度分级
- merge readiness 结论

### 亮点

- 模板化 reviewer 行为，提高输出一致性。
- 让 review 从自由发挥变成半结构化评估。

### 可学习的地方

- 多 agent 系统里，角色 prompt 的规范化非常重要。

### 可改进的地方

- 可以把输出进一步结构化成可解析格式，便于自动决策。

---

## 6. 旧命令与功能形态的理解

从仓库和文档脉络可以看出，这个项目经历了一个方向变化：

- 早期可能更依赖命令/引导脚本
- 现在更依赖宿主平台的原生 skill discovery

这说明项目在演化中逐渐认识到：

> skill-first 比 command-first 更适合这类 agent workflow 项目。

这是一个很重要的架构演进信号。

---

## 7. 我对“功能层”的总体判断

这个仓库的功能层做得最好的地方，是尽量不把自己做成一个重框架，而是：

- 用最小胶水接入宿主平台
- 把核心价值放在 skills 本身
- 让 hook 和模板只承担必要支撑作用

这是一种很克制的工程设计。
