---
id: "07072aa4-a37c-4325-9fed-9837dc923a93"
title: "dsh-mattpocock-skills-deck 折叠条点击异常的根目录键取证记录"
description: "dsh-mattpocock-skills-deck 折叠条点击仍收起的代码链路、离线复现及尚未确认的运行时分支"
status: "active"
created_at: "2027-01-01T15:14:06.654Z"
updated_at: "2027-01-01T15:14:06.654Z"
content_hash: "bbd27fa1d6253f3686e050d7dbfa379a2c5b310e60405b6763c7e05168520091"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-5f168d6c-d079-4c41-9a96-67556ba85916"
memory_body_ids:
  []
---

# 排查记录：dsh-mattpocock-skills-deck 折叠条点击后仍收起

调查对象：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-mattpocock-skills-deck`（1.9.0-beta.33）。本轮只做取证和离线复现，未修改插件，也未取得真实渲染进程日志。

## 已确认

- 插件为普通目录安装，版本 1.9.0-beta.33；通过同一套 Electron 运行时调用插件的更新查询时，npm registry 返回最新为 1.9.0-beta.33，`api.github.com` 连通。因此已留存的 `check-failed` 是瞬时失败记录，不能据此判断安装损坏或确有新版。
- 工作区设置 `C:\Users\XYD\.dsh\mattskillsdeck\settings.yaml` 完好可解析；该工作区记录为 `statusBar: show`、`deckTools: "on"`。
- 点击链路：`lib/client.js:48950` 的展开处理，在工具未关闭时调用 `setDeckStatusBar(st.cwd, true)`，忽略返回值。
- 写路径：`lib/client.js:21047` 的 `setViewFlagValue` 先取 `viewFlagWriteKeyOf(cwd)`；为空时记录 `settings.toggle {ok:false, reason:"no-root"}` 并返回 `false`。
- key 来源：`lib/client.js:20328` 的 `viewFlagKnownRootOf` 只认 `st.sessionWorkspaceRoot` 或 `wsKeyOf(cwd)` 能查到的根；读路径 `viewFlagOf`（约 `:20639`）也依赖同一个 key。空 key 会读不到 `statusBar: show`，`deckStatusBarOf` 因而回落为 `hide`。
- 离线从产物抽取上述函数、在 Node 中运行：设置已加载（`status=ready`），当 `sessionWorkspaceRoot` 为空且 `workspaceRootByCwd` 无该 cwd 记录时，`viewFlagDocKeyOf(cwd)` 返回 `""`，`deckStatusBarOf(cwd)` 返回 `"hide"`；调用 `deckDoorExpand` 后出现 `settings.toggle {flag:"statusBar", value:"show", ok:false, reason:"no-root"}`，且没有保存设置请求。与界面表现吻合。

## 未确认

- `sessionWorkspaceRoot` 来自宿主 `wf.cwd` 的响应；本轮未读到真实渲染状态，不能断定运行时确实走了空 key 分支。可能是根解析为空，也可能是 `wf.getSettings` / `wf.cwd` 请求失败。
- DSH 调试端口未开放；本机 `127.0.0.1` 的 50481–50483 返回 401。插件 debug 日志关闭，已有日志目录未见当天运行记录，因此缺 `settings.toggle`、`wf.cwd` 的运行时证据。

## 下一步取证与候选修法

1. 取得点击时的控制台或插件 debug 日志：出现 `settings.toggle … reason:"no-root"` 指向根解析为空；出现 `host.call.fail` 且方法为 `wf.getSettings` / `wf.cwd`，则查宿主会话服务或主目录能力。
2. 只在确认是 `no-root` 后考虑修客户端：让 `setViewFlagValue` 在根为空时退回原始 cwd 作 key（读路径 `viewFlagEntryKeyOf` 已能按归一化路径匹配记录），并让失败在状态栏可见。宿主请求失败的情况不由此补丁覆盖。
3. 修改后用真实点击、设置回读和回滚副本验证；本轮尚无修复可验收。
