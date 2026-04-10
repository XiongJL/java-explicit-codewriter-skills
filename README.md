# java-explicit-codewriter-skills

这是一个面向 **Claude Code** 的 Java Skill 项目，目标是在**提交前**对**指定变更范围**做“显式化、可审查化、注释增强”的定向丰富。

它不是为了机械拉长代码，也不是为了全局重构，而是为了在不改变功能语义的前提下，让本次变更更清晰、更完整、更便于审查（丰富丰富丰富代码！）

## 中文说明

### 适用场景

这个 skill 适合下面这类需求：

- 某个 Java 功能开发完成后，在提交前对指定改动进行丰富
- 将紧凑写法改成更显性的传统写法
- 在指定 diff 范围内补充中间变量、控制流和必要注释
- 提高代码审查可读性、可追踪性和变更可见度
- 在不改变行为的前提下，让改动看起来更完整、更容易解释

### 主要能力

- 将 `lambda`、方法引用改写为更显性的传统写法
- 将 `stream` 链式处理展开为 `for` 循环和中间变量
- 将三元表达式、复杂表达式拆成 `if/else` 和分步逻辑
- 将隐式判断改成更明确的 guard、分支和阶段化处理
- 补充对业务规则、边界条件、默认值和特殊分支的说明注释
- 在指定范围内增强代码可审查性，而不是扩大无关改动

### 使用原则

- 只处理用户明确指定的文件、类、方法或变更区域
- 能自然增强就增强，不能自然增强就保持干净
- 优先增加“可见步骤”和“有意义注释”，不是单纯增加行数
- 保持原有语义、返回值、异常行为、顺序和边界条件不变
- 不主动扩大到整个模块或无关文件
- 不为了凑 diff 引入无意义日志、测试或兜底逻辑

### 典型改写方式

- `lambda` -> 显式循环 / 传统写法
- `stream` -> `for` 循环 + `if` 判断 + 中间变量
- `Optional` 链 -> 显式空值判断
- 三元表达式 -> `if/else`
- 链式调用 -> 分步变量
- 复杂布尔表达式 -> 具名条件变量
- 隐式集合构造 -> 显式 `List` / `Map` 填充

### 仓库结构

```text
.claude/
  skills/
    java-explicit-codewriter/
      SKILL.md
      reference.md
      examples.md
      templates/
        rewrite-checklist.md
```

### 使用方式

将本仓库中的 skill 目录放入 Claude Code 的 skill 目录，或者直接复制到项目内的 `.claude/skills/` 下。

适合的调用方式例如：

- 在提交前，把这个 Java 方法改得更丰富一些，但不要改行为
- 只针对这次变更的几个方法，把 stream 改成更易审查的写法
- 给这段业务逻辑补充有意义的注释和中间步骤
- 只丰富当前 diff，不要重构无关代码

## English

This repository contains a **Claude Code** skill for targeted Java change enrichment before commit.

The goal is to make a requested change more explicit, more review-friendly, and better annotated without changing behavior.

### Best-fit use cases

- Enrich a specific Java change before commit
- Expand compact code into more explicit implementation steps
- Improve reviewability within a requested diff
- Add meaningful comments around business rules, edge cases, and processing flow
- Make touched code look more complete and traceable without broad refactoring

### Core capabilities

- Rewrite `lambda` expressions and method references into more explicit forms where helpful
- Expand `stream` pipelines into loops and intermediate variables where helpful
- Convert ternary or compact expressions into structured `if/else` logic
- Make control flow, validation, and aggregation steps more visible
- Add comments that explain intent rather than narrating syntax

### Operating principles

- Only modify the user-requested files, methods, classes, or change regions
- Enrich opportunistically, not mechanically
- Favor visible steps and meaningful comments over raw line-count growth
- Preserve behavior, return values, exception visibility, ordering, and boundaries
- Do not expand into unrelated files or module-wide rewrites
- Do not add low-value logs, tests, or fallback behavior just to enlarge the diff

### Typical transformations

- `lambda` -> explicit loop or traditional style
- `stream` -> `for` loop with intermediate variables
- `Optional` chain -> explicit null checks
- ternary expression -> `if/else`
- chained calls -> staged variables
- dense boolean logic -> named conditions
- implicit collection building -> explicit `List` or `Map` population
