---
id: "6b3beae6-bc04-48c0-a324-05cdaa59654c"
title: "dsh-skill-router 两缺陷修复（中文 token 估算 / 每轮 3 条 hint 合并）+ 热路径实测基线与 A/B/C 优化分级（未实施）"
description: "记录 dsh-skill-router 本次两个缺陷的根因与修法（estimateTokens 按字符类型估算、stale 提示合并为单条），以及用真实 49 份 SKILL.md 做的热路径分件计时（读盘 2.859ms/70%、buildIndex 0.832ms/20%、全链路 4.092ms）与真实日志 67 轮 token 审计（11 次注入/24224 token/362 per turn、judge 15 次），并固化按性价比排序的 A1–A3/B1–B2/C 不做的优化决策与待用户点头的两处行为变更。"
status: "active"
created_at: "2026-11-16T11:10:06.228Z"
updated_at: "2026-11-16T11:10:06.228Z"
content_hash: "5741e08a77f896898852cd90ad1ece2ee912021c27d3a6b3b7808a7bb3643806"
source_paths:
  - "node_modules/dsh-skill-router"
  - "plugin-sources/dsh-skill-router"
  - "_router_test/reinject.test.mjs"
  - "_router_test/estimate.test.mjs"
  - "_router_test/e2e2.mjs"
session_ids:
  - "mnemon-run-v1-be19f060-16b7-4e78-95bc-538d4644f2a7"
memory_body_ids:
  []
---

# dsh-skill-router：两缺陷修复 + 性能实测基线 + 优化分级（方案未落地）

承接 [`7635755e`](documents/active/dsh-skill-router-acp-q1-q4-q5-q8-7635755e.md)（重注入设计 Q1–Q4，本轮的 `stale` 分支就是它的实现）、[`64dcabb2`](documents/active/dsh-skill-router-hint-21-31-64dcabb2.md)（hint 档与自学习层，本轮的 hint 合并改在该链路上）、[`cf66f51b`](cf66f51b-8b83-459e-aebc-d5b87870759c)（steering 能力集）。

用户本轮原话：`/tdd /diagnosing-bugs 把这两条解决掉。看看这个插件能不能优化性能，优化性能那部分先别做,输出出来给我看一下。`
→ 两条缺陷**已改完并全绿**；性能部分**只测数字 + 出方案，一行实现都没动**。

## 1. 缺陷一：`estimateTokens` 对中文严重低估

**根因**：旧实现按固定比值 `字符数 / 3` 估算。中文实际接近 1 字 ≈ 1 token，26000 汉字被估成 8667 token，低于 `reInjectMaxTokens = 16000`（≈48KB）这条闸门，于是**本该被拦下只给提示的大文件反而注了全文**，正好与闸门目的相反。

**修法**：按字符类别分档估算——汉字/假名/谚文/全角符号每字 1 token（约 1.5 字/token，取保守侧），其余字符每 4 个 1 token。

| 输入 | 旧估算 | 新估算 | 真实值 |
|---|---|---|---|
| 30000 汉字 | 10000 | 20000 | ≈20000 |
| 30000 英文字符 | 10000 | 7500 | ≈7500 |
| 26000 汉字 | 8667（未拦截） | 17333（拦截） | ≈17333 |

`estimateTokens` 在 `lib/index.js:75` 导出；`_router_test/estimate.test.mjs` 新增 6 条断言，`fail 0`。

## 2. 缺陷二：一个场景挂 3 个技能时每轮发 3 条提示

**根因**：`lib/index.js:1118` 原为 `messages: [...incoming, ...stale.map(...)]`，每个 stale 技能各生成一条 `renderReloadHint`，第 2 轮起每轮 3 条 ≈ 240 token，且 3 条几乎同构的文本本身就是噪声。

**修法**：`stale` 折叠成**一条** `<skill_hint action="reload" skills="a,b,c">`，正文列出全部名字；单技能时仍走带 `pin` 入口的命令式版本（`renderReloadHint` 保留给单技能路径）。多技能版放弃 `pin` 引导（三选一让模型自己 `skill` 加载或忽略），换来 240 → 约 80 token。

多技能原文形状：

```xml
<skill_hint action="reload" skills="tdd,diagnosing-bugs,implement-spec">
本会话的场景「写代码」还在进行中，但下面这些技能的规矩正文已经不在当前上下文里了：
- tdd
- diagnosing-bugs
- implement-spec
需要哪个就调用 skill 工具重新加载哪个，然后按它的规矩做；都不需要就忽略这段提示，不要向用户提起它。
</skill_hint>
```

配套测试调整：原来断言「提示里带技能名」改为断言「header 带 `skills` 属性」（技能名从正文挪进属性，等价覆盖）。`_router_test/reinject.test.mjs` 18/0。

**全量回归**：`scenes 23/0`、`categories 27/0`、`categories.rpc 21/0`、`translate 29/0`、`translate.rpc 24/0`、`e2e2 39/0`、`limit 5/0`、`layout 21/0`、`estimate fail 0`、`reinject 18/0`，合计 244 项全过；路由质量抽样 `失败 0 / 31`（ppt-master / diagnosing-bugs / file-organizer 三个样例均 margin 4.6–10.3 命中）。

**装机状态**：两份代码目录（工作区源与本机 node_modules 安装副本 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router`）17 个文件 hash 全等（17/17 相等，0 不等），README 的重注入章节已同步改写。**host 插件没有文件 watcher，必须重启才生效**；本轮用户尚未重启验证。

## 3. 性能实测：热路径 4.092 ms，瓶颈在读盘不在算分

**测法**（关键，别退化）：mock `ctx` 但让 `skills.snapshot()` **真正读磁盘**——49 份真实 SKILL.md、426 KB，再对每个环节单独计时。脚本 `D:\tmp\sess\bench.mjs`、`D:\tmp\sess\bench2.mjs`。第一版 `bench.mjs` 在 `log.readLog is not a function` 处崩掉（`lib/log.js` 没导出该名），改用真实入口后重测，结论取 bench2。

| 环节 | 耗时 | 占 pre-step 全链路 |
|---|---|---|
| `readAllSkills`（读盘 + 解析 frontmatter） | **2.859 ms** | **70%** |
| `buildIndex`（60→真实 49 技能重建 token 索引） | **0.832 ms** | **20%** |
| `rank`（真实规模打分） | 0.029 ms | 1% |
| `matchScenes`（10 场景） | 0.004 ms | 0% |
| **pre-step 不命中全链路** | **4.092 ms** | 100% |
| pre-step 太短直接跳过 | 0.002 ms | — |

单看合成规模（60 技能、无读盘）：`buildIndex 0.731 ms/次`、`rank 0.099 ms/次`、`tokenize 0.003 ms/次`、`estimateTokens(63KB 中文) 0.278 ms/次`。

**判断**：每轮 4 ms 对用户不可感知（一次对话以秒计），读盘 + 建索引合计 90% 但绝对值微不足道。**真正的成本在 token，不在 CPU**。

## 4. token 侧实测（真实日志，67 轮）

脚本 `D:\tmp\sess\token-audit.mjs`；日志 86 行 / 26.4 KB。

| 判定 | 次数 |
|---|---|
| `skip` | 59 |
| `judge` | 15 |
| `inject` | 8 |
| `inject-scene` | 3 |
| `inject-group` | 1 |

真注入 11 次、共 **24224 token**，跨 67 轮 → **均摊 362 token/轮**（健康）。最贵 8 次：turn42 `inject-scene ppt-master+office-pptx` 4305、turn38 `diagnosing-bugs+tdd+implement-spec` 3780、turn52 / turn1 `file-organizer` 2774、turn2 `ppt-master` 2505、turn18 / turn13 `dsh-plugin-async-long-task` 2339、turn62 `diagnosing-bugs` 2166。hint 类历史为 0 次（闸门当时没触发到），按约 80 token/条估。

**用户体验上的真凶是 `judge`**：67 轮里出现 15 次（22%），每次都是一次完整 LLM 往返；而日志里 `judge` 只记 `decision`/`reason`，**没有 `ms` 字段**，现在无法量化。

## 5. 优化分级（用户要求「先别做」）

### A 档：值得做，用户能感觉到

- **A1 `judge` 加耗时打点** —— 加 `ms` 字段，跑一周拿到真实分布。**没有这个数字，后面全是猜**。约十分钟成本，优先级第一。
- **A2 收紧 `judge` 触发条件** —— 现三条件为「词表没命中 + 打分未过阈 + 有动作动词」，而 `ACTION_VERB`（`做|写|弄|搞|生成|改|修|整|搭|建|画|剪|测|查`）太宽，「这个改一下」就触发一次模型调用。改为**动作动词 + 具体名词**（技能名/场景名/产物类型：文档、表格、PPT、视频、插件、代码、测试…）同时出现才问。预期 22% → 约 8%。
- **A3 `judge` 超时从 45s 改成 3s** —— 等满 45 秒用户早就察觉卡了；超时即视为未识别、回落到普通打分路径。改一行，手感收益最直接。

### B 档：能砍 90% 计算，但用户感觉不到

- **B1 缓存 skills 快照**（省 2.859 ms）—— 按目录 mtime 或 DSH 的 `skills/change` 事件（`dsh-skill/lib/index.js:288-298`）失效。**风险**：「新装技能不出现」恰是用户先前明确要求过的硬性红线，所以必须 **mtime 兜底 + 事件加速**双保险，不能只订阅事件。
- **B2 缓存 token 索引**（省 0.832 ms）—— 失效条件三项：技能快照变、`aliases` 变、`cfg` 的 `aliasWeight`/`nameWeight` 变，全部用版本号比对。
- B1+B2 合计把 4.092 ms 压到约 **0.4 ms**；排在 A 之后做。

### C 档：明确不做

- 不给 `estimateTokens` 引 tokenizer：它只用于「注全文 vs 给提示」的二值判断，差一两千不改变结论，塞几十 KB tokenizer 不划算。
- 不把 `readLog` 改成流式：已有 mtime+size 缓存，14 KB 日志命中缓存零成本。
- 不动 `matchScenes`：0.004 ms，改它纯浪费。

### 待用户点头的行为变更

1. 场景级注入上限（如「一次场景注入 ≤ 4000 token」，超了只注最相关的 N 个）——turn42 那种 4305 token 单次注入才会被压住，但**会改变注入行为**，需明确授权。
2. 是否先重启验证两条修复、再做 A 档（A1 最快，A3 改一行）。

## 6. 结论与下一步

两条缺陷已修、244 项测试全绿、17 文件双目录 hash 一致，**但未重启即未生效**。性能侧结论：CPU 不是瓶颈（4 ms/轮），token 才是（362 token/轮可接受，`judge` 的 15 次模型往返才是可感知延迟来源）。下一步决策点在用户手里：先重启验收，还是先做 A1/A3。

工具与产物路径：`D:\tmp\sess\patch-render.mjs`、`bench.mjs`、`bench2.mjs`、`token-audit.mjs`、`sync-plugin.mjs`；测试目录 `_router_test/`。
