## Why

OpenSpec 项目的 specs 随迭代推进会持续增长，Agent 在接入项目时需要通过阅读已有 specs 来理解系统当前行为。但目前缺少一份结构化的指引，告诉 Agent 如何高效阅读、解析、引用 OpenSpec 的 specs 目录。本 change 创建一份专门的 skill 来解决这个问题——直接嵌入 Agent 上下文，指导其在 conversations 中如何与 specs 交互。

## What Changes

- 在项目根目录新增 `skills/openspec-read-specs/` 目录
- 创建 `skills/openspec-read-specs/SKILL.md`，包含 Agent 阅读 specs 的核心指引
- 创建 `skills/openspec-read-specs/references/spec-format.md`，作为 spec 格式的快速参考（progressive disclosure）
- 更新 `AGENTS.md`，补充 `skills/` 目录的说明

## Capabilities

### New Capabilities

- `spec-reading`: 一个 Agent skill，指导 Agent 高效阅读、解析和引用 OpenSpec 的 specs 目录。覆盖：目录定位、spec 格式识别（Requirement/Scenario/RFC 2119）、三步阅读策略（发现域 → 锁定相关域 → 读取）、delta spec 解读（ADDED/MODIFIED/REMOVED/RENAMED）、CLI 工具运用、以及避免与已有 specs 冲突的检测方法。

### Modified Capabilities

（无——当前 `openspec/specs/` 下尚无已有 specs）

## Impact

- **新增目录**：`skills/openspec-read-specs/`（版本控制）
- **新增文件**：`SKILL.md`（~300 行）、`references/spec-format.md`（~80 行）
- **修改文件**：`AGENTS.md`（补充 skills 目录说明）
- **依赖**：本 skill 参考 `openspec-refs/concepts.md` 中的 spec 格式定义
- **不涉及**：`schemas/spec-driven-w-review/` 不做任何修改
