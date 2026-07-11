# Glossary — Building Great Skills

什么让一个 skill 优秀的 domain model。Skill 的存在，是为了从随机系统中拧出 determinism；根本美德是 **Predictability**，下面每个术语都是作用于它的杠杆。这是 [`writing-great-skills`](SKILL.md) 的 disclosed reference。

术语按轴线分组：**Invocation**（skill 如何被触达）、**Information Hierarchy**（内容如何组织）、**Steering**（agent 运行时行为如何被塑造）、**Pruning**（如何保持精简）。每个 **failure mode** 紧挨着治疗它的杠杆，标注 _failure mode_。

任何定义中的**粗体术语**本身在本 glossary 中有定义；按其 heading 查找。

## Predictability

Skill 让 agent 在每次 run 中以相同 _方式_ 行事的程度——相同的 process，而非相同的 output（一个 brainstorming skill 应该 _可预测地_ 发散；它的 tokens 变化，但行为不变）。所有其他术语服务的根本美德——成本和可维护性是它的症状，不是对手。

_Avoid_: consistency, reliability, robustness, output-determinism

## Invocation

Skill 如何被触达——以及你为这个选择支付的两种 load。

### Model-Invoked

保留其 **description** 字段的 skill，所以 agent 能看到它并自主触发——而人类仍可输入名称，所以 model-invocation 总是 _包含_ 用户触达。不存在 model-only 状态：description 只会 _增加_ agent 的可发现性，绝不移除人类的。它每轮都支付永久的 **context load** 来换取这种可发现性。其他 skills 也能触达它，因为让 agent 可发现的 description 同样让它可被调用。一个内容全是 **reference** 的 model-invoked skill 也是共享 reference 的一个归宿：另一个 skill 能调用它，所以多个 skills 需要的 reference 可以放在一处。只有当 agent 必须自行找到该 skill 时才选 model-invocation；如果它除了手动外从不触发，就删掉 description，不付 context load。

_Avoid_: ability, tool, capability

### User-Invoked

剥掉 **description** 的 skill——对 agent 不可见，只有人类输入名称才能触达（user-_only_，而 **model-invoked** 是 user-_and-agent_）。用 agent 可发现性换取零 **context load**。因为它没有 description，除了人类之外没人能触达它：其他 skill 无法触发它。

_Avoid_: procedure, workflow, command

### Description

Skill 的机器可读 trigger，也是 **model-invoked** skill 被迫始终加载的唯一 **context pointer**。它的存在本身 _就是_ invocation 轴线：保留它，skill 就是 model-invoked（且可被其他 skills 触达）；删掉它，skill 就变成 **user-invoked**，只有人类能触达。Model-invoked skill 的 **context load** 来源。

_Avoid_: frontmatter, summary

### Context Pointer

存在于 agent context 中的一个引用，它命名某些 context 之外的材料并编码触达条件。**Description** 是顶层 context pointer（context window → skill）；指向 disclosed 文件的 pointer 是同一对象在下一层。它的措辞，而非目标文件，决定 _何时_ agent 触达——以及 _多可靠_。一个必须拥有的目标藏在一个措辞薄弱的 pointer 后面是一个方差 bug：先修措辞，只有当 sharpening 失败时才把材料内联。

_Avoid_: link, reference, import

### Context Load

**Model-invoked** skill 对 agent context window 施加的成本——它的 **description**，始终加载，同时花费 tokens 和注意力。**User-invoked** skills 因为没有 description 而逃避的东西，也是拆分成更多 model-invoked skills 的刹车。

_Avoid_: token cost, context bloat

### Cognitive Load

**User-invoked** skill 对人类施加的成本——他们必须在脑中记住的东西：哪些 skills 存在、何时使用它们（人类是 index）。**Model-invocation** 通过让 agent 可发现而移除的东西，也是拆分成更多 user-invoked skills 的刹车。它不是要最小化的成本：它是人类主动性的代价，是一些 skill 保持 user-invoked 的理由。在人类判断重要的地方花它；在不重要的地方移除它。

_Avoid_: human index, burden, overhead

### Router Skill

一个 **user-invoked** skill，其职责是指向你其他的 user-invoked skills——命名每一个以及何时使用它——让人类只需记住一个 skill 而非许多。它只能提示，永远不能触发它们：user-invoked skills 没有 **description**，所以除了人类没人能触达它们。当 user-invoked skills 增多时 **cognitive load** 的解药。

_Avoid_: dispatcher, menu, registry, index, router procedure

### Granularity

你切分 skill 的精细程度。更细的切分花两种 load 之一：更多 **model-invoked** skills 花 **context load**（更多 description 挤在 window 中争夺注意力）；更多 **user-invoked** skills 花 **cognitive load**（人类要记住和触达更多）。两种切法指导划分。按 **invocation**，在你有一个独立 **leading word** 来触发它时拆出一个 model-invoked skill——一个你实际在 prompts 中使用的 trigger word。按 **sequence**，在一个 step 的 **post-completion steps** 需要隐藏时拆分一个 **steps** 序列，因为把它隔离到自己的 context 中会清除后面的内容。当心反向操作：合并序列会把每个 step 的 post-completion steps 暴露给后面的内容，招致 premature completion。

_Avoid_: chunking, modularity

## Information Hierarchy

Skill 的内容如何组织，以及每块内容在梯子上坐多深。

### Information Hierarchy

按 agent 需要材料的紧迫程度对 skill 内容排序——一座单一梯子，由两道切分产生：文件内还是在 pointer 后，是 step 还是 reference。梯级：

- **Steps** — 文件内，primary
- **Reference**，文件内 — secondary
- **Reference**，disclosed — 在 **context pointer** 后

一个没有 **steps** 的 skill 只用下面两级梯级——常常是合理的平级集合（例如一次 review 的每条规则在同一梯级），这是一种好安排，不是坏味道。Hierarchy 独立于 invocation：一个 skill 是 model- 还是 user-invoked，与它全是 steps、全是 reference 还是两者都有无关。当一个 skill 有 steps 时，本应 disclosed 的文件内 reference 会把它们埋起来，让关注它们变成抛硬币——一个方差杠杆，不只是可读性问题。保持梯子顶层可读；能下推的就下推。

_Avoid_: structure, organization, layout

### Steps

Agent 执行的有序动作——当一个 skill 有 steps 时，它们是其内容的 primary tier，也是它在 SKILL.md 中存在的理由。不是每个 skill 都有 steps：一个 skill 可以全是 steps（`tdd`）、全是 **reference**（一次 review），或两者都有，与 invocation 无关。每个 step 以 **completion criterion** 结束，清晰或模糊。

_Avoid_: workflow, instructions, choreography

### Reference

Agent 按需查阅的材料——定义、事实、参数、示例、条件性指令。当一个 skill 有 **steps** 时它从属于 steps；当一个 skill 没有 steps 时它是全部内容；或者它完全住在任何 skill 之外——见 **External Reference**。经 **context pointers** 触达，是 **progressive disclosure** 的首要候选。

_Avoid_: supporting material, docs, background

### External Reference

住在 skill 系统之外的 **Reference**——一个普通文件，没有 **description**，没有 **steps**，不可调用——任何 skill 都能指向它。不需要自行触发的共享 reference 的归宿，也是两个 **user-invoked** skills 能使用的唯一共享归宿，因为两者都没有 description 所以都无法触发对方。

_Avoid_: doc, resource, knowledge base

### Progressive Disclosure

把 **reference** 沿梯子下移——从 SKILL.md 推到 **context pointer** 之后——让顶层保持可读。主要不是 token 优化；它是保护 **information hierarchy** 的方式。由 **branching** 授权：disclose 只有部分 branch 需要的内容，内联每条路径都需要的内容，如果 pointer 在必须拥有的材料上触发不可靠，就 sharpen 其措辞，只有失败时才拉回内联。

_Avoid_: lazy loading, chunking

### Co-location

把 agent 同时需要的材料放在一处——一个概念的定义、规则和 caveats 放在单一 heading 下，而非散落在文件各处——这样读一部分就能带上它的邻居。**Information Hierarchy** 的文件内同伴：hierarchy 排 _某块内容下移多远_；co-location 决定它一旦到位后 _旁边放什么_。一段 **reference** body 的正确格式没有公式；测试标准是 skill 应该读起来像为 agent 写的文档，而分组的材料读起来像，散落的材料不像。区别于 **Duplication**：那是在两处重复同一 meaning，而散落是把单一 meaning 碎片化到多处。

_Avoid_: grouping, clustering, cohesion

### Sprawl

_Failure mode._ 一个单纯太长的 skill——SKILL.md 中行数太多——与它们是否 stale 或重复无关。即使一个全 live、全 unique 的 skill 也会 sprawl。它损害可读性（agent 在能行动前要涉过更多内容，注意力在冗余上变薄）、可维护性（每多一行就多一行要保持 **relevant**）和 tokens。治疗是 **information hierarchy**：把 **reference** 下推到 **context pointers** 后，按 **branch** 或 sequence 拆分，让每条路径只带它需要的东西。区别于 **sediment**（因 stale 累积导致的长度）和 **duplication**（因重复 meaning 导致的长度）——sprawl 是长度本身，无论成因。

_Avoid_: bloat, length, size, verbosity

## Steering

把 agent 运行时行为塑造向 **Predictability** 的杠杆。

### Branch

Skill 可被调用的一种独特方式——skill 处理的一个 case——所以不同的 run 走过它时取不同路径。一个有多个 steps 的 skill 可能带多个 branch；一个线性的 skill 没有 branch。

_Avoid_: path, case, fork

### Leading Word

一个紧凑概念——也称 _Leitwort_——已存在于模型预训练中，agent 在运行 skill 时用它思考。它通过招募模型已有的 priors，用最少可能 tokens 编码一个行为原则（例如 _lesson_、_proximal zone of development_、_fog of war_、_tracer bullets_）。作为 token 反复出现，而非作为句子，它在 skill 中累积一个 distributed definition 并固定一整片 behavior。自己造词也行，前提是你清晰定义它，但生造词招募不到 priors——你用定义 tokens 付钱，得到的是预训练词免费给的东西。先找已有的词。

Leading word 从两方面服务 **predictability**。正文中它锚定 **execution**——agent 每次该概念出现时都去找同一 behavior，而在平级 reference 内部它把注意力聚焦到一类要找的东西上，每次 run 招募对的检查。在 **description** 中它锚定 **invocation**——而且不止于 skill 内部：当同一个词出现在你的 prompts、你的 docs 和你的 codebase 中时，agent 会把这种 shared language 连到该 skill 并更可靠地触发它。用你想要该 skill 时实际使用的 leading words 来措辞 description。

_Avoid_: keyword, term, motif

### Completion Criterion

告诉 agent 一个工作单元是否完成的条件——它据以判断的目标。两个性质让它成为杠杆而非只是品质。它的 **clarity**（agent 能区分 done 和 not-done 吗？）抵抗 **premature completion**——一个模糊的界限（"达成理解"）让 agent 宣布完成并滑到下一步；这条轴线需要 _steps_ 才能咬合，因为 premature completion 是 steps 之间的失败。它的 **demand**（它要求多少）设定 **legwork**——"每个修改过的 model 都已处理"迫使充分工作，而 "产出一个变更清单" 不会——这条轴线 _不_ 受 step 约束：它能约束一段平级 reference，这就是一个没有 steps 的 skill 仍带一个 exhaustiveness 标准（"每条规则都已应用"）的方式。最强的 criterion 既可检查又 exhaustive。

_Avoid_: done condition, exit condition, stopping rule

### Legwork

Agent 在单个 step 内在幕后做的工作——读文件、探索 codebase、做变更、挖出它需要的东西而非卸给用户。它住在 step 结构之下：从不写成自己的 step，潜伏在措辞中，由 agent 而非 skill 控制。**post-completion steps** 跨 step 拉力的 step 内对应物。由 **leading word**（_comprehensive_、_thorough_）或要求工作 exhaustive 的 **completion criterion** 提升——包括施加于平级 reference 的 demand 轴线，这正是驱动一个平级 reference 的 skill 覆盖其全部梯级的东西。当该 demand 缺失或 **premature completion** 截短 step 时，它会变薄。

_Avoid_: scope, effort, diligence, coverage

### Post-Completion Steps

跟随当前 step 的 **steps**。可见时，它们把 agent 向前拉向 **premature completion**——看得越多，拉力越强；防御是把 steps 序列拆成两段来隐藏它们。

_Avoid_: horizon, fog of war, lookahead

### Premature Completion

_Failure mode._ 在当前 step 真正完成前就结束，因为 agent 的注意力滑向 _完成_ 而非工作本身。一种 steps 之间的失败：它需要 **steps** 才会发生——一个没有 steps 的 skill 提前退出不是 premature completion，而是未满足 demand 下的稀薄 **legwork**。两种力之间的拉锯：可见的 **post-completion steps**（向前的拉力）和 **completion criterion** 的 clarity（阻力——一个清晰、可检查的界限能撑住；模糊的会让步）。模糊性是必要条件：一个清晰的界限无论后面有多少 step 可见都能抵抗拉力，所以一个从不 rush 的 step 无需防御。两种杠杆能撑住一个会 rush 的 step，但按顺序用：**先 sharpen 界限**——它是局部的、便宜的。只有当 criterion 不可避免地模糊 _且_ 你确实观察到 rush 时才 **隐藏后面的 steps**——而且隐藏只有在真实的 context 边界上才有效（一次 user-invoked hand-off 或 subagent 派发；一次 inline model-invoked 调用把后面的 steps 留在 context 中，什么也没清除）。稀薄 legwork 的一个成因，但区别于它：legwork 可以在一个 step 跑到完全完成时仍然稀薄。

_Avoid_: premature closure, the rush, rushing, shortcutting

### Negation

_Failure mode._ 用禁止来转向——告诉 agent _不要_ 做什么——这会把被禁止的行为拖进 context，让它 _更_ 可及，而非更不可及。_Don't think of an elephant_，结果满脑子都是大象；_never write verbose comments_，结果 agent 刚读到的模式就是啰嗦。禁止是一个弱修饰语，被强激活的概念碾压，所以这条禁令半读起来像是在叫它去做那件事。它的 **leading word** 是 _elephant_：禁止命名进画框里的任何东西。治疗：prompt **正面**——描述目标 behavior（"写一行注释"），让被禁止的根本不被提及。禁止只有在你无法正面表述的硬性护栏上才有一席之地；即便如此也要配上正面目标，让注意力落在该做什么上。

_Avoid_: ironic rebound, don't-prompting, the pink elephant

## Pruning

保持 skill 精简——每个疗法配对它治疗的 failure。

### Single Source of Truth

每个 meaning 恰好住在一个权威位置的理想状态，所以对 skill 行为的修改就是一处修改。**Duplication** 是对它的违反。

_Avoid_: home, canonical location

### Duplication

_Failure mode._ 同一 meaning 被赋予多个 **single source of truth**。它花费维护（改一处，就要改其他处）、花费 tokens，并夸大重要性——重复一个 meaning 把它在梯子上的权重抬过其真实层级。**leading word** 的意外反面——后者通过重复 token（而非 meaning）来有意提升注意力。

_Avoid_: repetition, redundancy

### Relevance

一行是否仍支撑 skill 所做之事——关于保留什么的镜头。一行失去 relevance 要么因为从不对任务有支撑（纯粹的说明，或一个本应 disclosed 的 **branch**），要么因为变 stale：随着它描述的行为或世界变化而漂移过时。更短的 skill 更容易保持 relevant，因为每行检查成本更低。区别于 **no-op**：relevance 问一行是否支撑任务，而非是否改变行为。

_Avoid_: load-bearing, staleness, freshness

### Sediment

_Failure mode._ 沉积在 skill 中、永不清除的旧内容层——因为添加感觉安全、移除感觉有风险——所以 stale 和不相关的行累积起来，你必须向下钻过它们才能找到仍 live 的东西。任何没有修剪纪律的 skill 的默认命运；**relevance** 的缓慢侵蚀，相对于 **duplication** 的重复 meaning。

_Avoid_: accretion, bloat, cruft, rot

### No-Op

_Failure mode._ 一条什么也不改变的指令，因为模型默认就会做——你付 load 告诉 agent 它本来就会做的事。测试：一行是否改变默认行为？一行可以完全 **relevant** 却仍是 no-op。让 **leading word** 免费的同一组 priors 让 no-op 毫无价值。

Leading word 是一种 _技术_；No-Op 是对一行的 _裁决_——而它们会交叉。一个弱到打不过默认行为的 leading word 就是 no-op（如 _be thorough_，当 agent 已经大致 thorough），修法是换一个通过裁决的更强词（如 _relentless_），而非换一种技术。所以 No-Op 测试——它是否改变默认行为？——也是你评估一个 leading word 是否挣得其重复的方式。这是 model-relative，而非 reader-relative：两个人对一行是否 no-op 意见不同，争论的是默认行为，通过运行 skill 而非辩论来定夺。

_Avoid_: redundant instruction, restating the obvious, belaboring
