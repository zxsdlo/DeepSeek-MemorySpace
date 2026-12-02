---
id: "905d74e8-48df-4616-bb81-5496315b49e8"
title: "dsh-skill-router：Q1 unmute（撤拒收≠重新挂上）落地实现、38 对线上冷演练结论与 Q2–Q4 现状"
description: "dsh-skill-router Q1 unmute 落地实现（categories.js unmuteSkill / buildBoard muted / rpc op / client 按钮）、撤拒收≠重新挂上的语义、38 对线上冷演练与 22 套件证据、Q2–Q4 现状与三条未验证风险。"
status: "active"
created_at: "2026-11-30T14:30:45.264Z"
updated_at: "2026-11-30T14:30:45.264Z"
content_hash: "90865a34426e9474a5633d1912e4554b21543568a5050b1a44afc9931fdbf160"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/categories.js"
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "_router_test/category-unmute.test.mjs"
  - "_router_test/category-detach.test.mjs"
  - "_router_test/_live-detach-rehearsal.mjs"
session_ids:
  - "mnemon-review-v1-e07b3516-a3b2-4bbb-84b1-129fa682a67e"
memory_body_ids:
  []
---

# Q1–Q4 定案后的落地：`unmute` 与「撤拒收 ≠ 重新挂上」

承接 [`5fa1463a`](documents/active/dsh-skill-router-manual-guessed-muted-5fa1463a.md)（detach 摘不掉的根因：归属 = 显式 `skills` ∪ 关键词 `guessed`，`detach` 只删显式那一段，故加 `muted`，并建议后续加 `op:"unmute"`）、[`d97f287e`](documents/active/dsh-skill-router-categories-json-d97f287e.md)（分类归属与场景/小组命中是两套数据）、[`ab47da64`](documents/active/dsh-skill-router-12-98-categories-json-ab47da64.md)（categories.json 分类契约）。

用户决定：**Q1–Q4 全部按先前建议执行**；其中 Q1（恢复自动）本轮落地，Q2–Q4 确认保持现状、不改代码。

## 1. Q1 实现位置（文件 / 行 / 作用）

行号对应 profile 实装目录 `C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/lib/`（源码在 `plugin-sources/dsh-skill-router/lib/`，由 `sync-sources.mjs` 同步）。

| 层 | 文件 | 位置 | 内容 |
|---|---|---|---|
| 数据 | `lib/categories.js` | `:299` | `unmuteSkill(data, skillName, idOrName)`：只从该分类 `muted` 删名字，**绝不写 `skills`**；分类不存在 → `没有这个分类`；空技能名 → 错误；本不在 `muted` → `unchanged`（幂等） |
| 数据 | `lib/categories.js` | `:359` | `buildBoard` 的分类桶新增 `muted: (category.muted ?? []).slice()`，前端靠它判断「该类是否曾拒收该技能」 |
| 传输 | `lib/rpc.js` | `:47` / `:777` | 导入 `unmuteSkill`；`category-save` 新增 `op === "unmute"` 分支，落盘与 `categoryMtime = 0` 沿用原逻辑 |
| 界面 | `lib/client.js` | `:2361` | `isMuted()` 判定 |
| 界面 | `lib/client.js` | `:2388` | 仅当 `isMuted && !belongs` 时渲染「已摘 · 恢复自动」按钮 |
| 界面 | `lib/client.js` | `:2409` / `:186` | 按钮文案与下划线小字样式 |
| 界面 | `lib/client.js` | `:1932-1940` | `attach`/`detach`/`unmute` 同属「不关抽屉 + 绿色 hint」分支；unmute 文案「「X」已恢复自动：关键词再命中就会归类。」 |

按钮嵌在技能选择行的 `<label>` 内，点击处理加了 `preventDefault` + `stopPropagation`，否则点按钮会顺带把复选框勾回。

## 2. 语义边界（本轮最重要的结论）

`unmute` 撤的是**拒收**，不是**重新挂上**。关键词本来就命中的技能，撤完自己回到该类（归属仍是 `guessed`）；原本靠手动挂上（关键词从不命中）的技能，撤完依然空着，要回来必须手动勾选（那会变成 `manual`）。

线上冷演练第一版把这件事误判成 bug：38 对关联里 14 对「摘了再恢复」归属没回来，核查后确认它们本来就是手动归属，属预期；断言随即改为「目标分类归属必须等于纯关键词判定」，第二轮 38/38 通过。

## 3. 线上冷演练（`_router_test/_live-detach-rehearsal.mjs`，全程只读线上文件，副本在临时目录）

- 两轮各 38 对关联：①摘掉后不复活 ②先摘再 `unmute` 后归属还原。最终 **两轮均 0 违规**。
- 演练真抓到一个 bug：`subagent-driven-development` 同时在「执行计划」「多代理协作」手动归属，摘一处后另一处手动归属残留（4 条违规），修掉后归零。
- 空分类数据形态（编程：0 个技能）确认，界面空态依赖它。

## 4. Q2–Q4 现状（未改动，作为既有行为记录）

- **Q2 空分类**：`client.js:2193-2202`，一行淡灰字「「X」下还没有技能。点技能行把它挂进来。」；未分类筛选为空时改「所有技能都有分类了。」；关键词编辑区保留。
- **Q3 失败提示**：`client.js:2409`、`:2082` 常驻红字；`:1939-1941` 失败只 `setNotice`，不改本地状态，复选框保持服务端数据。
- **Q4 抽屉不关**：`:1932-1940` attach/detach/unmute 留抽屉；`:2244-2250` 开抽屉清 hint/notice。

## 5. 验证证据

- 新套件 `_router_test/category-unmute.test.mjs`：先 RED（`unmuteSkill` 不存在直接抛、分类桶无 `muted`），实现后 **28 过 / 0 挂**（撤拒收不写手动、只影响目标分类、幂等、坏参数中文报错、落盘读回、RPC `category-save {op:"unmute"}`、面板源码锁）。
- 全量 **22 个 `*.test.mjs` 全过**；`category-detach.test.mjs` 有一条源码断言字符串因 `save()` 条件从两段变三段而失效，改为前缀匹配后通过。
- `node sync-sources.mjs`：21 个文件写入、hash 相同 21；`router.config.json` md5 仍为 `09d63b8a…`；`categories.json` mtime 未被演练改动。

## 6. 未验证风险（沿用并更新三条）

1. **`<label>` 内点按钮是否连带勾上复选框**：`preventDefault` 理论上拦得住 label 默认激活，但 `client.js` 无 watcher、**未在真界面点过**；必须完全退出 DSH 重启后手测。
2. **分类桶新增 `muted` 键的消费者**：仓库内只有 `rpc.js` 的 `categoriesPayload` 与 `client.js` 读它；仓库外若另有脚本读 `categories` 数组，需能容忍多一个键——无证据，标不确定。
3. **`unmute` 与 `detach` 的语义边界**：`loadCategories:83` 保证 `muted ∩ skills = ∅`，`assignSkill(attach)` 会清 `muted`，`unmuteSkill` 只动 `muted`，三者不冲突；真风险是用户把按钮当「恢复勾选」，只能靠文案缓解。

## 7. 交付前动作

`lib/*.js` 含前端代码，必须**完全退出 DSH 再启动**才加载新版本；启动后按序验证：分类页 → 点技能行 → 取消标「自动命中」的分类 → 出现「已摘 · 恢复自动」→ 点击 → hint 变绿、关键词命中则复选框自动勾回、不命中则保持空但按钮消失；再走一次失败路径（不存在的分类名直接 `category-save`）确认红字常驻。
