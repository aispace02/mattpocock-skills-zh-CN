快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=grill-with-docs
```

```bash
npx skills update grill-with-docs
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/grill-with-docs)

## 它做什么

`grill-with-docs` 围绕一份方案或设计对你 relentless 地追问，一次一个问题，直到你和 agent 达成共识——并在过程中把词汇和决策写下来。

这场 grilling **留下文档痕迹**。一次普通的访谈会让你的思路变清晰，然后在 session 结束时蒸发；这一个会在每个术语定型的当下把它捕捉进 `CONTEXT.md` glossary，并把那些难以逆转的一次性决策记录成 ADR。对齐的结果活过了这场对话，而不是只存在于你脑子里。

## 何时使用

你通过输入 `/grill-with-docs` 来调用它——agent 不会自行触发。

在改动最一开始用——方案还模糊、领域语言还没定型，你想在写任何代码之前把两者都压测一遍。如果你只想要访谈、不需要产物，请用 [grilling](https://aihero.dev/skills-grilling)；如果方案已经清晰、你只是想敲定或记录术语，请用 [domain-modeling](https://aihero.dev/skills-domain-modeling)。如果改动大到一次 session 装不下、路线还雾蒙蒙——一个全新项目、一个巨大的 feature 构建——从更上游的 [wayfinder](https://aihero.dev/skills-wayfinder) 开始：它把工作画成一张决策地图，路看清后再交回这条 main flow。

## 前置条件

这个 skill 是有状态的——它一边 grilling 一边写入你的仓库。定型的术语落进根目录的 `CONTEXT.md` glossary（或在由 `CONTEXT-MAP.md` 标记的多 context 仓库里落进对应 context 的 `CONTEXT.md`），真正难以逆转的决策落进 `docs/adr/` 下的 ADR。两者都是惰性创建——在第一个术语或决策定型之前什么都不存在——所以你不需要事先搭任何东西，但你需要在一个写这些文件是安全的地方。

## 这场 grill

引擎是一场 **grill**：沿着设计树一次一个问题地 relentless 走下去，在继续之前先解决决策之间的依赖，每个问题都附带一个推荐答案。代码库能回答的问题，它靠读代码库来回答，而不是问你。

让这个变体成为独立 skill 的，是答案的去向。grill 跑的时候，模糊的语言被磨成 canonical 术语并当场写进 glossary——不是攒到最后。glossary 始终是 glossary：纯词汇，没有实现细节，没有 spec。ADR 被克制地提供，只有当一个决策难以逆转、没有上下文会令人意外、并且是一次真正 trade-off 的结果时才给。大多数 session 产出一个更锋利的 glossary 和很少或没有 ADR，这就是它应有的形状。

## 怎样算成功

- 它一次只问一个问题并等待，而不是倒一份问卷给你。
- 术语在定型的当下被写进 `CONTEXT.md`，用的是项目自己的话。
- 它能伸手进代码库回答自己的问题。
- ADR 保持稀少——你不会被请去给可逆的选择盖橡皮图章。

## 它在哪里

`grill-with-docs` 是主构建链的开场步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

它排第一，在任何东西被写成 spec 之前：它产出共享的理解和定型的词汇，[to-spec](https://aihero.dev/skills-to-spec) 之后据此综合成一份 spec，而无需重新访谈你。它最近的邻居是 [grilling](https://aihero.dev/skills-grilling)（同一场访谈但不写文档）和 [domain-modeling](https://aihero.dev/skills-domain-modeling)（它所驱动的 glossary-and-ADR 纪律）。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
