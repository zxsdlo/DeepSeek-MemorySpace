---
id: "1685a158-d727-40ee-9a66-7e1aa535a917"
title: "Agent Loop Guard 0.3.7 遥测鉴权补丁实施面：复用 connection.isTrustedRequest、POST 一并放宽、不可触碰清单与断链幂等"
description: "dsh-agent-loop-guard 0.3.7 遥测/更新接口 403 的代码级补丁契约：可改与禁改函数清单（含行号）、优先复用 DSH 官方 isTrustedRequest 与回环兜底、POST 分支必须同步放宽、Copy+Move 原子断链、内容标记幂等、重启生效与残余不确定项。"
status: "active"
created_at: "2026-11-26T13:59:02.950Z"
updated_at: "2026-11-26T13:59:02.950Z"
content_hash: "5f2a696fc9729595baec073b4d0f5da6d3c9b84454cbbdea17c29c3cbc840c98"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-50fca2dc-bdfa-4c53-96f8-68324ac52160"
memory_body_ids:
  []
---

# Agent Loop Guard 0.3.7 遥测鉴权补丁实施面

状态：**静态分析完成，尚未改动任何文件**（等用户对修订版方案点头；原计划是用户口头「修复一下」触发）。
关联：根因链见 `54f4868a-c259-4317-b7c6-0944e630c390`；更新链路 / pnpm store 硬链接 / 补丁重生效流程见 `3a3c5e8a-92e8-48cd-b96f-16a9d53ab3ba`。本文只补两者都未覆盖的一层：**0.3.7 上到底改哪几行、哪些行绝对不能碰、怎么验**。

## 1. 目标文件与唯一调用点

- 补丁目标：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard\lib\index.js`
- 待替换函数：`isTrustedTelemetryRequest`，全仓**只有 `index.js:370` 一个调用点**（已 grep 确认），影响面就是 `GET/HEAD/POST /api/@goodandready/dsh-agent-loop-guard/telemetry`。
- 遥测数据源 `state.getTelemetry()`（`index.js:379`）不接收 request，`guard-state.js` 与本次改动无关。
- 注册方式：`ctx.inject(['webServer'], …)` → `wctx.webServer.register({ kind: 'exact', path })`（`index.js:351-405`），更新路由在 `:353-362`，遥测路由在 `:364-405`。

## 2. 可改 / 禁改清单

| 目标 | 处理 | 依据 |
|---|---|---|
| `isTrustedTelemetryRequest`（index.js） | **改** | 唯一 403 产生点 |
| `installExact()`（`plugin-updater.js:356-396`） | 不改 | 只读 `target.cliEntry / target.profileName / runtime()`，与鉴权无调用关系 |
| `status()` 的 `canAutoUpdate` 分支（`plugin-updater.js:330-343`） | **绝对不碰** | 该处另有独立 `requestRejection` 判断。桌面下 `canAutoUpdate=false` 才让更新按钮不出现；为「一致性」改它会翻成 true，凭空多出一个必然失败的按钮 |
| `isTrustedUpdateRequest`（`plugin-updater.js:88-116`） | 不改 | 桌面下更新按钮本就不该存在，改它只扩大影响面 |
| `client.js` | 不改 | `:278`、`:296`、`:365-366`、`:380-381` 全是相对路径 `fetch`，浏览器自动带 cookie/Origin；问题在宿主侧 |
| `cordis.patch.yml` | 不改 | 插件灵敏预设走 `scope.set`（`client.js:317-346`），与 `lib\*` 无关 |
| `_tmp_loopguard\*` | 不改 | 工作区脚本，不被插件 `import` |

## 3. DSH 侧可复用的官方语义（关键修正）

- `connection.isTrustedRequest(request)` 公开可用：`dsh-client-connection/lib/index.js:423-426`，内部调 `isTrustedApiRequest(request, trustedHosts, carrier?.host, carrier?.protocol ?? 'http:')`。
- 判据原文 `:235-245`：`host` 必须存在且为回环名、trusted authority 或 bind 地址；`sec-fetch-site === 'cross-site'` 直接拒；**`origin` 缺失即放行**；`origin` 存在时要求与 `host` 同 authority（`:253-264`）。
- `admit()`（`:412-416`）先跑同一套 source policy 再走认证，`isTrustedRequest` 就是它的无凭据版本。
- webserver 侧：通配地址绑定在配置校验阶段就抛错（`webserver/lib/index.js:308`），`authorize()` 在 `:657-663`。
- 结论：**不要自己发明判据**。补丁写成「`ctx.reflect.get('connection')` 拿到 `isTrustedRequest` 就用它，拿不到再退回 `回环地址 + host 端口一致` 的自研兜底」，能少一处版本耦合。

## 4. 必须一并修的第二处

`plugin-updater.js:71-83` 的更新/重置判定要求 `origin` 与 `host` **同时存在**，而桌面转发（`forwardWebRequest`）会把 `origin` 删掉。只修 GET 的话：遥测能显示，「重置遥测」POST 仍 403 —— 半修状态比全坏更难查。POST 分支必须同步放宽到与 GET 同一判据。

## 5. 断链与写入方式

- 实测 `fsutil hardlink list` 只有两条：profile 路径 + `pnpm\store\v11\files\77\1072c736…`。**没有其他项目引用该 inode**，但仍不能原地改。
- 正确：`Copy-Item` 到同目录临时名 → 校验 → `Move-Item -Force` 覆盖回原路径（同卷 rename，原子）。不碰 store。
- 禁止：`Remove-Item` 后 `Write`（存在原路径空缺窗口）。
- 代价：ACL 与 mtime 变化；pnpm 内容寻址 store 不受影响。
- **额外风险**：即使不升级，只要对该 profile 跑 `pnpm install`，pnpm 可能按 store 内容重新硬链接，把补丁冲掉。触发条件不止「升级」。

## 6. 幂等与版本漂移

- 判据用**内容标记** `// [loopguard-telemetry-auth-patch v1]`，不用 sha（断链后 sha 必变）。
- 定位用**函数体结构**（如 `if (!isLoopback(request?.socket?.remoteAddress)) return false;` 的上下文），不用行号——0.3.7 里这段已挪位。
- 三态：无标记 → 打；有标记且版本一致 → 跳过；有标记但版本不一致 → 报错停机，不猜。

## 7. 生效与验证

- DSH 按 `package.json` 的 `dsh.profile.bundles` 加载插件，改完**必须完全重启 DSH**；ESM 模块缓存仍在，刷新页面无效。
- 验证：重启后 `GET /api/@goodandready/dsh-agent-loop-guard/telemetry` 返回 200（而不是 403）；再点一次「重置遥测」确认 POST 200；`typeof conn?.isTrustedRequest === 'function'` 决定走的是主路还是兜底。

## 8. 残余不确定项

| 项 | 为什么不确定 | 怎么验 |
|---|---|---|
| 桌面运行时 `ctx.reflect.get('connection')` 是否真拿到实例 | 静态只能证明有回退分支 | 补丁里双路兼容 + 重启后看 200 与走哪条分支 |
| `pnpm install` 是否**立刻**重新硬链接 | 依赖 pnpm 版本的内容校验行为，无实测条件 | 断链后备份，跑 `pnpm install --lockfile-only` 看标记是否还在（别在现役 profile 上试） |

## 9. 复用提示

探测 DSH 宿主实现时，直接猜 `resources\app.asar\dsh\node_modules\...` 路径会失败（asar 不可当目录读）。可行做法：先把目标文件从 asar 抽到临时目录（本例 `C:\Users\XYD\AppData\Local\Temp\cua_gate\webserver-index.js`、`connection-index.js`），再对它 `Select-String`。
