---
id: "fcf7b004-2733-48e9-abe5-362220f6ead6"
title: "C 盘清理安全分级（本机实测）：可删 10.6 GB、禁删 12 项与 DSH/REA 目录的可删性判据"
description: "2026-11-25 对本机 C 盘逐目录实测的清理分级：A 类可删清单（Miasma 日志、rea-bundle\\cache、SquirrelTemp、updater 残留等 10.6 GB）、B 类有代价项、C 类禁删（DSH 运行时/插件/vendor/redteam/WinSxS/Installer/WindowsApps.tmp）、每项判定证据与搬移式暂存删除法。"
status: "active"
created_at: "2026-11-25T14:05:29.054Z"
updated_at: "2026-11-25T14:05:29.054Z"
content_hash: "cb9b3b69d3d24e214b216fe1b35e2246e945b4767b5119c7dac90dbb1fe514b2"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-38d14193-cb46-4f94-81f5-2cd11199e885"
memory_body_ids:
  []
---

# C 盘清理安全分级（2026-11-25 实测）

场景：用户要求"再确认一遍哪些可删、哪些不能删，别把自己删死，同时保证系统和其它软件正常运行"。全程只取证、未删任何文件。
主机：Windows x64，C: 168.90 GB 已用 / 306.90 GB 空闲，D: 137.50 GB 已用 / 794.00 GB 空闲（D 盘空间充足，支撑"搬移暂存"方案）。E 盘不存在。

## A 类：可删（合计约 10.67 GB）

| 路径 | 大小 | 判定证据 | 代价 |
|---|---|---|---|
| `%LOCALAPPDATA%\Miasma\Saved\Logs` | 6.90 GB | UE4 游戏日志，9 个 `Miasma-backup-2025.10.*.log`，最新写入 2025-10-18，一个月未改动；同级的 `Config / SaveGames / TBLCustom` 不动 | 游戏下次启动重建 Logs 目录 |
| `~\.dsh\plugins\rea-bundle\cache` | 0.78 GB | `bundle.manifest.json` 中 `cache` 命中 0 次、`vendor` 命中 17 次；`bundle.json` 的 6 个 path 全部指向 `vendor\`；`rea-shim.mjs:119`、`rea-guide.mjs:80` 只解析 `plugins/rea-bundle` 根 | 现有 REA 功能不受影响；只有重装/补 bundle 时需联网重下 0.78 GB |
| `%LOCALAPPDATA%\SquirrelTemp\tempd,tempb` | 0.85 GB | Wand 安装器解包残留（`Wand.nuspec` + `lib/package`），安装器进程已结束 | 无感 |
| `%LOCALAPPDATA%\@deepseek-aidsh-desktop-updater` | 0.56 GB | electron-updater 下载缓存（`installer.exe`、`pending\`），2026-11-23 | 下次更新自动重下 |
| `%LOCALAPPDATA%\CrashDumps` | 0.53 GB | ForgeTax 崩溃转储 8 个 + explorer 2 个 | 无感 |
| `%LOCALAPPDATA%\Temp` | 0.50 GB | 临时目录 | 需跳过占用中文件 |
| `%LOCALAPPDATA%\pcsuite-updater\pending\2.0.exe` | 0.49 GB | 已完成的待安装包 | 无感 |
| `%APPDATA%\Tencent\xwechat\update\download\4.2.1.8\patch.zip` | 0.06 GB | 已打完的微信补丁包 | 无感 |

以上代表性大文件逐个做过独占句柄测试（`File.Open`），全部 OPEN OK，未被占用。

## B 类：删得掉但有代价（需用户点头）

| 路径 | 大小 | 代价 |
|---|---|---|
| `%ProgramData%\IObit\Driver Booster\Backups` | 1.07 GB | 主要是 NVIDIA RTX 3060 驱动备份 `.dbb`，删后驱动异常无法一键回滚 |
| `C:\hiberfil.sys` | 6.30 GB | `powercfg /h off` 可省，但失去休眠与快速启动 |
| `%LOCALAPPDATA%\pnpm\store` | 1.71 GB | 不能手删；`pnpm store prune` 仅清无引用包，收益可能只有几百 MB |

## C 类：禁删（逐项后果）

| 路径 | 后果 |
|---|---|
| `~\.dsh\dsh-ops\shells\niubash-prepared` (0.77 GB) | bash 工具运行时（`niu.exe` + `winuxcmd` + assets），删了 shell/bash 类工具直接失效 |
| `~\.dsh\profiles\desktop\node_modules` (0.70 GB) | DSH 插件本体依赖 |
| `~\.dsh\plugins\rea-bundle\vendor` (1.51 GB) | Ghidra 12.1.4 / JDK 21 / adb / apktool / jadx / frida，删了 REA 全套失效（已验路径存在为 True） |
| `~\.dsh\dsh-runtimes\dsh-primary-runtime` (0.27 GB) | DSH 主运行时 |
| `~\.dsh\sessions` / `attachments` / `storages` (0.27 GB) | 聊天记录与附件 |
| `~\.dsh\redteam` (0.38 GB) | 用户自有 redteam 工具、engagements、purge 备份 |
| `~\.dsh\speech-to-text\sensevoice` (0.23 GB) | 语音识别模型 |
| `~\.dsh\dsh-windows-mcp\toolchain` (0.31 GB) | 桌面控制用 uv 工具链 |
| `C:\Windows\WinSxS` (8.91 GB) | 只能走 `DISM /Online /Cleanup-Image /StartComponentCleanup`，**不加 `/ResetBase`**（加了已装更新无法卸载） |
| `C:\Windows\Installer` (1.56 GB) | MSI 缓存，删了 Office 等无法修复/卸载 |
| `C:\pagefile.sys` (8.50 GB) | 虚拟内存，关闭在高负载下崩溃 |
| `C:\Recovery` (5.51 GB) | 恢复映像，删了无法重置系统 |
| `C:\Program Files\WindowsApps.tmp` (2.99 GB) | 实测 `File.Open` 抛 Access denied；owner = `NT SERVICE\TrustedInstaller`，Administrators 仅 Read&Execute。别 takeown 硬删；走 设置→系统→存储→临时文件 由系统自清 |
| `%APPDATA%\Tencent\xwechat` (2.87 GB) | 微信聊天记录（仅有 `update\` 下的旧 patch.zip 可删） |
| `%LOCALAPPDATA%\Doubao\User Data` (2.58 GB) | 豆包用户数据 |
| `C:\1`（madVR + LAV Filters）、`C:\wzcz\wzcz.exe`、`C:\steam`、`C:\PS`（Photoshop 2025 4.94 GB）、`C:\eSupport` | 软件本体/用户自备工具 |

## 推荐执行法：搬移式暂存（不用 `Remove-Item` 直删）

1. `Move-Item` 到 `D:\_trash_YYYYMMDD\`，保持原相对路径。
2. 搬完体检：DSH 重启一次、REA 跑一次 `binary_session`、游戏启动确认 Logs 重建。
3. 一周无异常后再 `Remove-Item -Recurse -Force D:\_trash_YYYYMMDD`。
4. 全程不删父目录、不用通配符递归，一个目标一条命令。

## 已知不确定项（下次接着核）

- `Miasma.log` 本身若游戏正在运行会被占用；搬运前先确认游戏未启动。
- `plugins\rea-bundle\scripts\rea-bundle-bootstrap.ps1` 未逐行阅读；删 cache 的最坏结果是重装 bundle 时重下 0.78 GB。
- rea-bundle 下另有 `bundle.manifest.json`（27,285 B）与 `mirror.json`（pluginVersion 2.0.18，dshHome=`C:\Users\XYD\.dsh`）作为路径与版本取证来源。

相关文档：`335623b9-a8b9-4b1c-a9bc-b316659d6536`（主机插件清单实测快照，可用于判断 `profiles\desktop\node_modules` 里哪些插件仍在用）。
