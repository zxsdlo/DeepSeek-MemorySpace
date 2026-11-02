---
id: "955bd4d4-9bca-4d06-a64a-94791f92b2a6"
title: "Windows 10「一键休眠」快捷方式 1 秒后自动恢复的诊断与修复（hiberfil.sys 缺失）"
description: "一键休眠快捷方式 1～2 秒即恢复的根因（hiberfil.sys 缺失）、事件日志与 powercfg 取证、shutdown /h 改法与待验证步骤，含提权脚本踩坑。"
status: "active"
created_at: "2026-11-01T15:34:21.796Z"
updated_at: "2026-11-01T15:34:21.796Z"
content_hash: "4c2a929ceaa67cf92fccc34d8cf92ab78df825543423ac840e9ae78270958064"
source_paths:
  - "sleepdiag.ps1"
  - "sleepdiag2.ps1"
  - "launch.ps1"
  - "launch2.ps1"
  - "sleepdiag.log"
  - "energy-report.html"
session_ids:
  - "43f4af63-eb7b-4fec-936d-a634e4287c2e"
memory_body_ids:
  []
---

# Windows 10「一键休眠」失效：症状、取证与修复

## 现象

桌面快捷方式 `一键休眠.lnk` 原目标为：

```
C:\Windows\System32\rundll32.exe  powrprof.dll,SetSuspendState Hibernate
```

按下后 1～2 秒机器"自己回来"：屏幕黑着、键盘 USB 断电（灯灭），但 CPU 在跑、风扇转、电源灯常亮。看起来像"睡着了又瞬间醒"，用户最初描述为"休眠没生效"。

## 结论（当前最佳解释）

**休眠根本没有启用：`C:\hiberfil.sys` 不存在。** 按下快捷方式后系统走到 S4 半途失败，回滚到 S0；屏幕/USB 的关断已经下发且未恢复，CPU 侧却已恢复工作 —— 于是呈现"黑屏但风扇在转"的残像。

`rundll32 powrprof.dll,SetSuspendState Hibernate` 本身也是不可靠的调用方式：末位参数以字符串传给布尔型参数，行为随系统版本漂移（实际请求的是休眠还是睡眠不确定），失败时静默无报错。因此正确做法是用 `shutdown.exe /h`。

## 证据（均来自本机提权脚本实测，2026-11-01）

| 证据 | 结果 | 含义 |
|---|---|---|
| `Test-Path -LiteralPath C:\hiberfil.sys` + `Get-Item -Force`（提权） | 均为空 / `hiberfil_exists=False` | 不是权限问题，休眠文件确实缺失 |
| `LastBootUpTime` | `10/23/2026 23:09:18` | 9 天未重启 |
| Kernel-General 12 / EventLog 6005 最近时间 | 同为 10-23 | 印证未真正重启（休眠唤醒必然重启一次） |
| Kernel-Power 187 → 42 → 107 | 三组，间隔 1～2 秒：11-01 23:20:50/23:21:01/23:21:02、11-01 23:17:10/23:17:12、10-31 22:58:29/22:58:30 | 187 = rundll32 调 SetSuspendState；42 = 进入睡眠(TargetState=5)；107 = 立即恢复(WakeFromState=5) |
| `powercfg /requests` | DISPLAY/SYSTEM/AWAYMODE/执行/PERFBOOST/ACTIVELOCKSCREEN 全部"无" | 没有程序持锁阻止休眠，不是软件请求问题 |
| `powercfg /lastwake` | 唤醒源计数 0 | 排除"被设备唤醒"（否则会点名设备） |
| `powercfg /devicequery wake_armed` | Realtek PCIe GbE、HD Audio ×2、HID Keyboard ×5、HID-compliant mouse ×3 | 仅说明这些设备有唤醒权限，不是本次原因 |
| `powercfg /energy /duration 30` | 12 错误 / 6 警告 | 全部是"高性能"方案耗电项、PCIe ASPM 关闭、USB 未选择性暂停、UCM-UCSI 设备问题码 `0x2b`；**均与休眠失败无关** |
| `bcdedit` | `hypervisorlaunchtype Auto` | 解释"混合睡眠：虚拟机监控程序不支持"，与休眠无关 |
| `powercfg /a` | 列出"待机(S3)"与"休眠"可用 | **与 hiberfil.sys 缺失矛盾，尚未解释**（标为不确定） |

## 已做的修改（可逆）

桌面 `一键休眠.lnk` 目标已改为：

```
C:\Windows\System32\shutdown.exe   /h
```

读回确认 `target=shutdown.exe`、`args=/h`、`window=1`。**尚未在真机上按过**，未验证。

## 待执行（需用户点头）

1. `powercfg /hibernate on` 重建 `hiberfil.sys`（约占内存 40%，需先确认 C 盘剩余空间；不足则停）。
2. 复核文件已生成，并重新对照 `powercfg /a`（解决上面那条矛盾）。
3. 用户按一次新快捷方式，再读 Kernel-Power 187/42/107 与 `LastBootUpTime`，确认这次真正落盘关机而非 1 秒回滚。

## 环境坑（下次复用）

- 提权脚本用 `Start-Process -Verb RunAs` 直接内联传参极易被引号/编码破坏（本机中文路径 `D:\DeepSeek Harness\电脑疑难杂症修复` 尤其明显）。可行做法：预置 `launch.ps1` 包裹器，子进程把 `child_exit=N` 与输出写进**工作区内**文件，父进程读回。
- 输出不要写 `%TEMP%` / `C:\Windows\Temp`：sandbox 为 workspace-write，写外部目录会被拒绝（`Permission denied`）。
- PowerShell 里自定义函数名 `R` 会与内置别名 `r`（`Invoke-History`）冲突，导致整段脚本报 `PositionalParameterNotFound`。别用单字母函数名。
- `powercfg /energy` 的报告在提权子进程的当前目录生成，必须显式指定输出路径并回读。
- 提权后有 UAC 弹窗，用户需手动点"是"；子进程退出码 0 不代表分析成功，必须检查产物文件是否存在。

## 产物

- [sleepdiag.ps1](<sleepdiag.ps1>) / [sleepdiag2.ps1](<sleepdiag2.ps1>)：提权诊断脚本（powercfg 全量 + 事件日志 + bcdedit）
- [launch.ps1](<launch.ps1>) / [launch2.ps1](<launch2.ps1>)：提权包裹器
- [sleepdiag.log](<sleepdiag.log>)：诊断输出
- [energy-report.html](<energy-report.html>)：`powercfg /energy` 原始报告
