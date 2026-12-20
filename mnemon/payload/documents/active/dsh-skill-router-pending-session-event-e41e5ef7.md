---
id: "e41e5ef7-b024-4b1b-8cb0-143bb682100b"
title: "dsh-skill-router 跟进结算修复：保留 pending 并用 session/event 补齐工具调用观察"
description: "记录 dsh-skill-router 跟进结算缺陷修复：pending 保留语义、session/event 观察补齐、测试证据与重启/内存边界。"
status: "active"
created_at: "2026-12-19T15:37:12.771Z"
updated_at: "2026-12-19T15:37:12.771Z"
content_hash: "fc468bf5c794d671dc1bd7949f7db22a4f79981d61ce28489a3d4585b41dca1e"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/HANDOFF.md"
  - "_router_test/follow.test.mjs"
session_ids:
  - "mnemon-review-v1-f24a124f-3de1-4a74-b5ba-8a22ca828038"
memory_body_ids:
  []
---

# dsh-skill-router 跟进结算修复：保留 pending 与 session/event 观察补齐

2026-12-19 的缺陷修复交接。跟进率、四分类桶、自动降权和评测基线见既有文档 `8e1a2245-3cd9-4f38-a6bb-382017da3ca1`；本文只记录其后的结算修复与验证边界。

## 缺陷与修正

- `settlePending` 原先先清空 `runtime.pending`，再用 pre-step 的 `incoming` 调 `collectOutcome`；未命中时待结算记录已丢失，且全为 unknown 不落盘。
- 宿主 `Agent.preStep` 的 `messages` 只送本轮新 claim 的入站消息，拿不到上一条用户消息之后的工具调用。修复增加 `session/event` 观察器，在 pending 窗口内从真实 `tool/call` 事件补齐数据。
- 修复后的顺序：先取 pre-step 历史；未命中且观察器可用、该 pending 带观察状态时用观察值补为 `found: true`；仍不可得则返回 `{outcome:false, settled:[]}`，不清 pending、不写 unknown。只有 `found: true` 才清 pending 并记录结算。

## 实现位置与数据形状

活动副本：`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/lib/index.js`；工作区 `plugin-sources/dsh-skill-router/lib/index.js` 同步后内容一致。

- `createRuntime` 的 `observeToolCall`：只观察当前 pending；从 `{type:"tool/call", data:{name, arguments}}` 取工具名，兼容字符串参数并尝试 JSON 解析。`skill` 的目标名非空时计入 `observed.called[target]` 与 `skillCalls`，其余工具计入 `otherTools`。按 session id 过滤，不串入其他会话。
- `noteInjection` 的 pending 增加 `sessionId` 与 `observed:{live, called, otherTools, skillCalls}`。`settlePending` 在 pre-step 历史未命中且 `sessionEventsLive && pending.observed.live` 时，用观察快照构造 `found:true` 的结果。
- `apply` 注册 `ctx.on("session/event", (session, event) => runtime.observeToolCall(session, event), { global: true })`，注册成功后才置 `runtime.sessionEventsLive = true`；观察回调异常被隔离，不影响路由。未接上观察器时保持 unknown 语义，避免把空观察误判为 inert。
- `HANDOFF.md` 已补结算数据来源；`_router_test/follow.test.mjs` 新增 T9–T12 覆盖真实事件形状补出 followed、跨会话隔离、`found=false` 保留 pending、观察器未接时不误判。

## 验证与边界

- checkpoint 报 `follow.test.mjs` 46 过 / 0 挂（原 40 项加新增 6 项），`wire.test.mjs` 12 过 / 0 挂，`estimate.test.mjs` 无失败，`node --check lib/index.js` 通过。
- 同步结果：24 个文件写入 24、hash 相同 24，插件活动目录与工作区源码一致。
- 宿主 `lib/*.js` 无热加载，需重启 DSH 才加载新代码；checkpoint 未给出重启后真实会话的端到端结算观测，已证实的是代码检查与测试。
- `pending` 仍仅存于内存；本次只保证进程内不提前清空，并补上窗口内事件观察。重启时未结算记录仍会丢失。
