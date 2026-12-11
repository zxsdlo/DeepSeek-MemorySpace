---
id: "54f4868a-c259-4317-b7c6-0944e630c390"
title: "Agent Loop Guard 0.3.6 遥测 403 根因：requestRejection 不存在 + 桌面版 forwardWebRequest 删头"
description: "第三方插件遥测/检查更新请求在 DSH 桌面版恒失败的完整证据链（插件二次校验退回 sec-fetch-site 分支）、三处证伪要点与待确认修复方案。"
status: "archived"
created_at: "2026-11-26T13:53:42.813Z"
updated_at: "2026-12-11T13:27:49.148Z"
content_hash: "ee1bab06f7404e1da4d1d80685120ef8710cda5977dc387414ccdc150f410d23"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-c9a258ab-b618-44ab-a7be-51a4548b3012"
memory_body_ids:
  - "default"
---

# Agent Loop Guard 0.3.6 遥测 403 根因定位

状态：**根因已定位，修复方案已提，尚未动任何文件**（等用户对 Q1–Q4 拍板）。触发语：用户只说了「修复一下」。

## 1. 现象

`@goodandready/dsh-agent-loop-guard` 0.3.6 在 DSH 桌面版里报「获取遥测数据失败」。插件自带 `plugin-updater.js` 与「已是最新版本」标记，说明它会自更新。

## 2. 证据链（全部来自本机文件）

关键文件在 profile 目录（**工作区之外**，不能作为 sourcePaths 登记）：
`C:\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard\lib\{client.js,plugin-updater.js}`；桌面版 `lib/main.js` 位于 `D:\DeepSeek Harness\resources\app.asar`。

| # | 位置 | 事实 |
|---|---|---|
| 1 | 插件 `lib/client.js:296` | 遥测请求为 `fetch('/api/@goodandready/dsh-agent-loop-guard/telemetry')`；非 2xx 时 `client.js:308-310` 打出「获取遥测数据失败」 |
| 2 | 插件 `lib/plugin-updater.js:51-68` | 宿主侧校验顺序：先取 `conn.requestRejection`；**取不到就退回**「回环地址 + `sec-fetch-site` ∈ {same-origin, none}」 |
| 3 | `app.asar`（扫 8509 个 <3MB 的 JS） | `requestRejection` 命中 **0 次**。connection 服务真实暴露的是 `admit()` / `isTrustedRequest()` / `authentication` |
| 4 | 桌面版 `lib/main.js` 的 `forwardWebRequest(request, hostUrl, hostCookie)` | GUI 不从 `http://127.0.0.1:55566` 加载，而是自定义协议 `dsh-app://app/`；`/api/...` 由该函数转发，转发前**显式删除 `host`、`origin`、`cookie`、`sec-fetch-site`**，再塞回 `cookie` |
| 5 | 合成结论 | 插件收到的是**没有 `sec-fetch-site`** 的请求 → 第 2 步退回分支恒 false → 403 → 前端报错 |

旁证：`curl http://127.0.0.1:55566/api/...` 得到 **401**（不带 cookie 时 web server 的 authorize 层正常表现），说明路由本身通，问题只在插件自己的二次校验。

## 3. 三处必须承认的不确定点（自查）

1. **403 是推断，未抓到实际响应。** 依据是代码链 + `forwardWebRequest` 删头；没在渲染进程看到状态码。→ 修完必须实测（红字消失 + 端点返回 JSON）才能宣布修好。
2. **`requestRejection` 扫描范围有限。** 只扫 app.asar 内 <3MB 的 JS；若插件从 profile 的 node_modules 拿到别处注入的同名方法，结论会变。已核实 profile 里没有 dsh-connection 独立副本，风险低，仍标注。
3. **改的是第三方插件源码，升级即被覆盖。** → 需要幂等补丁脚本，沿用 `_tmp_purge` 先例。

## 4. 修复方案（按优先推荐）

1. 改 `lib/plugin-updater.js` 校验：`requestRejection` → `admit()` → 回环地址 + `host` 头端口等于 webServer 端口（对齐官方 `isTrustedApiRequest` 判据），去掉对 `sec-fetch-site` 的硬性依赖。
   - 不选：往 app.asar 补 `requestRejection`（升级即失效，`admit()` 才是真实存在的等价 API）。
   - 不选：只要回环就放行（同机任意本地进程都能读遥测）；也不选「保留 sec-fetch-site 但缺失时放行」（形同放开）。
2. 幂等补丁脚本 `_tmp_loopguard\fix-telemetry-auth.mjs`：带备份、可重复跑、自动检测 already patched。
3. 重启 DSH 实测：端点返回 JSON、页面红字消失、顺带确认「检查更新」正常。
4. **连带覆盖 `/update`**：`client.js:278` 走同一套校验，很可能同样 403（只是没人点）。同一处函数，改一次两边受益。

## 5. 复用要点

- 桌面版任何走 `dsh-app://app/` 的相对 `/api/` 请求，到达插件时都**没有 `sec-fetch-site`，且 `origin` 已被清理**；插件若按「浏览器同源请求」判据做鉴权，在桌面版必然 403。诊断「第三方插件只在桌面版报错」，先查 `forwardWebRequest`。
- 判断插件依赖的 DSH API 是否存在，用「全量扫 app.asar JS 片段计数」比读文档可靠（本例 0 命中即证伪）。
