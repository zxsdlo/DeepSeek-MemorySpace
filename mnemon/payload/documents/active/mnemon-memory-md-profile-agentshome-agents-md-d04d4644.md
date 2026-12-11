---
id: "d04d4644-f058-4857-8087-e93af6c1b5ed"
title: "让规则\"全局生效\"的两条通道：mnemon MEMORY.md(跨 profile) 与 agentsHome 下的 AGENTS.md（未实测）"
description: "\"让规则全局生效\"的两条通道对比：mnemon ~/.mnemon/runtime/MEMORY.md 跨 desktop/web profile 共享（已验证）；<agentsHome>/AGENTS.md 注入机制源码找到但加载未实测。含 agentsHome 解析函数、去重与增量注入规则、零改动 SHA256 基线。"
status: "active"
created_at: "2026-12-10T14:59:09.263Z"
updated_at: "2026-12-10T14:59:09.263Z"
content_hash: "0eb1fb05ce63d43c5c23eb2c9a5bdbb7c53e268eee2aed50f347b9fefb46aba5"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-aa21c436-f4eb-4f35-a9c2-d128dd22eaff"
memory_body_ids:
  []
---

# 规则"全局生效"的落点选择（DSH desktop/web，2026-12-10 实测）

背景：用户要求一条"子智能体分工"规则不要只写进当前会话记忆，要**全局通用**。本轮把两条可能的通道查清，并把已验证/未验证分开。分工规则本身见文档 `97e858cd-2f18-47e8-bdda-d9c5560ed2e1`。

## 1. 通道 A：mnemon 运行时记忆（已验证，跨 profile）

```
C:\Users\XYD\.mnemon\runtime\MEMORY.md   （本机 2553 B，LastWriteTime 随写入更新）
C:\Users\XYD\.mnemon\runtime\USER.md     （696 B）
```

- `C:\Users\XYD\.dsh\profiles` 下只有 `desktop` 和 `web` 两个 profile；mnemon 数据与 `~/.mnemon` 共享，**两个 profile 都读同一份 MEMORY.md/USER.md**。
- `~/.dsh\mnemon`、`~/.dsh\dsh-mnemon` 均不存在；`~/.mnemon` 顶层为 `data / documents / runtime / skills / sources / state`。
- 结论：写一张 entry 就能覆盖"所有会话 + 两个 profile"。这是当前唯一**已验证**的全局通道。
- 注意：**跨会话、跨 profile，但不跨机器**。

## 2. 通道 B：`<agentsHome>/AGENTS.md`（机制找到，加载未实测）

从 `app.asar` 内的指令装配逻辑得到的顺序：

```
<agentsHome>/AGENTS.md  →  再从项目根到会话工作目录的候选链（宽泛→具体）
```

- 实现：`resolveAgentsHome(configured, env) = resolveRoot(configured, env, AGENTS_HOME_ENV, defaultAgentsHome)`，来自包 `@deepseek-ai/dsh-home-paths`；即 agentsHome 可由配置或 `AGENTS_HOME_ENV` 覆盖，默认走 `defaultAgentsHome()`。
- 去重规则：同一候选组内 trim 后内容相同的文件只渲染一次（`CLAUDE.md` 复制 `AGENTS.md` 不会重复注入；共享根 `AGENTS.md` 与 harness-home 那份重复时折叠为后者）。
- 增量生效：某次 `read`/`write`/`edit` 到达更深目录后，下一次请求会带上新适用的指令文件；文件变更会替换其内容。
- 不存在性核查（布尔检查全 False）：`C:\Users\XYD\.dsh\AGENTS.md`、`C:\Users\XYD\AGENTS.md`、`profiles/desktop/AGENTS.md`、`profiles/desktop/.dsh/AGENTS.md`、`C:\Users\XYD\.dsh\agents\AGENTS.md`、`C:\Users\XYD\.dsh\profile\AGENTS.md`。`.dsh` 顶层只有 `prompt-inject.md`（25273 B）。
- **未验证的部分**：新建 `<DSH_HOME>/AGENTS.md`（本机即 `C:\Users\XYD\.dsh\AGENTS.md`）是否真的被加载进系统提示，未做实测，标为待确认；验证方法：写入唯一标记字符串后跑一次真实任务，看是否出现在系统提示里。

## 3. 选型口径

| 需求 | 通道 | 状态 |
|---|---|---|
| 所有会话、两个 profile 都要读到 | mnemon `~/.mnemon/runtime/MEMORY.md` | 已验证 |
| 想要"文件式、跟仓库 AGENTS.md 同机制"的全局注入 | `<agentsHome>/AGENTS.md` | 机制已找到，加载行为未实测 |
| 只影响本项目 | 仓库根 `AGENTS.md` | 已验证（本会话即由它注入） |

## 4. 本轮附带确认的"零改动"事实

方案 1 要求保持配置现状：`profiles/desktop/cordis.patch.yml` 37418 B、`LastWriteTime 2026/12/10 22:32:47`、`SHA256=AB30F28512531B0E400773A818F9778E5D5D321DA8CB9C4B7F1C2574FBE1E5C6`，备份 `cordis.patch.yml.bak-before-claude-code-env-20261210-223241` 在位。`claude-code` 子智能体段落在 L1168-1178（`model: deepseek-chat`、`permissionMode: bypassPermissions`、`ANTHROPIC_BASE_URL: https://api.deepseek.com/anthropic`），本轮未改。同目录另有 12 份历史 `.bak-*` 备份（最早 4619 B）。
