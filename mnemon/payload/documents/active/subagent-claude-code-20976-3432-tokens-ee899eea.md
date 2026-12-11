---
id: "ee899eea-752c-4024-89d4-43ef8d153b2a"
title: "subagent-claude-code 每次调用的真实成本实测与工具集裁剪（20976→3432 tokens）验证矩阵"
description: "dsh-subagent-claude-code 单次调用的真实扣费实测（DeepSeek 余额差 ≈0.01 元/次，非 CLI 自报 0.105 USD）、无自动触发钩子的源码证据、--tools 裁剪后 token 与可用性实测、五条不改源码途径全部无效的记录、以及四个处置方案的取舍理由。"
status: "active"
created_at: "2026-12-10T14:45:51.490Z"
updated_at: "2026-12-10T14:45:51.490Z"
content_hash: "ebd77d49a427c12270f3b12fd76f02910d039c840bd504b0e7f91f6fe9f3ff00"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-0c5c96f9-6235-4631-8916-82766fea28c1"
memory_body_ids:
  []
---

# subagent-claude-code：真实成本实测与工具集裁剪

承接文档 `50917ddc-ab4a-4b3e-9561-f951adac91ff`（该文解决"没有 Anthropic 账号怎么落地"）。本文解决用户后续的疑虑：**"是不是每次任务都会自动调用、是不是很贵"**，以及能否把固定的 ~21K token 起步开销压下去。

环境：desktop profile，`@deepseek-ai/dsh-subagent-claude-code` 0.2.3-alpha.2，模型 `deepseek-chat` 经 `https://api.deepseek.com/anthropic`，`permissionMode: bypassPermissions`。

## 0. 结论

| 问题 | 结论 | 证据 |
|---|---|---|
| 会自动运行吗 | **不会**。只注册 provider，无任何自动触发钩子 | `grep agent/pre-step \| tools/pre-execute \| autoRun \| autoInvoke \| shouldRun` 全 0 命中；唯一注册点 `lib/index.js:551 ctx.subagents.registerProvider(...)` |
| 一次多少钱 | **≈0.01 元/次**（不是 0.105 USD） | DeepSeek 余额 97.48 → 97.43 CNY / 5 次全量工具集调用 |
| 重复调用会变便宜吗 | **不会**。兼容端点不返回缓存命中 | 连续 3 次同前缀，`cache_read_input_tokens` 恒为 0 |
| 能压到多少 | 只读档 3432 tokens（≈1/6）；工作档 4603 tokens | `--tools Read,Grep,Glob` / `+Edit,Bash` |
| 能靠配置压吗 | **不能**，必须改源码一行 | 5 条不改源码途径全部无效 |

## 1. 真实扣费必须用余额差测，不能信 CLI 自报

`total_cost_usd: 0.105`（每次 20975 input）是按 **Anthropic 单价**折算的，`modelUsage.deepseek-chat.costBasis` 明确写着 `unknown`。真实计价看余额：

```
GET /user/balance → {"total_balance":"97.48","currency":"CNY"}
5 次全量调用后    → 97.43 CNY
delta = 0.05 CNY / 5 = 0.01 CNY per call
```

换算：100 次 ≈ 1 元。所以"改第三方源码省下每次不到 1 分钱"在经济上不成立，这是后面方案取舍的核心依据。

另外验证了缓存：DeepSeek 的 Anthropic 兼容端点在 `usage` 里 `cache_creation_input_tokens` / `cache_read_input_tokens` 恒为 0，`service_tier: standard`。**同前缀重复调用按全价计费**，不要指望上下文缓存摊薄成本。

## 2. token 开销实测矩阵（同一 prompt，只改工具集）

| 工具集 | input_tokens | 相对默认 |
|---|---|---|
| 默认全量 | 20976 | 1× |
| Read | 2373 | 1/8.8 |
| Read,Grep,Glob | 3432 | 1/6.1 |
| Read,Grep,Glob,Edit | 3678 | 1/5.7 |
| Read,Grep,Glob,Bash | 4192 | 1/5.0 |
| Read,Grep,Glob,Edit,Bash（工作档） | 4603 | 1/4.6 |

**裁剪后仍能真干活**（这点必须验，否则省的是废 token）：

```
--tools Read,Grep,Glob + bypassPermissions
  → result: VER=0.2.3-alpha.2   input=4720   turns=2   is_error=false
```

对照：`--tools` 裁剪但不给 `bypassPermissions` 时，Read/Grep 会被权限闸门拦下，返回 "both the Read and Grep tools are blocked pending your permission" —— 即裁剪必须与 `permissionMode: bypassPermissions`（或 `dontAsk` 之外的放行配置）一起用才有效。

## 3. 五条"不改源码"途径，全部无效（已实测）

```
CLAUDE_CODE_TOOLS=Read,Grep,Glob            → 20976
CLAUDE_CODE_ALLOWED_TOOLS=Read,Grep,Glob    → 20976
ANTHROPIC_TOOLS=Read,Grep,Glob              → 20976
CLAUDE_CODE_EXTRA_ARGS / ADDITIONAL_ARGS / ANTHROPIC_EXTRA_ARGS → 20975
项目 settings.json 的 allowedTools / tools   → 20748 / 20744
--allowedTools（只放行，不减声明）           → 20975
```

`--allowedTools` 与 `--tools` 的区别是关键：前者只决定"能不能用"，**不减系统提示里的工具声明**；只有 `--tools` 真正裁掉声明，这才是 token 下降的唯一来源。

## 4. 为什么必须改源码

SDK 侧完全支持：

- `sdk.d.ts:46` → `tools?: string[]`，注释：*Array of allowed tool names. If omitted, inherits all tools from parent.*
- `sdk.mjs` 里映射逻辑：`if (K !== void 0) if (Array.isArray(K)) if (K.length === 0) Y.push("--tools","") else Y.push("--tools", K.join(","))` —— 即 `options.tools` 直接变成 `--tools`。

但插件不读它。`lib/index.js:297 claudeQueryOptions(spec, controller, capture, captureDiagnostic)` 只拼：`abortController / cwd / model / env / persistSession / disallowedTools / permissionMode / canUseTool / onElicitation / onUserDialog / supportedDialogKinds / spawnClaudeCodeProcess`，**没有 `tools`**。

配置层也无法绕过：`Config`（`lib/index.js:495`）字段固定为 `providerName / model / env / permissionMode / disposeGraceMs`，且 `spec` 的构造（L525–L547）只投影这五项；虽然 Config 不是 strict（实测加未知键不报错、原样保留），但未知键永远不会流到 query options。补丁点因此很明确：在 `claudeQueryOptions` 返回值里加一行 `tools: spec.tools`，并在 Config/spec 里透传。

## 5. 四个方案与取舍（用户当时要求"先给方案让我决定"）

| # | 动作 | 每次 token | 实际代价 | 副作用 |
|---|---|---|---|---|
| 1 | 保持现状 | 20976 | ≈1 分/次 | 无 |
| 2 | 打补丁加 `tools` 裁剪 | 3432–4603 | ≈0.2–0.5 分/次 | 改第三方源码，升级即失效；只读档下子智能体失去 Bash/Edit/Write |
| 3 | 分工：重活给 claude-code，轻活给 `subagent`(spawn) | 不变 | 按需 | 无，纯调度习惯 |
| 4 | 关掉 | — | 0 | 从 `cordis.patch.yml` 删掉 `tool-subagent-claude-code` 段 |

推荐 **1 + 3**。理由是可量化的：单次 1 分钱的节省与"升级后补丁失效、需重新定位 `claudeQueryOptions` 行号"的维护成本不成比例；而且裁剪到只读档会让它连写文件都做不了，等于废掉一半用途。真正的浪费是拿它做琐碎活，那属于调度问题。方案 2 只在"想要一个纯只读研究子智能体"且接受补丁丢失时成立。

## 6. 复核时容易踩的点

- `subagent` 工具的入参 schema 里 `provider` 是 `z.string().min(1).required()`（`tool-subagent`），但当前三处注册（`cordis.patch.yml` L284/L383/L445）**全部 `provider: spawn`**，所以"按次选 provider"要看 `modelSelection` / `modelDiscovery` 与 `agentOptions`，不能想当然认为调用方可以随手切到 claude-code。
- 该工具支持 `maxDepth`、`backgroundMode: continuable`、`modelSelection`、`allowedAgentPresets` 等，做成本治理时这些比工具集裁剪更值得先调（例如把轻任务显式路由给 spawn provider）。
- 插件 `import { query } from "@anthropic-ai/claude-agent-sdk"`，实际解析到 `profiles\desktop\node_modules\@deepseek-ai\dsh-subagent-claude-code\node_modules\@anthropic-ai\claude-agent-sdk\sdk.mjs`（嵌套 node_modules，不是顶层那份）；改补丁时要按这个真实路径定位，别改错副本。
