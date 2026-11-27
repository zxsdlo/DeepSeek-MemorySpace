---
id: "1b7c1d24-6693-47d0-a369-aee3fc114e2e"
title: "Agent Loop Guard 0.3.6 遥测 403 修复落地记录：断链补丁、14 项鉴权自测、pnpm 覆盖边界与回退"
description: "0.3.6 遥测 403 修复的 as-built 结果：最终 sha、仅断链 plugin-updater.js、鉴权判据实现、14/14 自测与重启后界面对照、pnpm install 保留 / --force 覆盖的实测结论、三项未验证与一步回退命令。"
status: "active"
created_at: "2026-11-26T14:05:50.965Z"
updated_at: "2026-11-26T14:05:50.965Z"
content_hash: "55b4a3f3fd526c432dfa0e1d50537d523069e386a3d36cd27df238ef637a7fe8"
source_paths:
  - "_tmp_loopguard/fix-telemetry-auth.mjs"
  - "_tmp_loopguard/patch-state.json"
  - "_tmp_loopguard/test-telemetry-auth.mjs"
  - "_tmp_loopguard/test-guard-core.mjs"
  - "_tmp_loopguard/backup/0.3.6/plugin-updater.js"
session_ids:
  - "mnemon-review-v1-3284c526-c264-4f3e-97e5-6080c589a591"
memory_body_ids:
  []
---

# Agent Loop Guard 0.3.6 遥测 403 修复落地记录（as-built）

状态：**已打补丁，已重启，界面已复测通过**。根因见 `54f4868a-c259-4317-b7c6-0944e630c390`，补丁契约（可改/禁改清单、行号）见 `1685a158-d727-40ee-9a66-7e1aa535a917`，pnpm 覆盖机制见 `3a3c5e8a-92e8-48cd-b96f-16a9d53ab3ba`。本文只记录「实际改成了什么样 + 实测到了什么」。

## 1. 最终落盘状态

| 项 | 值 |
|---|---|
| 包目录 | `C:\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard`（0.3.6） |
| 唯一改动文件 | `lib\plugin-updater.js`（其余 6 个 `lib\*.js` 未动） |
| sha256 | `DB9665535FC385B027B67F8E348BB7F27495C59D7EE8D269167BA9EDAD69B8F8` → `867DB395BE839C6684C0798828C3D11DF22BCFC3CE3A8E0825FAAADC34766196` |
| 差异规模 | 44 行 |
| store 污染 | 无：该文件 store-links=0（detached），pnpm store 副本 sha 仍为原值 `DB9665…` |
| 其余 6 文件 | `assistant-output-state.js`/`client.js`/`guard-helpers.js`/`guard-state.js`/`index.js`/`target-quota-guard.js` 均 store-links=1（与 store 同 inode，未触碰） |
| 标记 | `marker: 1`（幂等用） |

## 2. 补丁实现要点

- 新增 `telemetryHostFence()`：回环 socket + `host` 头为回环 + `host` 端口等于 webServer 端口，三者同时满足。
- `isTrustedTelemetryRequest`：**优先** `conn.isTrustedRequest(request)`，取不到实例才回落到 fence。
- POST 分支：仍强制 `x-dsh-loop-guard: 1`；`cross-site` 直接拒；`origin` 缺失（桌面转发器已删该头）放行；有 origin 则原样比对。
- 明确未动：`isTrustedUpdateRequest()`、`/update` 鉴权语义、`client.js` 前端、`guard-state.js`、`index.js`。前端改法因此不成立——问题不在 `!res.ok` 展示层。

## 3. 复测证据（全部本轮实测）

| 项 | 手段 | 结果 |
|---|---|---|
| 语法 | `node --check` | exit 0 |
| 鉴权判据 14 项 | `test-telemetry-auth.mjs` import 真实模块 | 14/14 PASS；桌面无 `sec-fetch-site` 的 GET、`[::1]`、POST 无 origin 均 true；端口不符/非回环/缺 host/外部 host/外部 origin/cross-site 均 false |
| 幂等 | 再跑一次 patch 脚本 | `RESULT: already patched, nothing to do.`，marker 仍 1 |
| 版本漂移 | `isolated\patched` 改 version 9.9.9 | exit 2：`marker present but package version changed (0.3.6 -> 9.9.9)` |
| 新版本未打 | `isolated\fresh` 改 0.3.7 | dry-run 判定「将打补丁」，exit 0 |
| 端到端遥测 GET | 重启后界面截图 `shot-05-telemetry.png` | 红字「获取遥测数据失败」→ 灰字「当前运行时段未检测到死循环违规。」= 200 + JSON 解析成功 |
| 路由与配置面 | 同页 16 个配置项 | 全部真实值（16/6/3/2/16384/todo_write/65536/4/3/6/8/12） |
| 计数·重置·振荡 | `test-guard-core.mjs` import 未改的 `guard-state.js` | PASS：全 0 → 2 次违规 `total:2` 且分桶正确 → reset 归零 → `detectOscillation` 返回 `{period:2,repeats:2}` |

## 4. pnpm 会不会冲掉补丁（实测，pnpm 11.28.5，隔离项目）

- 普通 `pnpm install`：**不覆盖**，marker 保留、sha 不变（`7ECA67…` 级隔离样例不变）。
- `pnpm install --force`：**覆盖**，marker 消失、sha 回原值。

推论：日常依赖安装安全；任何 `--force`/重装/整包升级后必须重打。补丁脚本自带 `--check`，重启前先跑，显示"将打补丁"再执行一次。

## 5. 仍未验证（不要当成已证实）

1. 桌面运行时 `conn.isTrustedRequest` 是否真拿到实例——只能进程内观测；但两分支在桌面场景语义等价，14 项已覆盖。
2. POST `/telemetry` 端到端——界面无「重置遥测」按钮，只有函数级 5 条断言。
3. 上游真升级是否覆盖——依据 `installExact()` → `plugin --profile desktop add` 整包替换，高置信未实测。
4. 风险推断项：「已是最新版本」可见性也可能受 `updateAvailable` 影响，`canAutoUpdate` 生效与否只是推断（`status()` 零改动、同 inode 已核实）。

## 6. 一步回退

```powershell
$pkg = "C:\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard"
Copy-Item "D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置\_tmp_loopguard\backup\0.3.6\plugin-updater.js" "$pkg\lib\plugin-updater.js" -Force
Remove-Item "D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置\_tmp_loopguard\patch-state.json"
```

已断链，写回不会污染 store；重启 DSH 后校验 sha 应回到 `DB9665…`。

## 7. 可复用方法论

- 判断插件依赖的宿主 API 是否存在：全量扫 app.asar 的 JS 片段计数（本例 `conn.requestRejection` 全库 0 命中即证伪），比读文档可靠。
- 改 third-party 插件前先 `fsutil hardlink list` 确认是 store hardlink，否则改动会回写污染 pnpm store；先 Copy+Move 断链再改。
- 「前端报错」先查后端状态码与删头行为（桌面 `lib/main.js` 的 `forwardWebRequest` 删掉了 `host/origin/cookie/sec-fetch-site`），不要先改 UI。
