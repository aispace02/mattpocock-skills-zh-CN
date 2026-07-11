快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=to-spec
```

```bash
npx skills update to-spec
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/to-spec)

## 它做什么

`to-spec` 把当前对话和你对代码库的理解整合成一份 spec（你可能更熟悉 PRD 这个叫法），然后发布到你的 issue tracker。

它**不会**再次向你提问。等你需要用到它时，对齐工作已经完成——`to-spec` 综合的是已经明确的信息，而不是再问一轮新问题。

## 何时使用

你通过输入 `/to-spec` 来调用它——agent 不会自行触发。

当某个改动已经讨论清楚、领域语言也已经定型，你想在写任何代码之前把这份共识写下来时，就用它。如果你*还没*对齐，先做 grill——这时请用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。要把定稿的 spec 拆成 ticket，请用 [to-tickets](https://aihero.dev/skills-to-tickets)。

## 前置条件

`to-spec` 会发布到你的 issue tracker，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先为这个仓库配好 tracker 和 triage label。它自己会应用 `ready-for-agent` label——不需要单独跑一次 triage。

## spec 包含什么

- **问题陈述** —— 用项目自己的词汇说明哪里坏了或缺了什么，以及为什么值得解决。
- **方案** —— 在任何实现细节之前，从高层次描述修复的整体形态。
- **用户故事** —— 一份详尽的、带编号的清单，列出这次改动必须支持的具体行为，每一条都可以独立检验。
- **实现决策** —— 对话过程中已经定下来的选择，避免之后被反复推翻。
- **测试决策** —— 这个 feature 会在哪些 seam 上被测试，以及"完成"长什么样。
- **范围外项** —— 这次改动刻意*不*覆盖的内容，用来给 ticket 划定边界。
- **补充说明** —— 其他值得留存但不适合放进上面任何一节的内容。

## 深模块

在写 spec 之前，`to-spec` 会先勾勒这个 feature 将被测试的 **seam**，并寻找 **deep module** 的机会——大量功能藏在一个小而稳定的接口背后。它偏好已有的 seam 而非新建，并尽量选择最高的 seam，理想情况下整个改动只用一个 seam。

这对 agentic 开发很重要：好的接口给测试一个稳固的靶子，这样接口下面的代码可以变，而测试不用跟着动。

## 怎样算成功

- 它直接开始写 spec，而不是再问你一轮新问题。
- 它在动笔前先和你确认 seam，并且尽量少提。
- spec 回来时用的是你项目的领域词汇，而不是泛泛的套话。

## 它在哪里

`to-spec` 是主构建链中的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

在方案和领域语言都定下来之后、把工作拆成实现 ticket 之前用它。它最近的邻居是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（把上下文磨锐利，让 spec 更精确）和 [to-tickets](https://aihero.dev/skills-to-tickets)（把 spec 变成一组 ticket 交给 [implement](https://aihero.dev/skills-implement) 去构建）。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
