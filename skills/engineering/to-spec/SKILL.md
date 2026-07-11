---
name: to-spec
description: 把当前对话整理成一份 spec 并发布到项目 issue tracker——不做访谈，只对你们已经讨论过的内容做综合。
disable-model-invocation: true
---

这个 skill 取当前对话 context 和 codebase 理解，产出一份 spec（你可能更熟悉它叫 PRD）。不要访谈用户——只需综合你已掌握的信息。

issue tracker 和 triage label 词汇应该已经提供给你——如果没有，运行 `/setup-matt-pocock-skills`。

## Process

1. 如果你还没做过，先探索 repo 以理解 codebase 的当前状态。在整个 spec 中使用项目的 domain glossary 词汇，并遵守你所触及区域的 ADRs。

2. 勾勒出你将要测试这个 feature 的 seams。优先复用已有 seams，而非新建。尽量使用尽可能高的 seam。如果需要新 seams，在你能达到的最高处提出。横跨 codebase 的 seams 越少越好——理想数量是 1 个。

和用户确认这些 seams 是否符合他们的预期。

3. 用下面的 template 撰写 spec，然后发布到项目 issue tracker。打上 `ready-for-agent` triage label——不需要额外 triage。

<spec-template>

## Problem Statement

从用户视角描述用户面临的问题。

## Solution

从用户视角描述问题的解决方案。

## User Stories

一长串带编号的 user stories。每条 user story 采用如下格式：

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

这些 user stories 应当极其详尽，覆盖 feature 的所有方面。

## Implementation Decisions

已做出的实现决策列表。可以包括：

- 将要构建/修改的 modules
- 这些 modules 中将要修改的 interfaces
- 来自开发者的技术澄清
- 架构决策
- Schema 变更
- API contracts
- 特定交互

不要包含具体文件路径或代码片段。它们很快就会过时。

例外：如果 prototype 产出了比散文更精确地编码某个决策的 snippet（state machine、reducer、schema、type shape），把它内联到相关决策中，并简要注明它来自 prototype。只裁剪到决策密集的部分——不是一份能跑的 demo，而是关键的那几处。

## Testing Decisions

已做出的测试决策列表。包括：

- 什么是好测试的描述（只测外部行为，不测实现细节）
- 哪些 modules 将被测试
- 测试的既有参照（即 codebase 中类似类型的测试）

## Out of Scope

本 spec 中不在范围内的内容描述。

## Further Notes

关于该 feature 的任何进一步说明。

</spec-template>
