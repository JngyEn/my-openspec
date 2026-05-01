## ADDED Requirements

### Requirement: 检测 specs 目录并触发建议

当进入一个包含 `openspec/specs/` 目录的项目对话时，Agent SHALL 检测到该目录的存在，并主动建议用户使用该 skill 来了解项目现状。

#### Scenario: 项目存在 specs 目录

- **WHEN** Agent 首次进入一个项目的对话，且项目中存在 `openspec/specs/` 目录（含至少一个子目录及其中的 spec.md）
- **THEN** Agent 提示用户：「检测到该项目已通过 OpenSpec 记录了系统行为规格，需要我阅读 specs 来了解项目当前状态吗？」

#### Scenario: 项目无 specs 目录

- **WHEN** Agent 进入一个项目的对话，但 `openspec/specs/` 目录不存在或为空
- **THEN** Agent 不触发 specs 阅读建议

### Requirement: 发现所有 spec 域

Agent SHALL 在需要了解项目全貌时，通过 CLI 工具或文件系统发现 `openspec/specs/` 下所有存在的域（domain）。

#### Scenario: 通过 CLI 发现域列表

- **WHEN** Agent 执行 `openspec list --specs`
- **THEN** Agent 获取到所有域的列表（如 `auth`, `payments`, `ui` 等 kebab-case 目录名）

#### Scenario: 通过文件系统遍历发现域

- **WHEN** `openspec` CLI 不可用或 `openspec list --specs` 无输出
- **THEN** Agent 遍历 `openspec/specs/` 目录，识别每个包含 `spec.md` 的子目录作为一个域

### Requirement: 解析 spec 文件结构

Agent SHALL 能够解析单个 spec.md 文件，识别以下结构元素：

- `## Purpose` 段落——域的高层描述
- `### Requirement: <name>` 标题——一条系统行为需求
- `#### Scenario: <name>` 标题——需求的具体场景
- RFC 2119 关键词——SHALL/MUST（绝对约束）、SHOULD（推荐）、MAY（可选）

#### Scenario: 读取完整的 spec 文件

- **WHEN** Agent 读取 `openspec/specs/auth/spec.md`
- **THEN** Agent 能够列出该文件中的所有 Requirement（名称和层级），并区分每条 Requirement 对应的 Scenarios

#### Scenario: 区分规范性关键词

- **WHEN** Agent 解析包含 "The system SHALL issue a JWT token" 和 "The system SHOULD log the attempt" 的 spec
- **THEN** Agent 将前者识别为绝对约束（SHALL），后者识别为推荐行为（SHOULD），并据此判断需求的强度

### Requirement: 执行三步阅读策略

Agent SHALL 按三步策略读取 specs：

1. 发现阶段：获取所有域列表，了解项目 spec 的全景
2. 筛选阶段：根据用户当前任务，锁定相关的域
3. 读取阶段：读取锁定域的 spec.md，提取与任务直接相关的 Requirement 和 Scenario

#### Scenario: 用户提出与特定域相关的任务

- **WHEN** 用户说「帮我加一个登录后跳转到 dashboard 的功能」
- **THEN** Agent 先发现所有域列表，发现 `auth`、`ui` 等域，锁定 `auth` 域，读取 `openspec/specs/auth/spec.md` 中的用户认证相关 Requirement，在理解现有行为后再提案

#### Scenario: 用户请求了解项目全貌

- **WHEN** 用户说「这个项目有哪些功能模块？」
- **THEN** Agent 先发现所有域列表，然后按需遍历各域的 `## Purpose` 段，给出简洁的全貌描述

### Requirement: 区分源 spec 与 delta spec

Agent SHALL 根据文件路径区分两类 spec：

- `openspec/specs/<domain>/spec.md`——系统当前行为的事实源（base spec）
- `openspec/changes/<name>/specs/<domain>/spec.md`——变更提案中的变更描述（delta spec）

Agent SHALL 仅在回答「系统当前如何工作」时引用 base spec；在需要了解待定变更时引用 delta spec。

#### Scenario: 用户询问当前系统行为

- **WHEN** 用户问「现在登录功能是怎么实现的？」
- **THEN** Agent 仅从 `openspec/specs/auth/spec.md` 中读取并引用 base spec 内容，不引用 change 中的 delta spec

#### Scenario: 多个 change 同时修改同一域

- **WHEN** `openspec/changes/` 下有两个活跃 change 都包含 `specs/auth/spec.md` 的 delta
- **THEN** Agent 识别出该域有多个待定变更，在引用当前行为时仍以 base spec 为准，在规划新变更时提醒用户注意存在冲突可能

### Requirement: 使用 CLI 工具辅助 spec 操作

在 `openspec` CLI 可用时，Agent SHALL 优先使用 CLI 命令进行 spec 相关的查询和校验，而非手动遍历文件系统。

#### Scenario: 获取 spec 详情

- **WHEN** Agent 需要查看 `auth` 域的 spec 详情
- **THEN** Agent 可执行 `openspec show auth --type spec` 获取结构化信息（支持 `--json` 输出用于程序解析）

#### Scenario: 校验 spec 格式

- **WHEN** Agent 完成 spec 修改后需要验证格式正确性
- **THEN** Agent 执行 `openspec validate <spec-name> --type spec` 检查 Requirement/Scenario 结构是否合规

### Requirement: skill 文件结构

`openspec-read-specs` skill SHALL 由以下文件组成：

- `skills/openspec-read-specs/SKILL.md`——skill 主体指令，包含 YAML frontmatter（name、description）和 Markdown 指令体
- `skills/openspec-read-specs/references/spec-format.md`——按需加载的 spec 格式详细参考，包含完整的 Requirement/Scenario 示例和 delta spec（ADDED/MODIFIED/REMOVED/RENAMED）示例

#### Scenario: skill 文件完整存在

- **WHEN** 用户或 Agent 检查 `skills/openspec-read-specs/` 目录
- **THEN** 该目录下存在 `SKILL.md` 和 `references/spec-format.md`，且 `SKILL.md` 的 YAML frontmatter 中包含 name 和 description 字段
