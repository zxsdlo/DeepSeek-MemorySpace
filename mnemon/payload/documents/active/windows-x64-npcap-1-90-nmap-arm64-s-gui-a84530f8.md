---
id: "a84530f8-ced6-4d95-84d5-3d676ca55df9"
title: "Windows x64 上装 Npcap 1.90 给 nmap 打通原始套接字（ARM64 包陷阱、/S 静默被限、GUI 自动点装与验收）"
description: "本机 nmap 7.92 缺 Npcap 的排查与安装全过程：npcap.com 下发 ARM64 包导致 NPFInstall「不是有效应用程序」、免费版 /S 静默安装 exit 2、改用管理员 GUI + /winpcap_mode=yes 自动按键完成安装、npcap 驱动与 WinPcap 兼容层验收命令，以及 npcap_wifi 未装的处理。"
status: "active"
created_at: "2026-11-05T13:11:32.323Z"
updated_at: "2026-11-05T13:11:32.323Z"
content_hash: "d3c0423c00b1d039013fedb1078c88a7c7695f6e2254268945e1230dce7cc387"
source_paths:
  - "_tmp_purge/install-npcap2.ps1"
session_ids:
  - "82c05dd6-41f3-40c2-92f9-890e2af44007"
memory_body_ids:
  []
---

# Windows x64 装 Npcap 1.90 给 nmap 用（含 ARM64 包陷阱与静默安装被限）

场景：dsh-purge「环境适配」面板里 nmap 只能走 connect() 模式（提示缺 Npcap）。任务要求：装 Npcap、`sc query npcap` 为 RUNNING、`C:\Windows\System32\drivers\npcap.sys` 存在、`nmap --version` 无 Npcap 警告、`nmap -sS 127.0.0.1` 可跑。工作区 `D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置`。

## 1. 结论速查

| 项 | 值 |
|---|---|
| 最终版本 | Npcap 1.90（安装器 `npcap-1.90.exe`，1,325,256 B，SHA256 `682B57E1C05EF375931975C9D6DED40888F4BFDF9F4B11571E654F962F1199B6`） |
| 服务 | `npcap` KERNEL_DRIVER，STATE = 4 RUNNING，START_TYPE = SYSTEM_START |
| 驱动 | `C:\Windows\System32\drivers\npcap.sys`（x64） |
| 安装目录 | `C:\Program Files\Npcap\`（NPFInstall.exe x64） |
| nmap 编译标记 | `Compiled with: ... Npcap-1.90 nmap-libdnet-1.12 ipv6` |
| WiFi 支持 | `npcap_wifi` 未装（安装时未勾 Dot11） |

## 2. 两个关键坑（都属实测结论）

### 2.1 npcap.com 下发的是 ARM64 包

`https://npcap.com/dist/npcap-1.90.exe` → 200，但解包后 `NPFInstall.exe`、`npcap.sys`、`NpcapHelper.exe`、`wpcap.dll`、`Packet.dll` 全部被识别为 **ARM64**；只有 `wpcap_x64.dll` / `Packet_x64.dll` 是 x64。表现：PowerShell 直接调用报

`程序"NPFInstall.exe"无法运行: 指定的可执行文件不是此操作系统平台的有效应用程序。`

在 ARM 机器上按 arch 参数拉包，结果仍是同一份 ARM64 内容——**不按 UA/架构分发**（`-x64/-win64/-amd64/-x86/-arm64` 变体 URL 全 404，只有 `https://nmap.org/npcap/dist/npcap-1.90.exe` 与 `npcap.com/dist/npcap-1.80.exe` 返回 200）。

7-Zip 列包会看到约 10 份同名 `npcap.sys`（各架构各一份，82584 / 71608 / 72120 / 68560 / 66008 / 69792 / 58808 / 56272 / 56280 / 88736 字节，最后一份 88736 就是 ARM64），按名字单文件解压会被覆盖，只剩 ARM64 那份 → 别走「解包 + 手装 inf」的路子。

### 2.2 免费版 `/S` 静默安装被封

对 x64 包跑 `/S` 直接 exit 2（"Installation aborted by script"），什么都没装。`/S /winpcap_mode=yes` 同样无效。

### 2.3 手动 pnputil 也装不出服务

`pnputil /add-driver npcap.inf /install` 虽报「已成功添加驱动程序程序包（发布名称 oem41.inf）」，但 `sc query npcap` 仍 1060（服务未安装）、`drivers\npcap.sys` 不存在——因为 Npcap 的服务是由 `NPFInstall.exe -i` 走 INetCfg 注册过滤器 `nmap_npcap` 建的，INF 本身是 NetService 类轻量过滤器，不是普通 PnP 驱动。同理 `NPFInstall -r` 在服务不存在时也返回 1060。

## 3. 成功路径（可重放）

1. **清残留**：删 `C:\Program Files\Npcap`、`C:\Windows\System32\Npcap`、`C:\Windows\SysWOW64\Npcap`，并清 `oem41.inf` 与两个 `HKLM\SOFTWARE\Npcap` 键。
2. **管理员启动官方 GUI 安装器**，带 `/winpcap_mode=yes`（保留 WinPcap 兼容层，旧工具可直接用）。
3. **自动按键**：安装器无静默接口，用 `SetForegroundWindow` + `SendKeys("{ENTER}")` 逐页确认（License → Options → Install → Finish），实测 6 轮内走完，安装器 exit=0。脚本：`C:\Users\XYD\AppData\Local\Temp\npcap-gui.ps1`，日志 `npcap-gui.log`。
4. **确认内部安装成功**：`C:\Program Files\Npcap\NPFInstall.log` 末尾出现
   `HrInstallComponent: executing, szComponentId = nmap_npcap.` → `_tmain: succeed, nStatus = 0.`
5. **验收**（全部实跑通过）：
   - `sc query npcap` → RUNNING / SYSTEM_START
   - `C:\Windows\System32\drivers\npcap.sys`、`C:\Windows\System32\Npcap\wpcap.dll`、`C:\Program Files\Npcap\NPFInstall.exe` 均存在且为 x64
   - `nmap --version` → `Compiled with: ... Npcap-1.90 ...`，无缺 Npcap 警告
   - `nmap -sS -Pn -n 127.0.0.1` → 135/tcp、445/tcp open，无警告（原始套接字生效，不再是 connect() 模式）

## 4. 附带与遗留

- WinPcap 兼容模式已开：`C:\Windows\System32\wpcap.dll`、`Packet.dll` 存在，只认 WinPcap 接口的旧工具可直接跑。
- 抓 802.11 无线流量需再勾 Dot11 支持：`"C:\Program Files\Npcap\NPFInstall.exe" -r2`（勾选后重跑）。
- 失败脚本留档：`_tmp_purge/install-npcap2.ps1`。
- 提权脚本行为的两个观察：`Start-Process -Verb RunAs` 子进程返回码常为 `-196608`/`0` 而实际动作已执行，别只信 exit code，要用标记文件（`marker exit=0 file=True admin=True`）+ 落地产物判定。
- dsh-purge 面板「环境适配」的 nmap 项在装完后即为完整能力；面板点「刷新」生效。
- 相关文档：Ollama/embedding 见 `03866303-cfe2-4a88-aa12-603abb3aedce`，gh CLI 安装见 `3842e253-f119-4ca5-9d65-b5da09cb0bf7`。
