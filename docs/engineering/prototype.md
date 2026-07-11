快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=prototype
```

```bash
npx skills update prototype
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/prototype)

## 它做什么

`prototype` 构建一个小巧的、一次性的程序，它唯一的任务就是回答一个设计问题——这个状态模型感觉对吗，或者这个 UI 应该长什么样。

这段代码**从第一天起就是 throwaway**，并且被这样标记。它不带测试、不带让它能跑起来以外的错误处理、不带抽象、不带持久化。重点是快速学到点东西然后删掉它——所以你一开始把它做硬的那一刻，你就已经停止 prototyping 了。

## 何时使用

输入 `/prototype`，或当任务匹配时由 agent 自动触发。

当你有一个在纸面上难以敲定的设计问题时用它——一个你脑中装不下所有 case 的状态机，或一个你看到几个版本并排放在一起之前想象不出的界面。如果出问题的是某个已经构建好的东西、你想找出为什么，请用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)；prototyping 探索的是该构建什么，而不是为什么已构建的东西坏了。

## 两条分支

问题决定形状，而形状有两种：

- **"这个逻辑 / 状态模型感觉对吗？"**——一个极小的交互式终端程序，把状态机推过那些尴尬的 case，在每次动作后打印完整状态，让你看清什么变了。
- **"这应该长什么样？"**——在同一条路由上的几个风格迥异的 UI 变体，可从一个浮动条切换，让你比较真实渲染而不是想象它们。

选错分支会浪费整个 prototype，所以问题排第一。两条分支都把状态放在内存里、一条命令启动、每一步都暴露完整状态。

## 把 prototype 作为一手来源

一个完成的 prototype 留下两样东西。**答案**——裁决加上它所敲定的问题——是你要持久捕获的东西（一条 commit message、一份 ADR、一个 issue）。**prototype 本身是一手来源**——答案所出自的可运行证据。

prototype 不该进 main 分支：没有测试、没有错误处理、没有要维护的东西。但这不是销毁它的理由。答案被捕获之后，把任何已验证的决策折叠进真实代码，然后把 prototype 收到一个 throwaway 分支上——不在 main、永不合并——并在实现 issue 上留一个指向它的 context 指针。main 分支保持干净；原始的探索对任何想重跑它的人都是一次点击之遥。一个在 main 分支里腐烂的 prototype 已经活过了它的目的——而作为一手来源收到侧分支上的 prototype 没有。

## 它在哪里

`prototype` 是一个随时可单独调用的 standalone：你进入它解决一个设计问题，然后退出来。它的答案常常喂给下一步——一个验证过的状态模型或 UI 方向成为 [to-spec](https://aihero.dev/skills-to-spec) 写出来的定稿输入，或一个值得记录的架构决策经由 [domain-modeling](https://aihero.dev/skills-domain-modeling) 记录。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
