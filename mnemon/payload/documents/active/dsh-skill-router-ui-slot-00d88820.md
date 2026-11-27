---
id: "00d88820-cd49-4277-a059-f67964b04072"
title: "dsh-skill-router 场景选择器 UI：slot 落点裁决、居中弹窗决策与重启验证闭环"
description: "记录场景选择器 pill + 弹窗的 UI 层实现结论：从 asar 提取的 conversation slot 契约全表、用户两轮位置反馈的演进（input.left order 25 → 屏幕居中 inset:0+margin:auto）、被删掉的坐标定位逻辑、popover 测试 5 条与全量 391 项、改 client.js 必须重启 DSH 才生效的验证流程、createPortal 兜底方案与 20 文件同步/配置路径复核。承接 85bc238d / ab47da64 / f15f43f3。"
status: "active"
created_at: "2026-11-21T12:07:06.591Z"
updated_at: "2026-11-21T12:07:06.591Z"
content_hash: "1c7b30ade159b5daa053a810edcfc4ac4f0cddcee11bcb1701d9637941837563"
source_paths:
  - "node_modules/dsh-skill-router/lib/client.js"
  - "_router_test/popover.test.mjs"
  - "_router_test/lock.test.mjs"
  - "sync-sources.mjs"
  - "plugin-sources/dsh-skill-router"
session_ids:
  - "mnemon-review-v1-145343ff-c5cc-4b43-875e-21cf3b6ed9d9"
memory_body_ids:
  []
---

# dsh-skill-router：场景选择器 UI 的落点裁决与居中弹窗

承接 [`85bc238d`](85bc238d-6a86-4db2-a234-4e4b56416aad)（配置被测试脚本污染的事故与 exit 守卫）、[`ab47da64`](ab47da64-df7b-4f79-9ea7-dbd54908850b)（12 项审计整改 + categories 设计契约）、[`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（scenes.json 设计树）。本文只记 UI 层：控件挂哪里、弹窗长什么样、怎么验证。

## 1. slot 契约（从 `D:/DeepSeek Harness/resources/app.asar` 提取）

包 `dsh-client-ui-conversation` 暴露的注入点，按屏幕位置分组——**先查这张表再谈「放在某区域」，不靠猜 slot 名**：

| 屏幕位置 | slot 名 | 类型 |
|---|---|---|
| 输入框底部·左（pill 当前落点） | `conversation.input.left` | list |
| 输入框底部·右（回退/模型/麦克风） | `conversation.input.right` | list |
| 输入框下方独立一条 | `conversation.input.dock` | list |
| 输入框上方浮层 | `conversation.input.overlay` | list |
| composer 外层（可包住整个输入框） | `conversation.composer` | chain |
| composer 条 | `conversation.composer.bar` | single |
| composer 下方 | `conversation.composer.dock` | list |
| 权限位（可吃掉「完全权限」） | `conversation.input.permission` | single |
| 计划位 | `conversation.input.plan` | single |
| 模型位 | `conversation.input.model` | single |
| 活动位 | `conversation.input.activity` | single |
| 会话标题栏·动作区 | `conversation.session.header.actions` | list |
| 会话标题栏·工具区 | `conversation.session.header.utilities` | list |
| 会话标题栏·右上角 | `conversation.session.header.corner` | single |
| 整个会话头 | `conversation.header` | single |
| 首屏 hero 选项行 | `conversation.hero.options` | list |

关键事实：`list` / `single` / `chain` 三种 slot 的 `inject` 入参形状不同；换 slot 只改 `lib/client.js` 的 `apply()` 一行 + `order`/入参形状，host 侧锁逻辑（`state.js` / `rpc.js` / `index.js`）只认 `sessionId`，不关心按钮画在哪，一行不用动。

## 2. 第一轮落点：`conversation.input.left`，order 25

用户最初要求「放在 AI 控制电脑旁边」，实现照做：pill（`+ / 完全权限 / AI 控制电脑` 右侧的「自动」）渲染成功、浮层可点开（场景 0/3、自动、写代码、写插件、做视频、做 PPT）。**说明 slot 名与注册没问题，分歧只在位置**。

## 3. 第二轮：用户要的是「像打开应用程序一样」的居中弹窗

用户的「图二」并非界面区域截图，而是上一轮回复正文的截图，因此「图二那个区域」无法指认。追问一轮后用户澄清：**点击「自动」后，屏幕正中弹出一个窗口**，即第一选择是居中 modal；第二选择才是「小框贴自动按钮旁」。

最终实现（只改 `lib/client.js`）：

- CSS 一行决定定位：`.sr-pop{position:fixed;inset:0;margin:auto;...}` —— 视口内恒定居中；宽高由内联 `width/height` 给，所以拖右下角改尺寸时中心不动（`transform:translate(-50%,-50%)` 会拖着跑，弃用）。
- 删除 `openPop()` 里按 `pillRef.getBoundingClientRect()` 算 `left/top` 的约 10 行（含视口边界夹取）；`getBoundingClientRect` 在 `ScenePill` 内零命中。
- 渲染处只保留 `width` / `height`，去掉 `style.left/top`。
- 保留：右下角 `resize:both` 拖拽改尺寸、尺寸记忆于 `localStorage["dsh-skill-router-popbox"]`、点外部关闭、Esc 关闭、点「自动」按钮本身不关闭、入场动画 `scale(.96)→1` 0.14s。
- **未加遮罩**：用户比照「打开应用窗口」，应用窗口不带半透明遮罩；需要时再套一层 `rgba` 全屏。
- 弹窗主体样式：`z-index:2147483000`、`min-width:220px / min-height:170px / max-width:520px / max-height:70vh`、全部颜色与圆角走 `--dsw-*` token（`--dsw-alias-bg-layer-2`、`--dsw-elevation-prominent`、`--dsw-radius-lg` 等）。

协作教训：用户说「图 X」时先确认指的是**界面元素**还是**弹窗形态/位置**；截图是回复正文截图时应直接说明无法指认并请其圈图，不要猜着改代码（本次因误判为「界面区域」多花了一轮）。

## 4. 测试与验证

- 新增 [`_router_test/popover.test.mjs`](_router_test/popover.test.mjs) 5 条，锁住这次的要求：居中实现不靠 left/top 坐标；不再按 pill 屏幕位置算坐标；resize 与入场动画仍在；尺寸仍记忆在 localStorage；点外与 Esc 仍可关闭。
- 全量 **391 项 0 挂**：lock 32 · e2e2 39 · groups 18 + groups.e2e 17 · categories 27 + rpc 21 · catautofill 18 + rpc 25 · translate 29 + rpc 24 · scenes 23 · autofill 14 · reinject 18 · wire 12 · layout 21 · limit 5 · estimate 6 · judge 6 · test 31 · popover 5。
- `e2e.mjs` 是 groups 时代的旧套件，7 个用例挂在已被 `e2e2.mjs` 取代的逻辑上，长期未修，**不计入**上述统计，避免把旧失败当回归。
- 测试器行为坑：`test.test.mjs` / `e2e2.test.mjs` 这类按 `*.test.mjs` 直接拼名的 runner，遇到只有 `test.mjs` / `e2e2.mjs` 的套件会 `MODULE_NOT_FOUND`（rc=1 但 0 断言），看 pass/fail 为 0 时要读 stderr 再判断。

## 5. 生效条件（关键）

改的是 `lib/client.js`（浏览器侧 bundle），**rebuild 只在 DSH 启动时发生，刷新页面不会重新打包 → 必须重启 DSH**。

重启后验收路径：点「自动」→ 应在屏幕正中弹出 → 选「写代码」→ 发一句「弄一下」→ 日志出现
`{"decision":"inject-locked","reason":"locked-default","scene":"写代码"}` 即通。

兜底：若仍不居中，说明祖先容器的 `transform` / `filter` 劫持了 `position:fixed` 的定位基准（Web 已知行为），改用 `createPortal` 把弹窗直接挂 `document.body`，一次性解决。

## 6. 同步与配置复核

- `sync-sources.mjs` 输出「文件 20 个，写入 20，hash 相同 20」，目标目录最后写入 `2026-11-21T12:05:53.919Z` —— 改完 client 侧必须重跑，保证 `plugin-sources` 与运行副本一致。
- 配置 6 路径复核全部落回 `C:/Users/XYD/.dsh/skills-manager/`：`router-hits.jsonl`、`router-state.json`、`aliases.learned.json`、`scenes.json`、`categories.json`、`groups.json`；参数 `sceneLimit 3 / judgeTimeoutMs 8000 / reInjectAfter 10 / reInjectMaxTokens 16000`（与 85bc238d 的污染事故呼应：任何跑测试的 pass 之后都要复查这 6 个路径没被临时目录顶替）。
- 技术约定（用户明确要求，跨轮沿用）：样式一律 `--dsw-*` token；UI 改动需同步 host 与 client 两侧（本次 host 无需改，但仍按约定核对）。
