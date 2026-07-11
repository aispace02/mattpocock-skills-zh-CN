---
name: to-tickets
description: 把一个 plan、spec 或当前对话拆解成一组 tracer-bullet tickets，每张声明自己的 blocking edges，发布到已配置的 tracker——edges 以文本形式每张 ticket 一个本地文件，或在真正的 tracker 上使用原生 blocking 链接。
disable-model-invocation: true
---

# To Tickets

把一个 plan、spec 或对话拆解成一组 **tickets**——tracer-bullet 式的垂直切片，每张声明哪些 tickets **block** 它。

issue tracker 和 triage label 词汇应该已经提供给你——如果没有，运行 `/setup-matt-pocock-skills`。

## Process

### 1. 收集 context

基于对话 context 中已有的内容来工作。如果用户传入一个引用（spec 路径、issue 编号或 URL）作为参数，抓取它并阅读其完整正文和评论。

### 2. 探索 codebase（可选）

如果你还没探索过 codebase，先做一次以理解代码的当前状态。Ticket 标题和描述应使用项目的 domain glossary 词汇，并遵守你所触及区域的 ADRs。

寻找 prefactor 代码的机会，让实现更轻松。"Make the change easy, then make the easy change."

### 3. 起草垂直切片

把工作拆成 **tracer bullet** tickets。

<vertical-slice-rules>

- 每个切片都切出一条狭窄但完整的路径，贯穿每一层（schema、API、UI、tests）——是垂直切片，而不是某一层的水平切片
- 一个完成的切片能独立 demo 或验证
- 每个切片的体量应刚好能放进一个全新的 context window
- 任何 prefactoring 应该先做

</vertical-slice-rules>

给每张 ticket 标明它的 **blocking edges**——即在它开始之前必须先完成的其他 tickets。没有 blockers 的 ticket 可以立即开始。

**大规模 refactor 是垂直切片的例外。** 一个 **wide refactor** 是一次机械式改动——重命名一列、改写一个共享 symbol 的类型——其 **blast radius** 扩散到整个 codebase，所以一次编辑就会同时破坏上千个 call sites，没有任何垂直切片能单独落地保持 green。不要硬把它塞进 tracer bullet；而是按 **expand–contract** 排序。先 expand：在旧形式旁边加上新形式，什么也不破坏。然后按 blast radius 分批迁移 call sites（按 package、按目录），每批作为一个 ticket，被 expand ticket 阻塞，因为旧形式仍然存在，CI 保持批批 green。最后 contract：一旦没有 caller 残留就删除旧形式，放在一个被所有 migrate 批次阻塞的 ticket 里。当连单批都无法保持 green 时，保留这个顺序，但让它们共享一个 integration branch，所有 ticket 都阻塞一个最终的 integrate-and-verify ticket——只有在那儿才承诺 green。

### 4. 向用户确认

把拟定的拆解作为带编号的列表呈现。对每张 ticket 展示：

- **Title**：简短的描述性名称
- **Blocked by**：哪些其他 tickets（如果有）必须先完成
- **What it delivers**：这张 ticket 让其可用的端到端行为

询问用户：

- 粒度是否合适？（太粗 / 太细）
- blocking edges 是否正确——每张 ticket 是否只依赖真正 gate 它的 tickets？
- 是否有 tickets 应该合并或进一步拆分？

反复迭代直到用户认可这个拆解。

### 5. 把 tickets 发布到已配置的 tracker

发布已认可的 tickets。**怎么发**取决于 `/setup-matt-pocock-skills` 配置的 tracker——tickets 本身无论哪种方式都相同，只有 blocking edges 的形态不同：

- **本地文件** → 在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md` 下每张 ticket 写一个文件，按依赖顺序（blockers 在前）从 `01` 开始编号。每个文件的 "Blocked by" 列出它依赖的编号/标题。使用下方的 per-ticket 文件 template——每张 ticket 一个文件，永远不要合并成单个文件。
- **真正的 issue tracker（GitHub、Linear、…）** → 按依赖顺序（blockers 在前）每张 ticket 发布一个 issue，这样每张 ticket 的 blocking edges 就能引用真实 identifiers。在平台有原生 blocking / sub-issue 关系的地方使用它；否则把每张 ticket 的 "Blocked by" 设为对应的 blocking issues。除非另有指示，打上 `ready-for-agent` triage label——这些 tickets 天生就是 agent 可接手的。

推进 **frontier**：即所有 blockers 都已完成的 ticket。对纯线性链条来说，就是从上到下。

不要 close 或修改任何 parent issue。

<local-ticket-template>

# <NN> — <Ticket title>

**What to build:** 这张 ticket 让其可用的端到端行为，从用户视角描述——不是逐层实现清单。

**Blocked by:** gate 这张 ticket 的编号/标题，或 "None — can start immediately"。

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent

在 tracker 上对 parent issue 的引用（如果来源是一个既有 issue，否则省略本节）。

## What to build

这张 ticket 让其可用的端到端行为，从用户视角描述——不是逐层实现。

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- 对每张 blocking ticket 的引用，或 "None — can start immediately"。

</issue-template>

无论哪种形式，都避免具体文件路径或代码片段——它们很快会过时。例外：如果 prototype 产出了比散文更精确地编码某个决策的 snippet（state machine、reducer、schema、type shape），把它内联并简要注明它来自 prototype。只裁剪到决策密集的部分——不是一份能跑的 demo，而是关键的那几处。

用 `/implement` 一次推进 frontier 上一张 ticket，在 tickets 之间清空 context。
