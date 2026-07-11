快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=codebase-design
```

```bash
npx skills update codebase-design
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/codebase-design)

## 它做什么

`codebase-design` 给你一套共享、精确的词汇，用来设计 **deep module**——大量行为藏在一个小接口背后，放在一个干净的 seam 上，能通过那个接口测试。

它是一种**语言，不是一套流程**。它不重构你的代码，也不递给你一份重构计划——它固定的是那些词（module、interface、depth、seam、adapter、leverage、locality），让每一次设计对话、以及每一个涉及设计的其他 skill 都用同一种方式说话。一致的语言才是重点；"component"、"service"、"API" 和 "boundary" 被故意禁用，因为它们模糊了那些要紧的区分。

## 何时使用

输入 `/codebase-design`，或当任务匹配时由 agent 自动触发。

当你在设计或改进一个 module 的接口、寻找加深的机会、决定一条 seam 放在哪里，或想让代码更可测、更便于 AI 导航时用它。其他 skill 在需要 deep-module 词汇时会把它拉进来。如果你想打磨的是项目的*领域*术语而不是 module 设计，请改用 [domain-modeling](https://aihero.dev/skills-domain-modeling)；要对一个已有代码库做一次完整的架构梳理，请用 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)。

## 深，而不是浅

一个 module **深**，是指大量行为位于一个小接口背后；**浅**，则是指接口几乎和实现一样复杂。depth 用 **leverage** 来衡量——一个调用方（或一个测试）每学一单位接口能驱动多少东西。关键在于，depth 是*接口*的属性，不是实现的属性：一个深 module 内部完全可以由一些小的、可替换的部件组成，只是它们从不对调用方暴露。

两个检查做了大部分工作。**删除测试**：想象删掉这个 module——如果复杂度消失了，它就是个 pass-through；如果复杂度在 N 个调用方身上重新出现，那它就在挣自己的位置。还有**一个 adapter 意味着一条假想的 seam；两个 adapter 才意味着一条真实的 seam**——在真有东西跨它变化之前，不要切 seam。

## 接口就是测试面

调用方和测试穿过的是同一条 seam，所以一个放对位置的接口给测试一个稳固的靶子，而下面的代码可以自由移动。这就是为什么这套词汇坚持用 **seam**（Feathers 的术语——你不必在那里编辑就能改变行为的地方）而不是语义过载的 "boundary"，也是为什么这里的 "interface" 指*一个调用方必须知道的每一个事实*：签名是，但 invariant、顺序、错误模式、性能也是——不只是类型层面的面。

## 有意拆出来

`codebase-design` 是 deep-module 词汇的**单一事实来源**，作为独立的 model-invoked skill 拆出来，这样任何东西都能调用它。其他 skill 指向它而不是复述这些词：[tdd](https://aihero.dev/skills-tdd) 借它来在写测试前放置一条 seam，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在重构已有代码时依赖它，[to-spec](https://aihero.dev/skills-to-spec) 在写 spec 前勾勒 seam 和加深机会时说的是它的语言。

把它保持为 standalone 的意义在于，你也可以单独调用它——当作一份**参考**，用来想清楚 module 设计——而不触发那些 skill 所要求的更大流程。把词固定一次，在一个地方，每一次设计对话就都继承了它们。

## 它在哪里

`codebase-design` 是一个**随时可单独调用**的 standalone——engineering skill 之下的共享词汇层。它最近的邻居是 [domain-modeling](https://aihero.dev/skills-domain-modeling)，针对问题领域而非 module 结构的平行词汇 skill。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
