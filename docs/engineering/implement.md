快速开始：

```bash
npx skills add vinvcn/mattpocock-skills-zh-CN --skill=implement
```

```bash
npx skills update implement
```

[源码](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/main/skills/engineering/implement)

## 它做什么

`implement` 把一份 spec 或一组 ticket 描述的工作构建成代码——驱动它穿过 test-driven development、typechecking 和完整测试套件，然后交给 review 并提交到当前 branch。

它**不**决定要构建什么。spec 已经定型、seam 已经商定；`implement` 执行那份计划，而不是重新打开它。它是手，不是头——思考已经在上游发生了。

## 何时使用

你通过输入 `/implement` 来调用它——agent 不会自行触发。

当工作已经被写成 spec 或拆成 ticket、你准备把它变成代码时用它。如果 spec 还不存在，先写——用 [to-spec](https://aihero.dev/skills-to-spec)，或用 [to-tickets](https://aihero.dev/skills-to-tickets) 把 spec 拆成 ticket。如果你只是想在没有完整 spec 的情况下以 test-first 方式构建某个东西，直接降到 [tdd](https://aihero.dev/skills-tdd)。

## 事先商定的 seam

`implement` 运行所依据的概念是 **seam**——一个 feature 被测试所在的稳定接口，在写任何代码之前选定。它不在构建中途发明 seam；它用的是已经选好的那些（在 [to-spec](https://aihero.dev/skills-to-spec) 期间），并通过 [tdd](https://aihero.dev/skills-tdd) 针对它们写测试。在事先商定的 seam 上工作，正是让实现保持诚实的原因：测试瞄准的是稳固的东西，所以下面的代码可以动，而测试不用跟着动。

围绕这个核心，它保持循环紧凑——频繁 typecheck、过程中跑单个测试文件、最后跑一次完整套件——然后以一次 review pass 和一次对当前 branch 的提交收尾。

## 它在哪里

`implement` 是主链靠近尾部、review 之前的那一步 build：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review
```

在工作被 specced 和排序之后用它，不是之前。它关键的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)（产出它要处理的 ticket——每张声明自己的阻塞边）和 [tdd](https://aihero.dev/skills-tdd)（它在内部驱动，在每个 seam 写测试，然后跑自己的 [code-review](https://aihero.dev/skills-code-review) pass 并提交）。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会给你指路。
