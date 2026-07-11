快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=setup-matt-pocock-skills
```

```bash
npx skills update setup-matt-pocock-skills
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/setup-matt-pocock-skills)

## 它做什么

`setup-matt-pocock-skills` 教会一个仓库 engineering skill 在它里面应该怎么行为——issue 放在哪、triage label 叫什么、领域文档放在哪——并把这些答案记录成其他 skill 读取的 **config**。

它写的是 config，不是把行为硬编码。engineering chain 假设 `docs/agents/` 下存在三个文件；这个 skill 是产出它们的一次性 bootstrap，从你的真实仓库（`git remote`、已有 label、已有 `CONTEXT.md`）中发现并和你确认，而不是猜测。它是 prompt 驱动的——探索、呈现发现、确认、然后写——不是一个确定性的脚手架。

## 何时使用

你通过输入 `/setup-matt-pocock-skills` 来调用它——agent 不会自行触发。

**每个仓库一次，在首次使用任何其他 engineering skill 之前**运行它。如果 [triage](https://aihero.dev/skills-triage)、[to-spec](https://aihero.dev/skills-to-spec) 或 [to-tickets](https://aihero.dev/skills-to-tickets) 开始猜你的 issue 在哪、或应用不存在的 label，说明它们还没在这里被设置过。只有要切换 issue tracker 或从头开始时才重跑——日常微调就是直接编辑 `docs/agents/*.md`。

## 三个决策

它每个决策都先给一个推荐的答案、你一个词就能接受，并跳过它已经能推断的——所以大多数运行只是几次快速确认：

- **Issue tracker** —— 工作在哪里被追踪，让 `triage`/`to-spec`/`to-tickets` 知道该调 `gh`、`glab`、在 `.scratch/` 下写 markdown，还是遵循你描述的某套流程。GitHub、GitLab、local markdown，或其他。（它会提议和你的 `git remote` 匹配的那个。）
- **Triage labels** —— 只有在装了 `triage` skill 时才问，而且只问：保留默认 label（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`）吗？只有当你的 tracker 已经在用别的名字时才说否，这样 `triage` 会应用真实存在的 label，而不是创建重复的。
- **Domain docs** —— 假定是单 context（根下一个 `CONTEXT.md` + `docs/adr/`），这几乎适合每个仓库；只有当它嗅到 monorepo 信号时才会提出多 context 的 map。

产出是 `docs/agents/` 下的一组文件——`issue-tracker.md`、`domain.md`，以及装了 `triage` 时的 `triage-labels.md`——加上在你仓库已经在用的 `CLAUDE.md` / `AGENTS.md` 里指向它们的一个 `## Agent skills` 块。这些文件是工具链其余部分所站立的共享基底。

## 怎样算成功

- `issue-tracker.md` 和 `domain.md` 落到 `docs/agents/` 下（装了 `triage` 时还有 `triage-labels.md`），并且你的 `CLAUDE.md` 或 `AGENTS.md` 里出现一个 `## Agent skills` 小节。
- 它提议的 tracker 和你真实的 `git remote` 匹配，label 和你仓库里已存在的字符串匹配。
- 之后，`triage` 和 `to-tickets` 用正确的 label 在正确的地方行动，而不是问或猜。

## 它在哪里

`setup-matt-pocock-skills` 是一个**运行一次的 setup**——整个 engineering 集合所站的根基，而不是你重复的步骤。它的邻居是那些读取它所写内容的 skill：[triage](https://aihero.dev/skills-triage)（它应用这里配置的 label 词汇表），以及 [to-spec](https://aihero.dev/skills-to-spec) / [to-tickets](https://aihero.dev/skills-to-tickets)（它们发布到在这里配置的 issue tracker）。先跑它；下游的一切都假设它已经跑过。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
