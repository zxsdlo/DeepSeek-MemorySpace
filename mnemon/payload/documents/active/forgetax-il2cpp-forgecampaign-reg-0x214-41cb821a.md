---
id: "41cb821a-14fa-438e-a20b-c27eff8fbc07"
title: "ForgeTax IL2CPP 运行时取证：ForgeCampaign 对象布局、写内存坑与 [reg+0x214] 静态定位（大成功改造）"
description: "ForgeTax（Unity IL2CPP）实机调试阶段的已验证结论：ForgeCampaign 对象定址与字段偏移、记录副本步长、强制结果字段的静态写点反汇编、CE/WriteProcessMemory 权限坑与断点方法论、存档路径与元数据头部。"
status: "active"
created_at: "2026-11-16T13:23:45.410Z"
updated_at: "2026-11-16T13:23:45.410Z"
content_hash: "5178cad86a18301ba8cdafb00c511944905aeb96b13ec365fe9a774c9f452287"
source_paths:
  - "forgetax/MemScan.cs"
  - "forgetax/inspect_objs.ps1"
  - "forgetax/md2.ps1"
  - "forgetax/test_write.ps1"
  - "forgetax/obj_base.ps1"
session_ids:
  - "mnemon-run-v1-5830ecab-9604-4e71-a7e7-c86709e14bb5"
memory_body_ids:
  []
---

# ForgeTax 运行时取证：ForgeCampaign 对象与 forcedNextResult 改造路径

承接文档 `ff0c792d-ff66-45a3-b49b-7e2df0d67ace`（侦察与 CT 表计划）。本篇只记录**实机调试阶段已验证的事实**，用于继续实现「永远大成功」等功能，替代猜测枚举值。

## 1. 对象定址（运行时已验证）

- 游戏进程：`ForgeTax.exe`（Unity 6000.5.5f1 + IL2CPP）。CE 自动化脚本 `openProcess("ForgeTax.exe")` 可稳定挂载；如已有调试器占用会 attach refused，需先释放。
- **地标模式**：对象 `+0xBC..+0xC8` 是四个连续 int32 计数器 `damage / holdDuration / greatCount / feverCount`（本次取到 `86 / 195 / 80 / 46`）。以该四连值做 AOB 扫描，命中的地址减去 **0xBC** 即 `ForgeCampaign.Record` 对象起始。
- 本次运行结果：4 个 campaign 副本对象 = `0x2119F26A000 / 0x2119F26A480 / 0x2119F26A6C0 / 0x2119F26A900`，**副本步长 0x240**，同一时刻四个副本字段值完全一致（同一存档的多份活动引用）。
- 邻域校验：`0x2119F26A240`（klass 不同，字段是垃圾值）与 `0x2119F26AB40` 不是 campaign 记录 —— 只看地标不够，必须同时校验对象头 klass 指针（本次 `0x20F213954F0`，per-run 变化，脚本里应动态取首个命中对象的 `[obj+0x08]` 作为过滤器）。
- 字符串侧信号：`+0x10`、`+0x30` 指向 `"ForgeCampaign.Record.balanceRevision.contractDea…"` 这类字段名串，可作二次确认。

## 2. 字段偏移表（本轮实测值）

| 偏移 | 含义 | 本轮值 |
|---|---|---|
| `+0x08` | klass 指针 | `0x20F213954F0` |
| `+0x10` / `+0x30` | 字段名字符串指针（IL2CPP FieldInfo 名） | `…balanceRevision.contractDea…` |
| `+0xBC..+0xC8` | damage / holdDuration / great / fever（地标四连 int32） | 86 / 195 / 80 / 46 |
| `+0xD4` 附近 | broken 计数 | 52 |
| `+0x128` | **wallet（double）** | `312672185868` |
| `+0x210` | `forcedResultSerial`（int32） | 0 |
| `+0x214` | **`forcedNextResult`（int32，初始 −1）** | −1 |
| 记录其他区 | `round=22`，序列号类字段散落 | — |

记录结构总大小约 0x240；`campaign` 的 112 个字段声明顺序 = 内存布局顺序（此前已逐项对上）。

## 3. 关键工具坑（曾导致整轮结论错误）

- **OpenProcess 少给 `PROCESS_VM_WRITE (0x0020)`** → `WriteProcessMemory` 返回 `False`、内存纹丝不动，但脚本当时把「回读未变」误记为「游戏每帧把字段清回 −1」。修正权限后实测：写 wallet 立即回读 +1（`…858 → …859`），写 `forcedNextResult=3` 后 300ms 仍为 3。
- 结论：**`forcedNextResult` 不会被游戏逐帧重置**，可以直接持久写入，无需每帧回写循环。
- 实现要点：C# 侧改用 `OpenProcess(PROCESS_VM_READ|PROCESS_VM_WRITE|PROCESS_VM_OPERATION|PROCESS_QUERY_INFORMATION)`，写入后必须回读校验并记录 `Marshal.GetLastWin32Error()`（本次失败时 error=0，说明是句柄权限而非 API 错误码问题）。
- **不要杀挂载中的 CE 进程**：CE 作为调试器附着游戏时，结束 CE 会把 `ForgeTax.exe` 一起带走（本轮因此让用户重启了两次游戏）。存档自动保存，进度未丢（`run_release24_v1_1.json` mtime 保留在原时刻）。

## 4. `forcedNextResult (+0x214)` 的静态定位

在 `GameAssembly.dll` 风格模块（len ≈ 28,539,392）中扫描 `[reg+0x214]` 位移，仅 4 处命中：

| 位置 | 段 | RVA | 首字节 / ModRM |
|---|---|---|---|
| 候选 1 | .text | `0x1C37DD` | `0x83 0x8b` |
| 候选 2 | il2cpp | `0x354B44` | `0x89 0x8b` |
| 候选 3 | il2cpp | `0x44526A` | `0x83 0x89` |
| 候选 4 | il2cpp | `0xD16D84` | `0x83 0x89` |

`RVA 0x44526A` 是**写**该字段的游戏逻辑，反汇编形态：

```
mov  eax, [rbx+0x18]
and  eax, 1
xor  eax, 1
shl  eax, 2          ; 结果只能是 0 或 4
mov  [rbx+0x214], eax
call 0x48_17A0       ; 生成新的 forcedResultSerial
```

推论：枚举里确实同时存在 `0` 与 `4`，且这条路径属于「设置/清除强制结果」的切换入口，**不是敲剑时的判定读取点**。剩下 3 处一处是 `GetHashCode`、一处是对象拷贝，因此真正的判定读取必须靠硬件访问断点抓 RIP，不能靠枚举猜值。

## 5. 断点方法论与当前阻塞

- 在 `obj+0x214` 上设硬件访问断点（CE `debug_setBreakpoint(addr, b)`，trigger=`b` 表示访问），一次布 4 个副本；地标命中 4/4、断点 arm 成功（`ok=true r=true`）。
- 但等待窗口内 **fires=0**：说明当时游戏停在主菜单/存档未加载（`landmark hits=0`），或该字段的读取走的是非直接 `+0x214` 寻址（如结构整体/托管封装访问）。
- 探针改造方向：CE 侧循环扫描，每 2 秒检测地标；**一发现对象才挂断点**（早挂会因地址未分配而空转），随后长窗口等待击打。运行时状态判定：`landmark hits=0` ⇒ 运行未加载，不是断点问题。

## 6. 元数据与存档

- `global-metadata.dat`：`D:\SteamLibrary\steamapps\common\ForgeTax\ForgeTax_Data\il2cpp_data\Metadata\global-metadata.dat`，size=6035644，header version=107。头部关键字段：`stringOffset=388884 / size=1016111`，`typeDefinitionsOffset=1668 / size=834`，`fieldsOffset=2914576 / size=499346`，`fieldDefaultValuesOffset=1284416 / size=45872`，`defaultValueDataOffset=2830708`。`typeDefinitions` 仅 834 字节 ⇒ 该头部字段并非全量类型表，逐类型枚举需另找正确 section（此前按此解析只得到 9 个类型，结论不可用）。
- `ForgeCampaign` 类名字符串在 metadata 的偏移约 `0x487C85`（nameIndex=187342）；`ForgeStrikeResult` 未在该索引附近命中，需换 section 再查。
- 存档目录：`C:\Users\XYD\AppData\LocalLow\DefaultCompany\ForgeTax\Save\`
  - `run_release24_v1_1.json`（约 19928 B，主运行存档，明文 JSON）
  - `codex.json`、`achievements.json`、`tutorial.json`、`anonymous_queue_release24.json`
  - `settings.json`：**无任何调试/作弊开关**，仅音量、灵敏度、26 个按键绑定、分辨率 1920x1080、frameRate 120、telemetry 字段。
- 存档 mtime 是判断「游戏是否已关闭 / 进度是否落盘」的可靠信号（游戏正常退出后才写 `anonymous_queue_release24.json`）。

## 7. 工作区产物

`default-workspace\forgetax\`：`MemScan.cs`（RPM/WPM 封装，已修权限）、`test_write.ps1`（写入+回读校验）、`obj_base.ps1` / `inspect_objs.ps1`（对象枚举与字段打印）、`md_enum.ps1` / `md2.ps1`（metadata 解析）、`strike_test.ps1`。
CE 侧：`C:\Program Files\Cheat Engine\autorun\zz_probe2.lua` / `zz_probe3.lua` / `zz_probe4.lua`（autorun 自动加载，负责等地标、挂断点、写日志 `bp214.log`）。

## 8. 下一步

1. 用户加载原运行 + 敲一把剑，探针抓到 `+0x214` 的真实读取 RIP 与判定分支。
2. 由该 RIP 反推「大成功」对应的枚举值，改为 AOB 注入固定返回值（或直接常写 `+0x214`）。
3. 落地为 `ForgeTax.CT`（含 wallet double、计数地标、forcedNextResult）+ README。
