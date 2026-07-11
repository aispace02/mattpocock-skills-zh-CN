---
name: wayfinder
description: 把一大块工作——超过单个 agent session 能容纳的体量——规划成 issue tracker 上一张由调查 ticket 组成的共享地图，然后逐一解决它们，直到通往目的地的路清晰可见。
disable-model-invocation: true
---

一个松散的想法到来了——太大，单个 agent session 装不下，而且笼罩在雾中：从这里到**目的地**的路还看不见。Wayfinding 讲的是找到这条路，而不是直扑目的地。这个 skill 把路绘制成 repo 的 issue tracker 上的一张**共享地图**，然后逐个处理它的 ticket，直到路径清晰。

目的地因每个 effort 而异，而命名它是绘图的第一步——它塑造了每一个 ticket。它可能是一个要交接并迭代的 spec、一个要在 planning 开始前锁定的决策，或一个就地完成的变更（比如数据结构迁移）。这张地图与领域无关——engineering 工作、课程内容，任何符合这种形状的东西都行。

## Plan, don't do

Wayfinder 默认是**规划**：每个 ticket 解决一个决策，当路已清晰——在有人去做这件事之前没什么可决定的了——地图就完成了。那种想直接动手做活的冲动，通常就是你已经到达地图边缘、该交接了的信号。一个 effort 可以在它的 **Notes** 中覆盖这个默认值——把执行纳入地图本身——但除此之外，产出的是决策，而不是交付物。

## Refer by name

每张地图和每个 ticket 都是一个 issue，所以它有一个**名字**——它的标题。在人类阅读的一切内容中——叙述、地图的 Decisions-so-far——用这个名字来称呼它，绝不要用裸 id、编号或 slug。一整面 `#42, #43, #44` 毫不可读；名字一眼就能看懂。id 和 URL 不会消失——名字包裹着它的链接——但它们藏在名字*里面*，绝不替代名字。

## The Map

地图是本 repo 的 issue tracker 上的单个 issue，标记为 `wayfinder:map`——它是规范产物。它的 ticket 是该地图的子 issue。

地图是一个**索引**，不是存储。它列出已做出的决策并指向持有细节的 ticket；一个决策只存在于一个地方——它的 ticket——所以地图从不复述它，只做摘要并链接。

**地图、它的子 ticket、blocking 和 frontier 查询在物理上存放于何处，取决于具体 tracker。** Issue tracker 应该已经提供给你了——如果没有，运行 `/setup-matt-pocock-skills`。查阅 tracker 文档的 "Wayfinding operations" 章节了解 _这个_ repo 如何表达它们。如果没有提供 tracker，默认使用 local-markdown tracker。

### The map body

整张地图的低分辨率视图，每个 session 加载一次。Open ticket **不**列出——它们是 open 的子 issue，通过查询来发现。

```markdown
## Destination

<到达这张地图终点意味着什么——这个 effort 正在寻找其路径的 spec、决策或变更。一两行；每个 session 在选择 ticket 前先以此为方向。>

## Notes

<领域；每个 session 都应查阅的 skills；这个 effort 的长期偏好>

## Decisions so far

<!-- 索引——每个 closed ticket 一行：足以判断相关性，然后点开链接查看 ticket 持有的细节 -->

- [<closed ticket 标题>](链接) — <答案的一行摘要>

## Not yet specified

<!-- 见 "Fog of war"：你能感知到但还无法 ticket 的、在范围内的雾；随着 frontier 推进而毕业 -->

## Out of scope

<!-- 见 "Out of scope"：被判定超出目的地的工作；closed，永不毕业 -->
```

### Tickets

每个 ticket 是地图的**子 issue**；tracker 的 issue id 是它的身份标识。它的 body 就是问题本身，大小适配一个 100K token 的 agent session：

```markdown
## Question

<这个 ticket 解决的决策或调查>
```

每个 ticket 带一个 `wayfinder:<type>` 标签——`research`、`prototype`、`grilling`、`task` 之一（见 [Ticket Types](#ticket-types)）。

一个 session 通过把 ticket 指派给驱动该地图的 dev 来**认领**它，**首先**、在任何工作之前完成，这样并发的 session 就会跳过它。这个 assignee _就是_ 认领：一个 open、unassigned 的 ticket 是未被认领的。

Blocking 使用 tracker 的**原生**依赖关系——这一点至关重要，因为它会在 tracker 自己的 UI 中_可视化_地渲染出 frontier，这样人类无需打开地图就能看到哪些可以拿来做。只有当 tracker 缺乏原生 blocking 时，才回退到 body 约定。当一个 ticket 的所有 blocking ticket 都 closed 时，它就是 **unblocked** 的；**frontier** 是 open、unblocked、unclaimed 的子 issue——已知世界的边缘。

答案不是 body 的一部分——它在解决时记录（见 [Work through the map](#work-through-the-map)）。解决 ticket 时创建的 assets 从 issue 链接过去，而不是粘贴进来。

## Ticket Types

每个 ticket 要么是 **HITL**——human in the loop，_与_ 一个代表自己说话的人类一起做——要么是 **AFK**，由 agent 独自驱动。一个 HITL ticket 只有通过这种实时交流才能解决；agent 绝不替人类站到那一边（一个自己回答自己问题的 grilling agent 就破坏了这点）。

- **Research**（AFK）：阅读文档、第三方 API，或知识库等本地资源。创建一个 markdown 摘要作为链接 asset。当需要当前工作目录之外的知识时使用。
- **Prototype**（HITL）：通过制作一个廉价、粗糙、具体的 artifact 来提升讨论的保真度——一个提纲、一个粗略草稿、一个 stub，或通过 /prototype skill 产出的 UI/logic 代码。把 prototype 作为 asset 链接。当 "how should it look" 或 "how should it behave" 是关键问题时使用。
- **Grilling**（HITL）：通过 /grilling 和 /domain-modeling skills 进行对话，一次一个问题。这是默认情形。
- **Task**（HITL 或 AFK）：在能做*决策*之前必须完成的手动工作——没什么要决定、要 prototype、要 research 的，但讨论被卡住直到它完成。注册一个服务以便评估其 API、开通权限、移动数据以便看清其形状。这是唯一一种 *做* 而非 *决定* 的类型——它之所以在地图上有一席之地，是因为它解除了某个决策的阻塞，而不是因为它交付了目的地。Agent 能独自完成的部分就独自驱动（AFK）；否则它给人类一份精确的 checklist（HITL）。当工作完成时解决；答案记录做了什么以及由此产生的事实（凭据位置、新 URL、行数）供后续 ticket 依赖。

## Fog of war

地图是_有意_不完整的：不要绘制你还看不见的东西。在活跃的 ticket 之外是 **fog of war**——对那些你隐约知道会来、但还无法确定的决策和调查的朦胧视图，因为它们取决于仍然 open 的问题。解决一个 ticket 会清除它前方的雾，把现在能确定的东西毕业成新的 ticket——一次一个，直到通往目的地的路清晰且不再有 ticket。

地图的 **Not yet specified** 部分就是记录这层朦胧视图的地方：疑似的问题、日后要 revisit 的区域。它是通往目的地的未发现 frontier——这里的一切都在范围内，只是还不够清晰到能 ticket。视图允许你写多松散或多详尽都行；它同时充当路标，让协作者读到这里时知道 effort 的走向。

**是雾还是 ticket？** 测试标准是你现在能否精确地陈述问题——_不是_ 你现在能否回答它。

- **Ticket** 当问题已经很清晰——即使它被 blocked、你还无法行动。
- **Not yet specified** 当你还无法如此清晰地表述它。不要预先把雾切成 ticket 大小的碎片：它比 ticket 粗糙，一块雾可能在 frontier 到达时毕业成几个 ticket，也可能一个都没有。

**Not yet specified** 排除已经决定的（Decisions so far）、已经是活跃 ticket 的、以及 out of scope 的（下一节）。

## Out of scope

雾只朝着目的地的方向聚集。目的地固定了范围，所以超越它的工作是 **out of scope**——它不是雾，也不属于 **Not yet specified**。它在地图上有自己的 **Out of scope** 部分：你有意识地排除在 _这个_ effort 之外的工作。是范围，而非清晰度，让它落在这里。

Out-of-scope 的工作永不毕业——frontier 在目的地停止——所以它只有在目的地被重新划定、且作为全新 effort 而非延续时才会回来。

把某件事判定为 out of scope 是一种范围界定行为，不是路线上的一步。当一个已经存在的 ticket 发现自己其实位于目的地之后——绘图时错误纳入的，或被某个解决结果暴露出来的——**close 它**（一个 closed ticket 明确地不在 frontier 上）并在 **Out of scope** 部分留一行：摘要加上为什么 out of scope，链接到 closed ticket。它不进入 **Decisions so far**，那里记录的是实际走过的路线——范围边界不是其中一步。

## Invocation

两种模式。无论哪种，**每个 session 最多只解决一个 ticket。**

### Chart the map

用户带着一个松散的想法来调用。

1. **命名目的地。** 运行一次 `/grilling` 和 `/domain-modeling` session 来确定这张地图正在寻找其路径的东西——spec、决策或变更。目的地固定范围，所以先定下来。
2. **绘制 frontier。** 再次 grill，这次**广度优先**：在整个空间上展开，而非深入任何一条线索，浮现出 open 的决策和现在就能迈出的第一步。**如果这没有浮现出任何雾**——通往目的地的路已经清晰，整段旅程小到一个 session 就能装下——你不需要地图。停下来问用户想怎么继续。
3. **创建地图**（标签 `wayfinder:map`）：填好 Destination 和 Notes，Decisions-so-far 为空，把雾草绘进 **Not yet specified**。
4. **创建现在能确定的 ticket** 作为地图的子 issue——然后在**第二遍**中连接 blocking 边（issue 需要先有 id 才能互相引用）。连线把它们归入 frontier 和 blocked；你无法确定的留在雾里——**Not yet specified** 部分。
5. 停——绘制地图是一个 session 的工作；不要同时解决 ticket。

### Work through the map

用户带着一个地图（URL 或编号）来调用。Ticket 是**可选的**——没有的话，由你而非用户来选下一个决策。

1. 加载**地图**——低分辨率视图，不是每个 ticket body。
2. 选择 ticket。如果用户指定了，就用它。否则按顺序取第一个 frontier ticket。**认领它**：在任何工作之前把它指派给自己。
3. 解决它——**按需放大**：按需获取任何相关或 closed ticket 的完整 body；调用 `## Notes` 块中点名的 skills。拿不准时，用 `/grilling` 和 `/domain-modeling`。
4. 记录解决结果：把答案作为 **resolution comment** 发出，**close** 该 issue，并在地图的 Decisions-so-far 中**追加一个 context pointer**。
5. 添加新浮现的 ticket（先创建再连线）；把答案已使其可确定的雾毕业，把每一块毕业的雾从 **Not yet specified** 中清除，让它只以新 ticket 的形式存在。如果答案暴露出某个 ticket——这个或另一个——位于目的地之外，**把它判定为 out of scope**，而不是在路线上解决它。如果该决策使地图的其他部分失效，更新或删除那些 ticket。

用户可能会并行运行 unblocked 的 ticket，所以预期会有其他 session 在并发编辑 tracker。
