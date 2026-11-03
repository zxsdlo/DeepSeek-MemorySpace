---
id: "40f23357-3312-4141-96c0-31d66969216d"
title: "Ollama 嵌入服务看门狗：DSH 在跑时 15 秒自愈、退出 300 秒后停止（Windows 用户态方案）"
description: "在 DSH 运行时守护 11434 端口的 ollama serve：15 秒轮询、检测 DeepSeek*Harness* 进程、DSH 全部退出满 300 秒后杀掉 ollama/llama-server、DSH 回来后再拉起；含脚本路径、Run 键、命名互斥量、实测证据与三个易错点。"
status: "active"
created_at: "2026-11-02T14:47:42.778Z"
updated_at: "2026-11-02T14:47:42.778Z"
content_hash: "c64a78f1df4db9ddeb9b23d22c274a19563b41ca140adc9af22d35c294c6f3e0"
source_paths:
  - "ollama-install/test-watchdog.ps1"
  - "ollama-install/test-grace.ps1"
  - "ollama-install/start-ollama-hidden.vbs"
session_ids:
  - "65668d54-b7d3-405a-99e1-acf49f4a5b1f"
memory_body_ids:
  []
---

# Ollama 嵌入服务看门狗（DSH 在跑才保活，退出 5 分钟后停止）

承接并取代文档 `7c4c3bad-a41e-41ac-8813-e7bffae2d240` 中"Run 键只负责登录时拉起"的旧结论：现在服务由**看门狗**按 DSH 进程是否存在来保活/停止。首次安装见 `03866303-cfe2-4a88-aa12-603abb3aedce`，mnemon CLI 与 embedding 可选性见 `75ad464f-1af0-4059-9bae-eec491d6c90e`。

## 需求（用户原话推导的行为约定）

1. DSH（DeepSeek Harness）开着时，11434 上的 ollama 嵌入服务必须可用；中途掉了要自动拉起。
2. DSH 关闭后，**满 5 分钟**（从最后一个 `DeepSeek Harness.exe` 退出算起）把 ollama 进程也停掉，不长期占内存。
3. DSH 再打开时，最多等一个轮询周期（≤15 秒）服务恢复。
4. 方案选型：选 A（仅看 DSH 进程），不用常驻无关的看门狗；不引入计划任务，全部在 HKCU + 用户目录，无提权。

## 落盘组件（生效路径）

| 文件 / 键 | 作用 |
|---|---|
| `C:\Users\XYD\AppData\Local\Ollama\watchdog.ps1` | 主逻辑：每 15 秒检查；`Get-Process` 匹配 `DeepSeek*Harness*`；有 DSH 且 11434 不通 → 走 `start-ollama-hidden.vbs` 拉起 serve；连续 `GraceSec`(默认 300) 秒无 DSH → `Stop-Process` ollama*、llama-server*；写 `watchdog.log`；参数 `-GraceSec/-SkipMutex/-Pattern/-IntervalSec`（后两者供测试） |
| `C:\Users\XYD\AppData\Local\Ollama\start-watchdog.vbs` | 隐藏窗口启动上面的 ps1 |
| `C:\Users\XYD\AppData\Local\Ollama\start-ollama-hidden.vbs` | 隐藏启动 `ollama serve`（沿用 7c4c3bad 的修复版） |
| HKCU `...\Run\OllamaEmbedWatchdog` | `wscript.exe "...\start-watchdog.vbs"`，登录即驻留看门狗 |
| HKCU `...\Run\OllamaEmbedServer` | 登录即起 serve 的快路径（与看门狗并存） |
| `Startup\Ollama.lnk.disabled` | 保持禁用，避免官方托盘抢 11434 |
| `Local\OllamaEmbedWatchdog` 命名互斥量 | `WaitOne(0)` 失败即退出，防双开 |

测试脚本放在工作区 `ollama-install\test-watchdog.ps1`、`ollama-install\test-grace.ps1`（工作区里的 `start-*.vbs` 是早期副本，**不生效**，改配置只改 AppData 那份）。

## 关键设计点与理由

- **用进程名而非窗口/服务做判据**：DSH 是 Electron 多进程（实测同时 10 个 `DeepSeek Harness` 进程），只有全部消失才算关闭；通配 `DeepSeek*Harness*` 兜住改名风险。
- **宽限期从"最后一个进程退出"起算**：避免 DSH 崩溃重启时被误杀；`GraceSec` 是可调参数，默认 300。
- **杀进程而不是"卸载模型"**：空闲卸载只释放显存/内存中的模型，进程仍在，不满足"5 分钟后停止"。
- **复用 VBS 拉起**：与既有 Run 键同一入口，沙箱外启动是必须的（见下）。
- **不新增常驻进程**：仍只有一个隐藏 powershell 看门狗；`-SkipMutex` 只给测试用，自启走默认参数。

## 实测证据（2026-11-02 22:40–22:46）

```
反例（假进程名）：        DSH not running, no action
注册 Run 键：             OllamaEmbedWatchdog = wscript.exe "...\start-watchdog.vbs"
第一次自愈：              kill ollama → port False → healed=True in 6.6s → embed 768 维
宽限停机（20s 版）：      22:45:53 DSH absent, starting 20s grace period
                          22:46:13 no DSH for 20s (>= 20s) -> stopped ollama pids=16868
                          port_down = True after 22.5s
重新拉起：                22:46:17 DSH present (pid 1656), 11434 down -> launching serve
                          port_up = True after 1.5s；embed_dims = 768
稳定性复查：              port_up=True, watchdog=9600, ollama=13764
```

日志文件中 `watchdog start ... grace=300s` 一行即代表新代码生效。

## 三个易错点（已踩过）

1. **改脚本必须重启看门狗**：powershell 进程已把旧脚本载入内存，改文件不影响运行中的实例（PID 16816 仍跑旧逻辑，换成 9600 才带 `grace=300s`）。判断依据是日志首行的 `watchdog start` 参数。
2. **不要在会话沙箱内起 `ollama serve`**：能开端口但拉不起子进程，报 `error starting llama-server: pipe: Access is denied.`，三个端点全 500；必须沙箱外（VBS / 正常 shell）启动。
3. **两个 Run 键并存有副作用**：开机没开 DSH 时，`OllamaEmbedServer` 先起 serve，5 分钟后会被看门狗杀掉一次。不是 bug；嫌吵可删该键，代价是开 DSH 后多等最多 15 秒。

## 不确定项

- 真实 300 秒路径只用 `-GraceSec 20` 跑过同一段代码，尚未真实关闭 DSH 验证（等价性依据是参数化日志）。需要真实验收时：关 DSH → 观察 `no DSH for 300s -> stopped ollama` → 重开 DSH → ≤15 秒 `port_up`。
- 看门狗自身常驻内存约 20–40MB（隐藏 powershell）。

## 卸载 / 回滚

```
reg delete HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v OllamaEmbedWatchdog /f
Get-CimInstance Win32_Process -Filter "Name='powershell.exe'" | ? { $_.CommandLine -like '*watchdog.ps1*' } | % { Stop-Process -Id $_.ProcessId }
```

保留 `OllamaEmbedServer` 时，登录仍会拉起一次 serve，但没有自愈。

## 验收口径

`http://127.0.0.1:11434/api/embed` 返回 768 维；`mnemon status` 显示 `embedding_available: true`、`protocol: "ollama"`；`remember` 结果 `embedded: true`。
