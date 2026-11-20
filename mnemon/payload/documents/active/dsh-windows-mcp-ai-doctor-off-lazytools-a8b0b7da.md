---
id: "a8b0b7da-d6e1-4af1-938b-d05d069af57a"
title: "dsh-windows-mcp「AI 控制电脑」实测授权判定：doctor 的 OFF 是误报，真凶是 lazyTools 只放行入口工具"
description: "纠正上一份 patch 漂移文档中「Computer Use 会话开关只能人工点开」的结论：用 ControlStatus/Screenshot 与 pill 三重证据证明 grant 已开启，windows_mcp_doctor 的 OFF 源于 grantedFor 在 agent.session 为空时 return false，而真正阻断工具发现的是 lazyTools 惰性工具机制；附 pill 位置、窄窗 CSS 隐藏规则与不落盘事实。"
status: "active"
created_at: "2026-11-18T13:42:51.101Z"
updated_at: "2026-11-18T13:42:51.101Z"
content_hash: "3709e507aa375ee746aecb33f7a8c1066a56b391172f00201edc387f97d18f18"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-67c6253e-17db-43f2-8375-134fe681ba50"
memory_body_ids:
  []
---

# 「AI 控制电脑」开关：实测判定流程与两处误判

2026-11-18，同一台 desktop profile、同一个 dsh-windows-mcp 插件（0.2.11 / Windows-MCP 4.2.1）。上一份文档（`fe83293a-2f29-4b9e-bea4-c972348f9d9e`）把「重启生效」与配置漂移修好之后，留下一个结论：**会话级 Computer Use 授权只能人工点开**。本次实测**推翻了这个结论**——授权早就是开的，用户问「怎么做」时实际上什么都不用点。该文档的 patch/bridgeSettingsMatch/回滚部分仍然有效，本文只替换授权判定这一段。

## 结论先行

1. `windows_mcp_doctor` 打印的 `computer use : OFF for this session` 是**诊断工具自身的误报**，不代表真实授权状态。
2. 真实授权确实为 ON：pill、`ControlStatus`、`Screenshot` 三条独立证据一致。
3. 真正卡住工具可用的不是权限，而是**惰性工具（lazyTools）**：宿主只把 `windows_desktop` 这一个入口发给模型，其余 18 个工具要等模型先调入口才被 reveal 出来——所以用 `ops_discover_tools` 搜 `mcp__windows__*` 搜不到，是设计行为，不是缺权。
4. grant 不写磁盘，改完立即生效，**不存在「必须重启 DSH」这一步**。

## 三处独立证据（互相不可推导，任一条成立即可否掉 OFF）

| 检查 | 观测值 | 含义 |
|---|---|---|
| 输入框工具行 | 「完全权限 ▾」右侧的 `● AI 控制电脑`，悬停 tooltip：`AI 正在控制这台电脑 · 本会话 18 个桌面工具已注册` | 客户端读的是宿主 `/dsh-windows-mcp/state`，与真实 grant 同源 |
| `mcp__windows__ControlStatus` | `{"state":"ready","enabled":true,"policy":"relaxed","generation":11,"ui_busy":false}` | server 侧控制权就绪、宽松策略 |
| `mcp__windows__Screenshot` | 成功返回真实桌面图，区域 `(0,700,1920,1080)`，缩放比 `1.333333`，且拍到了 DSH 窗口本身 | 工具实际可执行，权限链打通的最终反证 |

## doctor 为什么会报 OFF —— 代码级根因

`lib/index.js:362` 附近 `grantedFor(agent, lookup)`：

```js
if (session === null || session === undefined) {
  const fallback = sessionIdOf(agent);
  if (fallback === null) return false;   // ← doctor 走的就是这一行
  ...
}
return defaultGrantEnabled();
```

`windows_mcp_doctor` 是插件内部自调的工具，执行时手上没有宿主会话对象 → `sessionIdOf(agent)` 返回 `null` → 直接 `return false` → 打印成 `OFF for this session`。**同一函数在 pill 的路径上走的是 `/state?sessionId=…` 传入的真实 sessionId**，所以 pill 显示 ON。两条路径输入不同，结论自然不同。

可稳定复现的判据：只要 doctor 的 OFF 与 pill 的 ON 同时出现，一律以 pill + `ControlStatus` 为准。

## lazyTools：本次真正的阻断点

- `lazyToolsEnabled()` 在 `settings.plugin.lazyTools !== false` 时为真（默认开）。
- `lib/index.js:484` 的 `if (granted && isToolRevealed(agent, name)) continue;` 只决定「工具定义是否发给模型」，与 grant 是两套状态：grant 存在 `sessionGrants` 这个 Map 里，reveal 存在 per-agent 的 `{all, names}` 里。
- 因此 `ops_discover_tools` 阶段看不到 `mcp__windows__*` 是**入口未触发**，一旦调用 `windows_desktop`，18 个工具当步全部 reveal，随后 `Screenshot`/`ControlStatus` 即可直接调用。
- 关联事实：设置页把 lazyTools 关掉，等价于对全部桥接工具常开 reveal。

## 失败路径排除（三条最容易踩的误判）

1. **把 `windows_desktop` 那次调用当成授权动作。** 它只触发 reveal，不写 grant（`index.js:484`）。→ 已核对。
2. **相信 doctor 的 OFF。** 见上，`fallback === null → return false`。→ 已核对为误报。
3. **以为要重启 DSH 才生效。** 文档里「桥接（重启 DSH 生效）」只针对 `toolCallTimeoutMs`、`screenshotScale` 这类要传给 server 的 env；grant 相关代码注释明确 `never written to disk here`（`lib/index.js:824` 附近）。→ 已核对，改完即用。

## 操作口径

- **要关闭时才点**：输入框下方工具行、`完全权限 ▾` 右边写有 `● AI 控制电脑` 的胶囊按钮，窗口 1920×1080 时屏幕坐标约 `(285, 932)`；小圆点灰=关、绿=开。
- 窗口窄于 860px 时标签被 CSS 隐藏（`.dwmc-label{display:none}`，`lib/client.js:93`），只剩圆点，靠 hover tooltip 辨认。
- 胶囊每 4s 轮询 `/dsh-windows-mcp/state?sessionId=…`，并在窗口 focus 时重读；写入期间 `busyRef` 抑制轮询，避免乐观切换被旧读覆盖。
- 槽位常量：`conversation.input.left`（pill）、`settings.section`、`settings.section.icon`；状态路由 `STATE_PATH = "/dsh-windows-mcp/state"`（`lib/client.js:27-39`）。

## 环境附注

本机没有 `C:/Program Files/PowerShell/7/pwsh.exe`；可用的 pwsh 在 `C:\Users\XYD\AppData\Local\Microsoft\WindowsApps\pwsh.exe`，系统 Windows PowerShell 在 `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`。写脚本调用时按实际路径取，别硬编码 Program Files。
