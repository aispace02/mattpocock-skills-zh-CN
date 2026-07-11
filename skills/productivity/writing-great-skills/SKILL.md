---
name: writing-great-skills
description: 编写和编辑优秀 skills 的 reference——让 skill 可预测的词汇和原则。
disable-model-invocation: true
---

Skill 的存在，是为了从随机系统中拧出 determinism。**Predictability**——agent 每次采取相同的 _process_，而不是产出相同的 output——是根本美德；下面所有杠杆都服务于它。

**粗体术语** 在 [`GLOSSARY.md`](GLOSSARY.md) 中定义；需要完整含义时查那里。

## Invocation

两种选择，成本不同：

- **Model-invoked** skill 保留 **description**，所以 agent 可以自主触发它，其他 skills 也能触达它（你仍可手动输入名称）。它会带来 **context load**：description 每轮都在 context window 中。机制：省略 `disable-model-invocation`，并写 model-facing description，带丰富触发措辞（"Use when the user wants…"、"mentions…"）。
- **User-invoked** skill 把 description 从 agent 触达范围中拿掉：只有你输入名称时才能调用，其他 skill 也不能调用它。零 context load，但会花 **cognitive load**：_你_ 必须记得它存在。机制：设置 `disable-model-invocation: true`；`description` 变成人类面向的一行摘要，不放触发列表。

只有当 agent 必须自行找到该 skill，或另一个 skill 必须调用它时，才选择 model-invocation。如果它只会被手动触发，就做成 user-invoked，不付 context load。

当 user-invoked skills 多到你记不住时，用一个 **router skill** 解决这种累积的 cognitive load：一个 user-invoked skill，负责命名其他 skills 以及何时使用它们。

## Writing the description

Model-invoked **description** 做两件事——说明 skill 是什么，并列出应触发它的 **branches**。每个词都会增加 **context load**，所以 description 比正文更需要修剪：

- **把 skill 的 leading word 放前面**——description 是它完成调用工作的地方。
- **每个 branch 一个 trigger。** 同义词如果只是重命名单一 branch，就是 **duplication**——"build features using TDD … asks for test-first development" 是同一个 branch 写了两遍。合并它们；只保留真正不同的 branches。
- **删掉正文已有的 identity。** Description 只保留 triggers，加上任何 "when another skill needs…" reach clause。

## Information hierarchy

Skill 由两类内容构成——**steps** 和 **reference**——它们自由混合：一个 skill 可以全是 steps、全是 reference，或两者都有。核心决策是用哪类、以及每个放在 **information hierarchy** 的哪一层。这是一座按 agent 需要材料的紧迫程度排序的梯子：

1. **In-skill step** — `SKILL.md` 中的有序动作，是 primary tier：agent 按顺序做的事。每个 step 以 **completion criterion** 结束——告诉 agent 工作是否完成的条件。让它 _可检查_（agent 能区分 done 和 not-done 吗？），并在重要的地方让它 _exhaustive_（"每个修改过的 model 都已处理"，而非 "产出一个变更清单"）——模糊的 criterion 会招致 **premature completion**。
2. **In-skill reference** — `SKILL.md` 中的定义、规则或事实，按需查阅。常常是合理的平级集合（一次 review 的每条规则在同一层）——这是一种好安排，不是坏味道。_这个 skill 全是 reference。_
3. **External reference** — 从 `SKILL.md` 推到独立文件中的 reference，经 **context pointer** 触达，只在 pointer 触发时加载。（涵盖 _disclosed_ reference——像 `GLOSSARY.md` 这样的同级文件，仍属于该 skill——一直到完全 **external reference**，它住在 skill 系统之外，任何 skill 都能指向它。）

要求严格的 completion criterion 会驱动充分的 **legwork**——agent 在工作内部的挖掘——无论 skill 是否有 steps，因为 "每条规则都已应用" 约束平级 reference，就像 "每个 step 都已完成" 约束一个序列。

下放太少会让顶层膨胀；下放太多会隐藏 agent 实际需要的材料。这种张力就是整个决策。

**Progressive disclosure** 是沿梯子下移——从 `SKILL.md` 推到链接文件中——让顶层保持可读。机制：skill folder 中的 linked `.md` 文件，用所含内容命名（这个 skill 把完整定义 disclose 到 `GLOSSARY.md`）。有些 skill 有多种用法，每种用法都是一个 **branch**——不同的 run 走过 skill 的不同路径。Branching 是最干净的 disclosure 测试：所有 branch 都需要的内容内联，只有部分 branch 需要的内容放到 pointer 后面。**Context pointer** 的 _措辞_，而非其目标文件，决定 agent 何时以及多可靠地触达材料。

梯子决定某块内容 _下移多远_，而 **co-location** 决定它一旦到位后 _旁边放什么_：把一个概念的定义、规则和 caveats 放在同一 heading 下，而非散落各处，这样读一部分就能带上它的邻居。

## When to split

**Granularity** 是你切分 skill 的精细程度，每次切分会花两种 load 之一，所以只在切分有收益时才切。两种切法：

- **By invocation** — 当你有一个独立的 **leading word** 应自主触发它，或另一个 skill 必须触达它时，拆出 **model-invoked** skill。你要为新加载的 **description** 支付 **context load**，所以这个独立触达必须值得。
- **By sequence** — 当前面的 **steps**（一个 step 的 **post-completion steps**）会诱使 agent 急着结束当前这步（**premature completion**）时，拆分一个 step 序列。把它们藏起来，鼓励 agent 在当前任务上做更多 **legwork**。

## Pruning

让每个 meaning 都有 **single source of truth**：一个权威位置，这样改变行为就是一处修改。

逐行检查 **relevance**：它是否仍支撑 skill 的工作？

然后逐句寻找 **no-ops**，而非只逐行：把每个句子单独做 no-op test，当一句失败时，删除整句而非只修剪词。要激进——多数失败的 prose 应删除，不应重写。

## Leading words

**Leading word** 是一个已存在于模型预训练中的紧凑概念，agent 会在运行 skill 时用它思考（例如 _lesson_、_fog of war_、_tracer bullets_）。它在文本中反复出现（虽然不一定——一个强 leading word 可能只需要出现一次），累积一个 distributed definition，并通过招募模型已有的 priors，用最少 tokens 固定一片 behavior。

它从两方面服务 predictability。正文中它锚定 _execution_：每次这个词出现，agent 都会去找同一个 behavior。Description 中它锚定 _invocation_：当同一个词出现在你的 prompts、docs 和 code 中时，agent 会把这种 shared language 连到该 skill 并更可靠地触发它。

寻找机会把 skills 重构为使用 leading words。三处展开的 triad（**duplication**）、花一句话绕一个概念的 description——每一段都可能 begging to **collapse** 成一个 token。例如：

- "fast, deterministic, low-overhead" -> _tight_ — 把跨一个 phase 重述的一个品质收成一个预训练词（一个 _tight_ loop）。
- "a loop you believe in" -> _red_ — 把一个模糊的 gate 转换成一个二元可观察状态（这个 loop 在 bug 上变 _red_，或没有）。

你同时赢得两份收益：更少 tokens，_以及_ 一个更尖锐的 hook 让 agent 挂住它的思考。假设每个 skill 都带着能被 leading words 退休的重述——去找它们。

## Failure modes

用这些来诊断用户在使用 skill 时可能遇到的问题。

- **Premature completion** — 在当前 step 真正完成前就结束，注意力滑向 _完成_。防御，按顺序：先 sharpen completion criterion（便宜、局部）；只有当它不可避免地模糊 _且_ 你观察到 rush 时，才通过拆分隐藏 post-completion steps（sequence 切法）。
- **Duplication** — 同一 meaning 出现在多个地方。它提高维护成本、浪费 tokens，并夸大该 meaning 在 hierarchy 中的重要性，超过其真实层级。
- **Sediment** — 因为添加看似安全、删除看似有风险而沉积的 stale layers。任何没有修剪纪律的 skill 的默认命运。
- **Sprawl** — skill 单纯太长，即使每一行都 live 且 unique。它损害可读性和可维护性，并浪费 tokens。治疗是梯子：把 **reference** 放到 pointers 后，按 **branch** 或 sequence 拆分，让每条路径只带它需要的东西。
- **No-op** — 模型默认就会做的一行，你付 load 却什么也没说。测试：它是否改变默认 behavior？弱 leading word（如 _be thorough_，当 agent 已经大致 thorough）就是 no-op；修法是换更强的词（如 _relentless_），而非换一种技术。
- **Negation** — 用禁止来转向会适得其反：_don't think of an elephant_ 反而命名了大象并让它更可及，而非更不可及。Prompt **正面**——描述目标 behavior，让被禁止的那个根本不被提及；只有在你无法用正面表述的硬性护栏上才保留禁止，即便如此也要配以应该怎么做。
