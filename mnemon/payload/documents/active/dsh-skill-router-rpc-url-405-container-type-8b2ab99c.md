---
id: "8b2ab99c-4dba-4afc-b108-f9733069293d"
title: "dsh-skill-router 面板排障：RPC 相对 URL 致 405、container-type 宽度塌陷、场景配色与容器宽度收列"
description: "记录 dsh-skill-router 面板两次真机故障的根因与修法：DSH 内置 rpc.call 用相对 URL 导致 405（改为绝对 URL 自建 fetch）、container-type:inline-size 让 .sr-main 作为 flex 子项宽度塌到 0（改用 ResizeObserver + data-narrow）、六色调场景配色与交互细节、host 端改动需重启而 client 端仅需刷新，以及 Windows 下 /tmp 被解析成 C:\\tmp 的坑。"
status: "active"
created_at: "2026-11-15T13:52:13.385Z"
updated_at: "2026-11-15T13:52:13.385Z"
content_hash: "e8b0eb0ab66832e6aa3c7167b5a2536f44a8043bcc7fefecc2fe0e84014bf71c"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
session_ids:
  - "mnemon-run-v1-61438c2b-e464-442e-888c-c7ece3c20cf2"
memory_body_ids:
  []
---

# dsh-skill-router 面板：两次真机故障的根因与修法

承接 [`00263619`](00263619-c30c-4a70-ab8e-9652b99b1a55)（scene-save 建改合一 / scene-delete / catalog）、[`041c482c`](041c482c-9f38-44bc-8613-5b8b1c9367fc)（client.js 与 rpc.js 一期落地）、[`3cd82fad`](3cd82fad-e917-4b4e-9f11-324db5afcae9)（重启后验收）。本文只记用户在面板上撞到的两类真机故障，以及随后为「配色 / 比例 / 互动」做的一版视觉改造。

## 1. 405：DSH 内置 rpc.call 发的是相对 URL

**现象**：面板所有请求 405，但 host 日志明确打出 `已注册 channel /dsh-skill-router`。

**证据链**（判定「路由没问题、是路径拼错」的关键）：
- 直接 `POST /dsh-skill-router/ping` → **401**（401 = 路由存在但要鉴权，说明注册成功）
- `POST /nope/nope` → **405**，`GET /nope/nope` → **404**：405 正是「POST 到不存在的静态路径」的标准响应

**根因**在 DSH 自己的客户端实现 `src/client/rpc.ts:47`：
```js
const route = `${channel}/${endpoint}`.slice(1)   // 去掉开头斜杠 → 相对路径
```
页面不在根路径时，浏览器把这个相对 URL 拼到当前目录后面，于是请求打到 SPA 的静态资源路径。

**修法**（`lib/client.js`）：弃用 `connection.rpc.call`，自己发绝对 URL，5 处调用全换：
```js
const url = `${window.location.origin}/dsh-skill-router/${endpoint}`;
fetch(url, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ type: "client-request", rpcId, method: endpoint, payload }),
  credentials: "same-origin",
});
```
并把报错信息改成带**实际请求 URL + 页面 URL**，下次拼错一眼可见。

## 2. 页面「一片空白 / 字竖着排」：container-type 把 flex 子项宽度压到 0

**现象**：给面板加了一版配色后，表格整体塌成最左侧一条，右侧大片空白，用户当场炸了。

**根因**：给 `.sr-main` 加了 `container-type: inline-size`。该属性会让元素成为尺寸容器、宽度不再由内容撑开；而 `.sr-main` 同时是 flex 子项且带 `min-width: 0`，结果宽度塌到 0，每列被压成约 10px，文字竖排。

**修法**：
- 删掉 `container-type` 和全部 `@container` 查询（本次改动后计数 0）
- 改为 `ResizeObserver` 量**容器自身**宽度（侧边栏宽度 ≠ 窗口宽度，量 window 是错的），写 `data-narrow="1"|"2"`
- CSS 按档位收列：`<620px` 藏「触发说法 / 最近」两列，`<460px` 再藏「命中」，并收窄 `.sr-q`、`.sr-ribbon`/`.sr-seg-lbl`
- 负 margin 必须跟着 padding 一起变：原写死 `-24px`，窄屏 padding 变 14px 时会溢出 10px，改为 `.sr-main-wrap[data-narrow="1"]{margin:-16px -14px -32px}` 与 `.sr-main[data-narrow="1"]{padding:16px 14px 32px}` 成对出现

## 3. 配色与互动（一版视觉改造）

- 每个场景按名字哈希落到 6 个稳定色之一：`sr-tone-0 … sr-tone-5`（青/蓝/紫/粉/橙/绿），同名永远同色；名字前小圆点带光晕
- 选中态（如「做PPT」）：整行背景染色 + 左侧 2px 色条 + **场景名文字本身变该色** + 技能 chips 边框与底色跟随
- 悬停：行背景提亮，chips 边框渐变为该场景色
- 概览四张卡各带左侧色条，数字用该色
- 过渡统一 .13–.15s；抽屉从右侧滑入；按钮按下 1px 下沉；抽屉宽 `min(380px, 48%)`，不再硬占 380px
- tab 行可横向滚动，窄屏不换行挤压

## 4. 生效路径：host 改重启，client 改刷新

- 改 `lib/rpc.js`（host 端 endpoint）→ **必须重启 DSH 进程**，无 watcher，不重启面板里还是旧 endpoint（点「新建场景」会直接报错）
- 只改 `lib/client.js`（渲染/样式）→ 刷新页面即可；若刷新无变化，说明 client 包缓存了旧文件，仍需重启一次
- 每次改完同步 16 个文件到 `plugin-sources`，用 hash 全等校验（16/16 相同、不同 0），并跑语法检查

## 5. 环境坑

- 在 Windows 上 `node -e` 里写 `/tmp/sess/x.js` 会被解析成 `C:\tmp\sess\x.js` → ENOENT；**必须写全 `D:/tmp/sess/x.js`**

## 6. 未完成 / 下一步

- 用户要求「去网上搜一下」参考做真正的视觉设计；当前骨架照抄 `dsh-mnemon`、只调了 token，没有做过视觉设计，这一轮被明确点名为问题
- 场景侧手动增删已通（建/改/删 + catalog 下拉 + 说法增删即刻写盘）；技能条目本身的手动登记仍未做
