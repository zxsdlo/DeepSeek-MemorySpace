---
id: "3c5e48e5-7976-42f9-afef-3c567c61cfa3"
title: "iQOO 11 Tailscale 断线自愈守护 tswatch.sh：探 tun0 → 亮屏/解锁 → am start → 盲点开关，实测 12s 自愈、单实例与重启不持久"
description: "被控机 iQOO 11 上以 adb 拉起 /data/local/tmp/tswatch.sh 守护 Tailscale 的完整实现与实测证据（force-stop 后 12s 自愈、日志格式、setsid nohup 启动、重复拉起产生多实例、PowerShell 引号导致 adb shell 内联循环失败改推送脚本、盲点坐标 172 275 依赖 UI、锁屏密码未去则守护无效、重启后需手工重拉），以及\"必须用户手动去锁屏/不装 MacroDroid\"的边界结论。"
status: "active"
created_at: "2026-11-23T13:17:35.889Z"
updated_at: "2026-11-23T13:17:35.889Z"
content_hash: "9ffd18793b88e4ff1447be3d88f34c2cdde9e93729e32423a7bce1e5efe00cbf"
source_paths:
  - "tswatch.sh"
  - "tscount.sh"
  - "s11_vpn3.png"
session_ids:
  - "mnemon-review-v1-930eaeb0-380c-4ef5-9005-ec4a3a8e4826"
memory_body_ids:
  []
---

# 被控机 Tailscale 自愈守护（tswatch.sh）落地实录 — iQOO 11

时间：2026-11-23 21:00–21:16（Asia/Shanghai）。设备：`10AD6G2F3S002R1`（PD2243 / V2243A，iQOO 11，被控端，固定放公司常插电）；控制端 `10CGA90DX3000SL`（PD2505 / V2505A，iQOO 15）。

关联文档（不重复其内容）：
- `ed0d662a-d27c-4da8-a2e3-0b29fd5dd554` — adb 白名单 / appops / standby-bucket 回读判据、vivo 常开 VPN 只能手点、15 的完整复原、`standby-bucket reset` 落到 45(restricted) 的坑。
- `12358ec9-3bc8-45f9-8745-922ece494937` — 远端黑屏根因（安全窗口禁投屏）、重启后必须本机解锁的死循环、去锁屏步骤。
- `270ef065-e6ba-4c21-b501-d59e3a584243` — Tailscale + adbd 5555 打通、`100.79.156.76:5555` 会话、FLAG_SECURE 反截图。

本机脚本副本：`C:\Users\XYD\Documents\deepseek-harness\default-workspace\tswatch.sh`（设备侧同名 `/data/local/tmp/tswatch.sh`，约 586 B）。

## 1. 为什么必须有守护进程

Tailscale 的可外部调用组件只有 `com.tailscale.ipn/.MainActivity` 与 `.ShareActivity`，**没有可用来开关 VPN 的 exported receiver / service**（`dumpsys package` 枚举所得）。因此：

- 能做到：探到 `tun0` 消失 → 亮屏 → 取消钥匙串 → 拉起 MainActivity → 盲点开关按钮。
- 做不到：从 shell 语义上直接"连 VPN"。`input tap` 需要 `INJECT_EVENTS`，无 root 的 shell 没有该权限，只能靠模拟点击；更进一步，若锁屏带密码，点击落在锁屏上，守护无效。

系统级保活的「始终开启的 VPN」在这次实测中**不可依赖**：`settings get secure always_on_vpn_app` 最终确实读回 `com.tailscale.ipn`（先前 vivo 拦截时为 `null`），但设好之后 `am force-stop com.tailscale.ipn`，等 20 s 系统并未自行拉起，`tun0` 与进程均为 0。所以常开 VPN 只作为附加，真正生效的是守护脚本。

## 2. 守护逻辑（每 60 s 一轮）

```
ip addr show tun0 | grep -q 'inet '  → 有则 sleep 60 继续
否则：
  input keyevent 224        # 亮屏
  wm dismiss-keyguard       # 仅对"无密码"锁屏有效
  am start -n com.tailscale.ipn/.MainActivity
  input tap 172 275         # Tailscale 首屏连接开关中心（由截图量取）
  写 /data/local/tmp/tswatch.log
```

日志格式（实测原文）：

```
2026-11-23 21:14:22 tun0 down, reconnect
2026-11-23 21:14:34 reconnected OK
```

## 3. 实测证据

| 动作 | 结果 |
|---|---|
| 手动跑一轮（先 force-stop） | `before: 0` → `after: 1` |
| 断网测试：`am force-stop com.tailscale.ipn` | `tun0_after_kill=0`，等 85 s 后 `tun0_now=1`；日志间隔 12 s → **自愈 12 秒** |
| 实例计数 | `instances=1`，PID 489（`setsid nohup` 重拉后） |
| 隧道 | `tun0: inet 100.79.156.76/32 scope global tun0` |

## 4. 启动与单实例

adb 前台会话断开后子进程会被收回，因此必须脱离会话：

```bash
adb -s 10AD6G2F3S002R1 shell "setsid nohup /data/local/tmp/tswatch.sh >/dev/null 2>&1 &"
```

先 `device/bin/setsid`、`nohup` 均存在（`/system/bin/setsid`、`/system/bin/nohup`）。**重复执行会产生多实例**：实测一次误操作后同时存在 20723 / 20783 / 20858 三个 `sh /data/local/tmp/tswatch.sh`。收尾方式是先用 `tscount.sh` 数实例，再保留一个、kill 多余；最终稳定为 `instances=1`。

## 5. 踩到的坑（可复用的教训）

1. **PowerShell → `adb shell` 内联复杂 shell 会炸**：`$(ls /proc ...)`、`tr '\000' ' '` 这类结构在 pwsh 里被解析成 `ParserError`（中文报错乱码为 `����������Ч����`），命令根本没进设备。解法：把逻辑写成脚本推上去执行 —— `adb push tscount.sh /data/local/tmp/` 后 `sh /data/local/tmp/tscount.sh`、执行前先 `sh -n` 做语法检查（返回 `SYNTAX_OK`）。
2. **`/proc/<pid>/cmdline` 读取失败是噪声不是故障**：脚本遍历 `/proc` 时大量 `can't open /proc/<pid>/cmdline: No such file or directory`（进程在遍历瞬间退出），此时 `instances=0` 是**假阴性**，实际守护正跑着。判实例要看 `ps -A` 里的 `sh /data/local/tmp/tswatch.sh`。
3. **`input tap` 坐标与 Tailscale 首屏绑定**：`172 275` 是当前版本的开关中心，App 更新布局后失效；日志会体现为反复 `tun0 down, reconnect` 而没有 `reconnected OK`。
4. **守护依赖解锁后的界面**：`wm dismiss-keyguard` 只能清无密码锁屏。11 上锁屏密码一天不去，守护就一天形同虚设 —— 这也是"去锁屏"从建议升格为必做项的直接原因。
5. **重启即失效**：守护不是自启动服务，`reboot` 后不回来，需重连电脑重跑第 4 节那一行。

## 6. 边界结论

- 不安装 MacroDroid（用户明确否决）：那类无障碍自动点击 App 能"连点都自动"，但要多一个常驻无障碍应用，收益不抵风险。
- 15（控制端）不留任何残留：`always_on_vpn_app`、deviceidle 白名单（Tailscale + Screen Remote）、bucket、RUN_ANY/RUN_IN 全部复原（细节见 `ed0d662a`），本轮只在 11 上施工。
