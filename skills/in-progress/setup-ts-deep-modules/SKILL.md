---
name: setup-ts-deep-modules
description: 在 TypeScript repo 中接入 dependency-cruiser，让每个 package 成为 deep module——实现藏在子文件夹里，只能通过 entry-point 文件访问。用户主动调用。
disable-model-invocation: true
---

# Setup TS Deep Modules

让这个 repo 里的每个 package 都成为 **deep module**：大量行为藏在小 interface 之后。一个 package 的公开 surface 是它的 **entry points**——位于 package 根目录的文件——而它子文件夹里的一切都是隐藏的。这个 skill 安装 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 和让 entry points 成为唯一入口的规则，然后证明这些规则真的会生效。

关于这套词汇（deep module、interface、seam、depth），运行 `/codebase-design` skill——通篇使用它的语言。

## The shape this enforces

```
src/packages/
  <name>/
    index.ts        ← an entry point (public). Import this from outside.
    client.ts       ← another entry point. Packages may expose SEVERAL.
    lib/            ← implementation: hidden from outside, free to import each other.
    tests/          ← co-located tests + fixtures (a subfolder, so private).
```

公开 surface 是 package 的**根文件**——不是某个指定的 `index.ts`。按约定，实现放在 `lib/`、测试放在 `tests/`，给每个 package 统一的两文件夹形状。但规则本身是通用的：*任何*子文件夹里的*任何东西*都是私有的，所以你永远不需要扩展配置来新增一个文件夹。

四条规则，全部为 `error`：

1. **Entry-point boundary**——package 外部的代码（app 代码或另一个 package）只能 import 那个 package 的 entry points（它的根文件），绝不能 import 它子文件夹里的任何东西。
2. **Intra-package freedom**——一个 package 自己的文件之间可以自由互相 import。
3. **Tests through the entry points**——`<pkg>/tests/` 下的文件可以 import 任何 package 的 entry points 和自己的 `tests/` fixtures，但绝不能 import 任何 package 的子文件夹内部（连自己的也不行）。跨 package 的集成测试没问题；deep imports 不行。
4. **No cycles**——不允许依赖环。

**Entry points，不是 barrel。** 因为公开 surface 是*每一个*根文件，一个 package 可以暴露多个小 entry points（`index.ts`、`client.ts`、`server.ts`），而不是把一切都漏斗式汇聚到一个巨大的 `index.ts`。不鼓励重新导出整棵子树的 barrel 文件——保持 entry points 小巧，把实现藏在子文件夹里。

分层（哪些 package 可以依赖哪些）是一个*不同的*关注点，在本仓库的配置中留作注释占位，供你自行填写。

## Steps

### 1. 检测环境

- **Package manager**——`pnpm-lock.yaml` → pnpm，`yarn.lock` → yarn，`bun.lockb` → bun，否则为 npm。在下方的每条命令中都使用它（`pnpm`/`yarn`/`npm run`/`bunx`）。
- **Packages root**——如果存在 `src/` 就用 `src/packages`，否则用 `packages`。如果 repo 已有另一种明显的约定，和用户确认选择。
- **既有配置**——检查是否存在 `.dependency-cruiser.*` 文件。如果存在，**不要**覆盖它：把四条规则和 options 合并进去，并告诉用户你加了什么。

**完成条件：** package manager、packages root 和既有配置状态都已确定。

### 2. 安装 dependency-cruiser

用检测到的 package manager 把 `dependency-cruiser` 安装为 devDependency。

**完成条件：** `dependency-cruiser` 已在 `devDependencies` 中。

### 3. 写入配置

把 [`dependency-cruiser.config.cjs`](./dependency-cruiser.config.cjs) 复制到 repo 根目录，命名为 `.dependency-cruiser.cjs`。把 `PACKAGES_ROOT` 设为第 1 步检测到的根。规则基于路径深度、与扩展名无关，所以不需要做其他适配。

**完成条件：** `.dependency-cruiser.cjs` 存在且 `PACKAGES_ROOT` 正确，四条 forbidden 规则都在。

### 4. 接入检查

- 新增一个 `lint:boundaries` 脚本：`depcruise <packages-root>`（或 `depcruise src`）。
- 把它并入 repo 的 umbrella check 命令——也就是已经运行 typecheck 的那条命令（例如一个 `check` / `ci` / `validate` 脚本）。**不要**动 `tsconfig`，也不要加 path aliases。
- 如果没有 umbrella 脚本，就加上 `lint:boundaries`，并告诉用户把它纳入 CI。

**完成条件：** `lint:boundaries` 存在，并且作为和 typecheck 同一条命令的一部分运行。

### 5. 搭建示例 package

创建一个提交到仓库的 `<packages-root>/example/`，作为 copy-me 模板：

- `index.ts`——一个 entry point。导出一个委托给内部文件的函数（这样这个 package 就明显是*深的*，而不是透传）。
- `lib/impl.ts`——位于**子文件夹**中的内部文件，被 `index.ts` 引用，从外部不可达。
- `tests/example.test.ts`——**只** import `../index`（一个 entry point），并对公开函数做断言。

告诉用户这是一个可复制或删除的起步模板。

**完成条件：** 示例 package 存在，通过根 entry point 暴露其行为，并把 `impl` 藏在子文件夹中。

### 6. 证明规则真的会生效

这是整个 skill 的完成判据——一份在违规时不失败的配置毫无价值。

1. 运行 `lint:boundaries`。它必须在干净的示例上**通过**。
2. 临时在 `tests/example.test.ts` 里加一个 deep import（例如 `import { thing } from "../lib/impl"`）。再次运行 `lint:boundaries`——它必须以 `tests-through-entrypoints` **失败**。
3. 撤销这个 deep import。再跑一次——它必须**通过**。

**完成条件：** 你观察到了一次通过、然后因 deep import 失败、再通过。如果第 2 步没有失败，说明规则没有正确接入——在收尾前修复。

### 7. 记录约定

在 packages 文件夹中写一个 `README.md`（`<packages-root>/README.md`）——紧挨它所约束的 packages——内容覆盖：`src/packages/<name>/` 布局（entry points 在根、`lib/` 放实现、`tests/` 放测试）、"只通过 package 的 entry points（它的根文件）import"，以及如何运行 `lint:boundaries`。**明确反对 barrel 文件**——暴露几个小 entry points，而不是通过一个 index 重新导出整棵子树。保持在 copy-me 片段加四条规则各一段的程度。

然后在 repo 的 agent-instructions 文件里加一条指向它的 **context pointer**——如果有 `CLAUDE.md` 就用它，否则用 `AGENTS.md`（如果两者都不存在就创建 `AGENTS.md`）。一行就够，例如 `Packages are deep modules — see [src/packages/README.md](./src/packages/README.md) before adding or importing one.`。这正是让 agent 发现边界规则、而不是撞上去的关键。

**完成条件：** `<packages-root>/README.md` 存在并反对 barrel，且 repo 的 `CLAUDE.md`/`AGENTS.md` 链接到它。

## Notes

- 配置里的 `$1` 反向引用（dependency-cruiser 的分组匹配）正是让一个 package 能访问自身内部、而外部访问不到的关键——不要把它们展平成每 package 各自的独立规则。
- 公开还是私有由**深度**决定：一个 package 的根文件是 entry points；任何子文件夹里的东西都是私有的。约定的子文件夹是 `lib/`（实现）和 `tests/`，但规则并不硬编码它们——任何子文件夹都是私有的，所以新增文件夹永远不需要改配置。新增一个 entry point 就是加一个根文件——不需要 barrel。
- Package 是**扁平的**：根目录下一层直接子目录。一个 package 的内部可以任意深地嵌套；但一个 package 不能包含另一个 package。
- 使用 `.cjs`（不是 `.js`），这样配置里的 `module.exports` 即使在 `"type": "module"` 的 repo 里也能工作。
