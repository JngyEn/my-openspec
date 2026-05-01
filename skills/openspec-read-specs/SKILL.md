---
name: openspec-read-specs
description: |
  Guide for reading and understanding OpenSpec specs. Use this skill whenever the user
  asks about project specs, system behavior documentation, wants to understand what the
  system currently does, or when you detect an openspec/specs/ directory that could
  inform the current task. Also proactively suggest using this skill when entering a
  project conversation where openspec/specs/ exists.
---

# OpenSpec 阅读指引

本 skill 指导你如何高效地阅读、解析和引用 OpenSpec 项目的 specs 目录。

---

## 1. Why Read Specs

OpenSpec 将系统的期望行为以规格（spec）的形式固化在 `openspec/specs/` 目录中。每个 spec 文件描述一个**域（domain）**的系统行为——它是该域当前行为的唯一事实源（source of truth）。

### 阅读 specs 的价值

- **理解项目现状**：在写任何代码或提案之前，先搞清楚系统现在是怎么设计的
- **避免与已有行为冲突**：新提案如果与已有 Requirement 矛盾，会被 specs 检测到
- **复用已有的设计决策**：specs 中的 Requirement 代表项目团队已经达成共识的约束，不需要重新推导
- **降低沟通成本**：specs 是结构化的、机器可解析的文档，比自然语言文档更精准

### 何时应当阅读 specs

- 进入一个新项目对话时
- 用户提出功能修改、Bug 修复或提案请求时
- 需要了解某个具体模块（如认证、支付）的当前行为时
- 用户问「这个项目有哪些功能模块？」时

### 进入新项目时的主动行为

当你首次进入一个项目对话，检测到 `openspec/specs/` 目录下有至少一个子目录且包含 `spec.md` 时，应主动向用户建议：

> 检测到该项目已通过 OpenSpec 记录了系统行为规格，需要我阅读 specs 来了解项目当前状态吗？

---

## 2. Locating Specs

### Spec 目录结构

所有 spec 文件遵循以下路径约定：

```
openspec/specs/
  <domain>/         # 一个域，kebab-case 命名
    spec.md          # 该域的系统行为定义
```

每个子目录是一个**域**（如 `auth`、`payments`、`ui`），子目录内的 `spec.md` 是该域的行为规格。

### 发现所有域（优先使用 CLI）

**推荐方式：使用 OpenSpec CLI**

```bash
openspec list --specs
```

输出所有域的 kebab-case 名称列表。

查看某个域的详细信息：

```bash
openspec show <domain> --type spec
openspec show <domain> --type spec --json   # 结构化输出，含 Requirement 和 Scenario 解析结果
```

校验 spec 格式的正确性：

```bash
openspec validate <spec-name> --type spec   # 检查 Requirement/Scenario 结构是否合规
```

**回退方式：文件系统遍历**

当 CLI 不可用或命令执行失败（非零退出码、JSON 解析错误、权限问题等）时，回退到文件系统遍历：

```bash
ls openspec/specs/
```

遍历每个子目录，将包含 `spec.md` 的子目录识别为一个域。

### 规则优先级

1. 先尝试 `openspec list --specs`
2. 如果 CLI 不存在或命令返回错误，自动回退到文件系统遍历
3. 回退路径不可用时，告知用户无法发现 specs

---

## 3. Spec Format

### 文件结构

每个 `spec.md` 由以下结构元素组成：

| 结构元素     | Markdown 标记             | 说明                     |
| ------------ | ------------------------- | ------------------------ |
| 域描述       | `## Purpose`              | 域的高层描述，可选但常见 |
| 需求         | `### Requirement: <name>` | 一条系统行为需求         |
| 场景         | `#### Scenario: <name>`   | 需求的具体使用场景       |
| 规范性关键词 | SHALL/MUST/SHOULD/MAY     | 定义了需求的约束强度     |

**注意**：`#### Scenario:` 必须使用 **4 个 hashtag**（不可用 3 个或 bullet 替代）。

### RFC 2119 关键词

| 关键词           | 含义                               |
| ---------------- | ---------------------------------- |
| `SHALL` / `MUST` | 绝对约束，必须满足                 |
| `SHOULD`         | 推荐行为，除非有充分理由否则应遵守 |
| `MAY`            | 可选行为                           |

在理解 Requirement 时，区分这三种强度等级有助于判断哪些约束是刚性的（不可变更），哪些是可协商的。

### Scenario 格式

每个 Scenario 使用 WHEN/THEN 格式：

```
- **WHEN** <触发条件>
- **THEN** <系统响应>
```

### 解析步骤

1. 读取 spec.md
2. 提取 `## Purpose` 段落（如果存在）——快速了解域的高层目标
3. 遍历 `### Requirement:` 标题——找到所有行为需求
4. 在每个 Requirement 下遍历 `#### Scenario:` 标题——理解需求的具体表现
5. 在 Requirement 和 Scenario 描述中识别 RFC 2119 关键词——判断约束强度

### 应对非标准格式

当 spec.md 不完全符合上述规范时（如 Requirement 下没有 Scenario、Scenario 使用非标准层级、缺少 RFC 2119 关键词等），采用 silent best-effort 策略：

- **尽力从现有结构中提取有用信息**——即使没有 Scenario，也能识别出 Requirement 名称和描述
- **不因格式问题中断阅读流程**——spec 的核心价值在于其内容，而非格式完美程度
- **仅在严重到无法判断意图时**——才提醒用户格式可能存在问题

### 完整格式示例

> **需要完整的 Requirement / Scenario / Delta Spec 示例？**
> 阅读 `references/spec-format.md`，其中包含标准的 Requirement+Scenario 示例以及 ADDED / MODIFIED / REMOVED / RENAMED 四种 delta spec 段落的完整展示。

---

<!-- 板块 4: Reading Strategy -->

## 4. Reading Strategy

采用**三步阅读策略**，按需逐步深入：

### 第一步：发现（Discover）

获取项目中所有域的列表，了解 specs 的全景：

```bash
openspec list --specs
# 或回退到
ls openspec/specs/
```

**输出示例**：`auth  payments  ui  notifications`

此时你已经知道项目有哪些功能模块被 specs 覆盖。

### 第二步：筛选（Filter）

根据用户当前任务，锁定相关的域。

**场景 A：用户提出了具体任务**

用户：「帮我加一个登录后跳转到 dashboard 的功能」

→ 锁定 `auth`（认证相关）、`ui`（页面跳转相关）

**场景 B：用户想了解项目全貌**

用户：「这个项目有哪些功能模块？」

→ 先列出所有域名称，然后按需遍历各域的 `## Purpose` 段，给出简洁的全貌描述

### 第三步：读取（Read）

读取锁定域的 `spec.md`，提取与任务直接相关的 Requirement 和 Scenario：

```bash
openspec show <domain> --type spec --json
# 或直接读取
cat openspec/specs/<domain>/spec.md
```

**读取时关注**：

- 该域有哪些核心行为约束（SHALL/MUST）？
- 当前任务是否与已有 Requirement 冲突？
- 是否存在可以复用的设计模式？

**完成后**：基于读取到的 spec 内容，在生成提案或执行任务时主动引用相关 Requirement。

---

<!-- 板块 5: Delta Specs -->

## 5. Delta Specs

### 两种 Spec 类型

| 类型                        | 路径                                             | 含义                                 |
| --------------------------- | ------------------------------------------------ | ------------------------------------ |
| **源 spec**（base spec）    | `openspec/specs/<domain>/spec.md`                | 系统**当前**行为的唯一事实源         |
| **增量 spec**（delta spec） | `openspec/changes/<name>/specs/<domain>/spec.md` | 某个变更提案中对 spec 的**计划修改** |

### 使用规则

- 回答「系统当前如何工作」时 → **仅引用 base spec**
- 了解待定变更的影响时 → 引用 delta spec
- 两个来源都涉及同一域时 → 以 base spec 为准描述当前状态，同时提醒用户存在待定变更

### Delta Spec 的四种段落

| 段落                       | 含义                                           |
| -------------------------- | ---------------------------------------------- |
| `## ADDED Requirements`    | 新增的行为需求                                 |
| `## MODIFIED Requirements` | 修改已有需求（包含完整的替代内容）             |
| `## REMOVED Requirements`  | 移除的需求（需附 **Reason** 和 **Migration**） |
| `## RENAMED Requirements`  | 仅改名（使用 FROM:/TO: 格式）                  |

### 多 Change 冲突检测

当 `openspec/changes/` 下存在多个活跃 change，且它们都包含同一域的 delta spec 时：

1. 仍以 base spec 为准回答当前系统行为
2. 在规划新变更时，提醒用户存在冲突可能：「注意：`auth` 域在 change A 和 change B 中都有待定变更，建议按序实施或协调」
3. 不要自主合并或解决冲突——交给用户决策

> 完整的 delta spec 示例（含每种段落的具体写法）见 `references/spec-format.md`。

---

<!-- 板块 6: Practical Guidelines -->

## 6. Practical Guidelines

### 何时读

| 情况                          | 行动                                                |
| ----------------------------- | --------------------------------------------------- |
| 首次进入项目对话              | 发现所有域 → 速览各域的 `## Purpose` → 主动建议用户 |
| 用户提出功能修改 / Bug 修复   | 锁定相关域 → 读取 spec → 提案前引用                 |
| 用户询问「XX 功能怎么实现的」 | 读取对应域 spec → 引用 Requirement 回答             |
| 用户要求了解项目全貌          | 发现域列表 → 遍历 Purpose 段 → 简洁描述             |
| 生成 tasks 前                 | 重读相关 spec，确保实现不偏离已有的行为约束         |

### 何时不读

- 用户明确说「不用看 specs，直接改」——尊重用户决定，但简要提醒可能存在的冲突
- 项目没有 `openspec/specs/` 目录——无需主动提及
- 任务不涉及系统行为变更（如纯格式化、拼写修正）

### 如何引用

**每次基于 spec 做决策或提案时，主动向用户引用相关 Requirement**。引用格式：

```
根据 `specs/auth/spec.md` 中的 Requirement: User Authentication，
系统当前 SHALL issue a JWT token on successful login。当前提案在此基础上新增...
```

引用要点：

- 包含文件路径——让用户知道信息来源
- 包含 Requirement 名称——精准定位
- 说明与当前任务的关系——为什么这个 Requirement 相关

### 与用户的交互模板

**检测到 specs 时的主动提示**（中文）：

> 检测到该项目已通过 OpenSpec 记录了系统行为规格，需要我阅读 specs 来了解项目当前状态吗？

**发现冲突时的提示**：

> 注意：当前提案与 `specs/auth/spec.md` 中的 Requirement: Token Expiry 存在冲突——现有 spec 要求 token 有效期为 24 小时，但你的提案改为 72 小时。是否要修改提案或更新 spec？

**多 change 冲突时的提醒**：

> 提示：`auth` 域在 change `add-oauth` 和 change `add-sso` 中都有待定的 delta spec。建议先确认实施顺序，或协调两者的变更范围。

### 语言约定

- Skill 指令语言：简体中文
- OpenSpec 术语保持英文：MUST/SHALL、SHOULD、MAY、WHEN/THEN
- 代码路径和命令保持英文：`openspec/specs/auth/spec.md`
- 与用户交流：使用用户对话时所用的语言（中文项目用中文）
