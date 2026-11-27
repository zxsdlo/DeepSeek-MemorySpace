---
id: "3d8167fa-fbb3-4b4c-b8f2-30000f467125"
title: "dsh-skill-router 场景弹窗贴「自动」按钮：JS 坐标三次失败 → CSS 结构定位定稿与四分支兜底"
description: "记录场景选择弹窗从视口居中改到贴「自动」按钮的四轮迭代：8 层父容器爬升取输入框锚点、直接读 pill rect 算 left/bottom 均偏移约 300px，最终删掉全部 JS 坐标、改为 .sr-pill-wrap 相对定位 + .sr-pop 绝对定位 left:0/bottom:calc(100%+6px)；含测试零命中断言清单、394 项验收、20 文件同步与重启 DSH 要求、createPortal 四分支兜底。"
status: "active"
created_at: "2026-11-21T12:30:37.624Z"
updated_at: "2026-11-21T12:30:37.624Z"
content_hash: "5bd7e7b36b51b6495983f981192dd63920fa63389dbe89050dbf6da646e46283"
source_paths:
  - "node_modules/dsh-skill-router/lib/client.js"
  - "_router_test/popover.test.mjs"
  - "sync-sources.mjs"
  - "plugin-sources/dsh-skill-router"
session_ids:
  - "mnemon-review-v1-fea51b06-5328-4af5-9808-ad02c55420af"
memory_body_ids:
  []
---

# dsh-skill-router 场景弹窗：从 JS 坐标到 CSS 结构定位的定稿

承接 [`00d88820`](00d88820-cd49-4277-a059-f67964b04072)（场景选择器 slot 落点裁决、居中弹窗 `inset:0 + margin:auto`、391 项验收）。本文记录该文之后的三轮返工：用户要求弹窗「放到红框位置、在自动旁边、底边不超过对话框」，前两次用 JS 算坐标全部偏移，第三轮彻底改为 CSS 结构定位。

## 1. 三轮演进与失败根因

| 轮次 | 做法 | 结果 |
|---|---|---|
| 2 | 从「自动」按钮往上爬最多 8 层父节点，取第一个 `height >= pillH+10 && height <= 460 && bottom >= pillBottom-1` 的容器当锚点（意图是输入框上沿） | 弹窗被推到输入框上方，离按钮更远；用户「离自动的距离有点太远了」 |
| 3 | 直接读 `pillRef.current.getBoundingClientRect()`：`left = clamp(pillLeft)`、`bottom = vh - pillTop + 6` | 仍偏，实测弹窗 x≈1100 而按钮 x≈810，差近 300px；用户「你这次还是改错」 |
| 4（定稿） | 删除全部 JS 坐标计算，弹窗改为按钮同一容器的**绝对定位子元素** | 394 项 0 挂，等待重启真机验收 |

关键诊断：**`pillRef` 拿到的 rect 与屏幕上按钮的真实位置不是同一回事**（ref 可能挂在别的节点，或取值时机不在布局完成后）。因此「用 JS 测量再算位置」这条路在本插件里不可验证——此后任何位置修复都不再引入坐标数字。

曾被误删的中间逻辑值得记住：第 2 轮的父容器爬升是助手自己加的，它把弹窗顶到输入框上方，直接违反「底边不超过对话框」；最终版测试专门断言 `anchorTop` 零命中，防止回潮。

## 2. 定稿实现

CSS：

```css
.sr-pill-wrap{position:relative;display:inline-flex;align-items:center}
.sr-pop{position:absolute;left:0;bottom:calc(100% + 6px);}
```

渲染结构（client.js 的 `ScenePill`）：

```js
h("span", { className: "sr-pill-wrap" },
  h("button", { ref: pillRef, className: "sr-pill", ... }, ...),   // 「自动」
  open && box ? h("div", { ref: popRef, className: "sr-pop", style: { width, height } }, ...) : null,
)
```

- `left:0` = 对齐容器左沿；`bottom:calc(100% + 6px)` = 底边落在容器上沿外侧 6px。位置由布局引擎计算，无数字可写错。
- 内联只剩 `width` / `height`；尺寸记忆在 `localStorage` 的 `dsh-skill-router-popbox`。
- 保留：右下角把手拖拽改尺寸、点外面关闭、Esc 关闭、点「自动」按钮本身不关闭、入场动画 `scale(.96)→1` 0.14s。
- **不加遮罩**：用户要的是「像打开一个应用程序」，应用窗口无半透明遮罩。
- 唯一剩余 JS 只算高度防顶出屏幕：`room = Math.max(150, (pillRect?.top ?? vh - 96) - 32)`，`height = Math.min(saved?.h ?? 268, room)`；算错只影响高度，不影响位置。

删除的旧代码：`openPop()` 里 10 行按 `getBoundingClientRect()` 算 `left/top` 并夹取视口边界、渲染处 `style:{left, top}`；`ScenePill` 内 `getBoundingClientRect` 现为零命中。

## 3. 测试锁（`_router_test/popover.test.mjs`，5 条）

```
✔ 弹窗是绝对定位子元素，位置只由 CSS 决定     （inset:0 / margin:auto 零命中）
✔ 容器是 relative 的定位基准                   （.sr-pill-wrap position:relative）
✔ JS 不再算 left/bottom 坐标                   （box.left / box.bottom / left:`${box.left}` / bottom:`${box.bottom}` 全零命中；anchorTop 零命中）
✔ 宽度与高度仍然走内联尺寸
✔ 尺寸记忆与关闭方式都还在
```

全量 `394 项 / 0 挂`。`_router_test` 套件分布（该轮实测）：`e2e2` 39 · `lock` 32 · `translate` 29 + rpc 24 · `categories` 27 + rpc 21 · `scenes` 23 · `groups` 18 + `groups.e2e` 17 · `catautofill` 18 + rpc 25 · `reinject` 18 · `autofill` 14 · `wire` 12 · `layout` 21 · `popover` 5 · `limit` 5 · `estimate` 6 · `judge` 6 · `test` 31。

踩坑记录：批量 runner 早期按 `<name>.test.mjs` 拼路径，实际文件是 `e2e.mjs` / `e2e2.mjs`，首轮出现 `MODULE_NOT_FOUND ... _router_test\test.test.mjs` 与 `e2e2.test.mjs`，rc=1 且 `.e` 有栈、`.o` 0 行——文件名映射问题，不是代码问题。`e2e.mjs` 是 groups 时代旧套件，7 例常挂，已被 `e2e2.mjs` 取代，不计入验收口径。

## 4. 交付与生效流程

- 部署位置：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\lib\client.js`；真源为工作区 `plugin-sources/dsh-skill-router`。
- 同步：`node sync-sources.mjs` → **20 个文件，写入 20，hash 相同 20**（如 2026-11-21T12:28:38.634Z 一轮）。
- 配置 6 路径复核全部落在 `~/.dsh/skills-manager/`：`router-hits.jsonl`、`router-state.json`、`aliases.learned.json`、`scenes.json`、`categories.json`、`groups.json`；调参现值 `sceneLimit 3 | judgeTimeoutMs 8000 | reInjectAfter 10 | reInjectMaxTokens 16000`。
- **改 `lib/client.js` 必须重启 DSH**：rebuild 只在启动时发生，刷新页面无效。验收前先比对进程启动时间与 client.js mtime。

## 5. 重启后仍不对时的四分支（用户只需报一句，无需描述位置）

| 现象 | 病因 | 修法 |
|---|---|---|
| 弹窗贴按钮但被切掉一截 / 完全看不见 | 某个父容器 `overflow:hidden` | 改 `createPortal` 挂到 `document.body`，脱离所有父容器 |
| 弹窗在按钮上方但左右差几十像素 | 按钮有 padding，`left:0` 对齐外框 | 加固定微调 `left:-28px` 一类，由用户报「偏左/偏右 + 大致像素」 |
| 还是飞到屏幕中间或右边 | 新 bundle 未加载 | 查进程启动时间 vs `client.js` mtime，属 rebuild 未发生 |
| 四分支都试过仍不对 | slot `conversation.input.left` 父容器布局与假设不符 | 把场景选择挪到自控容器（面板顶部），避开他人 CSS |

## 6. 桌面取证的可用手段

本轮用 Windows-MCP 量坐标：`dsh-windows-mcp 0.2.11`，托管的 `windows-mcp v0.8.9`，18 个 `mcp__windows__*` 工具（`Snapshot`/`Screenshot` 需先调 `windows_desktop` 才显形），computer use 仅本会话有效、不落盘。1920×1080 下 `Screenshot` 返回缩放系数 1.333333（图像像素 ×1.3333 = 屏幕坐标），截图存 `_ui_check/`（`now.png`、`inputbar.png`）。该轮实测「自动」按钮上沿≈983、输入框上沿≈915 —— 但这些测量值后来被证明与 `pillRef` 在运行时取到的值不一致，只能在无 ref 可用时解释截图像素。
