---
id: "3853cab5-2f4a-44c8-864f-8daadf027ea8"
title: "dsh-skill-router：A1–A3 性能档落地验收（242 测试全过）+ 两个实现级坑 + 后续只做 judge 缓存"
description: "记录用户批准 A 档后 judgeScene 耗时打点、shouldJudge 触发收紧、judgeTimeoutMs 可配三项的真实实施结果与验收（242 测试全过、17 文件 hash 全等、需重启），两条实现级踩坑（config num 三参夹取、名词白名单必然漏判），以及「4ms CPU 不值得优化、只有 judge 结果缓存值得做」的后续判断；取代 6b3beae6 中「A/B/C 未实施」的状态。"
status: "active"
created_at: "2026-11-16T11:16:22.211Z"
updated_at: "2026-11-16T11:16:22.211Z"
content_hash: "2a321bdc75b26980659d24b73bd23d13dbe4cfc4361e1a3ec04179a35caf9728"
source_paths:
  - "node_modules/dsh-skill-router/lib/index.js"
  - "node_modules/dsh-skill-router/lib/config.js"
  - "node_modules/dsh-skill-router/README.md"
  - "_router_test/judge.test.mjs"
  - "_router_test/e2e2.mjs"
  - "plugin-sources/dsh-skill-router"
session_ids:
  - "mnemon-run-v1-2880da11-680f-4ad0-9609-7652c70374a1"
memory_body_ids:
  []
---

# dsh-skill-router：A1–A3 落地验收 + 后续优化判断

承接 [`6b3beae6`](documents/active/dsh-skill-router-token-3-hint-a-b-c-6b3beae6.md)：该文记录两缺陷修复、热路径实测基线（读盘 2.859ms/70%、buildIndex 0.832ms/20%、全链路 4.092ms）与真实日志 token 审计（67 轮、11 次注入 24224 token、judge 15 次），并把优化分成 A/B/C 三档但**未实施**。用户随后要求列 A/B 档优缺点并回「A」，本文件记录 A 档三项的落地与验收。

**状态：A 档已全部实施并验证通过。`6b3beae6` 中「方案未落地／待用户点头」的表述以本文为准，旧文不改动（create-only）。**

## 一、A1 —— judgeScene 耗时打点

`judgeScene` 的每个**真实耗时返回点**都带 `ms`：成功、`no-match`、`unknown-scene`、`timeout`、`stream-failed`。`no-llm` / `no-route` 等早退**不带**——它们没花时间，记 0 会污染统计。

计时起点 `startedAt = Date.now()` 在进 try 之前。三处落盘都写了 `ms: judged.ms ?? null`：`inject-judged` 的 commit、judge「无内容可注」日志、judge 失败日志。

## 二、A2 —— 触发收紧 `shouldJudge(query)`

判据 = **有动作动词 ∧（有具体对象 ∨ 超过 8 字）**。

这里返工过一次，值得记：第一版写成纯「动词 + 名词白名单」，`e2e2` 直接挂 4 条（14/14b/14c/14e）——「给我整一个季度汇报的东西」里**「汇报」不在白名单**，于是一路 `below-threshold`，漏掉了本该走 judge 回收的重注入。结论：**名词白名单必然漏，而漏的代价是漏判**（比多问一次的代价高）。改成短句兜底：≤8 字且无对象才跳过（拦住「弄一下」「整一下」这类无信息量的），长句一律放行给 judge。

## 三、A3 —— `judgeTimeoutMs` 可配

默认 **8000**（原硬编码 45000，对 reasoning 模型偏紧/偏松都不合适），范围 1000–120000。

踩坑：`lib/config.js` 里的 `num(key, min, max)` 是**三参数、无 fallback 的夹取器**，不是「(默认值, 上限)」语义。写成 `num("judgeTimeoutMs", 8000, 120000)` 等价于「不得低于 8000」，测试喂 `{judgeTimeoutMs: 100}` 期望夹到 1000、实得 8000。正确写法是 `Math.max(1000, Math.round(num("judgeTimeoutMs", 1000, 120000)))`。

## 四、验收

- 全量 **242 项全过**：test 31 · scenes 23 · categories 27 · categories.rpc 21 · translate 29 · translate.rpc 24 · e2e2 39 · limit 5 · layout 21 · estimate 6 · reinject 18 · judge 6
- 新增 `_router_test/judge.test.mjs` 6 条：动词+对象要问、只有动词不问、无动词不问、长句对象不在白名单仍要问、`judgeTimeoutMs` 默认与夹取、三个返回点都带 `ms`
- 12 个文件语法全过；**17 文件同步 `plugin-sources/dsh-skill-router`，hash 不一致 0 个**
- README 补 `judgeTimeoutMs` 一行
- **host 插件无 watcher，必须重启** 才让 A1/A2/A3 生效；重启后日志出现 `ms` 字段

## 五、后续还能优化什么（判断已固化）

| # | 改动 | 收益 | 代价 |
|---|---|---|---|
| 1 | **judge 结果缓存**：同会话同场景认出一次后 N 轮不再问 | 15 次模型往返砍到几次，省**秒级等待** | 换个说法会被旧结论挡住，需按 query 指纹缓存而非按场景名 |
| 2 | 缓存 skills 快照（registry 版本或 mtime 失效） | 2.859 ms（70% CPU） | 违背「新装技能必须出现」；2.8ms 用户感知不到 |
| 3 | 缓存 token 索引 | 0.832 ms | `aliasesOf` 现为函数不是值，须先改成值才能比对失效，漏了就用旧索引打分 |
| 4 | `matchScenes` 预编译 flatten | 0.004 ms | 不值得 |

**结论：只有第 1 项值得做。** 4ms 级 CPU 用户根本感知不到；真正的开销源是每次 judge 的模型往返（几百 ms 到数秒），而真实日志 67 轮里它跑了 15 次。B1/B2 省的东西看不见，赔的却正是「新装技能必须立刻被看见」这条硬要求。

下一步需要的是**重启后跑几轮、用新写入的 `ms` 字段拿到 judge 真实耗时分布**，缓存方案（TTL/指纹粒度/失效条件）应以这份数据定，而不是先定后测。
