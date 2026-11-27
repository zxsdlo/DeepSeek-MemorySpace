---
id: "ed0d662a-d27c-4da8-a2e3-0b29fd5dd554"
title: "iQOO 11 Tailscale 保活落地与 15 复原实录：adb 白名单/appops 生效、vivo 常开 VPN 只能手点、reset bucket 反成 restricted 的陷阱"
description: "在 iQOO 11（被控）上执行 Tailscale 后台保活的 adb 命令与回读判据、Tailscale 包可外部调用组件枚举结论（无开关 VPN 的 receiver/service）、15（控制端）误改后的完整复原步骤，以及 cmd jobscheduler/standby-bucket reset 落到 45(restricted) 需再改回 10 的坑；含 vivo 拒绝 adb 写 always_on_vpn_app 的现场证据。"
status: "active"
created_at: "2026-11-23T13:06:10.453Z"
updated_at: "2026-11-23T13:06:10.453Z"
content_hash: "0cd3bdaba8d9ffd84f122e687bc72ec581371cf36772a0db1c06a6aa4044e08c"
source_paths:
  - "s11c.png"
  - "s15e.png"
session_ids:
  - "mnemon-review-v1-c4c2404a-f233-4376-9b40-afb645573a4b"
memory_body_ids:
  []
---

# iQOO 11 Tailscale 保活：能落地到哪一步，以及 15 复原实录

时间：2026-11-23 实测执行（链路本身 2026-11-17 已打通）。
关联文档：
- `270ef065-e6ba-4c21-b501-d59e3a584243` — Tailscale + adbd 5555 打通、`100.79.156.76:5555` 会话、FLAG_SECURE 反截图、vivo 常开 VPN 写入差异（本文不重复其链路细节）
- `12358ec9-3bc8-45f9-8745-922ece494937` — 锁屏密码输入即黑屏 = 安全窗口，重启后无人解锁的死循环
- `2a853296-c8cb-4e5e-b7b7-4ff7fc79baa8` — 远程打卡需求评审（本地定时自动化 + 远控兜底的取舍）

## 0. 设备与环境（本次执行用到的确切值）

| 角色 | 序列号 | 型号 | Tailscale 侧 |
|---|---|---|---|
| 被控（公司常驻） | `10AD6G2F3S002R1` | PD2243 / V2243A（iQOO 11） | `100.79.156.76`，被控服务 adbd 5555 |
| 控制（随身） | `10CGA90DX3000SL` | PD2505 / V2505A（iQOO 15） | 发起端 |

adb：`/cygdrive/d/vivo/pcsuite/adb_41/adb.exe`（即 `D:\vivo\pcsuite\adb_41\adb.exe`），可在 Git Bash 里直接用。
本轮 11 已插卡：`rmnet_data2 = 10.11.123.69`，`MOBILE[NR] CONNECTED ctnet` —— 此前“11 无 SIM 无法走流量”的结论现在不成立，蜂窝路径可测。
11 还同时挂着 `wlan0 192.168.110.210` 与 `wlan1 192.168.110.2`（双 Wi-Fi 接口，注意 `ip route` 可能走错口）。

## 1. 现场取证：确认“被系统杀掉”是真掉，不是网络抖动

```bash
"$ADB" -s 10AD6G2F3S002R1 shell 'ps -A | grep -i tailscale'      # 空 → 进程不存在
"$ADB" -s 10AD6G2F3S002R1 shell 'ip addr show tun0'              # Device "tun0" does not exist.
"$ADB" -s 10AD6G2F3S002R1 shell 'settings get secure always_on_vpn_app'   # null
```

三条同时为空即判定：VpnService 已断、无隧道、无系统级保活。**只看 Tailscale UI 显示“已连接”不可靠** —— 必须看 `tun0` 与进程。
`dumpsys connectivity` 里 `NetworkAgentInfo ... Transports: CELLULAR ... NOT_VPN` 也能反证 VPN 未接管流量。

## 2. 在 11 上实际下发的保活三件套（回读已确认）

```bash
A="$ADB"; S=10AD6G2F3S002R1
"$A" -s $S shell cmd deviceidle whitelist +com.tailscale.ipn
"$A" -s $S shell am set-standby-bucket com.tailscale.ipn active
"$A" -s $S shell cmd appops set com.tailscale.ipn RUN_ANY_IN_BACKGROUND allow
"$A" -s $S shell cmd appops set com.tailscale.ipn RUN_IN_BACKGROUND allow
# 回读
"$A" -s $S shell cmd deviceidle whitelist
"$A" -s $S shell am get-standby-bucket com.tailscale.ipn
"$A" -s $S shell cmd appops get com.tailscale.ipn RUN_ANY_IN_BACKGROUND
```

回读判据（11 上实测达成）：
```
whitelist: user,com.tailscale.ipn,10413
bucket: 5                      # EXEMPTED，比 active(10) 更高一档
RUN_ANY: RUN_ANY_IN_BACKGROUND: allow
RUN_IN : RUN_IN_BACKGROUND: allow
```
注意 `set-standby-bucket ... active` 之后回读是 **5** 而不是 10：一旦进了 deviceidle 白名单，系统把 bucket 抬到 EXEMPTED。想据此验证要按 5 判，别以为没生效。

## 3. 做不到的部分（决定性，别再重试）

- **vivo 拦截 adb 写常开 VPN**：`settings put secure always_on_vpn_app com.tailscale.ipn` 执行成功但回读恒为 `null`，`always_on_vpn_lockdown` 同理。只能用户手点：`设置 → 网络与互联网 → VPN → Tailscale 齿轮 → ✓始终开启的 VPN / ✓封锁不使用 VPN 的连接`。这是唯一能让系统主动重拉 VpnService 的机制。
- **Tailscale 没有可编程开关**：`dumpsys package com.tailscale.ipn` 的 exported 组件只有 `MainActivity`（MAIN/VIEW）和 `ShareActivity`（SEND/SEND_MULTIPLE）。**没有用于启停 VPN 的 receiver/service**，所以脚本最多把界面拉到前台（`am start -n com.tailscale.ipn/.MainActivity`），点不动那个开关。
- **`input tap` 不行**：需要 `INJECT_EVENTS`，shell uid=2000 无此权限；Termux 无 root 同样不行（且本机 `run-as com.termux` 直接报 `packagelist_parse failed`，Termux 实际未安装/不可用）。
- 因此“全自动重连”只剩两条：系统级常开 VPN（手点一次），或装 MacroDroid 走无障碍点按（多一个常驻无障碍 App，收益不抵风险）。

## 4. 控制端（15）误改后的完整复原（可复用模板）

改之前先存现场，复原时按存的值回填，**不要用 `reset`**：

| 项 | 原值 | 复原命令 |
|---|---|---|
| `always_on_vpn_app` | `null` | `settings delete secure always_on_vpn_app` |
| deviceidle 白名单 | 无命中 | `cmd deviceidle whitelist -com.tailscale.ipn` / `-com.screen.remote.android`，回读命中数 0 |
| standby-bucket | 10 (ACTIVE) | `am set-standby-bucket <pkg> 10` |
| appops RUN_ANY/RUN_IN | `default` | `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND default`（同 RUN_IN） |

**坑**：`cmd jobscheduler reset-standby-bucket`（或对 bucket 直接 reset）在 vivo 上会把 bucket 变成 **45 = RESTRICTED**，比原来的 10 更差。复原流程必须“记原值 → 显式写回”，不能图省事用 reset。本次就是 reset 后落到 45，再手工改回 10 才收尾。

## 5. 剩余待办（阻塞点）

1. 由用户手点 11 的「始终开启的 VPN」两项 → 之后执行 `settings get secure always_on_vpn_app` 应返回 `com.tailscale.ipn`（这是 vivo 上唯一可信的落地判据）。
2. 手点后 `am start -n com.tailscale.ipn/.MainActivity` 拉起，再验 `ip addr show tun0` 与 15→11 往返时延（此前同 Wi-Fi 实测 12.9 ms）。
3. 隐藏后台任务卡片：清一次最近任务后不再从图标点开即可（VpnService 常驻不依赖界面）；“App 自己永久不出现”需要 `setExcludeFromRecents`（Tailscale 不提供）或 root + LSPosed，两台均无 root，只能走「隐藏应用 + 不去点开」。
4. 电池侧仍需手点：关闭「应用速冻」、`i管家 → 自启动`、后台高耗电允许。
