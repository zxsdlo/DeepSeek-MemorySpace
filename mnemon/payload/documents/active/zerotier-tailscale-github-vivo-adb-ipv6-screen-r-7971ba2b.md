---
id: "7971ba2b-7c53-465e-8e68-7edf21ea857d"
title: "双机远控中继选型修正：ZeroTier 安卓端分发渠道全不可得 → Tailscale（GitHub 直下 + vivo adb 安装 + 手机侧授权）；蜂窝 IPv6 直连负结果与 Screen Remote 固定地址结论"
description: "iQOO 11/15 远控中继方案在 2026-11-17 的实测修正：ZeroTier Android 包在所有可达渠道缺失（vivo 商店「暂不提供下载」、应用宝/小米/华为/酷安无包、apkpure/apkcombo/uptodown/apkmirror 超时、F-Droid 清华镜像索引无包、官方站只发 Win/Mac/Linux）；两机蜂窝 5G 均无 IPv6 默认路由故 IPv6 直连作废；改 Tailscale 1.104.6 universal APK（GitHub release 105 MB，12 线程镜像下载 42s）+ vivo 安装弹窗点击 + 手机侧登录授权；Screen Remote 目标填 100.x 虚地址:5555 且长期不变。"
status: "active"
created_at: "2026-11-17T14:05:21.389Z"
updated_at: "2026-11-17T14:05:21.389Z"
content_hash: "955e7963cfb2909f0ed1c5b518372c6bcb9a95faaf097f627c6d5928cdaffa1b"
source_paths:
  - "tailscale-1.104.6.apk"
  - "base.apk"
session_ids:
  - "mnemon-run-v1-5ae7b9a3-8527-4b55-9cd5-6401fdf1b6a2"
memory_body_ids:
  []
---

# 双机远控中继选型修正（2026-11-17 实测）

关联：`259cdc0b-67cf-483c-ba3e-07ad5d65890d`（trial_expired 根因与 frp/ZeroTier 落地方案）、`31b1a18f-555d-4413-884f-9eabd5903253`（lsftp.site 隧道注册判定）。本文只记录这两篇之后新增的实测结论与其对旧方案的修正，不重复根因分析。

## 1. 结论先行

1. **ZeroTier 方案在本次环境下不可落地**——安卓包在所有可达分发渠道都拿不到（见 §2），不是下载方式问题，是渠道缺失。
2. **IPv6 直连方案作废**——两机走蜂窝 5G 时虽有 IPv6 地址但**无 IPv6 默认路由**，出不去（见 §3）。旧文里「手机在国外网络可用 IPv6」这一前提必须撤回。
3. **当前唯一推进中的路径**：Tailscale（客户端已装进两台手机，差手机侧登录/授权），目标地址用其 `100.x` 虚拟 IP + `5555`。
4. 备用/并行路径：ToDesk（商店可装，自带国内中继，最快可用）；蒲公英/花生壳（国产组网，免费带宽有限）；自建 VPS + frps/frpc（最稳，无需第三方账号）。

## 2. ZeroTier 安卓分发渠道实测表

| 渠道 | 结果 |
|---|---|
| vivo 应用商店（`market://search`） | 搜到条目，点安装即提示「该应用暂不提供下载我要反馈」 |
| 酷安 `coolmarket://search` | 同 vivo 商店渲染，无独立包 |
| F-Droid 清华镜像 `mirrors.tuna.tsinghua.edu.cn/fdroid/repo/index-v1.jar` | **可下载（17.8 MB）**，解包 `index-v1.json` 后确认**索引中无 com.zerotier.one** |
| `download.zerotier.com` 根 / `dist/` / `RELEASES/` / `PRERELEASES/` / `obsolete/` | 目录可列（RELEASES 57 项），**只有 Win/Mac/Linux/debian/redhat 等，无 APK** |
| 应用宝 `sj.qq.com`、`android.myapp.com` | 搜索接口 200 但结果不含 zerotier；`appdetail` 404 |
| 小米 `app.mi.com`、华为 `appgallery.huawei.com` | 详情页 200 但页面无包链接 |
| apkpure / apkcombo / uptodown / apkmirror | PC 与手机两侧均**连接被断或超时**（`000`/timeout） |
| GitHub `zerotier/android` | 404（该仓库不存在） |

判断依据：ZeroTier 官方安卓版只在 Google Play 发布，国内渠道无镜像 → 需要加速器 + Play + 谷歌账号，成本高于换方案。

## 3. IPv6 直连负结果（实测，非推断）

- 家里宽带 PC 与两机在家用 WiFi 下都有可出网的公网 IPv6（`2409:8a55:...`/`2409:815a:...` 前缀）。
- 关闭 WiFi 只留 5G 后：手机仍拿到 `2409:815a:5110:5d1:.../64` 地址，但 `ip -6 route` 无默认路由，`curl -6` 立即 `Network is unreachable`，`/system/bin/ping6` 报 `connect: Network is unreachable`；Android 自带 `ping` 不支持 `-6`。
- 公网侧反向探测同样不通：`r.jina.ai` 代理取 `http://[公网IPv6]:26557` 全部 `WinError 10060`，服务端探针日志只有 `HTTP LISTENING [::]:26557` 而无入连。
- 结论：**「有 5G 信号/有 IPv6 地址」≠「有 IPv6 出口」**。手机在公司/移动网络下几乎拿不到可用 IPv6，不能作为主方案。
- 收尾已把两台手机恢复到原状（都回连家庭 WiFi `192.168.110.x`，移动数据开关复原），未改动系统设置。

## 4. 被控端本地状态（保持有效）

- 被控服务 `com.screen.remote.android`（另有 `com.xlfd.gongwangtong`）本地部分完成度高：`adbd` 与主进程均在跑，内核 tcp 表显示 `5555`（hex `15B3`）在 `0.0.0.0` 与 `::` 上 LISTEN。
- 缺的只有**服务端签发的外网地址**（`lsftp.site/api/adbtunnel` → `trial_expired`），因此中继换谁都能用，`5555` 这个被控端口不用改。
- 排查方法论修正：Android 16 限制普通应用只能看自己进程的套接字，**Termux 内 `cat /proc/net/tcp` 返回空是权限所致，不是没有监听**；查监听必须走 adb shell。

## 5. PC 侧工具链（可复用）

- 电脑上没有独立 platform-tools，但有 vivo 手机助手自带 adb：`D:\vivo\pcsuite\adb_41\adb.exe`，可直接连两台机。
- 设备标识：`V2243A` = iQOO 11（家中/被控端），`V2505A` = iQOO 15（公司/控制端）。
- 常用只读检查：`adb -s <SERIAL> shell ip -6 addr`、`ip route`、`cat /proc/net/tcp`、`dumpsys package <pkg>`；UI 自动化用 `uiautomator dump` + `input tap X Y`（坐标取自 dump 的 bounds 中心）。

## 6. vivo 上 adb 安装 APK 的两个坑

1. **安装确认弹窗**：`adb install` 触发 vivo「外部来源应用」二次确认，`uiautomator dump` 可见文本 `来自"未知来源"`、`继续安装`、`继续安装第三方应用需身份验证`；必须 `input tap` 点「继续安装」才会 `Success`。
2. **`INSTALL_FAILED_ABORTED: User rejected permissions`**：用户当时正在用手机、把弹窗划掉/拒绝就会得到这个错。重试安装即可，不是包损坏。**用户在用手机时不要抢操作**（本次用户已明确要求）。

## 7. Tailscale 落地步骤（本次实际走通到授权页）

1. 取包：GitHub release `tailscale/tailscale-android` 最新版，资产 `tailscale-android-universal-1.104.6.apk`（105,727,207 B）；直连只有 ~0.04 MB/s，用 12 线程分段下载，42 s 完成。
2. 安装：`adb -s <SERIAL> install -r tailscale-android-universal-1.104.6.apk`；11 一台一次过，15 一台被拒后重点弹窗通过。
3. 启动：`adb shell am start -n com.tailscale.ipn/.MainActivity`，首屏 `Welcome to Tailscale` + `Log in`。
4. 登录页：点 `Log in` 会拉起浏览器到 `login.tailscale.com/login?next_url=/a/<authkey>`；手机侧 `curl` 该页 200（Apple/GitHub/Google/Microsoft 四种登录）。手机上可用浏览器：`com.microsoft.emmx`(Edge)、`com.vivo.browser`、`com.android.browser`。
5. 账号态：在 Edge 里打开授权链接时页面直接显示「把 V2243A 接入你的 tailnet」+ `Connect device`，说明浏览器内已有登录态 → **这一步只需用户点一下确认，助手不能代点**（授权是设备入网的用户同意动作）。
6. 两台都确认后各得一个 `100.x.y.z`，此后 Screen Remote 主机填 11 的 `100.x.y.z`、端口 `5555`，**一次填好长期不变**（ZeroTier/Tailscale 的 managed IP 是固定分配，不是 DHCP 租约）。可在后台 Members 页给 11 手动绑定固定 IP，重装也不变。

## 8. 给后续会话的操作纪律

- 用户明确说过：**他在操作手机时助手停手**，不要再 `input tap`；需要动手先问一句或等他示意。
- 打卡已经完成，不要再把「今天的打卡」当作时间压力去催方案选型。
- 未经用户点选，不要在他手机上连续点击商店/浏览器页面（曾因为他人切到微信而中断过一次）。
- 中继服务器这一段必须由用户提供（VPS 凭据或第三方账号登录），其余 adb 侧工作助手可全部代做。
