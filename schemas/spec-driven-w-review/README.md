# spec-driven-w-review

`spec-driven-w-review` 是一个基于 OpenSpec 官方默认 `spec-driven` schema fork 出来的自定义工作流。

它保留了官方 `spec-driven` 工作流的主体结构：

```text
proposal → specs → design → tasks → apply
```

并在 `design` 与 `tasks` 之间加入了一个新的审读节点：

```text
proposal → specs → design → alignment-review → tasks → apply
```

## 设计动机

OpenSpec 的默认 `spec-driven` 工作流非常适合将需求、规格、设计与实现任务分层沉淀下来，使 AI Coding 过程更加可控、可追踪、可预测。

但在实际使用中，`specs` 和 `design` 编写完成之后，用户通常需要自行审读这些文档，判断其中是否存在：

- 与真实意图不一致的设计；
- 范围边界不清晰的问题；
- 没有显式写出的隐含假设；
- 容易遗漏的兼容性、迁移、错误处理或测试问题；
- 看似合理但实际不符合项目习惯的实现方向。

这个审读过程对用户的注意力和经验要求较高。很多问题往往不是在第一次阅读文档时就能发现，而是在后续实现或验收阶段才暴露出来。

因此，本 schema 在任务拆解前加入 `alignment-review` 节点，让 Agent 主动协助用户审读已经生成的 `proposal.md`、`specs/**/*.md` 和 `design.md`。

## alignment-review 的作用

`alignment-review` 的目标不是替代 OpenSpec 原有的 proposal、specs 或 design，也不是引入一个全新的重型流程。

它的定位是：

> 在生成 `tasks.md` 之前，通过 Agent 与用户的交互式审读，确认当前 specs/design 是否真正符合用户意图，并在必要时将确认后的修改同步回上游文档。

具体来说，`alignment-review` 会关注：

- 当前设计是否符合用户真实目标；
- specs/design 中是否存在模糊或冲突之处；
- 是否有遗漏的边界情况；
- 实现范围是否过大或过小；
- 是否存在未明确的兼容性、迁移或错误处理问题；
- 是否有需要在任务拆解前确认的技术取舍；
- 当前 artifacts 是否已经足够指导实现。

## Source of Truth 约定

本 schema 采用以下约定：

- `proposal.md`、`specs/**/*.md` 和 `design.md` 是生成任务时的事实源；
- `alignment-review.md` 是审读过程的决策日志；
- 如果审读过程中改变了行为、范围、架构、验收标准或实现方向，应先更新对应的 proposal/spec/design；
- `alignment-review.md` 不应作为覆盖 specs/design 的旁路说明；
- 只有当上游 artifacts 已经同步完成，并且 `alignment-review.md` 标记为 ready 后，才应生成 `tasks.md`。

换句话说，`alignment-review.md` 记录“审读确认了什么”，而不是保存一套与 specs/design 冲突的新规则。

## 工作流

理想使用流程如下：

```text
1. 创建 proposal.md
2. 创建 specs/**/*.md
3. 创建 design.md
4. 进入 alignment-review
5. Agent 协助用户审读 specs/design
6. 如有必要，修改 proposal/specs/design
7. 写入 alignment-review.md
8. 确认 ready 后生成 tasks.md
9. apply 阶段按 tasks.md 实现
```

## 与默认 spec-driven schema 的区别

相比 OpenSpec 默认 `spec-driven` schema，本 schema 只做了一个核心扩展：

```text
新增 alignment-review 节点，并让 tasks 依赖 alignment-review
```

默认流程：

```text
proposal → specs → design → tasks → apply
```

本 schema：

```text
proposal → specs → design → alignment-review → tasks → apply
```

除此之外，proposal、specs、design、tasks 和 apply 的基本职责仍然遵循官方默认 schema 的设计。

## 使用建议

推荐使用 `/opsx:continue` 逐步推进工作流，尤其是在进入 `alignment-review` 时，让 Agent 与用户完成必要的审读与对齐。

不建议在复杂变更中直接使用快进式流程跳过 review，因为 `alignment-review` 的主要价值来自于：

- Agent 主动指出潜在问题；
- 用户以较低心智负担回答关键问题；
- 在实现前修正 specs/design；
- 避免后续 tasks 基于错误或不完整的设计生成。

对于很小的变更，`alignment-review` 可以很轻量，只需确认没有明显问题并标记 ready。

对于较复杂的变更，`alignment-review` 可以作为一个交互式设计审读环节，帮助用户发现被动阅读时容易忽略的问题。

## 适用场景

该 schema 适合以下情况：

- 用户已经习惯 OpenSpec 的 spec-driven 工作流；
- 希望在进入实现前提高 specs/design 的可靠性；
- 希望 Agent 更主动地参与设计审读，而不只是生成文档；
- 希望减少用户独自审读长文档时的认知负担；
- 希望将用户在审读中确认的关键决策沉淀为 artifact；
- 希望让 AI Coding 产物更加可观测、可预测、可追踪。

## 不适用场景

该 schema 不适合以下情况：

- 极小改动，不需要 proposal/spec/design/tasks 的完整流程；
- 用户希望 Agent 直接快速实现，不需要中间审读；
- 团队不希望在 tasks 前加入任何额外 gate；
- review 结果不会被同步回 specs/design，只作为独立备注保存。

## 文件说明

本 schema 通常包含：

```text
schema.yaml
templates/
  proposal.md
  spec.md
  design.md
  alignment-review.md
  tasks.md
README.md
```

其中：

- `schema.yaml` 定义 artifact 依赖关系与生成说明；
- `templates/alignment-review.md` 定义审读记录的输出格式；
- `alignment-review.md` 会在具体 change 中生成，用于记录审读结论；
- `tasks.md` 会在 review ready 后生成。

## 设计原则

本 schema 的设计原则是：

1. **尽量保持 OpenSpec 默认工作流风格**
   不引入复杂的新阶段，不改变 proposal/specs/design/tasks 的基本职责。

2. **让审读成为 workflow artifact**
   用户与 Agent 的审读结果不只停留在聊天上下文里，而是沉淀到 `alignment-review.md`。

3. **避免双重事实源**
   review 中确认的变更需要同步回 proposal/specs/design，避免后续实现阶段读取到互相冲突的说明。

4. **降低用户审读负担**
   用户不需要独自发现所有问题，而是由 Agent 主动指出值得确认的地方。

5. **在任务生成前解决高影响不确定性**
   `tasks.md` 应该基于已经对齐过的 specs/design 生成，而不是在实现阶段才发现方向错误。

## 总结

`spec-driven-w-review` 的目标是为 OpenSpec 默认 `spec-driven` 工作流补充一个轻量但关键的设计审读环节。

它希望解决的问题是：

> specs/design 写完后，用户被动审读容易遗漏问题；而 Agent 可以通过主动审读和交互式确认，帮助用户在任务生成前发现并修正设计偏差。

因此，本 schema 的理想效果是：

- 保留 OpenSpec 原本清晰、轻量、artifact-driven 的工作流；
- 在实现前增加一次用户与 Agent 的设计对齐；
- 让 specs/design 更符合用户真实意图；
- 让后续 tasks 更可靠；
- 让整个 AI Coding 流程更加可预测。
