---
id: "270ef065-e6ba-4c21-b501-d59e3a584243"
title: "双机远控（iQOO 11/15）Tailscale 链路打通与端到端验证：scrcpy 服务端取证、FLAG_SECURE 反截图障碍、vivo 常开 VPN 写入差异"
description: "iQOO 11（被控）/ iQOO 15（控制）经 Tailscale + adbd 5555 打通 Screen Remote 的最终可用状态、会话地址填写流程、在被控端进程侧验证流是否出帧的方法，以及 vivo 机型常开 VPN 可写性差异与 FLAG_SECURE 导致的截图/UI 抓取失效。"
status: "active"
created_at: "2026-11-17T14:17:46.654Z"
updated_at: "2026-11-17T14:17:46.654Z"
content_hash: "98ba84e921ebbc981f89a83edf729ba95763cfc6b9c02ca32bcc6d6b069e4585"
source_paths:
  - "ui.py"
  - "s11c.png"
  - "s15e.png"
session_ids:
  - "mnemon-run-v1-df541a22-0bd8-4319-8aa0-38fc305bee18"
memory_body_ids:
  []
---

# 双机远控 Tailscale 链路打通与验证（2026-11-17 实测，iQOO 11 / 15）

关联：`7971ba2b-7c53-465e-8e68-7edf21ea857d`（ZeroTier 分发失败 → Tailscale 选型、蜂窝 IPv6 直连负结果、Screen Remote 固定地址结论）、`31b1a18f-555d-4413-884f-9eabd5903253`（lsftp.site 隧道未注册判定）、`259cdc0b-67cf-483c-ba3e-07ad5d65890d`（trial_expired 根因、frp/ZeroTier 落地）。本文只记 7971ba2b 之后新增的「已打通 + 怎么验证 + 还剩哪些手动作业」的实测结论。

## 1. 最终状态

- 15（控制端，V2505A）打开 Screen Remote → 点会话 `iqoo11` → 点「点击连接」，11 画面在 15 上显示，**链路已通**。
- 路径：`15 (100.100.121.104) → 11 (100.79.156.76):5555`，走 Tailscale 虚拟机网卡，不经软件作者的 `lsftp.site:26557` 中继，因此 `trial_expired` 授权问题不再影响连接。
- 会话地址已从旧值改为 `100.79.156.76:5555` 并保存；Tailscale 虚地址对同一 tailnet 长期稳定，**不需要每次改**。
- 可替换为 MagicDNS 名 `v2243a.tail42d7f4.ts.net:5555`：不受 IP 变化影响，比裸 IP 更稳（未实测切换，属建议项）。

## 2. Screen Remote 里改会话地址的正确操作

主页长按会话 → 菜单（连接会话 / 管理功能 / 编辑会话 / 复制会话 / 复制 URL / 删除会话）→「编辑会话」→ 编辑「会话地址」行（`TextView '100.79.156.76:5555'`）→ 分别填「主机」「端口」两个 `EditText` → 「保存」。

坑：直接连续 `input text` 会与旧值粘连（出现过 `100.795555`、`100.79.5555100.79.156.76`），必须先清空输入框再分别写入 host / port，并用 `uiautomator dump` 复核两个 EditText 的文本，再点保存。

## 3. 验证「真的在传屏」的方法（不依赖控制端截图）

15 侧无法取证（见 §4），所以判定全部取在 11 侧：

1. `ps -A | grep app_process` 应能看到 scrcpy 服务端，形如
   `CLASSPATH=/data/local/tmp/scrcpy-server.jar app_process / com.genymobile.scrcpy.Server 5.0.1 scid=... max_size=1080 video_bit_rate=2000000 max_fps=60 tunnel_forward=true send_frame_meta=true video_encoder=c2.qti.avc.encoder`。
2. **CPU 累计时间两次采样递增**（实测 00:00:07 → 00:00:08，`%CPU` ≈ 17.7~18.7）——进程活着不等于在编码，时间增长才说明在出帧。
3. 11 上 `cat /proc/net/tcp`（十六进制端口 `15B3` = 5555）应有来自 15 的 ESTABLISHED 条目，且 `socket` 两侧成对出现。
4. 有 `/data/local/tmp/scrcpy-server.jar` 落地 + `app_process` 常驻，是 Screen Remote 已被控端的直接证据。

反例：只看到 TCP ESTABLISHED 而 `app_process` 数为 0 / CPU 时间不涨，只说明 adb 连接建立，scrcpy 未起流。

## 4. 15 上的反取证障碍（会影响后续自动化）

- Screen Remote 主界面启用了防截屏：`mDisableSecureWindows=false` 的窗口下 `screencap` 只得黑屏，`uiautomator dump` 只能拿到 ~3.3 KB 的顶层节点（无子节点文本）。
- 可行替代：先按 UI 文本/坐标表（`TextView` 列表 + 坐标）盲点操作，再靠 `dumpsys window` 的 `mCurrentFocus` 与 11 侧进程证据确认；或临时用无障碍/点击器（15 上装有 `com.shanzhi.clicker`）操作。
- 截图产物：`s11b.png`、`s15e.png` 等仅对 11 侧或非安全窗口有效。

## 5. 两台机器的差异（写系统设置时踩到的）

| 设置 | 11（V2243A） | 15（V2505A） |
|---|---|---|
| `settings get global always_on_vpn_app` | `null`（`settings put` 写入后仍为 null，被 vivo 拦截） | `com.tailscale.ipn`（写入成功） |
| 电池优化白名单 | 已加 `com.tailscale.ipn`、`com.screen.remote.android` | 同左 |
| Tailscale 版本 | 1.104.6（GitHub universal APK，经 gh-proxy 12 线程，100.8 MB） | 同左 |

结论：11 的「始终开启的 VPN」只能手动到 设置 → 网络 → VPN → Tailscale 开启；另外两台的 Tailscale 自启动/后台运行、以及 11 的「被控服务」自启动必须保持开启——`adbd` 的 5555 端口就是被控服务拉起的。

## 6. 剩余的定时炸弹

1. **Key expiry ≈ 5 个月（约 2027-04）**：到期后两台互相不可达。须在 `my.tailscale.com` → Machines → 对两台 `...` → Disable key expiry。
2. **被控服务自启动失效即断链**：11 上 `com.xlfd.gongwangtong` 的 `AutoStartBroadReceiver` 在后台拉起前台服务时抛
   `ForegroundServiceStartNotAllowedException: startForegroundService() not allowed due to mAllowStartForeground false: service com.xlfd.gongwangtong/.ShellService`
   （vivo 后台启动限制）。重启后若发现 5555 不通，先查这条，再到系统里放行自启动/后台。
3. 15 上 `always_on_vpn_app` 一旦被系统重置为 null，重启后 Tailscale 不会自动连，链路同样断。
