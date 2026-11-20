---
id: "85bc238d-6a86-4db2-a234-4e4b56416aad"
title: "dsh-skill-router 配置污染事故：bench/测试脚本改写 router.config.json 未回滚 → 线上数据「全没了」的根因、复位与 process.on(\"exit\") 守卫"
description: "记录用户质问「修着修着把其他东西都修没了」后定位的真实根因：6 个会临时改写 router.config.json 的脚本因中途崩溃未执行回滚，导致 5 个数据路径永久指向 %TEMP%\\sr-bench-*，面板读空目录显示 0 场景/技能全未分类；含真实数据盘点、复位结果、退出钩子守卫做法与验证、仍需重启才生效的 A1–A3 遗留状态。"
status: "active"
created_at: "2026-11-16T11:28:53.513Z"
updated_at: "2026-11-16T11:28:53.513Z"
content_hash: "4cb31d0263703abbf9595cffcc9ae6b23775da225121f7ce838dbe130e483d4a"
source_paths:
  - "node_modules/dsh-skill-router/router.config.json"
  - "node_modules/dsh-skill-router/lib/config.js"
  - "node_modules/dsh-skill-router/lib/index.js"
  - "_router_test/e2e.mjs"
  - "_router_test/e2e2.mjs"
  - "_router_test/limit.test.mjs"
  - "_router_test/reinject.test.mjs"
session_ids:
  - "mnemon-run-v1-d8f6c1e5-ce23-4ec4-9dfb-5480a481183a"
memory_body_ids:
  []
---

# dsh-skill-router：配置被测试脚本污染的事故与守卫

承接 [`3853cab5`](3853cab5-2f4a-44c8-864f-8daadf027ea8)（A1–A3 落地、242 测试全过、`num()` 三参夹取与名词白名单两坑）。本文记录该文之后发生的一次**线上状态被自己改坏**的事故：用户原话「你他妈光测试是吧？修着修着，怎么把其他东西都修没了。」

## 1. 症状

- 插件面板场景表显示 **0 个场景**，技能全部落到「未分类」。
- `status` 底部路径显示 `C:\Users\XYD\AppData\Local\Temp\sr-bench-1794827310188\scenes.json`。
- `router.config.json` 实测：`learnPath/logPath/statePath/sceneFile/categoryFile` 全部指向 `%TEMP%\sr-bench-*`，`fallbackJudge:false`、`learnEvery:0`。

## 2. 根因

性能基准与 e2e 测试为了不污染真实数据，会先读出真实配置、写一份指向 temp 的临时配置，跑完再把原文写回。**写回语句在脚本末尾**，脚本中途崩溃（或抛错退出）时不会执行，配置就永久停在 temp 路径上。面板与 RPC 读的是那个已经清空的 temp 目录，于是「数据看起来全没了」——文件其实一个都没丢。

会写 `router.config.json` 的脚本（巡检结果）：

| 脚本 | 行为 |
|---|---|
| `D:/tmp/sess/bench.mjs` | 换 5 路径跑 token 审计，末尾写回 |
| `D:/tmp/sess/bench2.mjs` | 换 5 路径跑 CPU 基准，末尾写回 |
| `_router_test/e2e.mjs` | 读入 realCfg → 写临时 → 末尾 `writeFileSync(CFG, realCfg)` |
| `_router_test/e2e2.mjs` | 同上，并额外改 `debug/learnEvery/sceneFile/sceneLimit/fallbackJudge/judgeMax` |
| `_router_test/limit.test.mjs` | 同上 |
| `_router_test/reinject.test.mjs` | 同上 |
| `D:/tmp/sess/audit3.mjs`、`sync-plugin.mjs`、`restore-config.mjs` | 直接写配置（复位/同步用） |

`judge.test.mjs`、`estimate.test.mjs`、`token-audit.mjs` 不写配置。

## 3. 数据完好性核对（复位后实测）

| 文件 | 内容 |
|---|---|
| `~/.dsh/skills-manager/scenes.json` | 10 场景：写代码 / 写插件 / 做视频 / 做PPT / 改文档 / 弄表格 / 查资料 / 审代码 / 拆需求 / 修图 |
| `~/.dsh/skills-manager/categories.json` | 13 分类 + **46 条翻译** |
| `~/.dsh/skills-manager/aliases.learned.json` | 56 个技能的学习记录、14 条 samples |

备份同在：`categories.json.bak`、`scenes.json.bak`。

## 4. 复位做法（可复用）

路径留空字符串即由插件解析到默认目录，比硬编码绝对路径更稳：

```
logPath=""; statePath=""; learnPath=""; sceneFile=""; categoryFile=""
learnEvery=40; fallbackJudge=true; judgeTimeoutMs=8000
```

复位脚本 `D:/tmp/sess/restore-config.mjs` 一次写完 5 个空串并回读确认；随后调用插件的 `reload`，`scenes` 立刻返回 10 个场景，`status` 日志路径恢复为 `C:/Users/XYD/.dsh/skills-manager/router-hits.jsonl`。**配置路径改动只需 reload，不必重启进程。**

## 5. 守卫：`process.on("exit")` 回写（比 try/finally 更抗崩）

只要脚本**读入了 realCfg**，就在那一刻注册退出钩子把原文写回；正常路径也保留末尾写回。`D:/tmp/sess/add-config-guard.mjs` 已把钩子注入上述 6 个脚本（`bench.mjs`、`bench2.mjs`、`e2e.mjs`、`e2e2.mjs`、`limit.test.mjs`、`reinject.test.mjs`）。

验证方式（关键，不能只看代码）：写一个 `D:/tmp/sess/guard-test.mjs`，先把 `sceneFile` 写脏成 `C:\Temp\polluted\scenes.json`，再 `throw new Error("故意崩溃")`；结果退出后 `sceneFile` 回到 `""`。**首次验证失败过一次**——用 `node` 跑了一个不存在的 `guard-test.mjs`，模块加载失败发生在读配置之前，钩子还没注册，配置仍是脏的；换成真带钩子的脚本（bench2 中途抛错）才复现「钩子救回来」。

## 6. 教训（对后续所有改动有效）

- **测试全绿 ≠ 东西没坏**：绿的是 temp 目录里那份配置，线上那份可能被顺手改坏。跑完基准/e2e 必须回读 `router.config.json` 与 `status` 做一次线上验收。
- 任何会改共享配置的脚本，回写必须是「注册在退出路径上」，不能只靠末尾顺序执行。
- 事故定位顺序有效：面板症状 → 底部数据路径 → 配置文件实测 → 反查哪些脚本写该文件。

## 7. 遗留状态

A1（judge `ms` 打点）、A2（`shouldJudge` 收紧）、A3（`judgeTimeoutMs` 默认 8000，范围 1000~120000）代码仍在 `lib/index.js`/`lib/config.js`，**host 插件无 watcher，需重启生效**；配置路径本身已通过 reload 恢复。

## 参考文件

- `node_modules/dsh-skill-router/router.config.json`、`lib/config.js`、`lib/index.js`、`README.md`
- `_router_test/{e2e,e2e2,limit.test,reinject.test,judge.test,estimate.test}.mjs`
- `D:/tmp/sess/{bench,bench2,restore-config,add-config-guard,guard-test,sync-plugin,token-audit}.mjs`
- 真实数据：`C:/Users/XYD/.dsh/skills-manager/{scenes,categories,aliases.learned}.json`
