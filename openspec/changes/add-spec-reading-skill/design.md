## Context

本仓库是一个 OpenSpec 自定义 schema 项目，维护 `spec-driven-w-review` 工作流。当前项目没有任何 agent skill。本 change 创建第一个 skill——`openspec-read-specs`，用于指导 Agent 阅读和理解 OpenSpec 的 specs 目录。

构造上，skill 是 OpenCode / Claude Code 识别和加载的 Markdown 文件。skill 遵循三层渐进加载机制：metadata（name + description）始终在上下文中、SKILL.md body 在触发时加载、bundled resources 按需引用。

设计约束：

- 本 skill 的消费者是 AI Agent，不是人类
- Skill 以指导行为（behavior change）为目标，不产出结构化摘要
- 触发方式：用户明确要求 + Agent 自动推荐（检测到 `openspec/specs/` 目录时）
- 语言：简体中文（OpenSpec 术语和文件路径保持英文）

## Goals / Non-Goals

**Goals:**

- Agent 能自主发现 `openspec/specs/` 目录并理解其作为系统行为事实源的角色
- Agent 能解析 spec.md 中的 Requirement / Scenario / RFC 2119 关键词结构
- Agent 能执行三步阅读策略：发现域 → 锁定相关域 → 读取并引用
- Agent 能区分源 spec（`openspec/specs/`）与 delta spec（`openspec/changes/<name>/specs/`）
- Agent 能运用 OpenSpec CLI 工具辅助 spec 操作
- Skill 通过 YAML frontmatter 的 description 字段实现准确触发和自动推荐

**Non-Goals:**

- 不改变 OpenSpec 工具链本身
- 不创建新的文件格式或 spec 语法
- 不生成可视化的 specs 地图或摘要输出
- 不覆盖 proposal / design / tasks 等 artifact 的生成逻辑
- 不处理 `openspec/specs/` 之外的文档（如 README、API docs）

## Decisions

### Decision 1: SKILL.md 采用六板块结构

以上下文而非流程为组织原则，将 SKILL.md 分为 6 个自包含的板块：

| #   | 板块                 | 职责                                                 |
| --- | -------------------- | ---------------------------------------------------- |
| 1   | Why Read Specs       | 建立心智模型——specs 是什么、读它们有什么用           |
| 2   | Locating Specs       | 目录导航——在哪找、怎么列举                           |
| 3   | Spec Format          | 格式解析——如何识别 Requirement / Scenario / RFC 2119 |
| 4   | Reading Strategy     | 操作步骤——三步法                                     |
| 5   | Delta Specs          | 进阶理解——ADDED / MODIFIED / REMOVED / RENAMED       |
| 6   | Practical Guidelines | 行为约束——何时读、何时不读、如何引用、如何检测冲突   |

**理由**：板块化布局方便 Agent 在不同阶段只关注需要的板块。例如，用户问「现在登录功能怎么实现的」时 Agent 主要参考板块 2+3+6，而在为当前任务做 context building 时参考板块 4。

**替代方案**：

- 按流程编排（检测→发现→读取→引用）——更线性但不够灵活，Agent 在对话中通常只需要其中某个子集
- 按优先级编排（must-read / nice-to-read）——过于主观，不同任务优先级不同

### Decision 2: Skill description 采用「场景触发 + 能力描述」双段式

```yaml
description: |
  Guide for reading and understanding OpenSpec specs. Use this skill whenever the user 
  asks about project specs, system behavior documentation, wants to understand what the 
  system currently does, or when you detect an openspec/specs/ directory that could 
  inform the current task. Also proactively suggest using this skill when entering a 
  project conversation where openspec/specs/ exists.
```

**理由**：description 是 skill 的唯一触发机制。分两段——第一段说明能力（what it does），第二段说明触发条件（when to use）——确保 Agent 既能按需加载，也会在检测到条件时主动建议。

**替代方案**：

- 纯能力描述（只有 what）——Agent 可能不会主动加载，需要用户每次都显式说「用 openspec-read-specs」
- 纯触发描述（只有 when）——Agent 可能加载了但不知道该做什么

### Decision 3: 格式参考放在 references/spec-format.md 而非 SKILL.md 正文

SKILL.md 在板块 3（Spec Format）中描述格式的识别规则（标题层级、关键词），但完整的格式示例（包含 Requirement+Scenario 完整示例、delta spec 四种段落的完整示例）放在 `references/spec-format.md` 中作为按需加载的资源。

为确保 references 真正被 Agent 发现和加载，板块 3 末尾应包含显式的加载指引（如 "For complete Requirement/Scenario and delta spec examples, read references/spec-format.md"）。

**理由**：

- SKILL.md 保持在 ≤ 300 行，避免 Agent 在每次都加载大量示例
- 格式参考仅在 Agent 首次理解 spec 格式或需要确认 delta spec 写法时加载，不需要反复占用上下文
- 遵循 skill 设计中的 progressive disclosure 原则（三层加载体系中的第三层）
- 在板块 3 中显式引用确保 references 被触发，避免 Agent 遗漏 bundled resources

**替代方案**：

- 全部放在 SKILL.md 中——会让 SKILL.md 膨胀到 ~400+ 行，每次触发都携带大量冗余信息
- 完全不放格式示例——Agent 可能对 delta spec 的 ADDED/MODIFIED/REMOVED 段落产生误解

### Decision 4: 不依赖 `openspec-refs/` 目录

本 skill 的内容虽然从 `openspec-refs/concepts.md` 中提炼，但 skill 文件本身不引用 `openspec-refs/`。

**理由**：

- `openspec-refs/` 已被 gitignore，在消费本 skill 的第三方项目中不存在
- Skill 必须是自包含的——它不能假设使用者安装了 OpenSpec 的文档缓存
- SKILL.md 和 references/spec-format.md 中已包含所有必要信息

### Decision 5: CLI 优先，文件系统作为兜底

在板块 2（Locating Specs）中，指令 Agent 优先使用 `openspec list --specs` 和 `openspec show <name> --type spec` 等 CLI 命令；仅在 CLI 不可用或命令执行失败（非零退出码、JSON 解析错误等）时回退到文件系统遍历。

**理由**：

- `openspec show <name> --type spec --json` 提供结构化的 spec 数据（含 requirement 和 scenario 的解析结果），比手动解析 Markdown 更可靠
- CLI 不可用或命令失败的情况（如项目未安装 openspec 但存在手写的 specs 目录、spec 格式损坏导致解析失败）不阻断工作流，Agent 仍可通过文件系统完成基本操作

## Risks / Trade-offs

| 风险                                                                                              | 缓解措施                                                                                                                                         |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Skill description 描述不够准确，导致不该触发时触发                                                | 在 description 中明确触发边界（"when you detect an openspec/specs/ directory"），并用中文撰写与用户交互的提示语                                  |
| Agent 解析 Markdown spec 时误判 Requirement 层级（如将设计文档中的 `###` 标题误认为 Requirement） | 板块 3 的格式规则中明确区分：只有 `### Requirement:` 标题（以 "Requirement:" 开头）才是需求定义项；同时强调 `#### Scenario:` 必须用 4 个 hashtag |
| references/spec-format.md 中的示例与实际项目的 spec 风格不一致                                    | 示例完全基于 OpenSpec 官方 concepts.md 中的标准格式，确保与官方规范一致                                                                          |
| SKILL.md 的行数仍可能在后续迭代中膨胀                                                             | 板块 2、5、6 目前偏精简，预留扩展空间；如果超过 400 行则分离为 references/ 子文件                                                                |
| 用户项目使用中文撰写 specs，本 skill 用英文 OpenSpec 术语                                         | 在提示中明确「OpenSpec terms like MUST/SHALL, WHEN/THEN remain in English」，但 Agent 对用户的自然语言回应使用中文                               |

## Open Questions

以下问题在 review 阶段（review-checklist.md）中已与用户确认并解决：

| 问题                                                           | 决策                                                                    | 轮次    |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- | ------- |
| references/spec-format.md 的触发机制——Agent 如何知晓并加载它？ | 在板块 3（Spec Format）末尾添加显式加载指引                             | Round 2 |
| 遇到不符合 OpenSpec 标准格式的 spec.md 时如何处理？            | Silent best-effort 解析——尽力从现有结构中提取信息，不因格式问题中断阅读 | Round 3 |
| CLI 可用但命令返回错误时的处理策略？                           | 视为 CLI 不可用的特例，自动回退到文件系统                               | Round 4 |
| Agent 在对话中何时显式引用 spec 内容？                         | 每次基于 spec 做决策或提案时主动引用相关 Requirement/Scenario           | Round 5 |
| 当前 scope（7 条 Requirement）是否完整？                       | 范围完整，无需扩展                                                      | Round 6 |
