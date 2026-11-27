---
id: "ceb0a5ae-86a9-454d-bc5a-80911545134b"
title: "C 盘清理执行结果与两个真实阻塞：IObit ProgramData ACL 需提权、自身后台扫描进程句柄锁文件（Restart Manager 定位法）+ Miasma 日志遥测判定"
description: "2026-11-25 按既有 A 类清单实际执行删除的实测记录：净释放 8.87 GB、C: 可用 307.32→316.19 GB；717 MB 日志被自己残留 pwsh 扫描任务锁住的 Restart Manager 定位与解除；ProgramData\\IObit\\Driver Booster\\Backups 1.27 GB 因 Medium 完整性级别 + Administrators 属主而 26 个文件全 Access denied 及管理员解法；Miasma 6.9 GB 日志遥测取证结论（UTracking POST 到 EC2:4711、ClearOSCache、无注入/驱动/注册表写入）。"
status: "active"
created_at: "2026-11-25T14:26:10.408Z"
updated_at: "2026-11-25T14:26:10.408Z"
content_hash: "3623c7853724edf8da5526b36c5a61c8b3969e1280eb3e987682b34362706e56"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-60f3fae0-07da-48b4-a7fe-f6cecb040a94"
memory_body_ids:
  []
---

# C 盘清理执行结果与两个真实阻塞（2026-11-25 实测）

清理分级与 A/B/C 判据见既有文档 `fcf7b004-2733-48e9-abe5-362220f6ead6`（C 盘清理安全分级）。本文只记录**实际执行**后的结果、两个卡住的项及其根因，以及 Miasma 那 6.9 GB 日志的取证结论。

## 1. 执行结果

| 目标 | 大小 | 结果 |
|---|---|---|
| `%LOCALAPPDATA%\Miasma\Saved\Logs` | 6.89 GB | 已删空（9 个 .log） |
| `%LOCALAPPDATA%\SquirrelTemp\tempd` / `tempb` | 0.85 GB | 已删 |
| `%LOCALAPPDATA%\CrashDumps` | 0.53 GB | 已删（目录本身消失） |
| `%LOCALAPPDATA%\Temp` | 0.50 GB | 删 0.32 GB，剩 0.18 GB 被运行中进程占用（正常） |
| `%LOCALAPPDATA%\pcsuite-updater\pending\2.0.exe` | 0.49 GB | 已删 |
| `%APPDATA%\Tencent\xwechat\update\download\4.2.1.8\patch.zip` | 0.05 GB | 已删 |
| `C:\ProgramData\IObit\Driver Booster\Backups` | 1.27 GB | **未删成**，26 个文件全 Access denied |

C: 已用 168.42 → 159.55 GB，可用 307.32 → 316.19 GB，**净释放 8.87 GB**。
用户明确保留、逐项核对仍存在：`.dsh\plugins\rea-bundle\cache`、`vendor`、`AppData\Local\@deepseek-aidsh-desktop-updater`、`.dsh\dsh-ops\shells\niubash-prepared`、`.dsh\profiles\desktop\node_modules`、`Miasma\Saved\{SaveGames,TBLCustom\id,Config}`。

## 2. 阻塞一：717 MB 日志「被另一个进程占用」——其实是我自己的残留后台任务

- 现象：`Miasma-backup-2025.10.15-06.06.01.log`（717.1 MB）反复报 *The process cannot access the file ... being used by another process*，改名法同样失败。
- 定位：用 **Restart Manager**（`RmStartSession`/`RmiRegisterResources`/`RmGetList` 的 PowerShell 封装）查询持有者 → `pid=2260 app=PowerShell 7`；再用 `Win32_Process` 取命令行，含 `$dir='C:\Users\XYD\AppData\`，即上一轮全量扫描的后台 pwsh 任务仍在持句柄。
- 处置：`Stop-Process -Id 2260 -Force` 后该文件立即删除成功，`Logs` 目录条目归 0。
- 可复用教训：批量扫描/统计脚本若以后台任务形式留在运行，会长期持有文件句柄，导致后续删除随机失败；**删除前先清自己起的长驻扫描进程**。Restart Manager 是「谁占着这个文件」的首选定位手段，比装 `handle.exe` 省事。

## 3. 阻塞二：IObit 备份删不掉是权限，不是文件坏

证据链：

- 当前进程完整性级别 `Mandatory Label\Medium Mandatory Level`（S-1-16-8192），**未提权**（Administrator 角色生效 = False）。
- ACL：`BUILTIN\Administrators`（FullControl）、`NT AUTHORITY\SYSTEM`（FullControl）、`CREATOR OWNER`；`BUILTIN\Users` 仅 ReadAndExecute + Write。
- `takeown /f ... /r /d y` → *The current logged on user does not have ownership privileges on the file (or folder)*。
- `icacls ... /grant ...:F /t` → *Successfully processed 0 files; Failed processing 26 files*。
- 文件名是中文，控制台按 GBK 显示为乱码（如 `Ӣ�ض�?...`），不影响判定，但脚本处理时须用 UTF-8 / `-LiteralPath`。

管理员终端解法：

```powershell
takeown /f "C:\ProgramData\IObit\Driver Booster\Backups" /r /d y
icacls "C:\ProgramData\IObit\Driver Booster\Backups" /grant "$env:USERNAME:(OI)(CI)F" /t
Remove-Item "C:\ProgramData\IObit\Driver Booster\Backups\*" -Recurse -Force
```

若提权后仍失败，先停 IObit 相关服务/进程（服务可能持有句柄）再删。

## 4. Miasma 6.9 GB 日志的结论（原问题：这游戏对我电脑做了什么）

样本：`%LOCALAPPDATA%\Miasma\Saved\Logs` 下 9 个 log，共 6.9 GB；UE4 游戏 Miasma v1.01（Steam AppId 1649010，引擎 4.27.2 Shipping）。游戏本体目录 `D:\SteamLibrary\steamapps\common\Miasma\` 已不存在 → 日志为死数据。

- **写入范围**：仅 `Saved\` 下 `Logs`、`Config\WindowsNoEditor\*.ini`（1920×1080、画质档、`zh-Hans`）、`Config\CrashReportClient\UE4CC-*`（5 个，各 230 B）、`SaveGames\`（含 `steam_autocloud.vdf`）、`TBLCustom\id`（UserGUID）。**未**注入其他进程、未装驱动/服务、未写注册表、未读浏览器或文档。
- **系统级动作**：`LogTemp: Warning: Clearing the OS Cache` 一行，对应 UE4 `FPlatformMisc::ClearOSCache`（Trim 文件缓存，不动数据）。
- **联网三通道**：Steam API（成就/排行榜，多次 `k_EResultFail`）、Epic EOSSDK 1.14.2 初始化、GOG 工厂 `FOnlineFactoryGOG`。
- **自带遥测（唯一值得关注项）**：`UTracking::Send()` → `POST ec2-13-53-201-224.eu-north-1.compute.amazonaws.com:4711/t00002g`。9 局 9 次，`Compressed 8611414 to 107811`（压缩前 8.6 MB → 实际发送约 108 KB；全量日志去重后仅此 1 个 URL），载荷为击杀记录（Killer/Victim GUID、死亡位置、`Spike Limit Reached Num:100`）。发起方日志分类 `ZoneLog` 全部来自 `/Script/Miasma` 的类（`AZoneHUD`、`ATacticalPlayerController`、`ZoneKeyMappings`），判定为**游戏自带运营埋点**，非外挂/木马。
- 残余不确定：未解 pak 反编译 `UTracking` 确证；日志只记 `host:port` 未记 scheme（http/https 未知）。
- 机器指纹（仅存在于本地日志）：计算机名/用户名、i7-11800H、RTX 3060 Laptop、`OrayIddDriver Device`（向日葵远程桌面虚拟显示器，仅被枚举）。

## 5. 操作要点

1. 删前先确认目标不属于运行中的程序与其临时文件；`Temp` 残留 0.18 GB 属常态。
2. 文件「被占用」优先后台任务自省（Restart Manager → pid → 命令行核对），再怀疑外部进程。
3. `ProgramData` 下第三方软件（IObit 等）备份目录默认需管理员 + 改属主，Medium IL 下必然 Access denied，不要重复尝试。
4. 卸载后的 UE4 游戏日志是纯死数据；删 `Logs`/`Config` 无副作用，`SaveGames` 与 `TBLCustom\id` 保留。
