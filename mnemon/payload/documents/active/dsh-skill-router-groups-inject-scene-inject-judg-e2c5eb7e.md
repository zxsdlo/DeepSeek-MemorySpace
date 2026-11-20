---
id: "e2c5eb7e-7915-4d47-966a-92574d5f4d8d"
title: "dsh-skill-router 场景表落地：groups 退役、inject-scene 前置判定、漏判回收 inject-judged、23+39+31 全绿待重启验收"
description: "记录场景化技能加载从设计契约变成真实代码的执行结果：lib/scenes.js 新增与 index.js/config.js/README 改造、scenes.json 10 场景实测 10/10 零误判、场景整串命中取代单技能打分与 maxPerTurn、漏判回收三条件+封顶 6+当场注入+候选攒 3 晋升、mtime 热重载、测试 23/0 与 39/0 与 31/0、两份代码 14 文件 hash 全等、重启后三条验收命令。承接 f15f43f3 的设计契约与 64dcabb2 的自学习层。"
status: "active"
created_at: "2026-11-15T12:46:51.076Z"
updated_at: "2026-11-15T12:46:51.076Z"
content_hash: "62deeb264a173838d89e9522e9802d5b403ab894bf9861da981537b4914e485c"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/scenes.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/lib/config.js"
  - "plugin-sources/dsh-skill-router/README.md"
  - "_router_test/scenes.test.mjs"
  - "_router_test/e2e2.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-run-v1-6f388217-14d8-4000-b521-0b0992945f26"
memory_body_ids:
  []
---

# dsh-skill-router 场景表：从设计契约到真实代码

承接 [`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（/grilling 设计树 Q1–Q15 已定决策、Q16–Q19 待答、当时复核结论是「场景代码尚未存在」）与 [`64dcabb2`](64dcabb2-dda3-45d8-b112-1f58fd981cb1)（自学习别名层落地：四表、hint 档、硬链接同步坑）。

**本文是落地状态**：检查点事件 3168–3524 期间代码已写盘并全绿，`f15f43f3` 里「场景代码尚未存在」的结论已过期，但该文档仍是决策依据来源，不要改它。

## 0. 一句话状态

`groups` 走到尽头，被 **场景表** 取代：场景命中走前置快路（整串出现，比打分准），未命中再回落到原打分器；漏判由一次模型判定当场回收并记候选。三套测试 23/0、39/0、31 全过，两份代码目录 14 文件 hash 全等。**唯一未完成项：重启 DSH 后的真机验收。**

## 1. 为什么废 `groups`

`groups` 只能靠用户手动在 config 里堆 `"写代码": ["diagnosing-bugs","tdd","implement-spec"]`，三个结构性缺陷：

1. **词不长**：组名等于唯一触发器，用户换个说法（「全新的插件」而不是「写插件」）就漏。
2. **和手调阈值混在一个文件**：`router.config.json` 是人手调的阈值，场景词表却是会自己长的数据，混在一起导致「改配置」和「改词」互相污染。
3. **漏判无回收**：组没命中就彻底没有第二次机会，不像打分器还有 hint 档。

所以场景表独立成文件、独立生命周期、加持模型兜底。

## 2. 文件与数据结构

场景表：`C:/Users/XYD/.dsh/skills-manager/scenes.json`（与 `router.config.json` 分离）

```json
{
  "version": 1,
  "scenes": [
    {
      "name": "写代码",
      "phrases": ["写代码"],
      "skills": ["diagnosing-bugs", "tdd", "implement-spec"],
      "candidates": [],
      "hits": 0,
      "lastAt": null
    }
  ]
}
```

- `phrases`：正式触发词，flatten 后**整串出现**即命中。
- `candidates`：模型判出来的同义说法，攒够 3 条晋升进 `phrases`（`verifies` 到 3 进 official）。
- `hits` / `lastAt`：命中统计，`scenes` action 直接出表。

新建时落的是 **10 个场景 / 3692 B**：写插件、做视频、做PPT、写代码、改文档、弄表格、查资料、审代码、拆需求、做图。

`router.config.json` 删掉 `groups`，新增四个键：

| 键 | 作用 |
|---|---|
| `sceneLimit` | 每轮场景判定最多看几个场景 |
| `sceneFile` | 场景表路径，空 = 默认 `~/.dsh/skills-manager/scenes.json` |
| `fallbackJudge` | 漏判时是否调模型兜底 |
| `judgeMax` | 兜底判定上限（默认 6） |

## 3. 一轮请求的判定链（改动后）

```
用户这句话（只认 source.kind === "user"）
  ↓ 不足 4 字符 / 委托消息 → 直接放行
① 前置场景判定：phrases flatten 后整串出现在句子里
  ↓ 命中 → 注入组内全部技能全文，decision="inject-scene"，skill="a+b+c"
  ↓        不受 maxPerTurn 限制（组算一次），命中计数 +1
② 未命中 → 原打分器（别名覆盖率 vs description 覆盖率 × 负反馈乘子）
  ↓ ≥ hardThreshold → inject 全文；介于两档 → hint 一行
③ 仍未注入 且 fallbackJudge 开 → 调一次模型判「这话该用哪个场景」
  ↓ 判出 → 当场注入，decision="inject-judged"，同时把这句记进该场景 candidates
```

`why` 现在显示命中场景与命中的那个词（`via「全新的插件」`），`status` 加一行场景统计。

**隐藏技能可用**：`skills` 里允许放 `disable-model-invocation: true` 的技能（如 `implement-spec`）。它们不进 catalog、模型看不见，但 registry 里存在，场景照样能拿到全文。这是「平时不占 token、要的时候必须到」的正解。

## 4. 漏判回收（fallback judge）的三条件

不是每次漏判都调模型——那样每轮多付一次调用。三条件同时成立才调，且**封顶 6 次/会话**（`judgeMax`）：

1. 本轮没注入任何技能；
2. 有个技能本轮分数接近门槛（有候选可判，不是彻底没人相近）；
3. 本会话兜底次数未到 `judgeMax`。

回收后同一说法**只 bump 不新增条目**（避免同一句话反复撑大 `candidates`），攒够 3 条不同说法才晋升正式词表——第 4 次相同说法就直接走①，不再调模型。封顶 6 次的理由：兜底是补漏，不是主路；主路该是被词表覆盖。

## 5. 护栏与原路径一致

- 已用 `/技能名` 手势打过的技能不重复注入 → `decision:"skip"`, `reason:"already-gestured"`（日志里不再记成 inject）。
- 同会话同技能同正文 hash 只注入一次。**这条会挡住「第二次仍然注入」的预期**——见第 7 节的测试教训。
- 委托子 agent 的消息不注入、不进日志、不采样本。

## 6. 热重载与必须重启的边界

- **场景表改完不用重启**：`scenes.json` 按 mtime 自动重载，存盘即生效。这是它和插件本体最大的操作差异。
- **插件本体（`lib/*.js`）改动必须完全退出再启动 DSH**：host 插件没有 watcher。
- `cordis.patch.yml` 里 `config:` 下的 `enabled`/`mode` 只在**第一次**生成 `router.config.json` 时生效，之后以文件为准——改 patch 不生效不是 bug。

## 7. 测试与踩坑

最终：`scenes.test.mjs` 23 过 / 0 挂，`e2e2.mjs` 39 过 / 0 挂，`test.mjs` 0 失败 / 31。同步后两份代码目录 **14 文件 hash 全等**，README 13493 B。

实测映射（10 场景 × 14 句真话，正样本 10/10、负样本 0 误判）：

```
写插件[全新的插件] ← 写一个全新的插件     做图[架构图] ← 画个架构图
做视频[我要做一个视频]                     —  ← 今天天气不错
做PPT[做个ppt] ← 帮我做个PPT，三页         —  ← 解释一下什么是协程
改文档[docx] ← 改一下这个docx              —  ← 这个项目的进度怎么样
弄表格[弄个表格] ← 弄个表格算算账          —  ← 把这段文字翻成英文
查资料[查一下] / 审代码[审一下] / 拆需求[逼问我]
```

踩过的坑，按可复用度排：

1. **断言必须对齐真实去重语义**。用例 14d 原期望「第二次相同说法仍然注入」，实际被同内容 hash 去重挡住。这不是 bug，是正确的护栏——改断言为「第二次被内容去重挡住」，而不是去放宽去重。
2. **`makeCtx` 签名漂移**：`e2e2.mjs` 头部改成 `makeCtx()` 后，`old_string` 精确替换失败（`old_string was not found`），因为实际调用处仍是 `makeCtx(null)`、函数声明也不带参。定位方式是先 grep 函数声明与调用行的真实形状，再改，而不是猜。
3. **纠正类负反馈要有独立日志行**。用例 4b/4c/4d 起初失败，是因为纠正只记了 `correction` 未记 `smudge`（污点 count=1、`reason:"none"` 未到 3 次淘汰门槛）。补上 smudge 记录后三条一起过。
4. **`ctx` mock 必须覆盖 `skills.snapshot/get`、`tools.register`、`on`、`get("llm")`**，否则 `mod.apply(ctx, {})` 直接抛。

## 8. README 改动

`README.md` 里「技能组：一句话带出多个技能」整节（原行 113–134）被替换为「场景表」节，含 JSON 结构、命中规则、隐藏技能说明、跳过规则、「改完不用重启」、封顶 6 次的原理。日志节的 `decision` 说明补 `inject-scene` / `inject-judged`，并写明**验收口径**：`decision:"inject"` 的行数 vs 会话里真的 `skill` 工具被调用次数——前者是路由猜的，后者是模型认的。

## 9. 重启后待验收（未完成）

```js
skill_router(action="scenes")                        // 10 个场景表 + 命中统计
skill_router(action="why", text="写一个全新的插件")   // 命中「写插件」，via「全新的插件」
skill_router(action="why", text="今天天气不错")       // 不命中，回落打分也不注
```

再造一句词表外的话（例：「给我整一个季度汇报的东西」）测漏判回收：应调一次模型认出「做PPT」、当场注入 `ppt-master`、把这句记进 candidates；再说 2 句别的说法凑 3 条晋升正式词表，第 4 次不再调模型。

## 10. 文件改动表

| 文件 | 改动 |
|---|---|
| `lib/scenes.js` | **新增**：场景表读写、flatten 命中排序、候选攒 3 晋升、命中计数 |
| `lib/index.js` | 前置场景判定取代 `groups`；漏判回收；新 `scenes` action；`why` 显示命中场景；`status` 加场景行 |
| `lib/config.js` | 加 `sceneLimit/sceneFile/fallbackJudge/judgeMax`；`groups` 标记废弃 |
| `scenes.json` | **新建**，10 场景，3692 B |
| `router.config.json` | 删 `groups`，加四个新键 |
| `README.md` | 13493 B，场景表整节 |
