---
id: "97e858cd-2f18-47e8-bdda-d9c5560ed2e1"
title: "DSH subagent(spawn) 工具继承机制核查：toolFilter 已废弃、preset 继承、实测工具清单与 maxDepth 漏洞"
description: "修正并补齐 bc871193 中“能力边界待确认”一节：toolFilter/persona 已从 tool-subagent 移除（配置即启动报错），spawn 子智能体继承父会话当前 selectedDefault preset（claude-code），含子智能体自报的实测工具清单、subagent_claude_code 可继续下派的 maxDepth 缺口、以及 profile patch 中三份死 preset-super-code 冗余。"
status: "active"
created_at: "2026-12-10T14:55:13.453Z"
updated_at: "2026-12-10T14:55:13.453Z"
content_hash: "fbb7f46915d0ee1558d34f66a143cd7649ea4ec15f9a6f44b1d7a7088e9d34e6"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-b9ec11f8-b294-4e3a-87b1-f84d28d2731f"
memory_body_ids:
  []
---

# spawn 子智能体的工具来源：机制核查与实测清单

本文修正 `bc871193-b943-4fb6-9917-125aed9959cb` 第 3 节「能力边界（未验证，标为待确认）」。那一节写的“要做精确的轻活/重活划分，需逐个 preset 的 `toolFilter` 才能定界”是**错的**：`toolFilter` 这个字段已经不存在，配置了会让插件直接启动失败。成本侧结论仍以 `ee899eea-752c-4024-89d4-43ef8d153b2a` 为准。

环境：desktop profile，配置文件 `C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml`（工作区外的绝对路径），核查日 2026-12-10。

## 1. toolFilter 已废弃（决定性证据）

`@deepseek-ai/dsh-tool-subagent` 的 `lib/index.js:305`：

```js
for (const field of ["persona", "toolFilter"]) if (Object.hasOwn(config, field))
  throw new Error(`tool-subagent: ${field} is no longer supported; configure persona and tool
  plugins in an Agent Preset and select it with agentPreset (spawn only)`);
```

即：`toolFilter` / `persona` 一旦出现在 `tool-subagent` 的 config 里，插件**加载即抛错**，不是“用来限定工具”的开关。工具集归属完全交给 Agent Preset。profile patch 全文对 `toolFilter` 零命中，与此一致。

## 2. 谁决定子智能体的工具集

- 默认：**继承父会话当前的 preset**。`lib/index.js:221` 的模型侧说明原文：`Agent preset for this child. Omit to inherit the parent agent's current preset.`
- 覆盖：`subagent` 入参可选 `agent_preset`（`lib/index.js:348`，`enum: [...presets.choices]`，仅当 `allowedAgentPresets`/`agentPreset` 配置出 choices 时才暴露该字段）。
- 当前生效 preset 由 `agent-preset-registry` 的 `selectedDefault` 决定。profile patch L196-197 为 `default: standard` / `selectedDefault: claude-code`，所以**当前不是 super-code**，spawn 子智能体拿到的是 claude-code preset 的工具集。
- 校验约束：`presets.assertProvider`（L228 附近）要求 provider 具备 `agentPreset` 能力且 `inheritsParentContext === false`；fork provider 不能选独立 preset。

## 3. 子智能体自报的实测工具清单（claude-code preset 下）

```
有：pwsh  read  edit  write  grep  glob  skill  web_search
    plugin_manager  ask_user_question  subagent  subagent_fork
    subagent_claude_code  wait_agent  list_subagent_models
无：bash（Windows 上未注册；windowsBash: true 只影响主会话路径）
    office_render（需先加载 office 技能才挂上 —— claude preset 的
      dsh-claude-preset\cordis.patch.yml:349 声明了 tool-office，属条件性可用，不是缺失）
    super_code_task（super-code preset 独有，当前未生效）
```

旁证：子会话跑 `Write-Output TOOL_PWSH_OK` 有回显、读 `package.json` 前 3 行成功、`grep` 搜 AGENTS.md 返回 No matches、`glob *.md` 返回 29 条。

## 4. maxDepth: 1 只封了一条路

`tool-subagent` 三处 config 均为 `provider: spawn / toolName: subagent / backgroundMode: continuable / maxDepth: 1`。但子会话里**存在 `subagent_claude_code`**，它受 `maxDepth: provider-managed` 管辖，不在这条限制内 —— 即 spawn 子智能体仍可再下派一个 claude-code 孙会话。这是当前配置里唯一真正的递归/成本缺口。

## 5. 配置冗余（已确认但未改动）

`preset-super-code` 在 profile patch 中定义三次（L237 / L335 / L398），后写覆盖前写，仅一份有效或全部无效；三处 `tool-subagent`（L280 / L380 / L442）都落在这些 preset 块内，真正的 `tool-subagent` 注册来自 `dsh-claude-preset\cordis.patch.yml:317`（`provider: spawn` + `modelSelection: true` + `modelDiscovery: true`）。因此**不要**把“三处 provider: spawn”表述成“注册了三个工具”。全文唯一的 `agentPreset: ptc` 在 L471，属于 `cua-windows`，与 subagent 无关。

## 6. 选型结论（取代旧文档的“保守口径”）

| 任务 | 用谁 | 依据 |
|---|---|---|
| 读文件、grep/glob、跑 pwsh、改一处 | `subagent`（spawn） | 无 21K 固定块，按实际 token 计费 |
| 单次取值/检查一个字段 | 主会话直接做 | 派子会话本身也有系统提示成本 |
| 需 Claude Code 的 Skill/MCP/子代理机制 | `subagent_claude_code` | 仅它有 |
| 需继承本会话对话历史 | `subagent_fork` | spawn 不继承 |

成本口径修正：spawn 不是“免费”，其系统提示来自 `dsh-claude-preset` 的 `prompt-text.js`(24062 B) + `tool-descriptions.js`(23756 B)，粗估一万多 token；相比 claude-code 是全量 ~21K 降到一万多，**不是降到零**。该数字为估算，未实测（余额 97.19→97.19 仅说明低于 0.01 元精度，测不出）。
