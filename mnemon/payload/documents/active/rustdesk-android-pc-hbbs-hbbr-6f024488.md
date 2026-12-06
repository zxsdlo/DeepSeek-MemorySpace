---
id: "6f024488-95b7-4a3d-9921-6630f5ecaa58"
title: "RustDesk Android 被控端「连接错误」根因与 PC 自建 hbbs/hbbr 方案"
description: "RustDesk 1.5.3 在 15 控 11 时报「Access to mobile devices is restricted in your country」的服务端封锁根因与 APK 检索证据；PC 自建 hbbs/hbbr + Tailscale 方案、端口与带宽结论、输入控制 InputService 未绑定故障、root GhostLock 阻塞现状。"
status: "active"
created_at: "2026-12-05T15:09:13.150Z"
updated_at: "2026-12-05T15:09:13.150Z"
content_hash: "bacbc2c496d3f7d78cc3455196ca0bfe028951f0c6903c9463d4ce45ac73f6a5"
source_paths:
  - "20261205-225402-双机远控-5555与RustDesk.md"
session_ids:
  - "mnemon-review-v1-f645c5a9-de0d-4577-8f0a-932ba0414682"
memory_body_ids:
  []
---

# RustDesk Android 被控端「连接错误」根因与自建 ID 服务器方案

关联文档：`e0f94ef5-1f72-4e51-9934-c51289bea4bf`（Screen Remote 5555 未监听排障），那份覆盖的是另一条远控链路，本文只覆盖 RustDesk。

## 1. 现象与已定根因

被控端 11（vivo V2243A，adb 序列号 10AD6G2F3S002R1）上 RustDesk `com.carriez.flutter_hbb` 1.5.3，被控端 ID `1 011 515 445`。控制端 15 连接时报错原文：

```
连接错误
Access to mobile devices is restricted in your country.
确认
```

**根因：这句话由官方 ID 服务器下发，不是客户端本地判定，也不是网络故障。**

证据（对已 pull 的 APK 全量解包后逐文件检索）：

```
lib/arm64-v8a/librustdesk.so   37,795,467 字节
lib/arm64-v8a/libapp.so        12,518,304 字节
classes.dex                     3,708,344 字节
```

检索关键词 `Access to mobile` / `restricted in your` / `in your country` / `mobile devices are` → 全部 -1 命中。客户端只是把服务端返回的文本渲染出来。

官方 Discussion #7952（`Prohibited from use in China`）维护者原话：**"Now, we only restrict Android devices being controlled."** 即仅限制「Android 作为被控端」，正好命中「15 控 11」的场景。

**推论：换网络、重装、改设置、降版本都无效；唯一出路是不再走官方 ID 服务器。**

## 2. 采用的方案：PC 自建 hbbs/hbbr + Tailscale

- 软件 `rustdesk-server`（hbbs + hbbr）AGPL 开源，0 元，无设备数限制；公网 IP/域名/证书由 Tailscale 全包；不需要 VPS（用户已明确否决付费 VPS）。
- 端口：hbbs 21115 tcp / 21116 tcp+udp，hbbr 21117 tcp。**不要与客户端「IP 直接访问」的 21118 混淆，两者无关。**
- 11 与 15 的 RustDesk → 设置 → ID 服务器填 PC 的 tailnet IP `100.x.x.x`；PC 必须加入 `tail42d7f4.ts.net`（此前 PC 无 Tailscale 进程/网卡，是方案唯一缺件）。
- 关键收益：被控端**只主动出站**连 hbbs，无需本地常驻监听，直接绕开「21118 监听会消失」那个死结。
- 代价：PC 关机/休眠即失联（用户要无人值守，实际等于常开，至少关闭休眠与快速启动）。电费估算 13–27 元/月（30–60W、0.6 元/度、24h×30 天）。

## 3. 带宽与 PC 配置关系（用户明确问过）

中继只转发不编码：`11 采集编码 → 加密 → hbbr(PC) 原样转发 → 15 解码`。PC 的 CPU/内存/硬盘/百兆网卡影响≈0，单会话几十 MB 内存、占用不到一个核心的百分之几，10 年前 i3 足够。

- **真正的瓶颈是 PC 宽带上行。** 码率参考：看桌面/滑动/打字 1–2 Mbps；看视频/游戏 4–8 Mbps；高分屏全动态 8–15 Mbps。家宽 100M 套餐上行约 30M、300M 套餐上行 40–50M，30M 上行即可 1080p 流畅。
- 老机器真正会踩的坑：① PC 走老 802.11n 2.4G WiFi（抖动大、远程一顿一顿，应插网线）；② 休眠/快速启动（最易忘，一睡即失联）；③ 系统盘剩余空间过小（Tailscale 与 hbbs 写日志）。
- **P2P 打洞**：hbbs 只做信令，打洞成功后画面不经 PC，PC 配置彻底无关、PC 关机也不影响已建立连接；打洞失败才回落到 hbbr 中继吃 PC 上行。所以 PC 的实际角色是「信令台 + 兜底中继」。

## 4. 备用路径

- **IP 直连 21118**：11 设置里打开「IP 直接访问」，15 填 `100.79.156.76:21118`。零服务器成本，但实测监听不稳定：曾出现 `LISTEN *:527E`（十进制 21118），PC 侧 `TcpClient.Connect("192.168.110.59", 21118)` 成功，随后监听消失，`ss -ltn | grep 21118` 归零。只作备用。
- **回退 Screen Remote**：11 的 5555 在听、Tailscale `tun1 = 100.79.156.76` 已通，零成本，但只能看/点。

## 5. 未解决的第二故障：输入控制（只能看不能点）

已生效的配置：

```powershell
adb shell appops set com.carriez.flutter_hbb PROJECT_MEDIA allow   # 回读 allow
adb shell settings put secure enabled_accessibility_services "hello.litiaotiao.app/.LttService:com.carriez.flutter_hbb/.InputService"
adb shell settings put secure accessibility_enabled 1
```

写入成功且 10 秒采样不被刷掉，`dumpsys accessibility` 的 Enabled services 已含 `com.carriez.flutter_hbb/com.carriez.flutter_hbb.InputService`；但 **Bound services 只有李跳跳，RustDesk 的 InputService 未被绑定**，因此其 UI 里「输入控制」开关保持灰色。清单声明本身正确（`permission android.permission.BIND_ACCESSIBILITY_SERVICE`，label `RustDesk Input`），APK 的 `res/xml/` 内无无障碍配置文件。`accessibility_enabled 0→1` 强制重绑无效。**下一步应查 logcat 中 `AccessibilityManagerService` 对绑定请求的拒绝原因（是否缺 metadata 的 canRetrieveWindowContent，或 vivo 无障碍白名单拦截）。**

## 6. root 路线现状（GhostLock，未采用）

- 目标属性 `persist.adb.tcp.port` 由 adbd 启动时直读，写入即与网络形态解耦、重启必然 5555 在线——唯一彻底解。
- 阻塞点：LSPrivilege issue #825 标题即本机 `[Kernel] 5.15.197-g6cd3806ca286-dirty (vivo V2243A) — unverified geometry, W1 write fails`，失败点为 `[*] mcast ghost disarm ret=-1 errno=110`（ETIMEDOUT）→ `[-] Write 1 failed`。
- 社区结论（issue #900 评论）：公开几何均由源码重建推导，text 布局可验、`.data` 布局从未对真机验证，vivo 私有驱动使每个 data 符号移位；PD2266 实测漂移约 135 MB 且非恒定（0x80e0288 ~ 0x820b048），单一 delta 无法修正。
- 备选 CVE-2026-98260（POSIX CPU timer UAF）：上游 PoC `woshigenm/CVE-2026-98260`，Android 移植 `YuKongA/CVE-2026-98260`（`timer-extract boot.img --add`，exit 0=存在），5.15 vivo 需打 gist 补丁 `timer-extract_5_15_patch.diff`。
- 风险：首次 walk 解引用错锚点 → oops，而 `CONFIG_PANIC_ON_OOPS=y` + `CONFIG_PANIC_TIMEOUT=-1` → panic 后无限挂起，靠硬件看门狗约 40 秒复位；手机异地无人时 panic 起不来即彻底失联。`prepare_max_attempts=1` 可把脏失败变干净失败。vr.ko 门控：直接写 cred 不打 tag 时探针不跑故安全，但需要 `execl("/system/bin/sh")` 会被打标。

## 7. 设备与环境快照（2026-12-05）

```
11  uptime 3837s，USB transport_id:40，5555 在听（adbd 尚未持久化）
    adb_wifi_enabled=1；tun1=100.79.156.76（Tailscale 正常）
    wlan0=192.168.110.59 / wlan1=192.168.110.2 / rmnet_data2=10.2.156.116
    lockscreen.disabled=1 / vivo.lockscreen.disabled=1
    RustDesk pid 8632，uid u0_a89，前台；PROJECT_MEDIA=allow
    InputService 已写入 enabled 但未 Bound；21118 未监听
15  离线（adb devices 只有 11）
```

RustDesk 在 11 上当时实际监听：`0.0.0.0:5678 / 8903 / 8902`、`*:5555`、`*:39893`、`*:10191`（com.vivo.connbase）、若干 `127.0.0.1` 端口，无 21116/21117/21118。

## 8. 关键路径

```
交接文档        D:\20261205-225402-双机远控-5555与RustDesk.md
上一期交接      D:\20261203-204336-821-双机远控保活.md
RustDesk APK   C:\Temp\rd\rd.apk（29MB）；解包 C:\Temp\rd\apk\；源码 C:\Temp\rd\rsrc.zip
设备脚本        /data/local/tmp/tswatch.sh、tscount.sh、tsstop.sh（用途未验证）
```

## 9. 排障经验

- 截图与 input 坐标不同比例：`wm size = 1440x3200`，截图降采样 1373x3051，**换算 ×1.0488**。底部 tab 实际坐标：连接 185,3104 / 聊天 603,3088 / 共享屏幕 892,3104 / 设置 1258,3104。
- 取证源被 SELinux 全挡：`dmesg`→Permission denied，`/sys/fs/pstore/`、`/data/system/dropbox/`、`/data/anr/`、`/data/tombstones/` 均拒；`logcat -b kernel` 0 字节。`vivoboot.bootreason=HARD_RESET/PS_HOLD` 对软重启也成立，不可用于判定重启性质。
- 教训：`settings put` 写入成功 ≠ 功能生效（无障碍写入成功但服务未绑定），判定必须用 `dumpsys` 的运行时状态而非设置回读。
