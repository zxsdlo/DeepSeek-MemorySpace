---
id: "db0494cb-00e8-4684-95be-39184306d612"
title: "CE 表汉化流程：Rogue Legacy 2 Trainer [Pekar].ct 的 171 项 Description 改写与验收判据"
description: "把第三方 CE 表（.ct）界面文本整体翻成中文的可复用流程：177 vs 171 个 Description 的父标签判据、CE 双引号约束、CRLF/XML 完整性验收、译名口径表、桌面多表共存注意点；承接 RL2 偏移修复两篇。"
status: "active"
created_at: "2026-11-22T13:23:39.560Z"
updated_at: "2026-11-22T13:23:39.560Z"
content_hash: "44832a21deb15c067da5d33975473499eabc62302981bad04133673d325973ad"
source_paths:
  - "rl2fix/translate_pekar.py"
session_ids:
  - "mnemon-review-v1-9e24004d-463d-4bce-b655-e0d4e0e36050"
memory_body_ids:
  []
---

# CE 表汉化：从原始 .ct 到可用的中文表

承接 `3206fa4c-a9c4-4726-902d-999361f4b626`（RL2 双副本偏移修复）与 `8e4fcc94-e4de-4fac-b83c-c554a9fec225`（SaveFile +0x18 / AOB 重构）。本篇只讲**把别人的英文 CE 表整体汉化并交付**这条独立流程，不重复偏移修复内容。

## 1. 任务形态

用户给的是一份第三方训练器表：`C:\Users\XYD\Desktop\Rogue Legacy 2 Trainer [Pekar].ct`（161122 B，3894 个 CRLF，`CheatEngineTableVersion="45"`，作者 NDCK76 ft Pekar / 2024-03-26，标注适配 Steam v1.2.2a）。要求：**所有选项 + 全部子项翻成中文，然后另存到桌面**。

约束是「只改显示文本」：脚本、偏移、`<CheatEntry>` 结构一律不动，否则等于重写表而不是翻译表。

## 2. 关键判据：177 个 `<Description>` 里只有 171 个是界面条目

第一版脚本按出现顺序硬对齐，直接炸在 `assert len(matches) == len(T)` → `AssertionError: count mismatch`（171 条译文 vs 177 个槽位，exit 1）。

真因：文件里 6 个 `<Description>` 属于 **Lua 脚本内的注释**，不是界面节点：

- `Change of movss [rbp-1C],xmm5`（×3）
- `Change of addsd xmm0,xmm1`（×2）
- `Change of sub r13d,ecx`（×1）

它们的直接父标签不是 `<CheatEntry>`。**正确做法**：只取直接父标签为 `<CheatEntry>` 的 `<Description>`，恰好 171 个，与界面树一一对应。做这类改写前先数父标签，别数标签总数。

## 3. 改写实现（rl2fix/translate_pekar.py）

- 以 UTF-8（无 BOM）读写，保留 `\r\n`；写完校验 `lone_lf == 0`。
- 只替换 `<Description>"原文"</Description>` 行里的**引号内文本**，引号本身保留 —— CE 靠这对双引号保存显示串，译文里不得混入半角双引号。
- 按 `Description` 槽位顺序映射译文，映射数量必须与父标签为 `CheatEntry` 的数量相等，否则不写盘。
- 源文件只读，输出另存为新文件，不覆盖原始表。

## 4. 验收判据（三项都要过）

| 判据 | 本次实测值 |
|---|---|
| XML 可解析 + `<CheatEntry>` 数一致 | 171 / 171 |
| 行数与换行未破 | 3894 CRLF、`lone_lf 0`，行数 3895 对 3895 |
| 差异范围可解释 | 332 行变化 = 166 对旧/新行；未变的 5 项是 3 个 URL + 2 条 `=====` 分隔行（译文与原文相同） |

再加一道运行时验收：在 CE 里实际载入新表，把整棵条目树 dump 出来（171 条）确认显示为中文，不弹解析错误、条目层级不变。

产出：`C:\Users\XYD\Desktop\Rogue Legacy 2 Trainer [Pekar] 中文.ct`（161176 B，3894 CRLF）。原始表一字未动。

## 5. 译名口径（同类表可复用）

| 原文 | 译法 | 依据 |
|---|---|---|
| Gold Given To Charon / Accepted By Charon | 交给卡戎的金币 / 卡戎已收下的金币 | 卡戎是 RL2 收金币的摆渡人 NPC |
| Actual xxx / Modded xxx | 实际 xxx / 修改后 xxx | 一对：基础值 vs 加成结算后的值，同级必须成对命名 |
| Resolve / Resolve Add / Resolve Mod | 决心值 / 决心加算值 / 决心乘算修正 | 加算与乘算是两种结算路径 |
| Hestia / Geras | 赫斯提亚 / 杰拉斯 | 游戏内 BOSS 名 / 区域名 |
| Enchantress | 附魔师 | 符文商店 NPC |
| Fairy Rule | 仙灵规则（挑战限制条件） | 仙灵给的限制条件（禁跳、不可受伤等） |
| Souls Collected {Important: Don't edit this} | 已收集灵魂 {重要：此项不要修改} | 花括号内提示照译，保留警示语气 |
| `{Paused the game & select profile tab to populate}` | `{暂停游戏并切到「属性」页以填充}` | 括号是 CE 提示约定，译文保留括号形式 |

原则：游戏专有名词走官方/社区通用译名；`Actual/Modded`、`Add/Mod` 这类**成对字段名保持译法一致**，否则用户在树里看不出配对关系。

## 6. 桌面多表共存（会反复踩）

同一台机器桌面同时存在：`Rogue Legacy 2 .ct`、`Rogue Legacy 2.1 .ct`、`ExceptionAutoSave_Rogue Legacy 2.1 .ct`、`Rogue Legacy 2 Trainer [Pekar].ct` 及中文版。交付新表时明确告知**用哪一份**，并对原表保留 `.bak-<时间戳>`；用户「改了没变化」的头号原因就是开的是另一份文件。

## 7. 未做与可选延伸

- 那 6 条 Lua 注释有意未译；要连脚本注释一起汉化需另跑一遍并按注释父节点匹配，别和界面条目混在同一映射表里。
- 训练器表与修复过的 `ExceptionAutoSave` 表**互不替代**：前者给玩法开关（一击必杀、无冷却、机动参数），后者给存档字段直读直写。
