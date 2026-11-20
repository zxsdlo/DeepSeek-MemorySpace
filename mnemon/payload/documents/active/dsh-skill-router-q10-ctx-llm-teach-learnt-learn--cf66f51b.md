---
id: "cf66f51b-8b83-459e-aebc-d5b87870759c"
title: "dsh-skill-router 自学习别名（Q10 定案 + 三步落地计划）：ctx.llm 实测可用、teach/learnt/learn/forget 四动作、双份代码目录联接合并"
description: "承接 bf0c10f3 的 Q1–Q9 决策与 65b5146b 的基础实现，记录 Q10“能否真调模型”的实测定案（ctx.llm.stream + text-delta、agentDefaultModel.currentSelection、pre-step 自带 modelSelection）、自学习功能的三步执行顺序（先探针后开发最后合并装机）、文件级改动表、四个新工具动作、8 条测试路径、以及 node_modules 与 plugin-sources 两份代码未合并这个必须先解决的前置问题。"
status: "active"
created_at: "2026-11-15T10:35:21.540Z"
updated_at: "2026-11-15T10:35:21.540Z"
content_hash: "ecf99421fe96b796059c45d782fb94a47d3261563cc9bbda8f3bb0366ad41d6b"
source_paths:
  - "plugin-sources/dsh-skill-router"
  - "node_modules/dsh-skill-router"
session_ids:
  - "mnemon-run-v1-00874691-8717-49f2-9076-79828830a6c7"
memory_body_ids:
  []
---

# dsh-skill-router 自学习别名：Q10 定案与三步落地计划

承接 [`bf0c10f3`](documents/active/dsh-skill-router-q1-q9-bf0c10f3.md)（Q1–Q9：静态推导 + 历史信号、候选池只到 hint、污点式淘汰、被否方案的理由）与 [`65b5146b`](documents/active/dsh-skill-router-8-31-16-65b5146b.md)（基础插件已装进 profile、打分注入链路与测试结论）。那两份留下三个未定项：离线整理调哪个模型、`agent/pre-step` 里能否拿到模型选择、学到的别名除日志外是否另存。本文记录这三项里前两项的定案，以及用户"按你推荐的来 → 选A → 按你推荐的来"之后收敛出的执行计划。

## 1. Q10 定案：模型通道确实可用（结论：(b) 可行）

从 DSH 契约快照（`ctx.llm` 服务 inspect 结果）逐条查实，以下为确定事实，不是推测：

| 能力 | 事实 |
|---|---|
| 调用入口 | `ctx.llm` 存在，`stream(options: GenerateOptions): AsyncIterable<StreamChunk>` |
| 正文取法 | `StreamChunk` 是联合类型，`{type:'text-delta', index, text}` 即正文片段，拼接即完整回答；同族还有 `reasoning-delta`、`tool-call-delta`、`block-start/end`、`usage`、`finish` |
| 入参必填 | `GenerateOptions` 必填 `provider` + `model`，另可选 `messages: RequestMessage[]`、`system`、`temperature`、`maxTokens`、`signal`、`sessionId`、`purpose` |
| 当前模型 | `agentDefaultModel.currentSelection()` 可取当前 provider/model；`agent/pre-step` 的 payload 自带 `modelSelection`，无需自己维护配置 |
| 消息类型 | `RequestMessage = Message \| RequestUserInput`；`RequestUserInput = {role:'user', content: UserMessage['content'], id?:never, source?:never}` |

方向选择上，(b)"插件内调 `ctx.llm` 生成中文别名"优于 (a)"纯离线规则式抽词"：离线方案质量差一档，而 (b) 的接口证据已经齐了。

**但契约存在 ≠ 这条 profile 真能通**：`stream` 要求 `options.provider` 落在已注册 adapter 的路由上，`listProviders()` 未调用过，注册条数未知。所以第一步不是写功能，是打一发探针。

## 2. 前置问题：现在有两份代码

- `node_modules/dsh-skill-router/` —— DSH 实际加载的那份
- `plugin-sources/dsh-skill-router/` —— 为让它出现在 plugin-manager 里而补的 `dependencies` 指向的那份（曾有 `cpSync` 复制 11 个文件过去，内容相同但已独立）

改一份另一份不动就是代码不一致。**这条确定，且必须在动功能前处理**：第三步用目录联接（`mklink /J`）把 `node_modules` 那份指到 `plugin-sources`，从此只有一份真源码。在合并之前不碰任何一边。

## 3. 三步顺序（每步有独立的失败判据）

**第一步：写一次性 `skill_router action="probe-llm"` 探针**，向模型发一句"用十个字介绍你自己"，把返回文本原样打出来。

- 成功（拿到非空文本）→ 进第二步
- 失败 → 贴报错原文给用户，方案退回 (a) 离线规则式抽词

这一步单列的理由：它同时验证两件不确定的事——adapter 是否真注册（通道通不通）、`UserMessage['content']` 的确切形状（字符串还是 `ContentBlock[]`，该声明没取到）。写实现时按两种形式都兼容来构造，仍可能踩空，探针一次问清。时间盒半小时。

**第二步：写自学习**（在探针通过后）
**第三步：测试 + 同步两份代码 + 装机**（目录联接合并，重启验证真实行为）

## 4. 文件级改动

| 文件 | 职责 |
|---|---|
| `lib/learn.js`（新） | 样本收集、候选池、污点计数、升级/降级判定 |
| `lib/distill.js`（新） | 调 `ctx.llm` 生成中文别名；静态推导与离线整理共用同一入口 |
| `lib/state.js`（改） | 扩 `candidates` / `smudges` / `lastAlias` 三个字段 |
| `lib/index.js`（改） | 接信号采集、污点检测、注册新工具动作 |
| `lib/config.js`（改） | 加 `autoLearn` / `learnEvery` / `maxLearnedPerSkill: 6` |
| `aliases.learned.json`（新数据） | 学到的词与手写表（`lib/aliases.js` 的 24 条中文别名）物理分开，互不污染 |

设计延续 Q1–Q9 的约束：候选词只作为 hint 呈现、不直接参与匹配权重；学到的词不影响 margin；每个技能封顶 6 条。

## 5. 四个新工具动作

`teach`（手动教一条）、`learnt`（查看已学到的）、`learn`（手动触发一次离线整理）、`forget`（删一条学到的）。

## 6. 测试矩阵（8 条路径）

1. 三信号采集
2. 候选只到 hint、不进匹配
3. 同一候选 3 次命中后升级
4. 污点降级/淘汰
5. 每技能封顶 6 条
6. `teach` 生效
7. 学到的词不影响 margin
8. `forget` 删除生效

## 7. 三个风险与已定处理

1. **`ctx.llm` 拿到但 stream 不通**（不确定）→ 第一步探针，失败即退 (a)。
2. **`UserMessage['content']` 形状未知**（不确定）→ 构造时双形式兼容，探针同时验证。
3. **两份代码不同步**（确定）→ 第三步 `mklink /J` 合并为单一真源，合并前不改动。

## 8. 仍未查的事实

- 「模型调了 `skill` 工具」这个信号挂哪个事件：需查 `Event.listEvents`，事件名未定。计划边写边查，因此 `lib/index.js` 的信号采集接线位置也尚未定死。
