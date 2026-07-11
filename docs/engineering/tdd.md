快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=tdd
```

```bash
npx skills update tdd
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/tdd)

## 它做什么

`tdd` 以 test-first 的方式构建一个 feature 或修复一个 bug，一次一个行为，通过 red-green loop 把代码驱动出来。

它**不会**先写完所有测试。先批量写测试（"horizontal slicing"）产出的是测试*想象中*行为的测试——它们检查东西的形状，对真实变化变得麻木。`tdd` 取的是 vertical slice：一个测试，然后刚好够让它通过的代码，然后下一个测试，每个循环都由上一个教给你的东西所塑造。测试只瞄准公共接口，这样下面的实现可以变，而测试不用跟着动。

## 何时使用

输入 `/tdd`，或当任务匹配时由 agent 自动触发——以 test-first 方式构建一个 feature 或修一个 bug，或当你说"red-green-refactor"时。

当有一个具体行为要构建、你希望测试能扛得住 refactor 时用它。如果行为还没被钉住，先把 spec 定下来——用 [to-spec](https://aihero.dev/skills-to-spec)。当工作其实是关于接口的形状而不是测试时，用 [codebase-design](https://aihero.dev/skills-codebase-design)；`tdd` 在规划时会调用它取 deep-module 词汇。

## Red-green，一次一片

核心概念是 **red-green loop**：写一个失败的测试（red），加刚好够让它通过的代码（green），然后为下一个行为重复——每个循环都由上一个教给你的东西所塑造。第一个循环是一颗 **tracer bullet**：在你向外扩展之前，一个测试证明一条路径 end-to-end 走得通。因为你刚写下代码，你确切知道哪个行为要紧、怎么验证它——你绝不会被你不理解的测试结构套住而跑出车灯能照到的范围。

两条规则让测试保持诚实。一个好测试读起来像一份规约（"user can checkout with valid cart"），并通过公共 API 走真实代码路径，所以重命名一个内部函数永远不会弄坏它。而期望值来自一个独立的事实来源——一个 known-good 字面量、一个 worked example、spec——绝不按代码计算它们的方式来重新计算，因为那正是一个 **tautological** 测试靠构造就通过、却什么也不告诉你的原因。

Refactor 只在套件是绿的时候发生；红的时候绝不。

## 怎样算成功

- 它写一个测试，让它通过，然后才写下一个——不是一批测试跟一批代码。
- 测试命名的是行为，不是 internals，并且能在一次内部重命名后存活。
- 期望值是来自 spec 的字面量，而不是按代码同样的推导方式算出来的数字。

## 它在哪里

`tdd` 是主构建链用来写代码的那个 red-green loop：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

[implement](https://aihero.dev/skills-implement) 是这条 chain 的 build step，它在内部驱动 `tdd` 以 test-first 方式构建每张 ticket，再交给 [code-review](https://aihero.dev/skills-code-review)——所以 `tdd` 是那一步内部的引擎，而不是它自己的一步。你也可以直接调用它，每当有一个要构建的具体行为、却没有完整 spec 时。它的另一个邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，它靠它找到值得测试的 deep-module seam。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
