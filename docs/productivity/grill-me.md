快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=grill-me
```

```bash
npx skills update grill-me
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/productivity/grill-me)

## 它做什么

`grill-me` 围绕一份方案或设计跑一场 relentless 的访谈，走遍决策树的每一条分支，直到你和 agent 达成**共识**。

它**一次只问一个问题**并等待。它绝不倒一批问题给你——那让人发懵——而代码库能回答的问题，它会去读而不是问你。每个问题都带 agent 自己的推荐答案，所以你是在对一个提议做出反应，而不是盯着一个空 prompt。

## 何时使用

你通过输入 `/grill-me` 来调用它——agent 不会自行触发。

在构建之前用它，当一份方案感觉大体对、但你能感觉到里面藏着没解决的决策——你想让那些软点被找到、被逼到台面上的那一刻。如果你想让同一场盘问也留下 ADR 和 glossary 的文档痕迹，请改用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。如果这项工作大到一次 session 装不下、通往目标的路线还雾蒙蒙——一个全新项目、一个巨大的 feature 构建——从更上游的 [wayfinder](https://aihero.dev/skills-wayfinder) 开始，它先把工作画成一张决策地图，再并回这条 flow。

## 设计树

这场 session 把方案当作一棵决策的树来走，逐个解决它们之间的依赖——一个父决策先定，再定挂在它下面的选择。重点不是快速达成一致；而是把每一个隐含的判断变成显式的，让重要的东西不留作默默的假设。你从另一头出来时，方案的每条分支都已经被访问过。

`grill-me` 是**无状态的**：它不写任何东西，不留任何工作区。它在任何地方都能跑，唯一的产物是对话里那份磨利了的理解。这正是它和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 之间刻意的对照——后者把同一场访谈捕捉成持久的 ADR 和 glossary。

## 它在哪里

`grill-me` 是一个随时可单独调用的 standalone——每当一份方案需要硬化时你跑的那个构建前压测。它是 [grilling](https://aihero.dev/skills-grilling) primitive 的无状态、user-invoked 前门；它最近的邻居是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，那个有状态的同胞，跑同一场访谈但额外把决策记录成 ADR 和 glossary。如果产出是一份你想写下来的 spec，交给 [to-spec](https://aihero.dev/skills-to-spec)，它把定型的理解综合成 spec，而无需重新访谈你。当你不确定该用哪条 flow 时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
