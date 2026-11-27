---
id: "d226943e-3957-4528-8832-a55ce721a367"
title: "dsh-skill-router 场景锁定 Q8–Q12 定案：锁定=圈定技能池，含 scene-lock 三步实现交接"
description: "技能路由插件「场景锁定」第二轮的定案与实现交接：多选≤3、按会话、可中途切换；锁定只圈定技能池，池内仍按当前对话打分挑，池外与别名不参与；含 host/client 三步改动、11 份硬上限分配、测试清单与三处未核实风险。承接 e65d580d（Q1–Q7）。"
status: "active"
created_at: "2026-11-21T11:42:17.173Z"
updated_at: "2026-11-21T11:42:17.173Z"
content_hash: "6c50fd099fae16660aedd12796271800f739cc1b586f9dcf14d144ac79d587bc"
source_paths:
  - "plugin-sources/dsh-skill-router"
  - "dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts"
  - "dsh/node_modules/@deepseek-ai/dsh-session/lib/index.js"
  - "conv.js"
session_ids:
  - "mnemon-review-v1-966e3980-ba2e-4045-b7ae-e33e95e44aed"
memory_body_ids:
  []
---

# dsh-skill-router 场景锁定：Q8–Q12 定案 + scene-lock 实现交接

承接 [`e65d580d`](documents/active/dsh-skill-router-pill-q1-q7-slot-agent-pre-step-e65d580d.md)（Q1–Q7 定案、`conversation.input.left` slot 元数据、`agent/pre-step` payload 结构）、[`f15f43f3`](documents/active/dsh-skill-router-scenes-json-f15f43f3.md)（scenes.json 设计契约）、[`3cd82fad`](documents/active/dsh-skill-router-archify-scenes-json-3cd82fad.md)（场景表现有字段与坑）。
本文只记**第二轮新定的事**，并标明它推翻了上一轮的哪条结论。状态：设计树已空，父会话给出三步方案，等用户点头后动手（尚未写代码）。

## 0. 一句话

用户要在输入区加一个「场景锁定」pill：**按会话**选 1–3 个场景，锁定只用来**圈定候选技能池**；池内仍然按当前这句话打分挑选，不是全注，也不是「锁了就不挑」。

## 1. Q8–Q12 用户答案

| # | 问题 | 用户答案 | 落地含义 |
|---|---|---|---|
| Q6（改） | 弹窗里列什么 | **只有场景名称** | 去掉「挂几个技能 / 命中几次」两列；面板照旧可以显示统计 |
| Q8 | 3 个场景锁定后怎么截到 11 份 | **不一定吃满**，按当前对话与宿主提出的要求来挑技能；举例：新增功能/做新插件时不该塞「修 bug / 捉包」这类技能 | 锁定 ≠ 全注；池内按当前话排序取过阈值者。**这条同时推翻了 Q11 的"锁了就不挑"** |
| Q9 | 3 个场景在 pill 上怎么显示 | 按助手方案（B：第一个 + 计数） | `自动` / `写代码` / `写代码 +2`；并新增**可拖动改尺寸的浮层**（用户给了截图那种） |
| Q10 | 怎么回到「自动」 | 按助手方案（C） | 弹窗首行固定「自动（不锁）」+ 再点已选场景即取消，全取消自动回自动 |
| Q11 | 锁定时别名打分还开吗 | 按助手方案（B） | 池外一律不看：别名命中的 `caveman`、`grilling` 之类不得挤进名额 |
| Q12 | 池内一个词都没命中怎么办 | 按助手方案（A） | 取每个锁定场景自身排序的前 3 个（如 `diagnosing-bugs`、`tdd`、`implement-spec`）；3 场景最多 9 份，仍在 11 以内 |

用户另外补充的两条硬约束：
- **可中途换场景**：不是一次性设定，下一轮的 `pre-step` 就按新锁生效。
- **可多选，不超过 3 个**；超过 3 个时按「挤掉最旧」处理（点选顺序即优先级）。

## 2. 修正后的锁定语义（与 e65d580d 的差异）

- 仍成立：锁定后**关闭漏判回收**（省一次模型调用，且猜出来的场景会与锁定冲突）；锁定后**别名打分不参与**（Q11-B）。
- 被推翻：Q11 当时的"锁了就不再挑、场景技能全注"。Q8 明确要**池内按当前对话挑**。
- 因此分层是：**池外硬边界 + 池内软排序**。池外不看，池内看，池内没信号时才用场景自身顺序兜底。

## 3. 锁定算法（`agent/pre-step` 内的分支）

```
locks = state.locks.get(sessionId)            // string[]，≤3，按点选顺序
if (locks 为空) → 现有路径完全不变（judgeScenes → matchGroups → 别名 → 漏判回收）
else:
  skip judgeScenes / matchGroups / 别名 / 漏判回收
  pool = locks.flatMap(场景 → scene.skills)   // 已有字段，scenes.js 里每场景 slice(0, SKILLS_PER_SCENE)=7
  scored = pool.map(skill → rank(skill, 当前 user message))
  命中 = scored 中过阈值者，按分数降序
  if (命中为空) 命中 = locks.flatMap(场景 → 该场景前 3 个技能)
  注入 = 按点选顺序吃名额，总数 ≤ MAX_SCENE_SKILLS（11）
```

已观察到的常量/约束（来自插件源码 grep）：`SKILLS_PER_SCENE` 每场景 7；`MAX_SCENE_SKILLS = 11` 是硬上限，所以 3×7=21 必须先截断；`matchScenes(query, data, limit = SCENE_LIMIT)` 是现有入口。

## 4. 三步实现计划（父会话已给出，待点头）

### 第一步 · host 侧
1. `state.js` 加 `locks: Map<sessionId, string[]>`（≤3 个场景名），`save()` 落盘到 `router-state.json` 的 `data.locks`。
2. `rpc.js` 加 `scene-lock` endpoint：`{sessionId, scenes: []}` → 写入并返回当前锁。
3. `index.js` 的 `agent/pre-step` 按第 3 节分支实现；总数仍受 `MAX_SCENE_SKILLS = 11` 约束。

### 第二步 · client 侧
1. `client.js` 加 `composerPill`：注册 `conversation.input.left`，`id: "skill-router-scene"`，`order: 25`（紧跟 `dsh-windows-mcp` 的 24），`inject: sessionId => ({ sessionId })`。
2. pill 文案三态：`自动` / `写代码` / `写代码 +2`；样式照 `dsh-windows-mcp` 的 pill（28px 高、13px/500、无边框无底色、仅 hover 浮起、只用 `--dsw-*` 主题 token），同 slot 内两个控件必须同款。
3. 浮层：贴 pill **上方**浮出（不遮输入框、不抢焦点），**8 个 resize 手柄四角可拖拽改尺寸**，尺寸存 `localStorage`；首行「自动（不锁）」，之后每场景一行、**只显示场景名**、可多选、超 3 个挤掉最旧。
4. 改动即调 `scene-lock`，下一轮 `pre-step` 生效。

### 第三步 · 收尾
1. 新增 `lock.test.mjs`：锁 3 场景→池内按对话挑；池外技能一个不进；无信号取前 3；超 11 按点选顺序截；无锁时行为与现状完全一致。
2. 全量回归 + 同步 `plugin-sources` + 重启验收。
3. 面板「概览」加一行「本会话锁定：写代码」（未锁显示「自动」）——pill 只有 20 来字宽，状态得在面板可查。

## 5. 已核实事实 / 未核实风险

已核实：
- `conversation.input.left` 是 `{kind:"list", scope:"session"}`（`conv.js`），`dsh-windows-mcp` 用它 `inject(sessionId)` 能拿到值 → 按会话拆实例成立。
- client 插件范式：`window.__ModuleLoader__.load({ id, factory })` + `inject = ["slots"]` + `ctx.slots.inject(name, fn)` 内 `ctx.slots.register({name,id,order,label,inject}, Component)`。
- `agent/pre-step` 是 waterfall：payload 含 `{messages, signal, turn, step, modelSelection, agent}`，默认决策 `{kind:"enter", messages}`，可返回 `{kind:"reject"}`；`agent.ts:141 public readonly session: Session`，`session.ts:425 readonly id: SessionId`。

未核实（动手时先验证，不要当已知）：
1. `agent.session.id` 与 pill `inject(sessionId)` 是否同一个值 —— 两处赋值来源没查到，第一步先打一行日志核对。
2. 可拖拽浮层会不会被输入区父级 `overflow:hidden` 裁掉 —— `conversation.input.dock` 能往上挂说明浮层可出界，但 `input.left` 在内层容器，先做最小浮层验证溢出。

## 6. 源码位置（复核用）

- 插件包：`plugin-sources/dsh-skill-router`（`lib/scenes.js`、`lib/index.js`、`README.md`；`state.js` / `rpc.js` 按上述计划命名）。
- 现有参考实现：`dsh-windows-mcp/lib/client.js`（pill + settings 双 slot 的完整范式）、`package.json` 里 `dsh.bundle.patch` / `dsh.client.platform=web`。
- 宿主：`dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts`、`dsh/node_modules/@deepseek-ai/dsh-session/lib/index.js`。
