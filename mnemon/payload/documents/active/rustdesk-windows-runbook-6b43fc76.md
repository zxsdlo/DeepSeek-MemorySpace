---
id: "6b43fc76-36bc-4b19-8087-80e5ed6d6d0a"
title: "RustDesk 自建服务器 Windows 部署脚本包：批处理实测坑与操作 runbook"
description: "hbtest/hbboot/hbstatus 三脚本交付物清单；timeout /t 在重定向 stdin 下零等待的致命 bug 与 ping 延时修法；官方 zip 内 x86_64/ 子目录结构；schtasks 单引号带空格路径与 if...& 短路实测；四步部署 runbook 与 Tailscale 同 tailnet / 真重启依赖。"
status: "active"
created_at: "2026-12-06T13:05:49.554Z"
updated_at: "2026-12-06T13:05:49.554Z"
content_hash: "7f3d7caa1489870a37519c651f1bae92d6fcca8f3c274fc8f91c2fa474bca72c"
source_paths:
  - "rustdesk-server-deploy/hbboot.bat"
  - "rustdesk-server-deploy/hbstatus.bat"
  - "rustdesk-server-deploy/hbtest.bat"
  - "rustdesk-server-deploy/README.md"
  - "rustdesk-server-deploy/明天操作清单.md"
session_ids:
  - "mnemon-review-v1-24a5860d-5bf6-4558-a7a5-08b30f92f6da"
memory_body_ids:
  []
---

# RustDesk 自建 hbbs/hbbr 部署脚本包（Windows）— 实现交付与实测结论

前置背景与根因证据见既有文档 `6f024488-95b7-4a3d-9921-6630f5ecaa58`（Android 被控端被官方 ID 服务器拒��、自建 hbbs/hbbr + Tailscale 方案）。本文档只记录**脚本实现、Windows 批处理的实测坑**与**操作 runbook**，避免与前者重复。

## 交付物

目录 `rustdesk-server-deploy/`（工作区 `D:\百度网盘下载文件\DeepSeek Harness的工作区\杂项\rustdesk-server-deploy\`）：

| 文件 | 作用 |
|---|---|
| `hbtest.bat` | 只读自检，不改动系统。第 7 段测 GitHub 可达性（必须 `=> 200`），第 8 段打印本机 Tailscale `100.x.x.x` |
| `hbboot.bat` | 部署主体，需管理员。`--dryrun` 只打印计划。11 个阶段：need_admin / check_arch / find_tools / read_cfg / ask_tsip / check_ts / check_ports / prep_dir / prep_defender / get_bins / ensure_key / write_launchers / add_firewall / install_tasks / power_cfg / print_result |
| `hbstatus.bat` | 部署后自检：计划任务、进程、TCP 21115-21117、UDP 21116、密钥、日志尾部 |
| `README.md` / `明天操作清单.md` | 说明与排错表、按天执行清单 |

依赖只有系统自带 `curl.exe` + `tar.exe` + `schtasks.exe`，不装第三方。原方案用 nssm 做服务，其下载源返回 503，已弃用，改为**计划任务**（`RustDesk-hbbs` / `RustDesk-hbbr`，SYSTEM、开机即跑）。

## 关键实测结论（Windows 批处理坑）

1. **`timeout /t N` 在 stdin 被重定向时零等待直接返回**，实测输出：
   `ERROR: Input redirection is not supported, exiting the process immediately.`
   后果：`:ensure_key` 里 `timeout /t 9` 实际 0 秒，hbbs 还没写出 `id_ed25519.pub` 就被 `taskkill`，脚本误报「密钥未生成」；`launch-hbbs.bat` / `launch-hbbr.bat` 里的 `timeout /t 5` 会让崩溃重启变成无延迟狂重启、CPU 打满。
   **修法**：全部 5 处替换为 `ping -n (N+1) 127.0.0.1 >nul`。实测 `ping -n 6 127.0.0.1` 耗时 5.07 s，行为等价且不依赖 stdin。
2. **官方 Windows 包解压后不是平铺**：`rustdesk-server-windows-x86_64-unsigned.zip`（1.1.16，约 11.3–11.9 MB）内含 `x86_64/RustDeskServer.Setup.exe`、`x86_64/hbbr.exe`、`x86_64/hbbs.exe`、`x86_64/rustdesk-utils.exe`。`hbboot.bat` 第 187–193 行先找 `%HBDIR%\hbbs.exe`，找不到再 `dir /b /s` 递归，回落到根目录复制，逻辑已覆盖该结构。
3. **`schtasks /tr "'C:\Temp\a b\launch.bat'"` 单引号包裹带空格路径可用**：实测建出的任务命令行正确渲染为 `"C:\Temp\a b\launch.bat"`。
4. **`if "%DRYRUN%"=="1" (...) & exit /b 0` 的 `&` 不受 `if` 约束**：条件为假时 `exit /b 0` 仍执行 —— 这正是想要的短路效果（非 dryrun 直接返回函数体）。依赖这一点写批处理时要明确注释，别当成 bug 修。
5. `hbstatus.bat` 在本机（未部署）跑出的是全 `[X]`（0 通过 / 9 失败），属预期：本机不是目标机。

## 验证状态

- `hbboot.bat --dryrun` 走完全部阶段无中断，打印手机端四项配置值。
- 已下载官方 zip 结构探明（`tar -tf` 只读）。**未在用户工作机上安装或运行 hbbs/hbbr**；用户对在其实体机上做验证提出过疑问，随后已清理 `C:\Temp\rsverify`、`C:\Temp\rsdeploy`、测试计划任务与 `C:\rustdesk-server`，确认无残留（tasks: 0, procs: 0）。
- 结论：验证脚本行为的下载/试跑**不应在用户工作机上进行**，脚本一律拷到目标机执行。

## 操作 runbook（目标机，顺序不可颠倒）

1. `hbtest.bat` 双击（无需管理员）→ 确认第 7 段 `=> 200`、第 8 段打印出 `100.x.x.x` 并抄下。
2. `hbboot.bat` 右键以管理员运行 → 输入上一步的 `TS_IP` → 走完下载/解压/密钥/启动器/防火墙/计划任务/电源设置 → 抄下打印的公钥 Key。
3. **真重启** `shutdown /r /t 0`。Win10「关机再开机」是快速启动（假关机），计划任务不会触发；脚本已 `HiberbootEnabled=0` 但需一次真重启才生效。
4. `hbstatus.bat` 双击 → 必须出现 `状态: 可以用了`，否则别离场（人一离开即永久失联）。
5. 两台手机 RustDesk → 设置 → 网络：ID 服务器 / 中继服务器都填该 `100.x.x.x`，API 留空，公钥填第 2 步那串；改完**从最近任务划掉**再重开，ID 会重新分配。

## 未决 / 依赖

- 两台手机的 Tailscale 必须同一账号 / 同一 tailnet，否则 `100.x` 互不可见，且报错隐蔽（只表现为连接失败）。先做 30 秒验证：手机 A 的设备列表里能否看到手机 B。
- 目标机首次安装 Tailscale 必须在浏览器里点授权，脚本无法代做；若机上已有 ToDesk/向日葵/TeamViewer/AnyDesk 可远程完成，否则必须有人到机器旁按一次。
- 若目标机连不上 GitHub（第 7 段非 200），需改走离线包方案（本地下好 zip 拷过去、跳过下载直接解压）。
- 带宽瓶颈只在上行；P2P 打通后画面不经服务器，服务器只做介绍与中继兜底。
