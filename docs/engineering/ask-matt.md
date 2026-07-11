快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=ask-matt
```

```bash
npx skills update ask-matt
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/ask-matt)

## 它做什么

`ask-matt` 是本仓库 skills 的 router。你描述自己身处什么情境，它告诉你该走哪个 skill 或 flow，以及按什么顺序运行。

它**自己不做任何工作**。它不 grill、不写 spec、不修任何东西——它只负责定位。它主要为那些 **user-invoked** 的 skill 而存在：没有任何东西会替你触发它们，所以*你*得记得它们的存在，而 `ask-matt` 就是你把这份记忆卸载过去的地方。它也会指向那些你按名字调用的 model-invoked skill——`/tdd`、`/diagnosing-bugs`、`/prototype`、`/code-review`，以及两个词汇参考 `/domain-modeling` 和 `/codebase-design`。它回答"用哪个，以及什么时候用"，然后把你交给真正干活的那个 skill。

## 何时使用

你通过输入 `/ask-matt` 来调用它——agent 不会自行触发。

每当你不确定某个情境该用哪个 skill 或 flow 时就用它：你有个 idea 但不知从哪开始，有一堆 bug report 但不确定是不是该走 `/triage`，或者两个 skill 看起来可以互换而你分不清。如果你已经知道想用哪个 skill，跳过 router 直接调用。

## 是 flow，不只是 skill

`ask-matt` 让你用来思考的概念是 **flow**——一条*穿过*多个 skill 的路径，而不是单个 skill。大多数工作沿着一条 **main flow**（idea → ship：grill → spec → tickets → implement → review）跑，两条 **on-ramp** 并入它（一条给进来的 bug 和需求用的 triage 车道；一条会产出 idea 的 codebase-health 车道），其余都是你按需单独调用的 **standalone**。你问一个问题，就会被放到正确的 flow、正确的步骤上——而不只是被递一件工具。

## 它在哪里

`ask-matt` 是 **router**——覆盖整套的那个 standalone 地图。它是其他每个 docs 页面都会回链为 [ask-matt](https://aihero.dev/skills-ask-matt) 的节点，所以它从不在某条 chain *里*；它指向*每一条* chain。从它出发，你最常落到 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（main flow 的头部）或 [triage](https://aihero.dev/skills-triage)（给不是你创建的工作用的 on-ramp）。当连 router 自己的画面都过时了，它的 [源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/ask-matt) 才是权威的地图。
