# spec-driven-w-review

`spec-driven-w-review` 是一个基于 OpenSpec 官方默认 `spec-driven` schema fork 出来的自定义工作流。

它保留了官方 `spec-driven` 工作流的主体结构：

```text
proposal → specs → design → tasks → apply
```

并在 `design` 与 `tasks` 之间加入了审读节点，分为两个 artifact：

```text
proposal → specs → design → review-checklist → alignment-review → tasks → apply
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

因此，本 schema 在任务拆解前加入审读阶段，让 Agent 主动协助用户审读已经生成的 `proposal.md`、`specs/**/*.md` 和 `design.md`。

## 审读阶段

`spec-driven-w-review` 将审读拆分为两个 artifact，各自承担不同职责：

### review-checklist（过程追踪，多轮交互）

`review-checklist.md` 是一个**渐进式工作薄**，由 Agent 在每轮 Q&A 后更新。它负责：

- **持久化审读规则**：模板顶部通过 REMINDER 注释内嵌纪律约束，Agent 每次打开更新时都会重读，避免规则在快速增长的上下文中被淹没
- **追踪三阶段进度**：意图对齐 → 开放问题解决 → 设计挑战
- **逐轮记录 Q&A 日志**：确保多轮交互不丢失上下文
- **作为 alignment-review.md 的前置 gate**：所有检查项打勾后，才能进入最终总结

### alignment-review（最终总结）

`alignment-review.md` 是审读的**最终输出**，仅在 review-checklist 全部完成后生成。它只做干净总结：已确认的决策、已知风险、artifact 更新记录、以及是否 ready 的最终判断。不参与过程交互。

### 审读的三个阶段

1. **意图对齐**（Phase 1）—— 先理解、后挑战。Agent 以叙事方式逐个 artifact 展开其中的关键决策，每轮只讲一个决策点，让用户逐点确认或纠正，而非一次性总结后问"对吗？"。具体覆盖哪些决策由 artifact 内容决定，不强套固定类别。等所有关键决策对齐后进入下一阶段。
2. **开放问题**（Phase 2）—— 优先处理 design.md 中未决的 Open Questions。对每个问题，Agent 提供具体选项和推荐答案（附理由），与用户确认后更新 design.md。在开放问题解决之前，设计挑战没有意义。
3. **设计挑战**（Phase 3）—— 在意图对齐、开放问题解决后，系统性地挖掘：边界遗漏、兼容性/迁移缺口、错误处理、范围偏差、隐藏假设和技术权衡。

### 提问规则

- 每次只问一个问题，等待用户回答后再继续
- 始终提供具体选项，并标注推荐项及理由
- 避免开放式提问（"你觉得呢？"），不增加用户心智负担
- 如果答案可以从代码库中推断，直接解决，只在需要人类判断时才提问

审读的关注重点：

- Agent 的默认设计方向用户是否认可；
- specs/design 中是否存在模糊或冲突之处；
- 是否有遗漏的边界情况；
- 实现范围是否过大或过小；
- 是否存在未明确的兼容性、迁移或错误处理问题；
- design.md 中的 Open Questions 是否已全部解决；
- 当前 artifacts 是否已经足够指导实现。

## Source of Truth 约定

本 schema 采用以下约定：

- `proposal.md`、`specs/**/*.md` 和 `design.md` 是生成任务时的事实源；
- `review-checklist.md` 是审读过程的 Q&A 日志和进度记录；
- `alignment-review.md` 是审读的最终决策总结；
- 如果审读过程中改变了行为、范围、架构、验收标准或实现方向，应先更新对应的 proposal/spec/design；
- `review-checklist.md` 和 `alignment-review.md` 不应作为覆盖 specs/design 的旁路说明；
- 只有当上游 artifacts 已经同步完成，且 `alignment-review.md` 标记为 ready 后，才应生成 `tasks.md`。

## 工作流

理想使用流程如下：

```text
1. 创建 proposal.md
2. 创建 specs/**/*.md
3. 创建 design.md
4. 进入 review-checklist（多轮交互式审读）
5. Agent 逐阶段协助用户审读 specs/design
6. 如有必要，Agent 协助修改 proposal/specs/design
7. 所有检查项完成后，生成 alignment-review.md
8. 确认 ready 后生成 tasks.md
9. apply 阶段按 tasks.md 实现
```

## 与默认 spec-driven schema 的区别

相比 OpenSpec 默认 `spec-driven` schema，本 schema 做了以下扩展：

默认流程：

```text
proposal → specs → design → tasks → apply
```

本 schema：

```text
proposal → specs → design → review-checklist → alignment-review → tasks → apply
```

核心变化：

- 新增 `review-checklist` 节点，作为多轮交互式审读的工作薄
- `alignment-review` 降级为只读汇总，依赖 `review-checklist` 全部完成
- `tasks` 的依赖链穿过 `review-checklist` 和 `alignment-review`，形成结构强制

除此之外，proposal、specs、design、tasks 和 apply 的基本职责仍然遵循官方默认 schema 的设计。

## 使用建议

推荐使用 `/opsx:continue` 逐步推进工作流。进入 review 阶段时，Agent 首先创建 `review-checklist.md` 并开始逐轮 Q&A，用户在每轮回答一个问题即可。

不建议在复杂变更中直接使用快进式流程跳过 review。对于很小的变更，review 可以很轻量，只需确认没有明显问题即标记完成。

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

本 schema 包含：

```text
schema.yaml
templates/
  proposal.md
  spec.md
  design.md
  review-checklist.md
  alignment-review.md
  tasks.md
README.md
```

其中：

- `schema.yaml` 定义 artifact 依赖关系与生成说明；
- `templates/review-checklist.md` 定义渐进式审读工作薄的格式和规则；
- `templates/alignment-review.md` 定义最终审读总结的输出格式；
- `review-checklist.md` 和 `alignment-review.md` 会在具体 change 中生成；
- `tasks.md` 会在 review ready 后生成。

## 设计原则

本 schema 的设计原则是：

1. **尽量保持 OpenSpec 默认工作流风格**
   不引入复杂的新阶段，不改变 proposal/specs/design/tasks 的基本职责。

2. **让审读成为结构化工作流**
   用户与 Agent 的审读过程记录在 `review-checklist.md` 中，决策总结记录在 `alignment-review.md` 中。

3. **避免双重事实源**
   review 中确认的变更需要同步回 proposal/specs/design，避免后续实现阶段读取到互相冲突的说明。

4. **降低用户审读负担**
   用户不需要独自发现所有问题。Agent 提供具体选项和推荐，用户只需做选择。

5. **持久化审读纪律**
   通过 review-checklist 模板顶部 REMINDER 注释，确保多轮交互中规则不被上下文淹没。

6. **在任务生成前解决高影响不确定性**
   `tasks.md` 应该基于已经对齐过的 specs/design 生成，而不是在实现阶段才发现方向错误。

## 总结

`spec-driven-w-review` 的目标是为 OpenSpec 默认 `spec-driven` 工作流补充一个轻量但关键的审读环节。

它希望解决的问题是：

> specs/design 写完后，用户被动审读容易遗漏问题；而 Agent 可以通过主动审读和交互式确认，帮助用户在任务生成前发现并修正设计偏差。

因此，本 schema 的理想效果是：

- 保留 OpenSpec 原本清晰、轻量、artifact-driven 的工作流；
- 在实现前增加一次用户与 Agent 的交互式审读；
- 通过 review-checklist 的持久化规则确保多轮交互纪律；
- 让 specs/design 更符合用户真实意图；
- 让后续 tasks 更可靠；
- 让整个 AI Coding 流程更加可预测。
