---
id: "e0f94ef5-1f72-4e51-9934-c51289bea4bf"
title: "Screen Remote 连接失败根因：被控端 adb 5555 未监听（Tailscale 直连排障手册）"
description: "双机远控实测：Screen Remote 连接失败 = 被控端 adb 5555 未监听导致 RST，含三层判定、修复命令与 30 秒复发自检"
status: "active"
created_at: "2026-12-03T12:58:51.280Z"
updated_at: "2026-12-03T12:58:51.280Z"
content_hash: "be1a95b35d84c6f19c1f540bada274f546a150c0256c4d74cae8f560083f7d4b"
source_paths:
  - "20261203-204336-821-双机远控保活.md"
session_ids:
  - "mnemon-review-v1-d0741cb7-35ac-4c99-850e-09f94e0afc11"
memory_body_ids:
  []
---

# Screen Remote 连接失败排障：被控端 adb 5555 未监听（Tailscale 直连模式）

来源：双机远控保活交接文件 `D:\20261203-204336-821-双机远控保活.md` 的实测排障（2026-12-03）。

## 结论（已实测复现并修复）

- 真实根因：被控端「11」(V2243A / 10AD6G2F3S002R1, 100.79.156.76) 上 adbd 的 `5555` 端口未监听；控制端「15」(V2505A / 10CGA90DX3000SL, 100.100.121.104) 的报文到达 11 后被内核直接回 RST。
- 与网络组合无关：双 WiFi / 单 WiFi / 单移动数据 / 双移动数据全部失败，恰恰证明问题在端口层而非传输层——任何网络下目标地址都是 `100.79.156.76:5555`，都会拿到 RST。
- Screen Remote 已不走作者中继 `lsftp.site:26557`（已 trial_expired），而是直连被控端 Tailscale IP + adbd 5555；因此 11 上的 `com.screen.remote.android` 被控服务不需要运行。
- 并发根因：守护脚本 `tswatch` 已死（`instances=0`）。它只负责 `tun0` 存活，不负责 5555，是独立失效路径。
- 复发触发器：11 重启会清空 `service.adb.tcp.port` 并带走 tswatch。本次 uptime 反推开机时刻约 2026-12-01 08:31，`tswatch.log` 末条为 `11-27 09:27 reconnected OK`。

## 关键实测证据

- 15 的 logcat：`open-conn-track: flow TCP (TCP 100.100.121.104:44082 => 100.79.156.76:5555) got RST by peer` —— 报文已到达 11，无人监听。
- 修复前 11：`ss -ltn` 无 5555；`getprop service.adb.tcp.port` 为空；`tscount.sh` 输出 `instances=0`；`tun0 inet 100.79.156.76/32` 正常在线。
- 修复后：`adb tcpip 5555` → `LISTEN *:5555`、属性回读 `5555`；`setsid nohup .../tswatch.sh` → `pid=21243 instances=1`；15→11:5555 `nc -z` 连续 3 次 `rc=0`，对照组 5556 `rc=1 Connection refused`。
- 授权链正常：11 的 `dumpsys adb` user_keys 含 `V2505A@dadb-android`（15）、`XYD@DESKTOP-9TNAEGF`（PC）、`u0_a170@localhost`（Termux）、`shizuku`。
- 网络质量仅次要：15→11 ping 3/3 通但 RTT 28–1025ms、mdev≈438ms，只影响画面流畅度，不造成“连接失败”。

## 可复用手法

1. 判定顺序（由易到难）：被控端端口监听 → 控制端连通性(RST/refused/timeout) → 端口缺失则 `adb tcpip 5555` → adb 授权弹窗/密钥 → `tun0`/ping → 画面质量。
2. 三层判定：Tailscale 连通性看 `ip -4 addr show tun0 | grep inet` 与 `ping`；配对/权限看 `dumpsys adb | grep <控制端key名>`；网络限制看 `nc -z <ip> 5555; echo rc=$?`。
3. `adb tcpip 5555` 会重启 adbd，设备短暂 `device offline` → 可能 `unauthorized`，约 10–20 秒自恢复；卡在 unauthorized 时在手机屏幕勾“一律允许”，不要反复重跑 `tcpip`。
4. 守护进程必须用 `adb shell "setsid nohup /data/local/tmp/tswatch.sh >/dev/null 2>&1 &"` 启动，其它写法会被 adbd 会话回收。
5. shell 用户无权 `setprop service.adb.tcp.port 5555`（`Failed to set property`），只能靠 `adb tcpip`。
6. `/data/data/com.screen.remote.android/shared_prefs` 与 `/data/misc/adb/adb_keys` 对 shell 不可读；该 App 有防截屏，会话地址/端口只能由用户口述。

## 30 秒复发自检

```powershell
$adb="D:\vivo\pcsuite\adb_41\adb.exe"
& $adb -s 10AD6G2F3S002R1 shell "ss -ltn | grep 5555; sh /data/local/tmp/tscount.sh; ip -4 addr show tun0 | grep inet"
```

三行分别对应 端口 / 守护 / 隧道，任一缺失按上文对应步骤补齐。

## 仍未闭环

- 用户未提供完整报错文案/错误码；未确认 15 上 Screen Remote 会话实际填写的地址端口；未确认连接瞬间 11 是否弹 USB 调试授权框。
- 待办（交接文档 #2）：Tailscale 路径质量（RTT 抖动）导致的画面卡顿，与本次报错无关。
