---
id: "64dcabb2-dda3-45d8-b112-1f58fd981cb1"
title: "dsh-skill-router 自学习层已实现：四表别名池、hint 档候选、硬链接同步坑、21+31 用例全绿待重启验收"
description: "记录自学习别名层从计划到落地的执行结果：learn.js/distill.js/index.js 增补与四表结构（正式/候选/污点/禁用，3 次验证晋升、3 次污点淘汰、上限 6/技能）、三个关键设计判断（候选只到 hint 破死锁、验证解耦 lastInjected、自调且未注入才算正样本）、无 llm 时零生成的理由、两份代码目录硬链接导致 cpSync ERR_FS_CP_EINVAL 的修法、host 插件无 watcher 必须重启、测试 21/0 与 31/0、重启后三个待验证点。承接 cf66f51b 的计划、bf0c10f3 的 Q1–Q9、65b5146b 的基线路由。"
status: "active"
created_at: "2026-11-15T11:52:12.014Z"
updated_at: "2026-11-15T11:52:12.014Z"
content_hash: "4112eb4ac2eeef5ce663ac788c8e78b85754eb5e5dd84889d7ed0ae939c0b217"
source_paths:
  - "node_modules/dsh-skill-router"
  - "plugin-sources/dsh-skill-router"
  - "_router_test/e2e2.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-run-v1-8a3a9d07-255a-4a4a-9837-f2933f1433fa"
memory_body_ids:
  []
---

# dsh-skill-router 自学习别名层：落地结果（已写盘，待一次重启验收）

承接 [`cf66f51b`](cf66f51b-8b83-459e-aebc-d5b87870759c)（Q10 定案 + 三步落地计划 + 文件级改动表）、[`bf0c10f3`](bf0c10f3-4a41-4c53-9fcb-c16b7f4cd3ed)（Q1–Q9 决策：为什么只到 hint 档、污点式淘汰、被否方案）、[`65b5146b`](65b5146b-237e-4e0d-8e76-d5b34504bae7)（基线路由实现：agent/pre-step 打分注入、阈值 0.3/0.52、margin 1.45、别名权重 2.2、名权重 1.6）。

本文只记**执行结果与踩到的真 bug**，不重复已定案的取舍理由。

## 落盘文件

| 文件 | 内容 |
| --- | --- |
| `lib/learn.js`（新建） | 别名池：正式 / 候选 / 污点 / 禁用四张表；`maxLearnedPerSkill=6`、3 次验证晋升、3 次污点淘汰 |
| `lib/distill.js`（新建） | 唯一调模型的地方，只在离线提炼时跑；导出 `distillWithLlm` / `extractJson` / `snippetsFromSamples` |
| `lib/score.js`、`lib/config.js`、`lib/index.js`（改） | 接口打通、四个新配置键、`teach`/`forget`/`learn`/`learned` 四个 action、三路信号采集 |
| `router.config.json`（改） | 追加 `autoLearn` / `learnEvery:40` / `maxLearnedPerSkill:6` / `learnPath`；原 14 键不变 |
| `README.md`（重写，10311 B） | 新增控制台 action 表、配置键表、中文别名三条硬规矩、停用/卸载、已知边界 |

## 三个关键判断（代码里体现，不是文档口号）

1. **候选只到 hint 档，拿不到全文。** 若候选完全不参与打分，只能靠它命中的技能永远选不中、也永远验证不了 —— 死锁。给一行 `<skill_hint>` 是唯一既能验证又不污染注入的路径。
2. **候选验证挂在独立的 `lastCandidate`，与 `lastInjected` 解耦。** 实测 bug：原先挂 `lastInjected`，同一技能二次注入被内容去重挡掉 → 永远攒不到 3 次验证。这是本轮修掉的第一个真 bug。
3. **模型自调 `skill` 工具，且本轮没注入过，才算正样本。** 注入了再调只算听话，不计分 —— 这是切断自我强化回路的那一刀。负反馈同理：要求该别名是**唯一命中依据**才归责，否则误伤同句其他别名。

补充两条实现细节：无 `llm` 时**一条别名不生成**（规则式抽词会产出「技能/文件/测试」这种万能词，污染 margin，宁可没有，退化为「只攒样本」）；`extractJson()` 是手写花括号扫描器，穿过 ```json 围栏与前后客套话。

## 运维陷阱：两份代码目录是硬链接

`profiles/desktop/node_modules/dsh-skill-router` 与 `.dsh/plugin-sources/dsh-skill-router` 曾指向同一 inode（`nlink=2`），`fs.cpSync` 直接抛 `ERR_FS_CP_EINVAL: src and dest cannot be the same`。修法：**改用 read + write 重建目标文件**，不要 cp。校验口径：13 个文件逐一 hash 全等（`lib/aliases.js` ebaee24596a5、`lib/index.js` 9603a61b19ac、`lib/learn.js` 68beb66bf003、`cordis.patch.yml` 56026b526d02、`package.json` 1a4305f17e49 等）。profile 侧 `package.json` 里是 `file:../../plugin-sources/dsh-skill-router`，bundles 已含该插件（29 条）。

**host 插件没有文件 watcher**：改完 `lib/*.js` 不重启，新 action 仍落到旧分支（已实测）。所以「加功能 + 同步 + 验收」必须合并成一次重启。

## 测试

- `_router_test/e2e2.mjs`：**21 过 / 0 挂**，逐条覆盖手写别名全注入、候选 hint 且点名正确不给全文、验证 +1、注入后纠正记负反馈与污点（count=1 未到门槛不动别名）、`/手势` 采正样本、自调且未注入才计分、teach 重复被拒、learned/forget、无 llm 明确报原因、status 有自学习行、候选 3 次后晋升。
- `_router_test/test.mjs`：**31 过 / 0 挂**（含 `file-organizer` top=1.000 / second=0.097 / margin=10.30 这类逐条判定输出）。
- 9 个 lib 文件语法自检全 OK；同步后 13 文件 hash 全等。

## 重启后要验的三件事（当前唯一不确定处）

1. `skill_router(action="probe-llm")` —— `ctx.llm` 是 optional 服务（`ctx.get("llm")`），只查到契约、没查本 profile 是否注册 adapter。不通则退化成「只攒样本不生成别名」，`distill.js` 已写成返回 `no-llm` / `stream-failed: xxx`，不崩。
2. `messages[].content` 形状 —— `RequestMessage = Message | RequestUserInput`，`UserMessage['content']` 是字符串还是 ContentBlock[] 未取到声明，已双通道（先 `[{type:"text",text}]`，抛错退纯字符串）。
3. `status` 是否多出「自学习 开：样本 0 条 / …」一行 —— 出现即证明读到了新配置的四个键。

## 环境事实

工作目录 `D:\百度网盘下载文件\DeepSeek Harness的工作区\插件创造`；插件实际安装位 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router`，源头 `C:\Users\XYD\.dsh\plugin-sources\dsh-skill-router`；Node v24.22.1；`dshTarget` 0.2.2-rc.3，peer `@deepseek-ai/cordis ^4.0.1`。
