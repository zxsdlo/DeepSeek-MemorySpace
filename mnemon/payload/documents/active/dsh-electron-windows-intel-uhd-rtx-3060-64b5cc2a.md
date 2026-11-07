---
id: "64b5cc2a-2220-4ac5-a4cf-fbe356f8fab1"
title: "DSH（Electron）独显调度诊断：Windows「高性能」设置无效，渲染仍在 Intel UHD，RTX 3060 只承担拷贝"
description: "ASUS TUF Gaming F15 FX506HM 上让 DeepSeek Harness 走 RTX 3060 的只读取证与方案：GpuPreference=2 已生效但 Chromium 不认，实测 3D 在 Intel LUID、NVIDIA 仅 copy；含无 MUX 的硬件限制、--force_high_performance_gpu 改快捷方式步骤与回退，以及 ACL/执行策略排障记录。"
status: "active"
created_at: "2026-11-04T14:23:49.591Z"
updated_at: "2026-11-04T14:23:49.591Z"
content_hash: "e148db478554f332c84283416f9d40209e348b608821eecd74602f2910e97d0a"
source_paths:
  []
session_ids:
  - "d4c908a6-5f5b-43da-bea8-6fc4031ef500"
memory_body_ids:
  []
---

# DSH（Electron）独显调度诊断（ASUS TUF Gaming F15 FX506HM）

状态：**仅只读取证，未改动任何设置**；方案已拟好，等待用户确认 Q1/Q2 后执行第 1 步。

## 硬件与环境

- 机型：ASUS TUF Gaming F15 `FX506HM_FX506HM`（ASUSTeK）。
- 显卡：Intel UHD Graphics（`PCI\VEN_8086&DEV_9A60`）+ NVIDIA GeForce RTX 3060 Laptop GPU 6GB（`PCI\VEN_10DE&DEV_2520`，驱动 591.86，UUID `GPU-69a88a7b-e50a-93a1-b289-acce16a50eef`）。
- 另有 `OrayIddDriver Device`（向日葵虚拟显示器，`ROOT\DISPLAY\0000`）。
- 电源方案：高性能（`8c5e7fda-...`）。
- 显示器物理接在 Intel 上：`nvidia-smi` 显示 `display_active = Disabled`；FX506HM 无 MUX 直连，**即使渲染搬到 3060，像素仍需经 Intel 输出**——硬件结构，不可改。
- LUID 对照（由 GPU 引擎计数器 + 独占显存交叉确认）：
  - `0x00010171` = Intel UHD（独显显存 0，committed ~535MB）
  - `0x00010568` = NVIDIA RTX 3060（独占 341MB，与 nvidia-smi 342MiB 吻合）

## 关键发现

1. 用户设置确实存在：`HKCU\...\DirectX\UserGpuPreferences` 中
   `D:\DeepSeek Harness\DeepSeek Harness.exe ==> GpuPreference=2`（高性能）。设置没输错。
2. 但 DSH 的 GPU 进程（pid 21164）约 7 秒采样平均：
   - Intel（`0x10171`）：3D **15.6%**
   - RTX 3060（`0x10568`）：copy **11.2%**、3D **~1%**
   → **主渲染仍在集显**，3060 只承担部分跨卡拷贝；任务管理器显示 GPU 0 属正常现象而非误报。
3. 原因：Chromium/Electron 自行选择适配器（默认挑连着屏幕的那块），**Windows「设置 → 系统 → 显示 → 图形 → 高性能」对 Chromium 不生效**；它只认自己的开关 `--force_high_performance_gpu`。
4. 因此“改系统图形设置”这条路在该应用上无效，需要改启动参数（或 NVIDIA 控制面板按程序指定）。

## 拟定方案（待确认后执行）

1. 备份并给启动快捷方式加 `--force_high_performance_gpu`：
   - `C:\Users\XYD\Desktop\DeepSeek Harness.lnk`
   - `C:\Users\XYD\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\DeepSeek Harness.lnk`
   - 只改 `.lnk` 的 Arguments，不动 `DeepSeek Harness.exe`、不动系统设置；先备份 `.lnk`。
2. 用户完全退出 DSH 后从快捷方式重开（会断当前会话），重新用 GPU 引擎计数器采样，确认 3D 从 Intel 转到 3060。
3. 若无效：回退快捷方式（还原 `.lnk` 备份）→ 改 NVIDIA 控制面板「管理 3D 设置 → 程序设置」，为 `D:\DeepSeek Harness\DeepSeek Harness.exe` 指定高性能 GPU。

已向用户提的两个决策点：
- Q1 范围：只让 DSH 用 3060（建议，避免把 Edge/微信一起拖去独显费电），还是全系统优先独显。
- Q2 快捷方式：直接改现有桌面+开始菜单（建议，先备份），还是另建 `DeepSeek Harness (RTX)`。

## 排障副产物（环境/工具怪癖）

- 工作目录 `D:\DeepSeek Harness\电脑疑难杂症修复` 曾报 `SetNamedSecurityInfoW failed (Win32 5): grantWrite(...)`（缺 WRITE_OWNER）。已修复，备份留在 `D:\DeepSeek Harness\电脑疑难杂症修复-acl-recovery`。
- 用 PowerShell 直接跑临时目录里的技能脚本会被执行策略拦截：
  `...\dsh-acl-skill-*\scripts\diagnose-windows-sandbox-acl.ps1 ... 禁止运行脚本`（PSSecurityException，`about_Execution_Policies`）。需要时用 `-ExecutionPolicy Bypass` 或在当前进程内 `Set-ExecutionPolicy -Scope Process`。
- 采集 GPU 归属时，`Get-Counter '\GPU Engine(*)\Utilization Percentage'` 的实例名含 LUID，需再与 `Get-Counter '\GPU Adapter Memory(*)\Dedicated Usage'`、`nvidia-smi` 交叉对表，不能只看任务管理器序号。
