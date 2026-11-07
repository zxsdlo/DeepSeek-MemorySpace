---
id: "184bfdf6-98b1-41fd-a4f0-0be2cb4b7831"
title: "在 Windows 上补装 Npcap Wi-Fi(802.11) 组件 npcap_wifi：netcfg 安装、双服务共映像冲突、独立驱动映像、monitor 模式错误 50 的硬件判定"
description: "Npcap 1.90 已装但缺 Wi-Fi 过滤组件时的补装流程：Dot11Support=1、netcfg -c s -i nmap_npcap_WIFI 装服务、npcap/npcap_wifi 共用 npcap.sys 导致 sc start 报 2/183 的解法（复制独立 npcap_wifi.sys 并改 binPath）、WlanHelper 切 monitor 报 error 50 = ERROR_NOT_SUPPORTED 应判定为网卡硬件不支持而非配置问题，含验收与回滚命令。"
status: "active"
created_at: "2026-11-05T13:23:52.355Z"
updated_at: "2026-11-05T13:23:52.355Z"
content_hash: "e7b487ff05154cf500a568fb21c46e694a4226fb80172841eada08eb63aa10cb"
source_paths:
  []
session_ids:
  - "0e149e2c-8afd-40dc-81d2-1be8d6d7cf13"
memory_body_ids:
  []
---

# Windows 补装 Npcap Wi-Fi 组件 npcap_wifi 与监听模式可行性判定

场景（2026-11-05，Windows 10 19041 / PowerShell 5.1 / Npcap 1.90 / nmap 7.92）：
标准 `npcap` 驱动已装且 nmap 抓包正常，但系统里**没有** `npcap_wifi` 服务，`WlanHelper` 只能读到 `mode = managed`。目标是补装 Wi-Fi 过滤组件、并确认这台机器能不能进监听模式抓 802.11 帧/握手包。
前置文档：`a84530f8-ced6-4d95-84d5-3d676ca55df9`（Npcap 主驱动的安装、ARM64 包陷阱、GUI 自动点装）。

## 1. 顺序：先开 802.11 参数，再用 INF 装服务

```powershell
# 1) 打开 Dot11(802.11) 支持，安装器没勾 Wi-Fi 支持时它是 0
reg add "HKLM\SYSTEM\CurrentControlSet\Services\npcap\Parameters" /v Dot11Support /t REG_DWORD /d 1 /f

# 2) 用 INF 里的 Wi-Fi 过滤组件装服务（-c s = 服务类组件，-i = 组件 ID）
netcfg -v -l "C:\Program Files\Npcap\npcap.inf" -c s -i nmap_npcap_WIFI

# 3) 重绑过滤器（让新组件真正挂到网卡上）
& "C:\Program Files\Npcap\NPFInstall.exe" -r2
```

要点：
- 组件 ID 是 `nmap_npcap_WIFI`（标准组件是 `nmap_npcap`）。**不要用 `-c n`**（网络适配器类），实测 exit=-1 只回显帮助文本、什么也没装。
- 成功判据：`netcfg` 输出「完成」，`npcap.inf` 被复制成 `C:\Windows\INF\oem41.inf`；`sc qc npcap_wifi` 出现 `TYPE=1 KERNEL_DRIVER`、`GROUP=NDIS`、`DisplayName=Npcap Packet Driver (NPCAP) (Wi-Fi)`。
- `pcap.inf` 里 `[FilterWiFi.svc]` 写的是 `StartType = 3`（DEMAND_START），注释说明安装器会另行禁用；实际落地就是 demand，**不要按 `npcap` 的 1(SYSTEM_START) 去对齐**。
- 绑定检查：`Get-NetAdapterBinding` 里应看到 `WLAN → nmap_npcap_WIFI Enabled=True`（标准 `nmap_npcap` 仍绑 WLAN/以太网/vEthernet）。
- 早期踩过的次生坑：`reg delete ...\Services\npcap_wifi /f` 直接删会被拒（Access is denied），且删注册表项≠卸载组件；正确路径是 `netcfg` 装/卸。

## 2. 核心坑：两个服务不能共用同一个 npcap.sys

装好后 `sc start npcap_wifi` 会失败，现象随状态变化：

| 状态 | 报错 | 含义 |
|---|---|---|
| `npcap` 已 RUNNING | `StartService 失败 2` 系统找不到指定的文件 | 驱动映像被另一实例占用，加载器取不到 |
| 改成独立映像后 `npcap` 仍 RUNNING | `StartService 失败 183` 当文件已存在时无法创建该文件 | 同名驱动对象/映像已存在 |
| `npcap` STOPPED 后起 `npcap_wifi` | **成功**，STATE=4 RUNNING | 二者互斥，同时最多一个 |

即 `npcap` 与 `npcap_wifi` 默认都指向 `\SystemRoot\system32\DRIVERS\npcap.sys`，**天然互斥**；`sc config` 改 start 类型、`Restart-NetAdapter WLAN`、改 `Dot11Support` 都救不了。

标准解法（实测可行）：给 Wi-Fi 服务一份**独立驱动映像副本**，两个服务各自加载不同文件。

```powershell
sc stop npcap_wifi
sc start npcap                                   # 先把标准驱动拉起来
Copy-Item C:\Windows\System32\drivers\npcap.sys C:\Windows\System32\drivers\npcap_wifi.sys
Get-AuthenticodeSignature C:\Windows\System32\drivers\npcap_wifi.sys   # 期望 Valid（Npcap 签名对同名副本仍有效）
sc config npcap_wifi binPath= System32\drivers\npcap_wifi.sys
```

注意：即便换了独立映像，只要 `npcap` 在 RUNNING，`sc start npcap_wifi` 仍可能报 183；稳妥用法是**按需切换**：

```powershell
sc stop npcap; sc start npcap_wifi     # 用 Wi-Fi 组件时
sc stop npcap_wifi; sc start npcap     # 用完切回标准驱动（nmap 依赖它）
```

## 3. 监听模式：error 50 是硬件不支持，不是没配好

```powershell
& "C:\Program Files\Npcap\WlanHelper.exe" WLAN mode            # 读当前模式
& "C:\Program Files\Npcap\WlanHelper.exe" WLAN mode monitor    # 切监听
```

实测在 `npcap_wifi` 真正 `Running=True`（`Win32_SystemDriver` 确认）的前提下，切 monitor 仍返回：

```
Error: SetWlanOperationMode::SetInterface error, error code = 50 (??????) Failure
```

`50 = ERROR_NOT_SUPPORTED`。说明该 WLAN 网卡（Realtek/Intel 的 Windows NDIS 驱动）不向 Npcap 暴露 monitor 模式，与 Npcap 配置、`Dot11Support`、服务启动类型都无关。结论口径：
- 能抓 WLAN 接口上的**普通以太网帧**；
- 抓不到**原始 802.11 帧 / beacon / 握手包**，aircrack-ng 式握手包捕获在本机做不了；
- 要抓握手包需换支持监听的网卡（常见 Atheros 外置卡）或换 Kali。

排查顺序（避免误判）：先确认驱动真的在跑（`Get-CimInstance Win32_SystemDriver -Filter "Name='npcap_wifi'"`）→ 再执行 monitor 切换 → 只有驱动 RUNNING 时仍报 50 才归因硬件。切完 `WlanHelper WLAN mode managed` 还原，并用 `sc query npcap` + `nmap -sS 127.0.0.1` 确认标准抓包没被弄坏。

## 4. 收尾与回滚

推荐稳态：`npcap` RUNNING（全功能扫描可用）、`npcap_wifi` 保留配置但停用。

```powershell
sc config npcap_wifi start= demand   # 或 disabled 彻底关
sc stop npcap_wifi
sc start npcap
sc query npcap; sc query npcap_wifi
nmap --version        # 版本行应含 Npcap-1.90
```

回滚（彻底撤掉 Wi-Fi 组件）：
```powershell
sc stop npcap_wifi
sc delete npcap_wifi
Remove-Item C:\Windows\System32\drivers\npcap_wifi.sys
# 需要的话还原 Dot11Support=0，并用 netcfg 卸载 oem41.inf 对应组件
```
