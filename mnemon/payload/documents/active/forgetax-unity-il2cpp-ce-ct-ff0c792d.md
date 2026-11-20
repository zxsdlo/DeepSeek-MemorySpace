---
id: "ff0c792d-ff66-45a3-b49b-7e2df0d67ace"
title: "ForgeTax（Unity IL2CPP）CE CT 表改造：侦察结论、存档字段落点与功能矩阵"
description: "ForgeTax 游戏逆向侦察：Unity 6000.5.5f1 + IL2CPP + Obfuz 混淆、global-metadata 明文、存档明文 JSON 字段清单、A/B/C 三档功能与工时估计、CT 表交付规格与待用户拍板的 5 个问题。"
status: "active"
created_at: "2026-11-16T13:06:55.173Z"
updated_at: "2026-11-16T13:06:55.173Z"
content_hash: "9ed5ece7b82edc44c3288abf02bb5fef8f821ae524aa4c19e813a72d37be75ff"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-7400ecb2-8b05-420a-96dc-3cf7ace94bc4"
memory_body_ids:
  []
---

# ForgeTax CE 修改器（CT 表）改造侦察与计划

任务来源：用户要求用 Cheat Engine 写一个 `.CT` 表来改 ForgeTax 的玩法功能，参照其提供的截图与现有 Wand 修改器面板；用户明确要求「先列出来，我再确定」，并把耗时大的项先排除。

## 1. 目标与工具链事实（已验证）

| 项 | 值 |
|---|---|
| 游戏 | `D:\SteamLibrary\steamapps\common\ForgeTax\ForgeTax.exe` |
| 引擎 | Unity **6000.5.5f1**，**IL2CPP**（`GameAssembly.dll` ≈28.5 MB），x64 |
| 混淆 | 有 **Obfuz**（目录内 `Obfuz-LICENSE.txt`）；方法名被改成 `$XK`/`$zK` 形态，**类名未混淆**（`ForgeSteamSession`、`ForgeLocalization` 明文可读） |
| 元数据 | `global-metadata.dat` ≈6 MB，**未加密**（`Sword` 命中 108 次、`Relic` 86 次 → 可按需 dump 类型结构） |
| 运行态 | 进程 `ForgeTax` PID 23496（2026-11-16 20:56 启动，工作集 ≈1.36 GB） |
| CE | `C:\Program Files\Cheat Engine\cheatengine-x86_64.exe`，版本 **7.7** |
| Wand 训练器 | `C:\Users\XYD\AppData\Local\Wand` 下 `Trainer_50663_31c9ba500f.dll` 存在，但**字符串全加密**，提不出 AOB → 无法直接借用其偏移，需自行定位 |

侦察中被证伪/低价值的方向：直接 `strings` 搜 `Gold`/`Sword`/`Damage`/`Rage`/`Heat` 等玩法字段名全部 0 命中（IL2CPP 走元数据字符串池，不是明文符号表）；Wand DLL 也无可读特征串。

## 2. 存档是明文 JSON —— 这是定位内存的最佳跳板

路径：`C:\Users\XYD\AppData\LocalLow\DefaultCompany\ForgeTax\Save\`
- `run_release24_v1_1.json`（当前 run，含 `payload` 内嵌 JSON + `checksum`）
- `codex.json`（`entries[{id,best,seen}]` + `relics[]` 全量遗物 id 列表）
- `settings.json`、`achievements.json`

关键点：游戏运行时**持续写盘**（观察到 21:03:54 刚写入），因此可以「存档读数 → 内存精确扫描同值 → 反查静态指针链」，比盲扫稳得多。

从 `run_release24_v1_1.json` 读到的真实字段（每个功能的内存落点）：

```
wallet / startWallet            = 312673529868 (double)   ← 无限金币
Record.goldEarned               = 312707565913
consumables[{id:"starshard",count}]                        ← 无限/添加消耗品
relics[9]{id,rank,...}                                     ← 免费遗物、解锁遗物
offers[3]{id,price,cap,sold}                               ← 自由商人
rerolls / paidRerolls / freeRerollUsedRound                 ← 免费重抽
swords[..]{grade,strikes,value,heated,broken,active,worldTree} ← 无破损/剑等级/剑值/无加热/复制之剑
random{s0,s1,s2,s3}                                        ← 稀有权重 & 幸运（xorshift 状态）
forcedNextResult = -1 / forcedResultSerial                  ← 游戏自带"强制下次结果"字段 → 永远大成功的最省事入口
campaign.{tributeSucceeded, successfulTributes, lastRagePaid, dragonRematch*} ← 贡品判定、龙之愤怒
```

注意：存档里**没有**「遗迹积分」这种独立货币字段（只有 `wallet`、`swordCredits`、`Record.goldEarned`），该功能的落点需在游戏内「变一次值 → 对比存档」反推。`checksum` 是 HMAC，走存档编辑需要额外逆，属于另一个工程。

## 3. 功能矩阵（A/B/C 分档 + 工时）

### A 组：指针/数值，稳且快（≈3.5h 全做）
无限金币 `wallet` | 黄金倍增器 | 无限遗迹积分（落点待定） | 无限消耗品 `consumables[].count` | 添加消耗品 | 免费重抽 | 自由商人 `offers[].price=0`/`merchantSoldOut` | 无加热 `swords[].heated=0` | 设置剑等级 `swords[].grade`(0–47) | 剑值倍增器 | 无限狂暴 | 填充狂热充能 | 幸运倍增器 | 游戏速度 `Time.timeScale` | 锻造速度 | 超级速度 | **永远大成功** `forcedNextResult`

精选 8 项（无限金币、无限遗迹积分、无限消耗品、免费重抽、自由商人、无加热、设置剑等级、永远大成功）≈**2h**。

### B 组：改判定，需 AOB 注入 + 反复重启验证（≈3h）
无破损（拦耐久写入）| 无伤害（拦伤害结算）| 永远通过贡品（判定函数强制 true）| 免费遗物（价格判定强制过）——各 40–60m。

### C 组：明显不划算，建议放弃
解锁所有遗物（需写回 `codex.json` 才能持久，≥1.5h）| 高稀有遗物概率（xorshift + 权重表，≥1h）| 复制之剑（≥1.5h）| 添加剑（对象池未知，≥1h）| 重置龙之愤怒（需进战斗定位，≥1h）。全做合计 12–16h。

## 4. 交付规格（已提出的方案）

单个 `ForgeTax.CT`，CE 7.7 格式，按截图分四组（玩家/物品栏/武器/游戏）：
1. 热键沿用截图（F1、Shift+F5、Ctrl+F4、Alt+F2 等）；
2. **自定位**：表内嵌 Lua，加载时按 `GameAssembly.dll + 静态偏移` 解析对象，不写死绝对地址 → 换局/重启可用；
3. A 组用值记录 + 冻结，B 组用 auto-assembler 注入并带"恢复原字节"；
4. 附 `README.md`：每项效果、热键、验证方法、失效后重扫流程。

执行三步：CE 附加 PID → 用存档值精确扫 `wallet` 打通指针链 → 复用同一链路批量做 A 组 → 逐项进游戏验证 → 交付 `.CT` + README。

## 5. 待用户拍板（阻断项）

- Q1 做哪些：A 全做 / 精选 8 / A+B / 含 C 全量。
- Q2 验证方式：人工点 vs CE Lua 自动化（推荐自动化扫描 + 用户只在"花钱一次""锻造一次"两个节点确认，避免把临时副本地址当本体）。
- Q3 只改内存（退出即恢复）vs 附带存档编辑器（需逆 HMAC checksum，+1h）；推荐只改内存。
- Q4 无伤害/无破损这轮是否纳入（B 组，各 40–60m）。
- Q5 「遗迹积分」在哪个界面、跟什么一起涨（省 15 分钟反推）。

## 6. 复用注意

- 该游戏是 IL2CPP：纯数值项靠指针即可覆盖大半，但**判定类功能（无伤害/免费遗物/无破损）必须 AOB 注入**，不要指望改数值字段。
- 优先用 `forcedNextResult` 这类游戏自带调试字段，成本远低于注入。
- 每次改动前用存档当前值做"锚点扫描"，是这套流程里最强的定位手段。
- 本机曾有 dsh-purge 外挂门禁被摘除的记录，参见文档 `ed51454c-3968-48b8-b87d-bbd33ef85b7e`（环境前提，非本任务内容）。
