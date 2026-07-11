快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=wayfinder
```

```bash
npx skills update wayfinder
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/wayfinder)

## 它做什么

`wayfinder` 接手一个对单个 agent session 来说太大的工作——被雾笼罩着，从眼前到目标之间的路还看不清——把它在 issue tracker 上画成一张由调查 ticket 组成的**共享地图**，然后逐个解决，直到路看清为止。它**只规划，不执行**：每张 ticket 解决一个决策，当在有人去把东西造出来之前再没有需要决定的事时，地图就算完成了——所以它产出的是决策，而不是交付物。

## 何时使用

你通过输入 `/wayfinder` 来调用它——agent 不会自行触发。

当一项工作**超过单个 agent session 能承载的量**，而且通往其 **destination** 的路还雾蒙蒙时用它——你能感觉到工作的轮廓，但还无法把它写成 spec 或方案。要把一条*已经清晰*的线索变成 spec，请用 [to-spec](https://aihero.dev/skills-to-spec)；要把一份已经理解的方案切成可构建的 ticket，请用 [to-tickets](https://aihero.dev/skills-to-tickets)。wayfinder 位于这二者上游：当雾大到没法直接写 spec 时，你跑的就是它。

## 前置条件

地图及其 ticket 放在仓库的 issue tracker 上，所以 wayfinder 需要 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 铺好的 tracker 接线——它会写一个"Wayfinding operations"小节，描述 map、child ticket、blocking 和 frontier 查询在 GitHub、GitLab 或 local-markdown 下各如何表达。如果没有这份文档，wayfinder 会回退到 local-markdown 地图。

## 地图是索引，雾就是 frontier

**map** 是一个单一的 `wayfinder:map` issue，它的 ticket 就是它的 child issue——一个全队都能盯着的共享 URL。它是**索引，不是存储**：每个决策只存在于一个地方（它的 ticket），地图只做摘要和链接，从不复述。一个 session 以低分辨率加载地图，按需放大到单个 ticket。

在活动 ticket 之外是**fog of war**——你能预感会到来、但还没法钉死的决策。判断某个东西是 ticket 还是仍是雾，标准是你现在能否*精确地陈述这个问题*，而不是你能否回答它。解决一张 ticket 会清掉它前方的雾，把现在变得可描述的东西**graduating**成新的 ticket。**frontier** 就是那些开放的、未阻塞、未被认领的 ticket——已知世界的边缘——而 tracker 原生的 blocking 会把它可视化呈现，所以不用打开地图就能看到什么可拿。雾只向 **destination** 方向聚集；越过它的工作被判定为**范围外**，关闭，永不 graduating。

每张 ticket 要么是 **HITL**（human in the loop——grilling、prototype）要么是 **AFK**（agent alone——research）；HITL ticket 只能通过实时对话来解决，所以 agent 永远不会自己回答自己的问题。

## 怎样算成功

- 第一件事就是命名 **destination**——在任何 ticket 出现之前——因为它固定了每张 ticket 都要对照的 scope。
- 一张 map 就是一个 `wayfinder:map` issue；ticket 是它的 child issue，以**名字**指代，从不写一个光秃秃的 `#42`。
- 一个 session **最多只解决一张** ticket，把答案记作一条 resolution comment，关闭该 ticket，并向 *Decisions so far* 追加一行指针。
- 如果开场的 grill 里**没有出现雾**，它会停下来告诉你这段旅程够小，可以跳过地图。

## 它在哪里

`wayfinder` 是大想法的**入口匝道**：一项太大、太雾、无法一次写清 spec 的工作会先生成一张清理干净的决策地图，然后再并入主构建流程。当雾被推回去、路看清时，交给 [to-spec](https://aihero.dev/skills-to-spec) 去安排多 session 的构建（如果发现这项工作其实很小，就直接 implement）。它靠 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 来解决单张 ticket，靠 [prototype](https://aihero.dev/skills-prototype) 和 [research](https://aihero.dev/skills-research) 来处理需要它们的 ticket 类型。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
