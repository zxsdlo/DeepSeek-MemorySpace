---
id: "8e4fcc94-e4de-4fac-b83c-c554a9fec225"
title: "Rogue Legacy 2 中文版 CE 表（v1.2.x 更新）修复：SaveFile 偏移 +0x18、AOB 签名重构与三重复验"
description: "RL2 存档类 SaveFile 字段整体下移 +0x18 后的 CE 表修复实操记录：新 AOB 签名（唯一性 3.5GB 全扫验证）、57 个 Offset 改写、金币字段 CC→E4 的运行时对照判据、注入可用性实测与尾段不确定性。"
status: "active"
created_at: "2026-11-21T06:30:07.722Z"
updated_at: "2026-11-21T06:30:07.722Z"
content_hash: "b1c89da00f08789550506f63f5ff34e8eeb6261df7e32b90a831f9492b469ec1"
source_paths:
  - "rl2fix/wscan_ce.py"
  - "rl2fix/hook_test.py"
session_ids:
  - "mnemon-review-v1-c45bf9bf-6492-45ae-8e5b-fbc92514697c"
memory_body_ids:
  []
---

# Rogue Legacy 2 中文版 CE 表修复（v1.2.x）

任务来源：用户的 `Rogue Legacy 2 .ct`（ColonelRVH v1.1.0 表的中文翻译版，`CheatEngineTableVersion="52"`、`UsesMono="1"`、`[Misc]` 段被裁掉）在游戏更新后，勾选「获取资源基础地址」报 `Get_Resources_AOB 错误: Not all results found`。

## 1. 根因（结论先给）

不是 `CoinDrop` 符号解析失败，而是 `SaveFile` 类字段在 v1.2.x 中**整体下移 +0x18**：

| 字段 | 旧 | 新 |
|---|---|---|
| `GoldCollected` | `+0xCC` | `+0xE4` |
| `GoldCollectedBackup` | `+0xD0` | `+0xE8` |
| `GoldSpent` | `+0xE8` | `+0x100` |
| `GoldSpentOnSkills` | `+0xF4` | `+0x10C` |
| `MasterSeed` | `+0xC4` | `+0xDC` |

旧表第 152 行的 `aobscanregion(Get_Resources_AOB,CoinDrop:Collect+33,CoinDrop:Collect+233,4C 63 B8 CC 00 00 00)` 在更新后的全进程里**不再匹配任何字节**（扫描范围本身也随之失效），因此报 AOB 错。

判定要点：`aobscanregion` 报 `Not all results found` 时，先确认是「范围外」还是「字节不存在」。用一次全模块/全进程静态扫描即可区分——若字节串全进程 0 命中，就是特征本身过期，不要去修符号范围。

## 2. 新 AOB 签名（已验唯一）

```
4C 63 B8 E4 00 00 00 48 B8 ?? ?? ?? ?? ?? ?? ?? ?? 48 8B 00 48 63 88 E4 00 00 00 48 63 95 ?? ?? ?? ?? 03 CA 89 88 E4 00 00 00
```

- 42 字节固定签名；`48 B8` 后 8 字节是**每次启动都变的静态字段地址**，必须用 `??` 通配。
- 尾部 `03 CA / 89 88 E4 00 00 00`（`add ecx,edx` / 写回金币）比原始版多保留了上下文，用来压掉可能出现的近似匹配。
- 扫描验证（`rl2fix/wscan_ce.py`，按 CE 默认扫描保护：可执行 + 写时复制 + 可写）：**3,669,819,392 字节 ≈ 3.5 GB 全扫，命中 1 处**，地址 `0x2AAD510E4D6`，正是 `movsxd r15,[rax+0xE4]` 注入点 → CE `aobscan` 可唯一命中。
- 注意：初版签名写成 26 字节尾部只做了长度断言、匹配 0 命中（`AssertionError: pattern not found`），把尾部带 `03 CA 89 88 E4` 的 42 字节版本才命中。**特征长度不足是这类修复最常见的返工点。**

## 3. 表内改动（共 4 处 / 60 行）

1. 第 152 行：`aobscanregion(...4C 63 B8 CC 00 00 00)` → 上面 42 字节 `aobscan`。
2. 第 163 行：`movsxd r15,[rax+000000CC]` → `[rax+000000E4]`。
3. 第 175 行：`db 4C 63 B8 CC 00 00 00` → `... E4 00 00 00`。
4. `Save_Base` 下 **57 个 `<Offset>` 全部 +0x18**（`C4→DC`、`CC→E4`、`E4→FC`、`100→118` …含 `InHubTown/InCastle/CastleLockState/HasStartedGame` 等布尔与枚举）。

备份：`C:\Users\XYD\Desktop\Rogue Legacy 2 .ct.bak-20261121_141344`；与备份逐行 diff 只有上述 60 行不同（`orig(copy) lines 2149 / trainer lines 2587`，12 个 hunk）。

## 4. 偏移正确性的运行时对照判据（可复用）

把 `[存档对象+offset]` 的读数与游戏 UI 逐项对齐，一次性确认整块平移方向：

- `+0xE4` 与「拥有金币」同步（实测 490 → 90，花掉后一致）；
- `+0x100 = +0x10C = 1300`（GoldSpent 等于 GoldSpentOnSkills，说明只买了技能）；
- `+0x140` 首字节 = 1（InHubTown，人在庄园）、`+0x148 = 1`（HasStartedGame）、`+0x130 = -1`（HighestNGPlusBeaten = -1）。

若某项对不上而其余整体吻合，优先怀疑该字段在本版本被换类型/换语义，而不是平移量算错。

## 5. 注入可用性实测

`rl2fix/hook_test.py`（ctypes 直接写目标进程）：在 `0x2AAD...` 处写入 `jmp newmem`（stub 形如 `48 A3 <abs64> 4C 63 B8 E4 00 00 00 E9 <rel32>`），写完读回一致、回跳副本来回切换正常、还原无误。说明该地址可写可挂钩，CE 的 `alloc(newmem,$1000,...)` 方案成立。

## 6. 两个必须告知用户的操作前提

- 该地址只在「加金币」函数被 **JIT 编译之后**才存在。**刚开游戏还没捡过任何金币就勾选，仍会 `Not all results found`** —— 先捡一枚金币再勾。这是「表是对的但用户勾太早」的典型误报，不要误判为签名再失效。
- 中文版表父项未激活时子项隐藏（`moHideChildren`）是表的设计，不是文件损坏；需先勾 `--- Initialize Unity Engine Cheat Features ---`。

## 7. 残留不确定

尾段字段（`GlobalNPCDialogueCD` / `RunAccumulatedXP` / `<IsInitialized>k__BackingField`）按 +0x18 算出的读数可疑：`IsInitialized` 读到 0、浮点 `1.0f` 位置对不齐 → 尾段可能还插入了 4~8 字节。与金币/技能/属性无关，未修，已在交付说明中标注为不确定项。

## 8. 版本对照结论

桌面另存的 `Rogue Legacy 2 Trainer.ct`（`CheatEngineTableVersion="42"`，纯英文 v1.1.0 原表，偏移仍是 `CC`）与新版本无关，不能作为新偏移参考；中文版（ver 52 + `UsesMono="1"`）与它只差翻译 12 hunk 和 `[Misc]` 段裁切。**翻译版表在游戏更新后不能靠原版表反推偏移，必须以运行时读数重新标定。**

## 关联

同类 IL2CPP / CE 表取证方法论见 `41cb821a-14fa-438e-a20b-c27eff8fbc07`、`53db532c-331a-4f90-b7ec-5f13a9c7f2c3`（ForgeTax 项目，仅方法互通，数据不可混用）。
