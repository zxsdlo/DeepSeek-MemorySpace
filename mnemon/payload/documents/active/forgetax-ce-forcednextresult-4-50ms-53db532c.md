---
id: "53db532c-331a-4f90-b7ec-5f13a9c7f2c3"
title: "ForgeTax「永远大成功」CE 表交付：forcedNextResult=4 + 50ms 抢写、签名定位与实机验证"
description: "ForgeTax（Unity IL2CPP）作弊表实现阶段的结论与交付规格：ForgeCampaign+0x214 写 4 强制大成功、游戏消费后回 -1 故需定时器持续抢写、[+0x210]=0/+0x214=-1/+0x218=2 签名扫候选 + klass→[klass+0x10] 类名校验去重、CT 表单条目 + Ctrl+F6 热键、以及「greatEvents 单调涨而 damage/hold 冻结」的验证判据。"
status: "active"
created_at: "2026-11-16T13:47:00.934Z"
updated_at: "2026-11-16T13:47:00.934Z"
content_hash: "3f25ec227ea6999f47559f30914a88d000e57985d40ec032fd3873cb8c8ba1d6"
source_paths:
  - "forgetax/ForgeTax.CT"
  - "forgetax/README.md"
  - "forgetax/MemScan.cs"
  - "forgetax/ptrpath.ps1"
  - "forgetax/find_swords.ps1"
session_ids:
  - "mnemon-run-v1-bc660c04-b38e-448f-a033-37097c202fae"
memory_body_ids:
  []
---

# ForgeTax「永远大成功」CE 表：实现与验证

承接 `ff0c792d-ff66-45a3-b49b-7e2df0d67ace`（侦察与 CT 表功能矩阵）与 `41cb821a-14fa-438e-a20b-c27eff8fbc07`（运行时取证：对象布局、`[reg+0x214]` 静态写点、WriteProcessMemory 坑）。本篇只记**交付实现阶段**新增且可复用的部分。

## 1. 决定性的机制结论

- `ForgeCampaign` 对象 **+0x214 = `forcedNextResult`**：写 `4` → 下一次敲剑结果强制为「大成功」。
- **关键**：游戏读取后会把该字段重置为 `-1`（`0xFFFFFFFF`）。所以正确实现不是「写一次」，而是**定时器持续抢写**（实现用 50 ms 间隔的 CE Lua timer），并保持到条目关闭为止。
- 关闭时必须还原 `-1`，否则残留状态影响后续正常判定。
- 判定档位是 0 与 4 两极（游戏自身写点只出现这两个值）；`4` 对应大成功已被实机确认。

## 2. 定位方案（不写死地址）

每次启动对象地址都变，因此：

1. 特征串扫描：`[+0x210] = forcedResultSerial 0`、`[+0x214] = -1`、`[+0x218] = starter 2` 连续三字段 → 得候选（实测一次扫出 1087 个命中）。
2. 类名校验：候选首字段 → klass 指针 → `[klass + 0x10]` → 名字符串，须等于 `"ForgeCampaign"`（实测保留 7 个对象副本）。
3. 去重后**对全部副本一并写入**——同局存在多个 campaign 副本（0x1E6FEC90240 / 906C0 / 0x1E72DAF2000 / F2240 / F2480 / 0x1E72DBAA900 / DBAAB40 一组），只写一个会漏。
4. 未进存档（对象不存在）时不报错，每 2 秒重试接上；因此可以在进存档前就开启。

## 3. 验证判据（可复用的核心）

在 forced=4 保持期间连敲十几下：

- `greatEvents` 单调上升（6 → 150+），`damageEvents` / `holdEvents` 冻结不动 → 机制确认。
- 面板上那 5 个概率百分比（破坏 36.4% / 损伤 9.1% / 维持 15.1% / 成功 33.3% / 大成功 6.1%）属于**另一套显示逻辑**，不随内存强制字段变化；用户已裁定不必处理（m00410 / m00472）。

## 4. 交付物与结构

- `forgetax/ForgeTax.CT`：单条目「永远是 大成功 (Ctrl+F6)」，类型 11（Lua），地址符号 `ForgeTax.AlwaysGreat`；表内嵌约 4.5 KB Lua（`FX_Locate` / `FX_Start` / `FX_Stop` / `FX_KlassName` / `fx_scan_pattern` 等）。
- `forgetax/README.md`：三步用法（进存档 → CE 打开表选 `ForgeTax.exe` → 勾选或 Ctrl+F6）与原理说明。
- 辅助工具链：`forgetax/MemScan.cs`（C# 内存扫描：`ScanPattern` / `ScanAny` / `FindObjects` / `FindKlasses` / `FindInstances`）、`forgetax/ptrpath.ps1`（指针引用回溯）、`forgetax/find_swords.ps1`。

## 5. 踩过的技术坑

- `ct_load` 首次 `loadTable ok=true err=true`：CT 表结构（Lua 脚本字段与 `MemoryRecord` 属性名）必须严格匹配，修正后 `res=true / count=1 / hotkeycount=1`。
- 无头 CE 用 `zz_probe*.lua` 放 `C:\Program Files\Cheat Engine\autorun\` 自动执行验证：`FX_Start` 后 `tracked=3~4`、`+0x214` 稳定为 4、disable 后归 `-1` —— 这条「autorun 探针 + 全局函数探针」是验证 CT 表的稳定套路。
- PowerShell 侧 `IntPtr → UInt64` 转换失败（`$mb = [uint64]$mod.BaseAddress`）需显式转换；`ScanAny` 参数顺序写错会产生「',' 后缺少表达式」的解析错误。
- **操作风险**：对挂着手动调试器的 CE 实例 End Task 会连带杀掉被调试的 `ForgeTax.exe`（pid 11196 实例即如此）。CT 表本身不带调试器，可安全关闭。
