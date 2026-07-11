快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=handoff
```

```bash
npx skills update handoff
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/productivity/handoff)

## 它做什么

`handoff` 把当前对话压缩成一份**handoff 文档**——一份单一的写就的东西，一个新的 agent 读了就能从你停下的地方接手工作。

它**不**复述已经存在于别处的东西。任何已被 spec、方案、ADR、issue、commit 或 diff 捕获的东西，都通过路径或 URL 引用，绝不复制。这份文档只承载那条活的线索——你在做什么、为什么、下一步是什么——并且它被存到你操作系统的临时目录里，而不是工作区里，所以它永远不会变成另一个要维护的产物。

## 何时使用

你通过输入 `/handoff` 来调用它——agent 不会自行触发。传一段关于下一个 session 是干什么的备注，文档会据此裁剪。

当一场对话已经长到它的 context 有风险时用它——你接近 context 上限、要收工了，或刻意把工作交给另一个 agent——而你想保留这条线索，又不拖上整份记录。

## 这份文档承载什么

- **那条活的线索** —— 正在进行什么、为什么，用对话自己的话，去掉任何已经在别处写下来的东西。
- **建议的 skill** —— 指向下一个 agent 应该调用以继续的 skill。
- **引用，不是副本** —— 指向 spec、方案、ADR、issue 和 diff 的链接与路径，那些承载着已敲定细节的东西。
- **脱敏的密钥** —— API key、密码和 PII 在文档被写出之前剥离。

要握住的概念是**压缩**：一份 handoff 是把对话挤到只剩它可恢复的核心，这样一个新的 agent 继承的是动量，而不是噪声。

## 它在哪里

`handoff` 是一个随时可单独调用的 standalone——它坐在两个 session 之间的 seam 上，而不是某条构建链里。它和那些产出它所指向的产物的 skill 天然配对：[to-spec](https://aihero.dev/skills-to-spec)，因为一份完成的 spec 正是 handoff 引用而不是重复的那种已敲定细节。当你不确定哪个 skill 适合此刻时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
