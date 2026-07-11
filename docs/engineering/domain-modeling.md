快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=domain-modeling
```

```bash
npx skills update domain-modeling
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/domain-modeling)

## 它做什么

`domain-modeling` 在你设计时构建并打磨一个项目的 **ubiquitous language**——挑战模糊的词、用具体场景压测关系，并在术语定型的那一刻把 glossary 和决策写下来。

这是**主动的**纪律，不是被动的。仅仅读 `CONTEXT.md` 借用它的词汇是任何 skill 都能做的一行习惯；这个 skill 用在你正在*改变*模型的时候——为一个术语定 canonical 名、抓住代码和你刚说的话之间的矛盾、记录一个难以逆转的决策。它还保持 glossary 干净：`CONTEXT.md` 是 glossary 且只是 glossary——没有实现细节、没有 spec、没有草稿区。

## 何时使用

输入 `/domain-modeling`，或当任务匹配时由 agent 自动触发——当你在敲定术语、解决一个被重载的词、或记录一个架构决策时。

当*词*本身就是问题时用它：两个人对"cancellation"理解不同，"account"身兼三职，或一场设计对话总卡在一个从未被精确命名的概念上。如果出问题的是 module 的*形状*——seam 放哪、接口有多深——请用 [codebase-design](https://aihero.dev/skills-codebase-design)。如果你想在构建之前先盘问方案本身，请用 [grilling](https://aihero.dev/skills-grilling)。

## 前置条件

这个 skill 写入两个地方，两者都是惰性创建的——只有在有东西要记录时才创建。定型的术语写进根目录的 `CONTEXT.md`（或者，在一个由 `CONTEXT-MAP.md` 标记的多 context 仓库里，写进对应 context 的 `CONTEXT.md`）。决策写进 `docs/adr/`。事先什么都不需要存在；第一个定型的术语创建 glossary，第一个真正的 trade-off 创建 ADR。

## Glossary 与 ADR

两种产物，两种不同的门槛：

- **Glossary**（`CONTEXT.md`）捕捉语言。每次一个模糊的词被定为 canonical，就当场写下来——不是攒到一起——这样共享词汇始终和对话同步。它一丝不苟地保持没有实现细节。
- **ADR** 捕捉一个决策，而且门槛很高：只有当这个选择**难以逆转**、**没有上下文会令人意外**、并且是**一次真正 trade-off 的结果**时才提供。三条缺一条，就没有 ADR。这正是让 `docs/adr/` 成为重要岔路的记录，而不是日记的原因。

让这一切咬合的那一步是：当你说出某样东西怎么工作时，这个 skill 会把代码拿来交叉对照，并暴露矛盾——"你的代码取消的是整个 Order，但你刚说部分取消是可能的——哪个才对？"语言和代码被迫一致。

## 有意拆出来

`domain-modeling` 是构建项目 ubiquitous language 的**单一事实来源**，作为独立的 model-invoked skill 拆出来，这样任何其他 skill 都能调用它。[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在 grilling session 进行时依赖它来记录术语和决策，[triage](https://aihero.dev/skills-triage) 用它把 ticket 保持在项目自己的用词里，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在工作时也会调用它。

把它保持为 standalone，意味着你也可以直接调用它——当作一份**参考**，用来打磨模型——而不必走那些 skill 要求的步骤。语言住在一个地方，需要它的所有东西都指向那里。

## 它在哪里

`domain-modeling` 是一个**随时可单独调用**的 standalone，它和其他 skill 一样常常在固定步骤之下运行。它最近的邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，因为共享的语言正是让你精确命名一个 deep module 及其 seam 的前提；下游，一份定型的 glossary 正是 [to-spec](https://aihero.dev/skills-to-spec) 综合成用项目自己的话写的 spec 的原料。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
