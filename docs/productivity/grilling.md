快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=grilling
```

```bash
npx skills update grilling
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/productivity/grilling)

## 它做什么

`grilling` 是在你构建之前压测一份方案或设计的 relentless 访谈。它沿设计树逐条分支走下去，一次一个地解决决策之间的依赖，直到你和 agent 拥有同样的理解。

它**一次只问一个问题**，在问下一个之前等你回答——绝不倒一整批，那让人发懵。每个问题都带 agent 自己的推荐答案，而代码库能敲定的任何问题它都去探索而不是问你。在你确认共识已经达成之前，它不会开始执行方案。

## 何时使用

输入 `/grilling`，或当任务匹配时由 agent 自动触发——这是底层 primitive，不是仅供用户使用的入口。

当一份方案或设计还有软点、你想在写代码之前让它们浮出水面时用它。实际上你通常通过它的两个 wrapper 而不是按名字来调用它：想要一场纯 grilling session 用 [grill-me](https://aihero.dev/skills-grill-me)；想让 session 一边进行一边写 ADR 和 glossary，用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。

## 设计树

心智模型是一棵**设计树**：每份方案分叉成决策，而决策相互依赖。`grilling` 一次一个节点地往下走，所以一个早先的答案能重塑接下来是哪些问题。这就是问题单独、按依赖顺序到达的原因——一束平行的并行问题会丢掉让访谈收敛到共识的那种结构。

## 有意拆出来

`grilling` 是这项访谈技术的**单一事实来源**，作为 model-invoked 的 **primitive** 拆出来，这样每个需要访谈的 skill 都能调用它，而不是另造一个。[grill-me](https://aihero.dev/skills-grill-me) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 是它的两个 user-invoked 前门，但 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 和 [triage](https://aihero.dev/skills-triage) 也靠它来压测各自的决策。

把这项技术放在一个地方，意味着当你只想要这场访谈时——不要它的 wrapper 在上面加的 ADR 写作或 ticket 成型——你也可以直接调用它。

## 它在哪里

`grilling` 是主构建链之下的访谈 **primitive**：[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在 [to-spec](https://aihero.dev/skills-to-spec) 写 spec 之前跑它来磨利上下文。当你不确定哪个入口合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
