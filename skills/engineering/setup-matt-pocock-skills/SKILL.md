---
name: setup-matt-pocock-skills
description: 为 engineering skills 配置此 repo——设置 issue tracker、triage label 词汇和 domain doc 布局。首次使用其他 engineering skills 前运行一次。
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

搭建 engineering skills 所假定的每 repo 配置：

- **Issue tracker** — issues 存放在哪里（默认 GitHub；也开箱支持 local markdown）
- **Triage labels** — 五个 canonical triage roles 使用的字符串
- **Domain docs** — `CONTEXT.md` 和 ADRs 的位置，以及读取它们的 consumer rules

这是 prompt-driven skill，不是确定性脚本。先探索，展示发现，与用户确认，然后写入。

## Process

### 1. Explore

查看当前 repo，理解起始状态。读取已有内容，不要假设：

- `git remote -v` 和 `.git/config` — 这是 GitHub repo 吗？是哪一个？
- repo root 的 `AGENTS.md` 和 `CLAUDE.md` — 是否存在？其中是否已有 `## Agent skills` section？
- repo root 的 `CONTEXT.md` 和 `CONTEXT-MAP.md`
- `docs/adr/` 以及任何 `src/*/docs/adr/` directories
- `docs/agents/` — 这个 skill 之前是否已经输出过内容？
- `.scratch/` — 表明已经在使用 local-markdown issue tracker 约定
- 是否安装了 `triage` skill？（本 skill 旁边是否有 `triage` skill folder，或你的 available skills 中是否有 `triage`。）这决定 Section B 是否运行。
- Monorepo 信号——`pnpm-workspace.yaml`、`package.json` 中的 `workspaces` 字段，或有自己 `src/` 的、已填充的 `packages/*`。只在真正大型多包 repo 中才出现；它们的缺失意味着 single-context，而几乎所有 repo 都是 single-context。

### 2. Present findings and ask

总结已有内容和缺失内容。然后按顺序逐个 section 处理——一个 section，一个答案，然后下一个。

每个 section 先给出推荐答案，让用户用一个词就能接受。只在选择确实分叉时给一行 explainer；当探索已经把某个 section 定下来时就完全跳过它（`triage` 未安装时跳过 Section B，没有 monorepo 时跳过 Section C）。

**Section A — Issue tracker.**

> Explainer："issue tracker" 是这个 repo 存放 issues 的地方。`to-tickets`、`triage`、`to-spec` 和 `qa` 等 skills 会从中读取并写入——它们需要知道是调用 `gh issue create`、在 `.scratch/` 下写 markdown 文件，还是遵循你描述的其他工作流。请选择你实际用于跟踪这个 repo 工作的位置。

默认姿态：这些 skills 是为 GitHub 设计的。如果 `git remote` 指向 GitHub，推荐 GitHub。如果 `git remote` 指向 GitLab（`gitlab.com` 或 self-hosted host），推荐 GitLab。否则（或用户偏好），提供：

- **GitHub** — issues 位于 repo 的 GitHub Issues（使用 `gh` CLI）
- **GitLab** — issues 位于 repo 的 GitLab Issues（使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI）
- **Local markdown** — issues 作为文件位于本 repo 的 `.scratch/<feature>/` 下（适合个人项目或没有 remote 的 repos）
- **Other**（Jira、Linear 等）— 让用户用一段话描述工作流；skill 会把它记录为 freeform prose

把选择记录到 `docs/agents/issue-tracker.md`。GitHub 和 GitLab 模板带有一个 "PRs as a request surface" 标志，默认**关闭**——保持关闭，不要主动提及；想把 external PRs 放进 triage 队列的用户可以之后在文件里自己翻转该标志。

**Section B — Triage label 词汇。** 如果 `triage` skill 未安装就完全跳过这个 section（探索已经告诉你了）——未安装的 skill 不需要 labels。

如果已安装，只问一个问题：

> 是否要保留默认 triage labels？（推荐：**是**）

默认值是五个 canonical roles，每个 label 字符串等于其名称：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。选**是**则原样写入。只有当用户说否时——通常因为他们的 tracker 已在使用其他名称（例如用 `bug:triage` 代替 `needs-triage`）——才收集覆盖项，让 `triage` 应用已有 labels 而非创建重复项。

**Section C — Domain docs.** 默认 **single-context**——repo root 下一个 `CONTEXT.md` + `docs/adr/`。这适合几乎所有 repo；无需询问直接写入。

只有当探索发现 monorepo 信号时，才提供 **multi-context**——root 下 `CONTEXT-MAP.md` 指向每个 context 的 `CONTEXT.md` 文件。然后确认他们想要哪种布局。

### 3. Confirm and edit

向用户展示以下内容的草稿：

- 要添加到 `CLAUDE.md` / `AGENTS.md`（正在编辑哪个见 step 4 的选择规则）的 `## Agent skills` block
- `docs/agents/issue-tracker.md`、`docs/agents/domain.md` 和 `docs/agents/triage-labels.md`（最后一个仅当 `triage` 已安装时）的内容

写入前允许用户修改。

### 4. Write

**选择要编辑的文件：**

- 如果 `CLAUDE.md` 存在，编辑它。
- 否则如果 `AGENTS.md` 存在，编辑它。
- 如果两者都不存在，询问用户要创建哪一个——不要替用户选择。

当 `CLAUDE.md` 已存在时，绝不创建 `AGENTS.md`（反之亦然）；始终编辑已经存在的那个。

如果所选文件已有 `## Agent skills` block，就原地更新其内容，而不是追加重复 block。不要覆盖周围 sections 的用户编辑。

Block：

```markdown
## Agent skills

### Issue tracker

[一句话概括 issues 在哪里跟踪]。See `docs/agents/issue-tracker.md`.

### Triage labels

[一句话概括 label 词汇]。See `docs/agents/triage-labels.md`.

### Domain docs

[一句话概括布局——"single-context" 或 "multi-context"]。See `docs/agents/domain.md`.
```

只有当 `triage` 已安装且 Section B 运行时，才包含 `### Triage labels` 子块并写入 `docs/agents/triage-labels.md`。未安装时两者都省略。

然后使用本 skill folder 中的 seed templates 作为起点，写入 docs 文件：

- [issue-tracker-github.md](./issue-tracker-github.md) — GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md) — GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md) — local-markdown issue tracker
- [triage-labels.md](./triage-labels.md) — label mapping（仅当 `triage` 已安装时）
- [domain.md](./domain.md) — domain doc consumer rules + layout

对于 "other" issue trackers，根据用户描述从头写 `docs/agents/issue-tracker.md`。

### 5. Done

告诉用户 setup 已完成，以及哪些 engineering skills 现在会读取这些文件。说明他们之后可以直接编辑 `docs/agents/*.md`；只有当他们想切换 issue trackers 或从头开始时，才需要重新运行此 skill。
