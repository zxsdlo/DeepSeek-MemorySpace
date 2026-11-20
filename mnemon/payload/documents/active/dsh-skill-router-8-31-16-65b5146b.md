---
id: "65b5146b-237e-4e0d-8e76-d5b34504bae7"
title: "dsh-skill-router 落地实现：8 文件插件、打分与护栏参数、31+16 用例全绿、待重启验证真注入"
description: "dsh-skill-router 从设计共识到实际装箱的结果记录：agent/pre-step 打分注入链路、config/state/score/render/log 模块职责与关键数值（0.3/0.52/1.45/2.2/1.6/0.5^count 14 天半衰）、会话去重与每轮配额、skill_router 工具动作、autoPenalty 与轮次指纹两个修复、测试结论与三条未验证风险、重启后验收判据与别名表维护口子。承接 a931d76f 的设计共识。"
status: "active"
created_at: "2026-11-15T09:54:13.910Z"
updated_at: "2026-11-15T09:54:13.910Z"
content_hash: "3d3b07f8323dd1f38eeef0b64abd2533a6bf5c3f45f61dea4c7cd3a356b58f61"
source_paths:
  - "_router_test/test.mjs"
  - "_router_test/e2e.mjs"
session_ids:
  - "mnemon-run-v1-029b5285-5007-4e8b-9abd-1347b934b2f3"
memory_body_ids:
  []
---

# dsh-skill-router：实现已落地（装进 profile，待一次完整重启验收）

承接 [`a931d76f`](documents/active/dsh-skill-router-pre-step-skill-md-q1-q11-a931d76f.md)（Q1–Q11 设计共识，当时明确「先不要动、尚未落地代码」）与 [`4d600b1b`](documents/active/dsh-skill-name-4d600b1b.md)（无自动触发的机制实测）。本文只记**实现结果与验证状态**，取舍理由留在设计文档里。

## 落点

`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/`

| 文件 | 职责 |
| --- | --- |
| `lib/index.js`（~358 行，15.6 KB） | 挂 `agent/pre-step`，打分→裁决→注入，注册 `skill_router` 工具 |
| `lib/score.js` | `buildIndex / rank / isTooShort`，中文别名覆盖率与 description 覆盖率两路取最高 |
| `lib/aliases.js` | 24 个技能的别名表（手工维护，见「口子」） |
| `lib/config.js` | `normalizeConfig / loadConfig / persistConfig`，坏值一律回落默认 |
| `lib/state.js` | 去重、轮次配额、负反馈惩罚、统计、JSON 落盘 |
| `lib/render.js` | 全文注入 vs 一行提示两种渲染 |
| `lib/log.js` | `router-hits.jsonl` 命中日志 |
| `router.config.json` / `README.md` | 首次由 patch 播种，之后文件为准 |

测试件在工作区 `_router_test/`：`test.mjs`（31 条打分用例，24 条真实 description）、`e2e.mjs`（16 条注入路径用例，自建 mock ctx）。

## 打分与裁决的实际数值

- 分数 = max(别名覆盖率, description 覆盖率) × 负反馈系数；`aliasWeight 2.2`、`nameWeight 1.6`
- 进入判定 `threshold 0.3`，且第一名须领先次高 `margin 1.45` 倍，否则判歧义放弃
- `minHits 2`（防短句被单个常见词带偏）、`maxPerTurn 1`
- ≥ `hardThreshold 0.52` 注 SKILL.md 全文，过 0.3 不到 0.52 只注一行提示
- 实测：命中分全部 ≥0.9，未命中最高 0.252 ——阈值 0.3 正好卡在中间；0.52~0.9 区间近乎真空，实际行为等于「要么全文要么不注」

## 注入形态与护栏

- 只认 `source.kind === "user"` 的那一句话作为 query；从混杂的 catalog/时间戳中仍能还原用户原话（e2e 已覆盖）
- 注入消息 `source.kind = "skill-invocation"`，与内置 `/技能名` 同形，UI 显示成技能卡片，不冒充用户发言；role 仍是 `user`
- 去重键 = `agentId | skillName | contentHash`：同会话同技能同正文只注一次；正文一变 hash 变，立刻可重新注入新版
- `turnKey` 优先取用户消息 id，`payload.turn` 缺失时才回退 —— 这是修掉的 bug ①，否则 undefined 会让同会话只注入一次就永久锁死
- 已打过 `/手势` 的技能不重复注入；`mode:"shadow"` 只写日志不注入
- 每轮最多 1 次，`state` 落盘 `router-state.json`（penalties / stats）

## 负反馈

- 手动：`skill_router(action="bad", skill=...)` 罚 0.5 倍；`count` 上限 12，14 天半衰后自动回血，三次以上近似本机停用，`reset` 可清
- 自动（本次新增，bug 修复 ②）：内置 `CORRECTION` 窄词表（「别用这个 / 谁让你 / 别自作主张」等），命中时对上**一轮确实注入过**的技能降 0.85（温和版，不是 0.5）；靠 `runtime.lastInjected` 判来源，无注入时不误罚 —— e2e 两条用例分别验了「罚一次降权」与「不误罚」

## 工具面

`skill_router`：`status / why / on / off / bad / reset / reload`。真机已跑过 `status`、`why`×3、`bad`、`reset`；`ctx.skills.snapshot()` 返回「可见技能 24 条」，`ctx.workingDirectory.ensure()` 正常。

## 测试结论

- `test.mjs` 0 失败 / 31
- `e2e.mjs` 0 失败 / 16：注入正文格式、同 turn 二次不注入、同内容跨 turn 去重、不命中不改 `messages`、太短跳过、上游 reject 原样透传、换技能仍能注入、`/手势` 不重复、混入上下文仍认出原话、带 base directory 提示、自动负反馈、写命中日志
- 语法全绿（7 个模块 `node --check`），配置文件与 state 初次均干净（`stats` 全 0，`penalties` 空）

## 三条未验证风险（按风险排序）

1. **真机上「真注入」这一环没跑过。** e2e 用 mock ctx，`why` 只在真 registry 上验了打分；真 turn → handler → `session.append` 收下注入消息这条链缺实测。**重启后发一句「帮我做个PPT，讲一下这季度的销售情况」是判据**：看 `C:/Users/XYD/.dsh/skills-manager/router-hits.jsonl` 是否出现 `"decision":"inject","skill":"ppt-master"`，以及 UI 是否多一张卡片；反向验「今天天气不错」应无任何动作。
2. **`ctx.on("agent/pre-step", handler, {global:true, prepend:true})` 的两个 option 名未逐字核过。** 照 `dsh-purge` 的用法写的，cordis 源码未对照。即使被忽略也仍按普通 `on` 注册；内置两个 pre-step handler 都是 append，且本 handler `await next()` 后才拿最终 decision，顺序变化不影响结果 —— 风险低但未核实。
3. **注入正文永久留在会话历史。** 依据 `dsh-agent-loop/lib/index.js:878` 的 `session.append("user/message", message, {surfaceOp:"append"})`：`decision.messages` 每条都落盘，hard 档一次几千到几万 token，后续每轮都付。这是设计代价，由 `hardThreshold 0.52` 兜底。

另外：**当前进程里跑的是中途热加载的旧代码**，最后两处修复没进去，必须完整退出 DSH 再启动才算装上。

## 还留着的口子

- 别名表手工维护，新装技能不补别名就只剩 description 一路，中文问法容易漏
- 「整理一下」这类泛词仍可能撞 `file-organizer`：真撞了用 `skill_router(action="bad", skill="file-organizer")` 降权，或直接从别名里删
- 建议先 `mode:"shadow"` 跑一周看日志再切 `live`；`off` 一句话即可回退
