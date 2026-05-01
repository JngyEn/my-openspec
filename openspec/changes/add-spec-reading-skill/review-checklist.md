# Review Checklist

<!--
╔═════════════════════════════════════════════════════════════════╗
║  REVIEW RULES — RE-READ BEFORE EVERY UPDATE TO THIS FILE        ║
╠═════════════════════════════════════════════════════════════════╣
║ 1. ONE question per round. Wait for user response.              ║
║ 2. ALWAYS provide concrete options + mark one as recommended    ║
║    with a brief reason. Never ask "what do you think?" bare.    ║
║ 3. PRIORITY: resolve Open Questions (Phase 2) before Phase 3.   ║
║ 4. Phase 1 first: understand & confirm intent, THEN challenge.  ║
║ 5. Mark checkbox ONLY when the item is genuinely resolved.      ║
║ 6. Do NOT proceed to next phase until current phase is done.    ║
║ 7. At start of each round, check Phase Progress to pick next.   ║
║ 8. If answer is in the codebase, resolve silently — only ask    ║
║    when human judgment is genuinely needed.                     ║
╚═════════════════════════════════════════════════════════════════╝
-->

## Review Progress

<!-- Mark [x] only when resolved. Do NOT mark Phase ready until all sub-items are done. -->

### Phase 1: Intent Alignment

- [x] Review and summarize specs (key requirements, scenarios)
- [x] Confirm specs match user intent
- [x] Review and summarize design (key decisions, architecture)
- [x] Confirm design matches user intent
- [x] Identify and confirm any scope discrepancies

### Phase 2: Open Questions

- [x] List all open questions from design.md
- [x] Address each open question (recommendation → user decision)
- [x] Update design.md with resolved answers

### Phase 3: Design Challenge

- [x] Boundary conditions and edge cases
- [x] Compatibility and migration concerns
- [x] Error handling and failure modes
- [x] Scope validation (too large? too small?)
- [x] Hidden assumptions and implicit dependencies
- [x] Technical trade-offs (alternatives considered)

### Artifact Updates

- [x] All required changes synced to proposal.md
- [x] All required changes synced to specs/\*_/_.md
- [x] All required changes synced to design.md

### Ready

- [x] All phases above complete → alignment-review.md can be written

---

## Q&A Log

<!-- Record each round here. This is the detailed decision log. -->

### Round 1 — 意图对齐确认

**Context:** Phase 1 意图对齐 —— specs（7 条 Requirement, 11 Scenario）和 design（5 个设计决策）的摘要已写入文件。

**Question:** 以上 specs 和 design 是否准确反映了创建 openspec-read-specs skill 的设计意图？

**User's Answer:** 意图准确，继续 Phase 2 (Recommended)

**Resolution:** 意图对齐确认完成。7 条 R → 5 条 D 追溯完整无遗漏。进入 Phase 2。

### Round 2 — references 文件触发机制

**Context:** design.md 无显式 Open Questions 段落。审读发现 D3（格式分离）只定义了 references/spec-format.md 的存在，但未约定 Agent 如何知晓并加载它。

**Question:** 板块 3 是否需要显式指引 Agent 加载 references/spec-format.md？

**Options:**

- A. 在板块 3 末尾添加显式加载指引 (Recommended) —— 确保 references 被触发
- B. 仅在 SKILL.md 开头声明一次 references
- C. 不添加任何引用

**User's Answer:** 在板块 3 末尾添加显式加载指引 (Recommended)

**Resolution:** 确认在 SKILL.md 板块 3（Spec Format）末尾添加类似 "For complete Requirement/Scenario and delta spec examples, read references/spec-format.md" 的加载指令。此项需在实现阶段落实，并同步到 design.md 的 D3 描述中。

### Round 3 — 非标准 spec 格式的处理

**Context:** Phase 3 Design Challenge — 边界条件。当前 specs/design 默认 spec.md 格式规范（`### Requirement:` + `#### Scenario:` + RFC 2119），但真实项目的 spec 可能存在格式偏差。

**Question:** 当 spec.md 不符合 OpenSpec 标准格式时，skill 应如何指引 Agent？

**Options:**

- A. Silent best-effort: 尽力解析已有结构，忽略格式偏差 (Recommended) — 技能目标是辅助阅读，不应因格式问题阻断工作
- B. Warn + continue: 解析后提醒用户格式问题，但仍继续工作
- C. Fail fast: 报告错误并拒绝继续解析
- D. 不在 skill 中处理

**User's Answer:** Silent best-effort 解析 (Recommended)

**Resolution:** 确认 skill 在板块 3（Spec Format）的格式识别规则中应添加说明：当 spec.md 不完全符合规范时，Agent 应尽可能从现有结构中提取有用信息（如即使没有 Scenario 也能识别 Requirement），不应因格式问题中断阅读。此项应在 SKILL.md 板块 3 和/或板块 6（Practical Guidelines）中体现。

### Round 4 — CLI 可用但返回错误

**Context:** Phase 3 Design Challenge — 失败模式。D5 定义了"CLI 优先，文件系统兜底"，但仅区分了"CLI 可用/不可用"两种状态，遗漏了第三种：CLI 可用但命令返回错误。

**Question:** 当 CLI 可用但命令返回错误时，skill 应指引 Agent 采用什么策略？

**Options:**

- A. 自动回退到文件系统 (Recommended) — 与 D5 的"文件系统兜底"原则一致，CLI 失败视为 CL不可用的特例
- B. 报告错误 + 让用户决定是否回退
- C. Fail fast — 不提供回退

**User's Answer:** 自动回退到文件系统 (Recommended)

**Resolution:** 确认 skill 在板块 2（Locating Specs）中应将 CLI 不可用的定义扩展为"CLI 不可用或命令失败"，回退行为统一为文件系统遍历。此项应在 SKILL.md 板块 2 中体现，并在 R2 对应的 description 中体现（R2 Scenario 已可覆盖此场景）。

### Round 5 — spec 内容的引用时机

**Context:** Phase 3 Design Challenge — 隐式假设。Specs 要求 Agent 读取 spec 内容，但未约定 Agent 在对话中何时向用户显式引用 vs. 仅在内部使用。

**Question:** Agent 在什么情况下应该向用户显式引用 spec 内容？

**Options:**

- A. 仅在用户追问依据时引用 (Recommended) — 避免冗余输出
- B. 每次提案时主动引用
- C. 不在 skill 中规定

**User's Answer:** 每次提案时主动引用

**Resolution:** 确认 skill 在板块 6（Practical Guidelines）中应添加指引：Agent 在基于 spec 做决策或提案时，应主动引用相关的 Requirement 或 Scenario 作为上下文依据（如 "根据 `specs/auth/spec.md` 中的 Requirement: User Authentication…"）。此项应在 SKILL.md 板块 6 中体现。

### Round 6 — 范围验证

**Context:** Phase 3 Design Challenge — 范围验证。确认 7 条 Requirement 是否完整覆盖 spec reading 核心流程。

**Question:** 当前 spec-reading skill 的 7 条 Requirement 范围是否完整？

**Options:**

- A. 范围完整，无需扩展 (Recommended)
- B. 需要扩展范围

**User's Answer:** 范围完整，无需扩展 (Recommended)

**Resolution:** 确认当前 scope 完整。7 条 Requirement 覆盖了从检测、发现、解析、三步阅读、区分源/delta、CLI 辅助到文件结构的全流程。无遗漏场景。

---

## Phase 1: Intent Alignment Details

<!-- Record the alignment discussion. What did the artifacts say? Did the user agree? -->

### Specs Summary & Confirmation

specs 定义了 1 个 capability `spec-reading`，包含 **7 条 Requirement、11 个 Scenario**：

| #   | Requirement                 | Scenarios | 核心要点                                                                                                            |
| --- | --------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------- |
| R1  | 检测 specs 目录并触发建议   | 2         | 项目存在 `openspec/specs/` 时 Agent 主动建议；不存在时不触发                                                        |
| R2  | 发现所有 spec 域            | 2         | CLI (`openspec list --specs`) 优先，文件系统遍历兜底                                                                |
| R3  | 解析 spec 文件结构          | 2         | 识别 `## Purpose`、`### Requirement:`、`#### Scenario:` 和 RFC 2119 关键词 (SHALL/MUST/SHOULD/MAY)                  |
| R4  | 执行三步阅读策略            | 2         | 发现域 → 锁定相关域 → 读取引用；区分「特定任务」和「了解全貌」两种场景                                              |
| R5  | 区分源 spec 与 delta spec   | 2         | base spec (`openspec/specs/`) 回答当前行为，delta spec (`openspec/changes/`) 回答待定变更；多 change 冲突时提醒用户 |
| R6  | 使用 CLI 工具辅助 spec 操作 | 2         | `openspec show <name> --type spec [--json]` 和 `openspec validate` 优先于手动解析                                   |
| R7  | skill 文件结构              | 1         | `SKILL.md`（含 YAML frontmatter: name + description）+ `references/spec-format.md`                                  |

### Design Summary & Confirmation

design 定义了 **5 个关键决策**：

| #   | 决策                                                                                                                         | 理由摘要                                                                  |
| --- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| D1  | SKILL.md 六板块结构（Why Read Specs → Locating Specs → Spec Format → Reading Strategy → Delta Specs → Practical Guidelines） | 板块化布局方便 Agent 在不同阶段按需关注，避免线性流程的僵化               |
| D2  | description 双段式（能力描述 + 触发条件）                                                                                    | 确保 Agent 既能按需加载，也能主动建议；纯能力或纯触发都会偏废             |
| D3  | 格式参考分离到 `references/spec-format.md`                                                                                   | progressive disclosure——SKILL.md ≤300 行，示例按需加载不占上下文          |
| D4  | 不依赖 `openspec-refs/`                                                                                                      | 该目录已 gitignore，第三方项目不可用，skill 必须自包含                    |
| D5  | CLI 优先，文件系统兜底                                                                                                       | `openspec show --json` 比手动解析 Markdown 更可靠，CLI 不可用时回退不报错 |

**Requirements-to-Decisions 追溯**：7 条 Requirement 全部有对应设计决策覆盖，无遗漏。

- R1 → D2（description 触发机制）
- R2 → D1 板块2 + D5（CLI 优先定位）
- R3 → D1 板块3 + D3（格式规则 + 完整示例）
- R4 → D1 板块4（三步阅读策略）
- R5 → D1 板块5（Delta Specs）
- R6 → D5（CLI 优先）
- R7 → D1 + D2 + D3 + D4（文件结构与自包含性）

---

## Phase 2: Open Questions Resolution

<!-- For each open question in design.md, record the discussion and decision -->

---

## Phase 3: Design Challenge Details

<!-- Record findings from the stress-test. What gaps were found? What was decided? -->

---

## Artifact Update Log

<!-- Record which upstream files were changed and why -->

### design.md

| 变更                                              | 原因                              |
| ------------------------------------------------- | --------------------------------- |
| D3 补充板块 3 中显式 references 加载指引的说明    | Round 2 决策确认                  |
| D5 "CLI 不可用" 扩展为 "CLI 不可用或命令执行失败" | Round 4 决策确认                  |
| 新增 "Open Questions" 段落，记录 5 项 review 决策 | Phase 2 要求 + Round 2-6 决策沉淀 |

proposal.md 和 specs/spec-reading/spec.md 无需更新——review 决策属于实现细节和风险缓解，不改变 scope 或 requirement 定义。
