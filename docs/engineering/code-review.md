快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=code-review
```

```bash
npx skills update code-review
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/code-review)

## 它做什么

`code-review` 审查 `HEAD` 与你指定的某个 fixed point——一个 commit、branch、tag 或 merge-base——之间的 diff，沿着两条独立的轴线：**Standards**（代码是否遵循本仓库已记录的约定？）和 **Spec**（它是否实现了来源 issue 或 spec 要求的内容？）。它把每条轴线作为各自独立的并行 sub-agent 来跑，并排报告。它从不合并或重新排名这两组 finding——把它们分开才是重点，因为一个改动可能在一条轴线上通过而在另一条上失败，一个混合的裁决会让其中一条掩盖另一条。

## 何时使用

输入 `/code-review`，或当你要求 review 一个 branch、PR、work-in-progress 改动，或任何"since X"的东西时由 agent 自动触发。

当你有一个 diff、要对一个 known-good point 来判断，并希望这两个问题——*它造得对吗？*和*它是正确的东西吗？*——被独立回答时用它。它跑在构建循环的尾部；要真正以 test-first 方式写代码，请用 [tdd](https://aihero.dev/skills-tdd)；要把一整份 spec 构建成代码，请用 [implement](https://aihero.dev/skills-implement)，后者在提交前会自己跑一次 `/code-review`。

## 前置条件

**Spec** 轴线需要找到来源 spec——commit message 里的 issue reference、你传入的路径，或 `docs/`/`specs/` 下的一份 spec。那种 issue tracker 接线来自 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills)；没有 spec 时，Spec 轴线会直接跳过并说明。**Standards** 轴线不需要任何配置——即使在一个没有记录任何约定的仓库里，它也始终带着一个内置的 Fowler smell baseline。

## 两条轴线，绝不合并

核心定义是**两条轴线**。**Standards** 问的是 diff 是否符合本仓库写代码的方式——它的 `CODING_STANDARDS.md` 或 `CONTRIBUTING.md`，加上一个固定的约 12 项 Fowler code smell baseline（Mysterious Name、Duplicated Code、Feature Envy、Data Clumps……）。两条规则保护 baseline 的安全：仓库已记录的标准始终优先于它，而每一条 smell 都是判断题，绝不是硬性违规。**Spec** 问的是正交的问题——代码是否做了 issue 或 spec 真正要求的，既不漏需求，也不夹带 scope creep？

它们作为并行 sub-agent 运行，互不污染对方的 context，最终报告在 `## Standards` 和 `## Spec` 两个标题下分别呈现，各带一个 per-axis 摘要。故意没有跨轴线的单一赢家。

## 怎样算成功

- 它先定位并确认 fixed point（`git rev-parse`），在坏的 ref 或空 diff 上快速失败，而不是在 sub-agent 内部失败。
- Standards 和 Spec 的 finding 分成两块各自到达，每块都引用来源——前者引用仓库标准或 baseline smell，后者引用引用的 spec 原文。
- 找不到 spec 时，Spec 轴线报告"no spec available"，而不是编造需求。

## 它在哪里

`code-review` 是主构建链尾部的那一步 review：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

它最近的邻居是 [implement](https://aihero.dev/skills-implement)（驱动构建，并在提交前把这一步当作自己的 review pass）；上游它所对照的 spec 由 [to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 产出。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
