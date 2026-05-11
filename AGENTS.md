# AGENTS.md

## 仓库本质

本仓库是一个 **OpenSpec 自定义 schema 项目**，不是应用代码仓库。

## 目录结构

- `schemas/spec-driven-w-review/` — 核心内容
  - `schema.yaml` — 工作流定义
  - `templates/` — 各 artifact 的模板文件
- `skills/` — Agent skill 文件（项目根，版本控制）
  - `openspec-read-specs/SKILL.md` — 指导 Agent 阅读和解析 OpenSpec specs 目录
  - `openspec-read-specs/references/spec-format.md` — spec 格式的完整示例参考（按需加载）
  - `personal-knowledge-capture/SKILL.md` — 将生活反思、灵感和规划讨论沉淀为飞书或本地 Markdown 知识文档
  - `personal-knowledge-capture/references/` — 存储后端、审读流程、文档骨架和内容类型指引
- `openspec-refs/` — **OpenSpec 官方文档本地缓存**（已 gitignore），创建/编辑 schema 时务必参考，尤其是 `customization.md`
- `.gitignore` — 注意 `openspec-refs` 始终不应提交

## Schema 结构要点

schema.yaml 中每个 artifact 的关键字段：

| 字段          | 作用                                               |
| ------------- | -------------------------------------------------- |
| `id`          | artifact 唯一标识，用于 commands 和 config rules   |
| `generates`   | 输出文件名，支持 glob（如 `specs/**/*.md`）        |
| `template`    | `templates/` 目录下的模板文件名                    |
| `instruction` | AI 创建该 artifact 时的指令                        |
| `requires`    | 依赖的 artifact id 列表（依赖是 enable 而非 gate） |

- 模板用 markdown + HTML comment 向 AI 提供指引
- `apply` 块定义实现阶段的入口：`requires`（前置 artifact）和 `tracks`（追踪进度的文件）
- 验证：`openspec schema validate spec-driven-w-review`

## 编辑 schema 时的参考

OpenSpec 官方文档在 `openspec-refs/` 目录，编辑 schema 或模板前先查阅：

- `customization.md` — 核心参考，字段定义、模板指南、完整示例
- `concepts.md` — schema 工作流概念（artifact 依赖图、delta spec 格式）
- `cli.md` — `openspec schema *` 系列命令参考
