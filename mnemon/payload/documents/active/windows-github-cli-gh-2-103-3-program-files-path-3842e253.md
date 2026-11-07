---
id: "3842e253-f119-4ca5-9d65-b5da09cb0bf7"
title: "Windows 上装 GitHub CLI（gh 2.103.3）：镜像下载、分段损坏复现、提权落 Program Files 与机器 PATH"
description: "本机 gh 未安装的实证判定链，以及从 GitHub 直连慢→ghfast.top 镜像→分段并行下载产出坏 zip→顺序下载修复→CRC 校验→提权拷入 C:\\Program Files\\GitHub CLI\\bin 并写机器 PATH 的完整可重放流程与沙箱执行怪象。"
status: "active"
created_at: "2026-11-03T14:03:57.164Z"
updated_at: "2026-11-03T14:03:57.164Z"
content_hash: "dee16f4976db37919c2731b2494aa5a11ae1a7a5b79bb9063fcf37868a58dc35"
source_paths:
  - "gh-probe.js"
  - "gh-mirror-probe.js"
  - "gh-dl.js"
  - "gh-pdl.js"
  - "gh-seq.js"
  - "install-gh.ps1"
  - "launch-gh.ps1"
  - "gh-install/gh.zip"
  - "gh-install/gh/bin/gh.exe"
session_ids:
  - "16276e03-7463-47a9-9ce9-93593ca7fb30"
memory_body_ids:
  []
---

# 在 Windows 上安装 GitHub CLI（gh 2.103.3）

场景：用户要求确认 gh 是否安装；实测未安装后，在同一会话内完成下载、校验、提权安装与 PATH 写入。工作区 `D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置`，文件门禁 workspace-write。

## 1. 结论速查

| 项 | 值 |
|---|---|
| 版本 | `gh version 2.103.3 (2026-10-26)` |
| 落盘 | `C:\Program Files\GitHub CLI\bin\gh.exe` |
| 机器 PATH | 已含 `C:\Program Files\GitHub CLI\bin`（`machinePATH_has_bin=True`） |
| 安装包 | `gh_2.103.3_windows_amd64.zip`，15197187 B，`unzip -t` 全 OK |
| 有效下载路线 | 直连慢 → ghfast.top 镜像 + **顺序**下载（57–60 KB/s，265.5 s） |
| 生效条件 | **完全退出并重启 DSH Desktop**，新进程才继承机器 PATH |
| `DSH_GH_PATH` | 未设（PATH 已覆盖；写用户环境变量被沙箱拒） |

## 2. 「未安装」的判定链（值得复用的穷举口径）

`gh: command not found`（bash）、`where.exe gh` 找不到、User+Machine PATH 无 GitHub 条目、注册表卸载项 `DisplayName -match 'GitHub CLI'` 为空、以下路径全部不存在：`C:\Program Files\GitHub CLI`、`(x86)` 同名、`%LOCALAPPDATA%\GitHub CLI`、scoop shims、chocolatey bin、WinGet Links。顺带确认 git 独立存在（PortableGit 2.56.0），gh 不随 git 安装。

## 3. 下载：为什么弃直连、又为什么弃分段

- GitHub 直连实测约 46 KB/s（15 MB 需 5 分钟以上），首轮 node 下载 120 s 未完成即转后台并取消。
- 镜像探测（1 MB 取样）：`ghfast.top` 206 / 6.1 s，`gh-proxy.com` 206 / 8.9 s，`ghproxy.net` 502，直连 206 / 21.6 s。选 ghfast.top。
- **分段并行会产出坏包**：8 分片 × 2 MB、8 并发，脚本自报 `DONE bytes=11002883/15197187 chunks=8/8 failed=2`——失败的 2 片被当成成功收尾，文件大小却写成了目标值。解压时 `zlib.error: Error -3 while decompressing data: too many length or distance symbols` 暴露问题。教训：**分片下载必须校验每片字节数和整体大小/CRC，不能只信脚本的 DONE 行**。
- 顺序下载兜底脚本 `gh-seq.js` 直接写文件并打印进度与 `saved ... ok=true`，得到完整 15197187 B；`unzip -t` 报 `No errors detected`，`bin/gh.exe` 与 LICENSE 均 OK。
- 试过解压工具：系统 `/usr/bin/unzip` 可用，Python `zipfile` 对坏包报上述 zlib 错。校验优先用 `unzip -t`。

## 4. 安装：落 Program Files 不落用户目录

- 沙箱内直接 `mkdir` 到 `%LOCALAPPDATA%\Programs\ghcli` 和 `C:\Program Files\GitHub CLI` 均 `Permission denied`，故走提权脚本。
- `install-gh.ps1`：提权启动（UAC 由用户确认），把 `gh-install\gh` 拷到 `C:\Program Files\GitHub CLI\bin`，再写机器级 PATH。
- `launch-gh.ps1` 负责拉起并留痕：`launch.txt` 记录 `child_exit=0 enc_len=4360`；日志 `IsAdmin=True`、`copied exe=True`、`version=gh version 2.103.3`、`PATH added=C:\Program Files\GitHub CLI\bin`、`PATH contains bin=True`、`DONE exit=0`。
- 验收：cmd 内 `gh --version` 输出正常；`machinePATH_has_bin=True`。`bin` 目录 ACL 为 Users 只读执行（ReadAndExecute），符合预期。

## 5. 沙箱执行怪象（不是 gh 的问题）

1. `/c/Windows/System32/whoami.exe` 在 bash 内报「拒绝访问」，但 `./gh.exe`、绝对路径 gh、cmd 调用 gh 都能跑。说明沙箱对部分系统路径的执行有限制，与本安装无关。
2. PowerShell 里 `& $e --version` 失败：bash → powershell 传参把 `$e` 吃掉（`ResourceUnavailable`），文件本身 `exists=True`。改用 cmd 验证即通过。
3. 写 `HKCU` 用户环境变量（`setx` / `SetEnvironmentVariable`）被拒：「不允许所请求的注册表访问权」。所以 `DSH_GH_PATH` 未设，靠机器 PATH 覆盖。

## 6. 未验证 / 风险

- **插件到底读 PATH 还是只读 `DSH_GH_PATH` 未确认**：全盘 grep `DSH_GH_PATH` 120 s 未扫完已放弃，未看到插件源码。重启 DSH 后若仍报找不到 gh，再提权写用户级 `DSH_GH_PATH=C:\Program Files\GitHub CLI\bin\gh.exe`。
- 装的是 `windows_amd64` 包；Windows 10 19045 + exe 实际跑出版本号，反证架构匹配。
- 相关背景：`9f1c0b6a-36af-49c5-845c-615df6eb6ba1`（SkillHub 在 D 盘的手动安装）、`a70dee7a-4b23-4da8-bfa5-28af3ee96f1e`（本机访问 GitHub 的可行方式）。

## 7. 可复用脚本（工作区内）

- `gh-probe.js`：探测最新 release tag 与 asset 大小。
- `gh-mirror-probe.js`：1 MB 取样测速，比较直连与各镜像。
- `gh-dl.js` / `gh-pdl.js`：整体/分段下载（分段版**不可信**，见 §3）。
- `gh-seq.js`：顺序下载 + 进度 + 落盘字节数，最终有效路线。
- `install-gh.ps1` / `launch-gh.ps1`：提权拷贝 + 机器 PATH + 日志留痕。
- 产物：`gh-install/gh.zip`（已校验）、`gh-install/gh/bin/gh.exe`。
