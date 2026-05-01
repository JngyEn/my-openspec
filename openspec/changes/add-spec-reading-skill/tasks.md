## 1. 目录与文件骨架

- [x] 1.1 创建 `skills/openspec-read-specs/` 和 `skills/openspec-read-specs/references/` 目录
- [x] 1.2 创建空白 `SKILL.md`，写入 YAML frontmatter（name: openspec-read-specs，description 双段式：能力描述 + 触发条件，按 D2 中确认的文本）
- [x] 1.3 创建空白 `references/spec-format.md`

## 2. SKILL.md — 板块 1–3（基础认知）

- [x] 2.1 编写板块 1「Why Read Specs」：建立心智模型——specs 是系统行为的唯一事实源、阅读 specs 的价值
- [x] 2.2 编写板块 2「Locating Specs」：说明 spec 目录结构（`openspec/specs/<domain>/spec.md`）、CLI 优先策略（`openspec list --specs`、`openspec show --type spec`）、CLI 不可用或命令失败时的文件系统回退策略（R2、R6、D5 + Round 4）
- [x] 2.3 编写板块 3「Spec Format」：识别标题层级（`## Purpose`、`### Requirement:`、`#### Scenario:`）、RFC 2119 关键词区分（SHALL/MUST vs SHOULD vs MAY）、非标准格式时的 silent best-effort 策略（R3 + Round 3）、末尾添加 `references/spec-format.md` 的显式加载指引（D3 + Round 2）

## 3. SKILL.md — 板块 4–6（操作与行为约束）

- [x] 3.1 编写板块 4「Reading Strategy」：三步阅读策略（发现域 → 锁定相关域 → 读取引用），覆盖「特定任务」和「了解全貌」两种场景（R4）
- [x] 3.2 编写板块 5「Delta Specs」：区分源 spec 与 delta spec 的路径规则、base spec 回答当前行为 vs delta spec 回答待定变更、多 change 冲突时的提醒策略、ADDED/MODIFIED/REMOVED/RENAMED 四种段落的含义（R5）
- [x] 3.3 编写板块 6「Practical Guidelines」：何时读、何时不读 spec 的判断规则、如何正确引用 spec 内容（每次提案或决策时主动引用，附 Requirement 或 Scenario 名称）、冲突检测方法、与用户交互的提示语模板（R1、R5 + Round 5）

## 4. SKILL.md 质量检查

- [x] 4.1 校核 SKILL.md 总行数 ≤ 300 行，板块级行数分布合理（板块 2/5/6 精简，板块 1/3/4 详细）
- [x] 4.2 逐条对照 specs/spec-reading/spec.md 中的 7 条 Requirement，确认每个 Scenario 在 SKILL.md 中均有对应指引
- [x] 4.3 逐条对照 design.md 的 5 个设计决策（D1–D5）和 Open Questions 段落的 5 项 review 决策，确认全部落实

## 5. references/spec-format.md 编写

- [x] 5.1 编写完整的 Requirement + Scenario 示例（包含 `## Purpose`、`### Requirement:`、`#### Scenario:`、WHEN/THEN 格式、RFC 2119 关键词）
- [x] 5.2 编写 delta spec 四种段落的完整示例：ADDED Requirements、MODIFIED Requirements（含完整替代内容）、REMOVED Requirements（含 Reason + Migration）、RENAMED Requirements（FROM:/TO: 格式）
- [x] 5.3 校核 references/spec-format.md 行数 ~80 行，格式符合 OpenSpec 官方 concepts.md 规范

## 6. AGENTS.md 更新

- [x] 6.1 在 `AGENTS.md` 的「目录结构」段落中新增 `skills/` 目录的说明（含 `openspec-read-specs/` 子目录的结构和用途）
- [x] 6.2 校核更新后的 AGENTS.md 与现有格式保持一致（标题层级、表格风格）

## 7. 最终验证

- [x] 7.1 验证目录结构：`skills/openspec-read-specs/SKILL.md` 和 `skills/openspec-read-specs/references/spec-format.md` 均存在（R7）
- [x] 7.2 验证 SKILL.md YAML frontmatter 的可解析性（name 和 description 字段非空）
- [x] 7.3 全局回顾：确认所有产出物语言一致（简体中文，OpenSpec 术语和文件路径保持英文）
