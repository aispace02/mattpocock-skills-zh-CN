快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=to-tickets
```

```bash
npx skills update to-tickets
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/to-tickets)

## 它做什么

`to-tickets` 把一个方案、spec 或当前对话拆成一组 **ticket**——每张都是 tracer-bullet 式的纵向切片——并发布到你配置好的 tracker，每张 ticket 都声明哪些 ticket 阻塞它。

每张 ticket 都是一颗 **tracer bullet**——一条薄的*纵向*切片，贯穿所有集成层（schema、API、UI、测试），而不是某一层的横向切片。一条完成的切片可以独立 demo 或验证，这正是每张 ticket 能安全交给 agent 的原因。

## 何时使用

你通过输入 `/to-tickets` 来调用它——agent 不会自行触发。

当你已经有了一份达成共识的方案或写好的 spec，想把它拆成 ticket 时用它。你可以指向当前对话，也可以传入一个 spec 或 issue 引用，它会先把正文和评论拉取回来。如果这次改动还没写成 spec，先做一份——这时请用 [to-spec](https://aihero.dev/skills-to-spec)。

## 前置条件

`to-tickets` 会发布到你的 issue tracker，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先为这个仓库配好 tracker 及其 triage label 词汇表。在真正的 tracker 上，它会在发布时应用 ready-for-agent label。

## 一份产物，两种读法

阻塞边才是重点。它们让同一组 ticket 在不同 tracker 上有两种读法：

- **本地文件** → 每个 ticket 一个文件，放在 `.scratch/<feature>/issues/` 下，按阻塞者优先的顺序编号，边以文本形式写出。你自上而下手动处理它们，始终留在回路里。
- **真正的 tracker（GitHub、Linear）** → 每个 ticket 一个 issue，边表现为原生的阻塞链接（或 sub-issue）。任何阻塞都已完成的 ticket 就在 **frontier** 上，可以被认领——于是多个 agent 可以同时跑。

无论哪种媒介，边都存在 ticket 里；媒介只决定是否有人并行地利用这些边。`to-tickets` 负责产出产物——至于怎么跑（手动顺序，还是并行的一组 agent），由你决定。

## 纵向切片，不是横向切片

整个 skill 都建立在一个区分上。**横向**切片只交付改动的某一层——全部 schema，或全部 API——在每一层都落地之前什么都不工作。**纵向**切片，也就是 tracer bullet，一次只交付一条穿过*每一*层的窄路径，所以一完成就能 demo。

在切片之前，`to-tickets` 会先寻找 prefactoring 的机会——"先让改动变简单，再做这个简单的改动"——并把这类工作排在最前面。然后在发布任何东西之前，它会就拆分方式（粒度、阻塞边、哪些该合并或拆开）向你确认，并且按阻塞者优先的顺序发布，这样每张 ticket 的"Blocked by"都能引用到一张真实存在的 ticket。

## 大范围重构的例外

有一种形态会打破 tracer-bullet 规则：**wide refactor**——一次纯机械的改动（重命名一列、改一个共享符号的类型），其 **blast radius** 横扫整个代码库，一次编辑就在上千个调用点同时中断，没有任何纵向切片能单独落地为绿。`to-tickets` 改用 **expand–contract** 来切：expand（在旧形式旁边加上新形式，什么都不破坏）、migrate（按 blast radius 分批把调用点切过去，每批一张 ticket，因为旧形式还在，CI 全程保持绿）、然后 contract（没有任何调用方时删除旧形式）。当连分批都无法单独保持绿时，它们共享一个集成分支，全部阻塞一张最终的 integrate-and-verify ticket，绿只在那一处被承诺。

## 它在哪里

`to-tickets` 是主构建链中的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

它夹在 [to-spec](https://aihero.dev/skills-to-spec)（交给它一份定稿的、带用户故事的 spec 用来切片）和 [implement](https://aihero.dev/skills-implement)（构建每张 ticket，内部驱动 [tdd](https://aihero.dev/skills-tdd) 以 test-first 方式写测试，再做 [code-review](https://aihero.dev/skills-code-review)）之间。在 frontier 上每张 ticket 用一个全新 context 处理，之间清空。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
