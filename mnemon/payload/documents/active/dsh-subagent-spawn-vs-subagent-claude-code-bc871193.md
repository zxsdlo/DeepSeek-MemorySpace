---
id: "bc871193-b943-4fb6-9917-125aed9959cb"
title: "DSH 委派路由：内置 subagent(spawn) vs subagent_claude_code 的开销、能力边界与配置位置"
description: "两个子智能体 provider 的选型结论：spawn 无固定 21K 系统提示开销、按实际 prompt 计费（余额实测测不出 <0.01 元）、claude-code 有 ~21K 固定开销；含 cordis.patch.yml 三处 provider: spawn 注册位（三个 agent preset）、工具入参可选 provider/model/reasoning_effort 的源码依据，以及能力边界“待确认”的明确标注。"
status: "active"
created_at: "2026-12-10T14:49:10.273Z"
updated_at: "2026-12-10T14:49:10.273Z"
content_hash: "88fcf03a0717f2089d5b6e17d0f9df76b948aee35a8068dac80a5537e697148c"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-0ebbcfe2-ad3a-4cc1-aca1-ff44822323a1"
memory_body_ids:
  []
---

# 委派路由：`subagent`(spawn) vs `subagent_claude_code`

背景与结论接续文档 `ee899eea-752c-4024-89d4-43ef8d153b2a`（成本/裁剪实测）与 `50917ddc-ab4a-4b3e-9561-f951adac91ff`（DeepSeek 兼容端点落地）。用户在这一轮追问“轻活给 subagent(spawn) 是什么”，本文给出两者的定点差异与可验证证据。

## 1. 一句话差异

| | `subagent`（provider: spawn） | `subagent_claude_code` |
|---|---|---|
| 运行形态 | DSH 进程内新 agent | 独立 `claude.exe` 子进程（`@anthropic-ai/claude-agent-sdk-win32-x64`） |
| 模型 | 当前会话 LLM 路由（deepseek） | claude.exe 按 `ANTHROPIC_*` env（DeepSeek 兼容端点） |
| 每次固定开销 | 无固定系统提示块 | ~20976 input tokens（全量工具集） |
| 实测每次成本 | 余额 97.19 → 97.19 CNY（低于 0.01 元精度，测不出，不等于零） | ≈0.01 元/次 |
| 能否继承当前会话上下文 | 能，`subagent_fork` 直接继承 | 不能，独立进程独立 session |

计费提醒：spawn 仍按实际 prompt+输出 token 在同一 key 扣费，省掉的只是那 ~21K 固定内容，不要表述成“免费”。

## 2. 配置证据（desktop profile）

路径：`C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml`

```
  L284 / L383 / L445   provider: spawn
                       toolName: subagent
                       maxDepth: 1
                       backgroundMode: continuable
```

这三处分别位于三个不同 agent preset 块（约 L239、L337、L398）。同一时间只有当前选中的 preset 生效，所以不会同时注册三个同名工具——这一点曾是误判来源，不要再表述为“三处注册=三个工具”。

工具入参侧可按次覆盖路由（`tool-subagent` 源码）：`delegationModelRequest(args)` 读取 `provider` / `model` / `reasoning_effort`，空字符串视为未给出；schema 里 `provider`、`model` 为必填字符串；`modelSelection`、`modelDiscovery`、`agentPreset`、`allowedAgentPresets`、`maxDepth` 也可配。

## 3. 能力边界（未验证，标为待确认）

- spawn 子智能体拿到的是当前 DSH agent preset 的工具集；claude-code 拿到的是 claude.exe 的工具集（Read/Grep/Glob/Edit/Bash/WebFetch/Skill/MCP…）。
- 两者工具名与能力边界没有逐一比对过。要做精确的“轻活/重活”划分，需逐个 preset 的 `toolFilter` 才能定界；未查前按“spawn 不具备 Claude Code 生态（其自带 Skill/MCP/子代理机制）”这一保守口径使用。

## 4. 调度习惯（成本上的唯一有效手段）

- 轻活（读文件、跑命令、看代码片段、格式转换）→ `subagent`：省掉 21K 固定块。
- 重活或需要 Claude Code 生态 → `subagent_claude_code`。
- `ee899eea` 文档里“方案 1 + 3”（保持现状 + 按需分工）在实操上就落成上面这两条。
