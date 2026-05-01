# Spec 格式参考

本文件提供 OpenSpec spec 文件的完整格式示例。在你的 SKILL.md 板块 3（Spec Format）中已描述了格式的基本规则，此处展示具体写法，供需要精确参照时查阅。

## Requirement 与 Scenario 完整示例

以下是一个标准 spec 文件的完整写法：

```markdown
## Purpose

This spec defines how the system authenticates users and manages access tokens.

### Requirement: User can authenticate

The system SHALL authenticate users via username and password.
Upon successful authentication, the system SHALL issue a JWT token with a 24-hour expiry.

#### Scenario: Successful login

- **WHEN** a user provides valid username and password
- **THEN** the system returns a JWT token and redirects to the dashboard

#### Scenario: Failed login

- **WHEN** a user provides invalid credentials
- **THEN** the system returns a 401 error and SHOULD log the attempt

### Requirement: Token refresh

The system SHALL allow users to refresh an expired token using a valid refresh token.
The system MUST reject tokens that have been revoked.

#### Scenario: Refresh with valid refresh token

- **WHEN** a user submits a valid refresh token
- **THEN** the system returns a new JWT token pair
```

**关键规则**：

- `### Requirement:` 标头以 `Requirement:` 开头（3 个 hashtag）
- `#### Scenario:` 标头必须使用 4 个 hashtag
- `SHALL` / `MUST` = 绝对约束，`SHOULD` = 推荐，`MAY` = 可选
- 每个 Requirement 至少有一个 Scenario

## Delta Spec 段落示例

Delta spec 文件位于 `openspec/changes/<name>/specs/<domain>/spec.md`，
描述对源 spec 的计划修改。以下展示四种标准段落类型。

### ADDED Requirements — 新增需求

```markdown
## ADDED Requirements

### Requirement: User can enable two-factor authentication

The system SHALL allow users to enable TOTP-based 2FA via an authenticator app.

#### Scenario: User enables 2FA

- **WHEN** a user scans the QR code and enters a valid TOTP code
- **THEN** the system enables 2FA for the account
```

### MODIFIED Requirements — 修改已有需求

必须包含**完整的替代内容**（原文全部替换），不能只写变更部分：

```markdown
## MODIFIED Requirements

### Requirement: User can authenticate

The system SHALL authenticate users via username and password OR OAuth 2.0.
Upon successful authentication, the system SHALL issue a JWT token with a 12-hour expiry.

#### Scenario: Successful login via password

- **WHEN** a user provides valid username and password
- **THEN** the system returns a JWT token and redirects to the dashboard

#### Scenario: Successful login via OAuth

- **WHEN** a user authenticates via supported OAuth provider
- **THEN** the system returns a JWT token and redirects to the dashboard
```

### REMOVED Requirements — 移除需求

必须附 **Reason**（移除原因）和 **Migration**（迁移方案）：

```markdown
## REMOVED Requirements

### Requirement: Legacy password reset via email

**Reason**: Replaced by in-app password reset flow with better security

**Migration**: Users should use the new reset endpoint at `/api/v2/auth/reset-password`
```

### RENAMED Requirements — 仅改名

使用 FROM:/TO: 格式：

```markdown
## RENAMED Requirements

- FROM: `### Requirement: User login`
- TO: `### Requirement: User can authenticate`
```
