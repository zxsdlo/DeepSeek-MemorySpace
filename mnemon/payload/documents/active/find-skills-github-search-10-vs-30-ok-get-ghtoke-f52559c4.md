---
id: "f52559c4-fb45-486f-babb-6b7b8479c4e2"
title: "find-skills 的 GitHub 搜索配额口径与令牌接入：search 10/分 vs 30/分、预检与 ok 判定、Get-GhToken 三级读取"
description: "2026-10-24 实测的 GitHub 限流口径（core/search/code_search 匿名与带令牌差别）、限流与真空结果的区分方法、令牌只存用户级 GITHUB_TOKEN 与注册表兜底读取、以及令牌已在聊天明文出现的处置建议。"
status: "active"
created_at: "2026-10-24T11:28:50.825Z"
updated_at: "2026-10-24T11:28:50.825Z"
content_hash: "9ae915f0ec11474ef408c500f89217a36c81fac54bd0acba07bf147ae31dccb9"
source_paths:
  []
session_ids:
  - "227aacfa-48d9-4906-89bf-3f144272075c"
memory_body_ids:
  []
---

# find-skills 的 GitHub 配额口径与令牌接入（实测记录）

工作区 `D:\DeepSeek Harness\软件自检`；被改产物在工作区外：`C:\Users\XYD\.dsh\skills\find-skills\SKILL.md`（17233 B / 264 行）。

承接 `a70dee7a-4b23-4da8-bfa5-28af3ee96f1e`（find-skills 的 Windows/DSH 移植：路径、编码、代理、skillhub PATH）。本文只记该轮之后的配额与令牌部分。

## 1. 搜索用 search 配额，不是 60/时

原文档写「匿名限流 60 次/时」，把 `core` 与 `search` 两个配额搞混。实测：

| 配额 | 匿名 | 带令牌 |
|---|---|---|
| `core` | 60/时 | 5000/时 |
| `search` | **10/分** | **30/分** |
| `code_search` | 不可用 | 10/分 |

证据：`GET /rate_limit` → `search limit=10 remaining=10 reset=19:26:48`、`core limit=60 remaining=60 reset=20:25:48`；搜索响应头 `X-RateLimit-Limit=10`、`X-RateLimit-Resource=search`；带令牌后同一请求头 `X-RateLimit-Limit=30`，一次搜索后 `remaining=29/30`。

## 2. 空结果 ≠ 被限流（判读口径）

`Search-GitHub` 先用 `/rate_limit` 预检（该端点不消耗配额），`remaining ≤ 0` 直接返回 `ok=false` + 恢复时刻，不发搜索请求；被拒时从 `catch` 读 `X-RateLimit-Remaining` / `X-RateLimit-Reset`。

| 返回 | 含义 | 该怎么说 |
|---|---|---|
| `ok=true` 且 `items=0` | 配额正常、确实没结果 | 「GitHub 上没搜到」 |
| `ok=true` 且 `remaining=0` | 最后一次搜索，结果仍可用 | 附恢复时间提醒 |
| `ok=false` reason 为限流 | 根本没查 | 「限流，停到 HH:mm:ss」，禁止说没找到 |

实测两连发：`ok=True remaining=9 items=5`、`ok=True remaining=8 items=0`（后者是真没找到）。

## 3. 令牌接入方式（不入文件）

- 只写用户级环境变量 `GITHUB_TOKEN`；`Machine` 级未写。技能目录 + 工作区按 `.md/.json/.js/.mjs/.ps1` 扫 `ghp_` 命中 **0 文件**。
- 新开进程里 `$env:GITHUB_TOKEN` 常为空（DSH 进程启动早于 `setx`），故 `Get-GhToken` 三级读取：`$env` → 注册表 `User` → `Machine`。兜底后长度 40、前缀 `ghp_`，配额立刻读到 `search.limit=30`。
- 认证验证：`GET /user` → `login = zxsdlo`；响应头 `X-OAuth-Scopes = []`。
- `SKILL.md` 新增 §9.1「令牌管理」：禁止把令牌写进 SKILL.md、README、脚本、日志；新增 `Search-GhCode`（`filename:SKILL.md <词>`，实测 `total_count=3488`，样例 `AIDotNet/MoYuCode / skills/tools/qrcode-generator/SKILL.md`）。

## 4. 安全处置（未完成，需用户执行）

令牌在对话中以明文出现过，应视为已泄露：GitHub → Settings → Developer settings → PAT → Revoke，重新生成后 `setx GITHUB_TOKEN "新令牌"` 替换即可，技能无需改动（每次从环境变量读）。

## 5. 未实测 / 边界

- `X-OAuth-Scopes = []` 推断「只能读公开资源」，未试 push 或读私有库。
- 403/422 的 `catch` 分支未实测；PS 5.1 下 `$_.Exception.Response.Headers['X-RateLimit-Remaining']` 能否取值不确定。
- 「`remaining=0` 时结果照用」按 GitHub 语义推断，未构造到该次。
- 泄漏扫描只覆盖 `~/.dsh/skills` 与工作区，未含会话历史与 `%TEMP%` 探针脚本。
