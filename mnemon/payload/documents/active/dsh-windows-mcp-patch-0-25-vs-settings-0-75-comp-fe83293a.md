---
id: "fe83293a-2f29-4b9e-bea4-c972348f9d9e"
title: "dsh-windows-mcp 桥接配置漂移修复：patch 0.25 vs settings 0.75 与 Computer Use 会话开关不落盘"
description: "desktop profile 里 dsh-windows-mcp 面板长时间「重启生效」且截图缩放不符的根因（cordis.patch.yml 机器写入块与 settings.json 不一致）、bridgeSettingsMatch 复核口径、备份回滚、managed toolchain 与 uv tool 两条安装路径辨析，以及会话级 Computer Use 授权只能人工点开的结论与未验证风险。"
status: "active"
created_at: "2026-11-18T13:38:10.432Z"
updated_at: "2026-11-18T13:38:10.432Z"
content_hash: "532393ca3ace9f819000bc2c10459340fe3a6cc991f26fc2dd8cf8efc863acdd"
source_paths:
  - "_tmp_probe/mcp-probe.mjs"
  - "_tmp_probe/verify.mjs"
session_ids:
  - "mnemon-run-v1-41143d88-649b-4ff7-9d13-2e3a17bddf28"
memory_body_ids:
  []
---

# dsh-windows-mcp 桥接配置漂移修复

场景：2026-11-18，desktop profile 上 dsh-windows-mcp（插件 0.2.11 / 上游 Windows-MCP 4.2.1，managed toolchain 0.8.9）报错，用户要求修好。结论是**插件本体与上游 server 都正常**，问题分两层：一处配置不同步（已修），一处会话级开关（只能人来点）。

## 根因：两份文件对同一个字段说法不同

| 文件 | 字段 | 值 |
|---|---|---|
| `C:/Users/XYD/.dsh/profiles/desktop/cordis.patch.yml`（机器写入块） | `WINDOWS_MCP_SCREENSHOT_SCALE` | `"0.25"` |
| `C:/Users/XYD/.dsh/dsh-windows-mcp.settings.json` | `screenshotScale` | `0.75` |

后果有两层：面板永远显示「重启生效」（`applied: false`），而且**重启后真正传给 server 的仍是 patch 里的 0.25**，settings 里的 0.75 只是界面上的数字。

机制（`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-windows-mcp/lib/`）：

- `settings.js:211` 起的 `readBridgeSettings()` 从 patch 文本里按 `PROFILE_BLOCK_BEGIN/END`（`dependency.js:37`）截出块，再用正则读回 `toolCallTimeoutMs`、`args` 里的 `--exclude-tools`、`WINDOWS_MCP_SCREENSHOT_SCALE`、`WINDOWS_MCP_SCREENSHOT_BACKEND`、`WINDOWS_MCP_DISABLE_FLASH`。
- `settings.js:251` `bridgeSettingsMatch()` 把读回值与 settings 归一化值逐字段比，缺省字段回落到 `BRIDGE_DEFAULTS`（`dependency.js:430`：timeout 120000、excludeTools `App,PowerShell,FileSystem`、scale 0.75、backend `auto`、disableFlash true）。
- `index.js:1087` `settingsView()` 用 `bridgeSettingsMatch(current, patchText)` 算 `applied`，并令 `restartRequired = !applied`。
- 写入侧 `index.js:1372` 附近：POST settings 后若 `bridgeSettingsMatch` 为真就直接返回、不再写 patch；为假则取 `view?.versions?.activeExecutable ?? windowsMcpExecutable()` 调 `writeBridgeOverride()`。**拿不到 executable 时只改了 settings、patch 保持旧值** —— 这是「面板数值对、实际生效值错」的典型断点。
- `dependency.js` 的 `bridgeEnvLine()` 只输出 settings 侧的值，`withBridgeOverride()` 先删旧机器块再追加新块，所以 patch 机器块是**纯派生数据**，除修字段外不该手改结构。

## 已修

把 `cordis.patch.yml` 里 `WINDOWS_MCP_SCREENSHOT_SCALE` 从 `"0.25"` 改为 `"0.75"`（同文件中 `lowScoreThreshold: 0.25` 属于别的插件配置，保留未动）。

备份：`cordis.patch.yml.bak-20261118-213651`（回滚即拷回）。

复核用插件自己的判定函数（`_tmp_probe/verify.mjs` 直接调 `bridgeSettingsMatch`）：

```
problems      : []
settings.bridge: {"toolCallTimeoutMs":120000,"excludeTools":["App","PowerShell","FileSystem"],"screenshotScale":0.75,"screenshotBackend":"auto","disableFlash":true}
patch block   : {"toolCallTimeoutMs":120000,"excludeTools":["App","PowerShell","FileSystem"],"screenshotScale":0.75,"disableFlash":true}
applied(match): true
```

`applied: true` = 设置与桥接行一致，重启后 0.75 会真的传给 server。

## 实测证据：上游链路是通的，报错文案不是异常

- `windows_mcp_doctor` → `verdict: configuration looks complete`；managed install v0.8.9；UIA 见到 4 个顶层窗口 / 4 个句柄 / 100% 缩放。
- 手写 stdio 探针（`_tmp_probe/mcp-probe.mjs`，直接 spawn `windows-mcp.exe serve --exclude-tools App,PowerShell,FileSystem`）：`Screenshot` 返回真 PNG base64；`Snapshot` 136ms 返回光标、`Desktop 1`、窗口树；`DisplayInventory` 4ms 返回 `1920x1080 @ scale 1.0`。
- `list_mcp_resources(server:"windows")` → `serverInfo: windows-mcp 4.2.1`，桥接进程存活。

所以 issue #607 那种「No windows found」在本机没发生；插件对话框里那段红字是**排查说明**，不是运行时异常。

## 仍需人来操作的一步：Computer Use 会话授权

doctor 输出 `computer use : OFF for this session — every mcp__windows__* tool is hidden from the model and denied at dispatch`，`ops_discover_tools` 也搜不到任何桌面工具。

这个开关按设计**只存在宿主进程内存、按会话记账、不落盘**（`lib/index.js:84` 附近；README「授权不落盘」），文件里写不进去。恢复方式是人在输入框左上方 Computer Use 胶囊点开：当前会话立刻得到 18 个工具，`defaultGrant: true` 已在 settings 里，新会话默认开启。

## 三个风险点（未全部验证，按需复查）

1. **patch 的 0.75 可能被插件下次启动重写回 0.25** —— 依据 `dependency.js:453` 的 `bridgeEnvLine()` 从 settings 取值（现为 0.75），但若面板再存一次而 `writeBridgeOverride` 拿到 null executable，就退回「只改 settings」。当前用 `bridgeSettingsMatch` 验过是 `true`；**下次从面板保存后是否会再断，未验证**。
2. **`~/.windows-mcp` 整个目录不存在**（doctor 显示 `absent`，`config.toml` / `server.log` / `start-server` 全无）。探针跑通说明 0.8.9 不依赖它；但 Settings 里点「重新下载」时安装器可能依赖该目录写日志。**未动、未验证**。
3. **`windows-mcp : not installed through uv tool` 属正常** —— doctor 明确本机走 managed toolchain（`C:/Users/XYD/.dsh/dsh-windows-mcp/toolchain/0.8.9/windows-mcp/Scripts/windows-mcp.exe`）。别去 `uv tool install`，装完会变两份，`activeExecutable` 可能指错。

## 复跑入口

- `_tmp_probe/mcp-probe.mjs`：MCP 全链路实测（spawn + initialize + tools/call）。
- `_tmp_probe/verify.mjs`：配置一致性（调 `bridgeSettingsMatch`）。

相关文档：插件清单/patch 写法契约见 `210758ed-6b28-4f71-93fe-c30e1ccbd78e`；官方补丁漂移的修法与备份习惯见 `1c0fcc15-ebd2-452a-b18a-e2c141952049`。
