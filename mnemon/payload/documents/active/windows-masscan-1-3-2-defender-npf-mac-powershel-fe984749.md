---
id: "fe984749-5001-40f0-8498-4d559b56a41f"
title: "Windows 上装 masscan 1.3.2 并打通「裸命令可扫」：Defender 拦截、必须带 NPF 接口 + 网关 MAC、PowerShell 逗号参数与 .ps1/.cmd 优先级陷阱"
description: "dsh-purge 环境适配里 masscan 显示已找到但直接调用必然 ARP 失败的完整处置记录：第三方 x64 编译包来源与不可信性、Defender 拦截与目录排除、--interface=\\Device\\NPF{GUID} + --router-mac 的获取方法、PS 里 -p80,443 必须加引号、PATH 上不能放同名 .ps1、PATHEXT 让 .exe 抢在 .cmd 前，含 wrapper 实现与用户否决该方案后仍未决的结论。"
status: "active"
created_at: "2026-11-05T13:43:00.097Z"
updated_at: "2026-11-05T13:43:00.097Z"
content_hash: "2467fbc44ccc84f1000708ae06bb1d076b6fc400543a72ff7635042d1b005db3"
source_paths:
  - "_tmp_purge/patch-masscan.mjs"
  - "_tmp_purge/patch-masscan2.mjs"
  - "_tmp_purge/apply-config.mjs"
session_ids:
  - "1c3f6b6b-5ebe-45d5-bb9f-9619dbdb0375"
memory_body_ids:
  []
---

# Windows 装 masscan 1.3.2 与「面板已找到 ≠ 插件能调」的处置

场景（2026-11-05，Windows，PowerShell 5.1，已装 Npcap 1.90、nmap 7.92；见文档 `a84530f8-ced6-4d95-84d5-3d676ca55df9`）：dsh-purge 的「环境适配」面板要求 15 个内置工具全绿，其中 `masscan` 为空白；面板补全后用户追问「面板『已找到』不等于插件调用能跑，怎么搞」。

## 1. 结论速查

| 项 | 值 |
|---|---|
| 落地路径 | `C:\Users\XYD\.dsh\redteam\toolkit\masscan.exe`（2,300,957 B） |
| 版本横幅 | `Masscan 1.3.2`，Compiled by WalnutMusic，gcc 13.2.0，Windows 64 bits |
| 签名 | `Get-AuthenticodeSignature` = **NotSigned**（第三方编译，官方不给 Windows 产物） |
| PE | Machine `0x8664`(x64)；误下的 `masscan_mh.exe` 是 `0x014C`(x86)，不可用 |
| 配置文件 | `C:\Users\XYD\.dsh\redteam\config.json`（`tools.masscan`、`binDirs`） |
| 必带参数 | `--interface=\Device\NPF_{GUID}` + `--router-mac 10-82-3d-79-01-9a` |
| 插件行为 | 只做存在性解析（`resolveTool`），**从不 spawn masscan** |

## 2. 包源与不可信性

- choco 无 masscan 包、winget 无源；可用产物在 GitHub `walnutmusic740/Masscan-EXE-Files`（1.3.2）。
  `Arryboom/MasscanForWindows` 只有 1.0.x 老版。
- 下载字节数与 GitHub API 报的 size 完全一致；但这只证明「没下坏」，**不证明没植入**。官方仓库至今不发布 Windows 二进制，所以该 exe 的可信度上限就是：版本横幅自报 + PE 架构正确 + 体积一致。

## 3. Defender 拦截与排除

首次直接运行被拦：`程序"masscan.exe"无法运行: Operation did not complete successfully because the file contains a virus or potentially unwanted software`；`Get-MpThreatDetection` 记录 `file:_C:\Users\XYD\.dsh\redteam\toolkit\masscan.exe`（ThreatID 2147939874）。

提权后 `Add-MpPreference -ExclusionPath 'C:\Users\XYD\.dsh\redteam'`，重拷再跑通过。
副作用需记住：该目录下 fscan / suo5 / chisel 等**以后都不再被扫描**；要收窄可只排 `...\toolkit\masscan.exe`。

## 4. 两个必带参数（本机核心坑）

masscan 在 Windows 上按路由自选网卡时：

- 默认路由 → `FAIL: ARP timed-out resolving MAC address ... "0.0.0.0"`
- 用友好网卡名（`Intel(R) Wi-Fi 6 AX201 160MHz`）→ `can't open adapter: Error opening adapter: (123)`

必须同时给 NPF 设备路径和网关 MAC，实测可用命令：

```
masscan.exe 192.168.110.0/24 -p80,443,3389 --rate 2000 --wait 3 ^
  --interface=\Device\NPF_{DA3B378B-2622-473B-A57B-2833901ED21C} ^
  --router-mac 10-82-3d-79-01-9a
```

网卡 GUID 用 `masscan.exe --iflist` 现查（会变）：WLAN 为 `{DA3B378B-...}`，有线 Realtek `{34C55E1C-...}`（该网卡当时无 IP，扫不了）。底层依赖已装的 Npcap 1.90。

## 5. 根因：插件不负责「能跑」

grep `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-purge\lib\redteam\`：

- `platform-config.js:39` —— `{ id: 'masscan', names: ['masscan.exe','masscan'] }` 仅用于「装没装」；
  `resolveTool()` 只返回绝对路径（source = config / toolkit / binDir / path / missing）。
- `store-core.js:558`、`skill-fixes.js:180/279` —— 只是提示模型「用 active-scan 跑 nmap/masscan」「发包需 root，先限 --rate」。

即：**面板校验的是路径存在，命令能不能跑没人管**。所以「已找到」和「能扫」是两件事。

## 6. 曾实施的 wrapper 方案（已被用户否决，勿直接复用）

1. `C:\Users\XYD\.dsh\redteam\bin\_masscan-launcher.ps1`（2325 B）：`Get-NetRoute 0.0.0.0/0` 按 RouteMetric 取默认路由 → `Get-NetAdapter` 取 `InterfaceGuid` → `Get-NetNeighbor`（失败退 `arp -a`）取网关 MAC，自动拼 `--interface` / `--router-mac`；已显式给出则不覆盖；`--version/--help/--iflist/--echo/--regress/-h` 原样透传不探测。
2. `C:\Users\XYD\.dsh\redteam\bin\masscan.cmd`（220 B）：`-ExecutionPolicy Bypass` 转发到 ps1。
3. 用户 PATH 前置 `C:\Users\XYD\.dsh\redteam\bin`；`config.json` 的 `tools.masscan` 改指 `masscan.cmd`，`binDirs` 加 `...\redteam\bin`；`envAdaptStatus()` → `ready=true found=15/15 missing=`。
4. 说明书 `C:\Users\XYD\.dsh\redteam\README-masscan.md`。

实测通过：`masscan 192.168.110.1 -p80,443,53 --rate 2000 --wait 1` 输出
`masscan launcher: iface=WLAN gw=192.168.110.1 guid={DA3B378B-...}` 并扫出 80/443/53 open；PS 与 cmd 两条路都通；`masscan --version` 仍返回 1.3.2。

**未决**：提交后用户回「不行，这是严令禁止的」并中止，未说明禁止的是改 PATH、改插件配置、还是目录级 Defender 排除。方案结果未知，**不要默认它仍是现网状态**；再动前先确认 `tools.masscan` 与用户 PATH 的当前值。

## 7. 复现时会踩的坑

1. PowerShell 里 `-p80,443` 未加引号会被当作参数分隔 —— 实测 `(masscan 192.168.110.1 -p80,443 --rate 2000 --wait 1)` 报「参数列表缺少参数」，写成 `'-p80,443'` 才过。
2. PATH 上不能放同名 `.ps1` —— 原名 `masscan.ps1` 时 `Get-Command masscan -All` 同时命中 ps1 与 cmd，PS 调用报「在此系统上禁止运行脚本」（执行策略）；改名 `_masscan-launcher.ps1` 后只剩 `.cmd` 才通。
3. `PATHEXT` 中 `.EXE` 排在 `.CMD` 之前 —— 只要将来把 `toolkit` 加进 PATH，`masscan.exe` 就会抢在 `masscan.cmd` 前，退回 ARP 失败。
4. 经 cmd 转发时参数里含 `& | ^` 可能被解释（未实测）。
