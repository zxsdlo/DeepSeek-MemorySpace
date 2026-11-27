---
id: "3206fa4c-a9c4-4726-902d-999361f4b626"
title: "Rogue Legacy 2 CE 表双副本同步修复收尾：两份 .ct 同改、启用顺序与实测判据"
description: "RL2 CE 表修复的收尾结论（承接 8e4fcc94）：桌面存在两份同源 .ct（Rogue Legacy 2 .ct / Rogue Legacy 2.1 .ct），必须同步修改否则“改了没变化”；含最终 AOB 串与偏移改法、字节数/备份、CE 启用顺序与“先捡金币再勾选”的实测判据、角色属性条目的未决项。"
status: "active"
created_at: "2026-11-21T07:13:01.813Z"
updated_at: "2026-11-21T07:13:01.813Z"
content_hash: "786e5d8132a65527f2f90571233538bc3ed0599906f1f5ca89b0a884f326813c"
source_paths:
  - "rl2fix"
session_ids:
  - "mnemon-review-v1-1f9436b7-ad34-49b7-980d-610967cd183d"
memory_body_ids:
  []
---

# Rogue Legacy 2 CE 表修复收尾：双副本同步与启用顺序

承接 `8e4fcc94-e4de-4fac-b83c-c554a9fec225`（SaveFile 整体 +0x18、AOB 签名重构、57 个 Offset 改写、三重复验）。本篇只记该轮收尾**新增且下次会踩到**的部分，不重复前篇的扫描方法论。

## 1. 关键陷阱：桌面有两份同源表，只改一份等于没改

| 文件 | 实际字节 | 说明 |
|---|---|---|
| `C:\Users\XYD\Desktop\Rogue Legacy 2 .ct` | 92026 B（CRLF 2149 行，lone LF 0） | ColonelRVH v1.1.0 中文翻译版 |
| `C:\Users\XYD\Desktop\Rogue Legacy 2.1 .ct` | 92045 B（CRLF 2149 行） | 同一张表的副本，**用户平时双击打开的是这一份** |

- 两份逐行 diff 仅第 152 行注释尾部不同（`2.1` 保留 ` // should be unique`，另一份是 `v1.2.x  -`），功能完全等价。
- 只修补 `.ct` 时，用户在 CE 里看到的仍是 `2.1` 的旧脚本，症状表现为“明明改好了却毫无变化”——排查时必须先确认 CE 标题栏/最近文件指向哪一份。
- 原备份 `Rogue Legacy 2 .ct.bak-20261121_141344` 已被用户删除；`Rogue Legacy 2.1 .ct.bak-20261121_150259` 是当时的回滚点。今后改动前先各自备份，两份**同时**打补丁并核对字节数。

## 2. 最终生效的改法（三处必须一致）

```
aobscan(Get_Resources_AOB,4C 63 B8 E4 00 00 00 48 B8 ?? ?? ?? ?? ?? ?? ?? ?? 48 8B 00 48 63 88 E4 00 00 00 48 63 95 ?? ?? ?? ?? 03 CA 89 88 E4 00 00 00) // Rogue Legacy 2 v1.2.x - gold field at +0xE4
```

1. 扫描行：由 `aobscanregion(..., CoinDrop:Collect+33..+233, 4C 63 B8 CC 00 00 00)` 换成 42 字节全长签名（全可执行页唯一），去掉 region 约束。
2. 注入指令 `movsxd r15,[rax+0xCC]` → `[rax+0xE4]`；还原指令 `db 4C 63 B8 CC 00 00 00` → `E4`。
3. 57 个子项 `<Offset>` 全部 +0x18：金币 `CC→E4`、GoldSpent→`0x100`、GoldSpentOnSkills→`0x10C`。

判据：旧签名 `4C 63 B8 CC 00 00 00` 在新版进程里出现次数为 **0**；新片段 `4C 63 B8 E4 00 00 00` 出现 **2** 次（另一处非目标），故签名必须带上后续 `48 B8 ??×8 48 8B 00 48 63 88 E4 … 03 CA 89 88 E4` 才能唯一定位。目标指令落在 `0x2AAD510E4D6` 一带，同函数内还有 `add ecx,edx / mov [rax+0xE4],ecx`，这是 +0xE4 的静态依据。

## 3. CE 启用顺序（实测，顺序错会误判为“表坏了”）

1. 打开 **两份中的任意一份**（内容一致），先勾表头 `--- Initialize Unity Engine Cheat Features ---`，子项自动展开。
2. 再勾 `获取资源基础地址[更新:获取金币]`，按 **Space** 激活（点复选框常只选中行不切换状态）。
3. `Base Address` 头几秒为 0、子项显示 `??` 属正常：要有一次金币拾取触发 `mov [Save_Base],rax` 才落值。**先捡一枚金币再勾选**，否则仍会 `Not all results found`。

## 4. 运行时验证证据（可复现）

- `Save_Base` 解引用 → `0x2AA1AC2B1C0`；`+0xE4` 读出 `GoldCollected=12`，游戏 HUD 左下角同时显示“金币 12 +25%”。
- `GoldSpent=1850` 与 `GoldSpentOnSkills=1850` 自洽（只买过技能）。
- 操作角色移动/跳跃/挥剑，金币 12→24，`+0xE4` 实时跟随变化。

## 5. 未决项

`获取角色属性基础地址[更新:返回游戏]` 走的是 Mono 符号路径（`BaseCharacterController:FixedUpdate`），本轮未完成同等验证；若继续报错，按同一思路换成全可执行页唯一的长签名，而不是沿用 region 扫描。
