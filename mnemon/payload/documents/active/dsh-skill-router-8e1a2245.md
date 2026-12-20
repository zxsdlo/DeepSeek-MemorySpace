---
id: "8e1a2245-3cd9-4f38-a6bb-382017da3ca1"
title: "dsh-skill-router：跟进率自动降权与打分器评测基线"
description: "记录 dsh-skill-router 跟进统计、自动降权与多技能包诊断的实现，以及 60 条评测集的复现方法、基线数字和已知失败。"
status: "active"
created_at: "2026-12-19T14:38:00.399Z"
updated_at: "2026-12-19T14:38:00.399Z"
content_hash: "1247af87aa69e832418b987b1d99e1713e2182c2d0833a283a814fdf34bf2d7b"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/follow.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/lib/config.js"
  - "plugin-sources/dsh-skill-router/README.md"
  - "plugin-sources/dsh-skill-router/HANDOFF.md"
  - "_router_test/eval/eval.mjs"
  - "_router_test/eval/data.mjs"
  - "_router_test/eval/items.jsonl"
  - "_router_test/eval/scorecard.md"
  - "_router_test/follow.test.mjs"
session_ids:
  - "mnemon-review-v1-98f03c9e-d6fc-4016-aa2d-a069ca384b3d"
memory_body_ids:
  []
---

# dsh-skill-router：跟进率自动降权与打分器评测基线

来源为已完成 checkpoint 的交付说明与工具证据（2026-12-19）；具体运行状态以代码和部署后观测为准。调研背景参见文档 `71b54280-2d91-42c3-a501-e4a9a820b1ca`，其中建议是候选方案，本文记录的是后续实现与观察结果。

## 1. 跟进统计与自动降权

- 新模块 `lib/follow.js`（交付说明：325 行），把注入后的模型采用情况接到现有路由生命周期。
- 注入发生在用户消息 M 的 pre-step；到下一条用户消息到达时结算。四分类：调用注入的技能 `followed`；调用别的工具 `unfollowed`；纯文本无工具调用 `inert`；用户纠正 `corrected`。`inert` 和 `corrected` 不进分母，窗口截断未知不记桶。
- 仅打分路径的 hard 全文注入 `decision === "inject"` 进入自动降权。同技能可判定样本 ≥5 且跟进率 <25%，调用 `penalize(skill, "auto: no-follow x/y", 0.9)`；每技能每自然日最多一次、总次数上限 12。
- `followDemote` 默认 `false`：影子模式只记 `wouldDemote`，不写 penalties。作为功能上线前的保守默认。
- 多技能注入（场景/小组/锁定等）按 decision + 成员集合聚成 `bundles`，记录成员调用分布、`calledOther` 包外调用、跟进/未跟进。可判定样本 ≥5 且组有效率 <25% 时只给低效包提示，不改场景表，也不进入单技能降权。
- `lib/index.js` 增加 `FollowStore`、`pending`、`noteInjection()` 与 `settlePending()`；仅真正发生注入时记 pending，包含 `inject-scene`、`inject-group`、`inject-locked`、`inject-judged` 及 soft `hint`。报表入口 `skill_router(action="follow")`，`status` 附跟进摘要。
- `lib/config.js` 新增 `followDemote` 和 `followPath` 归一化配置；环境变量 `DSH_SKILL_ROUTER_FOLLOW` 可指定路径。运行数据位于 `~/.dsh/skills-manager/follow-stats.json` 与 `follow-events.jsonl`。

## 2. 评测工具与可复跑基线

工作目录 `_router_test/eval/`：

- `items.jsonl`：60 条标注，中文 40 / 英文 20，正例 40 / 负例 20；说明称盲写标注，跑分前只探过 4 句。
- `catalog.snapshot.json`：68 个技能的语料快照，含候选别名。
- `data.mjs`：读取语料与现网别名（手写表 + `aliases.learned.json`），导出 `scoreQuery()`；与 `runtime.evaluate` 同构但不实际注入。
- `eval.mjs`：只测 `buildIndex → rank → decide`，产出 `scorecard.md`。不含场景、小组、锁定或判模型，不是端到端效果评测。按 id 的 md5 排序切 dev 48 / holdout 12（80/20）。
- `why.mjs "一句话"`：打印候选排序、eff、doc/alias 分、hits 与判定，定位漏注/误注。
- 评测结果带配置快照 `cfg=be36b3b45068` 与别名指纹 `a259cc2897877243`；改阈值、词表或权重后重跑时需区分数据和配置变化。基线只作观察，不设通过线。

配置快照：`threshold=0.3`、`hardThreshold=0.52`、`margin=1.45`、`nameWeight=1.6`、`aliasWeight=2.2`、`minHits=2`、`maxPerTurn=1`、`mode="live"`、`enabled=true`。

| 指标 | 全体 | dev | holdout |
|---|---|---|---|
| 正例 Top-1 | 28/40（70.0%） | 22/31（71.0%） | 6/9（66.7%） |
| 应注未注 | 11/40（27.5%） | 8/31（25.8%） | 3/9（33.3%） |
| 负例误注 | 1/20（5.0%） | 1/17（5.9%） | 0/3（0%） |
| 判了注入但错技能 | 1/40（2.5%） | 1/31（3.2%） | 0/9（0%） |

分组：alias-in 27 条，Top-1 与判定注入均 26/27，漏 1；alias-out 13 条，Top-1 2/13、判定注入 3/13，漏 10；neg 20 条，误注 1。

已知失败及意义：

- `zh05`「帮我审查一下这次的改动」：期望 code-review，但 anysearch-event-research eff=0.3569、code-review eff=0.2619，skip:ambiguous；说明 alias-in 也可能受描述撞词和歧义判定影响，不全是阈值问题。
- `zh37`「别用测试驱动了，我不想写测试」：否定意图却因别名「测试驱动」直接 hard 注入 tdd（eff=1）；是需专门处理的否定/反例问题，泛化调高阈值可能影响正例。
- alias-out 多例被 threshold 或 margin 拦截；`en15` clean up a messy folder on my desktop 被 dsh-mnemon-memory-space-setup 以 soft 误注；`en14` 的 openspec-new-change 虽分高却 skip:ambiguous。说明仅补别名表不必然解决错技能。

## 3. 验证、同步与后续

- checkpoint 回归输出：新增 `follow.test.mjs` 40 过 / 0 挂；全量回归 22 个套件全绿，覆盖 scenes、categories、catautofill、translate、autofill、limit、layout、reinject、wire、lock、e2e2、groups、estimate/judge/popover、基础测试及 follow。详情见交付记录，测试通过不替代线上重启后实测。
- `node _router_test/sync-sources.mjs`：23 文件写入，hash 相同 23；安装目录与此轮 `plugin-sources/dsh-skill-router` 同步。README/HANDOFF 已记录新动作、配置、文件地图与评测基线。
- 测试曾污染真实跟进统计；已隔离为 `follow-stats.json.bak-test-pollution-20261219` 和 `follow-events.jsonl.bak-test-pollution-20261219`。后续改测试应确保统计/日志指向临时路径，避免再写用户运行数据。
- 交付时未重启 DSH；改 host 侧 `lib/*.js` 后需重启才生效，再通过 `skill_router(action="status")` / `action="follow"` 验证实时统计。此点是部署后续待办，不是已观察到的生产验收。

## 4. 相关路径

- 源码与说明：`plugin-sources/dsh-skill-router/lib/follow.js`、`lib/index.js`、`lib/config.js`、`README.md`、`HANDOFF.md`。
- 评测与报告：`_router_test/eval/eval.mjs`、`data.mjs`、`items.jsonl`、`catalog.snapshot.json`、`scorecard.md`、`why.mjs`。
- 测试与同步：`_router_test/follow.test.mjs`、`_router_test/sync-sources.mjs`。
- 安装位置（来自同步证据）：`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/`。
