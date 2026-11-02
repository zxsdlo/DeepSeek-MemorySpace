---
id: "050145ac-8256-48a0-ac4b-3513435fbb3c"
title: "DSH 技能合并为 skill-install 与技能目录清理（.trash 残留、重复副本、改名校验）"
description: "B 组两个技能合并为 ~/.dsh/skills/skill-install 的过程与验收，7 个疑似残留技能目录的清理（.trash 里仍有真实内容），删除技能目录前先查 profiles/node_modules 活副本，以及 qrcode 合法却不进技能表的未解问题。"
status: "active"
created_at: "2026-10-24T10:11:30.036Z"
updated_at: "2026-10-24T10:11:30.036Z"
content_hash: "33e113dae37296a0d8c7773646f07e64d3181b7a9952f8a9ceee5f5fdeebcb1b"
source_paths:
  []
session_ids:
  - "68c1fe6b-d30d-4380-ab00-212eb77a8f56"
memory_body_ids:
  []
---

# DSH 技能合并与技能目录清理记录

工作区 `D:\DeepSeek Harness\软件自检`。任务：把 B 组两个技能 `dsh-skill-pack-install` 与 `dsh-skill-pack-install-verify` 合并为一个，再删除 7 个疑似残留技能目录，并把合并产物改名为 `skill-install`。

## 1. 最终状态

| 项 | 值 |
|---|---|
| 合并后技能 | `C:\Users\XYD\.dsh\skills\skill-install\SKILL.md`（258 行，18,176 B） |
| frontmatter 五项校验 | fmOpen / fmClosed / nameMatch / hasDesc 均 True，colonRisk=False |
| 旧名字 | `dsh-skill-pack-install`、`dsh-skill-pack-install-verify`、`dsh-skill-pack-install-and-verify` 三个目录名均已不存在 |
| 残留目录 | 7 个全部删除，共释放 17,877,766 B |
| 技能表 | 21 条，含 `skill-install`；`qrcode` 仍缺席 |

## 2. 合并后的操作序列

判定仓库是不是技能包（找 `skills/<名>/SKILL.md`，不是就列仓库实际内容并给编号选项、不写任何文件；带 manifest.json v3 的浏览器扩展交人工）→ 下载（直连三连败退 node fetch 并核对字节数）→ 修 frontmatter → 写入 `~/.dsh/skills/<名>/` → 三层验收：文件层（围栏闭合、`name` 与目录名逐字相等、description 存在且无裸冒号）、加载层（技能表真的出现该名字）、偏好落盘层（需要时）。结论只接受「已加载 / 未加载（原因）」，不接受「装着待确认」。

触发词保留两个旧技能的全部中英写法，另补「技能装好了吗」「验证技能包」「自检技能」「verify the skill pack installed」；description 写成一条链以避免裸冒号。

## 3. 本次新发现（此前文档未覆盖）

1. **删掉的 SKILL.md 会被 DSH 挪进 `<技能目录>/.trash/<时间戳>-SKILL.md`**，所以「目录里没有 SKILL.md」不等于空目录：`archify` 单个目录 200 个文件、17.8 MB，`obsidian-bases` 还留着 `references/FUNCTIONS_REFERENCE.md`。`Remove-Item` 不进回收站，`.trash` 里的原文会一起被删——清理前必须先列内容确认。
2. **删技能目录前先查活副本**：`archify` 的活副本在 `~/.dsh/profiles/desktop/node_modules/@tt-a1i/archify-dsh/skills/archify/SKILL.md`。删掉 `~/.dsh/skills/archify` 后技能表里 `archify` 仍在，证明删的是重复副本；漏了这步可能让正在用的技能整个消失。
3. **改名要三处一致**：目录名、frontmatter `name:`、H1 标题。`name:` 与目录名差一个字符技能就不进表；改名后实测 nameMatch=True 且技能表直接显示 `skill-install`。
4. **技能表会静默漏掉合法技能**：`qrcode` 的 SKILL.md 完好（8,884 B）却不在表里；技能总数 21（远低于 30）时仍不出现，故「30 条上限」的解释不成立。未验证假设：它的 `metadata` 用了带尾逗号的 JSON5 写法。真实原因待查。

## 4. 环境备注

本次 `pwsh` 工具每次调用都失败在 `SetNamedSecurityInfoW failed (Win32 5): grantWrite(D:\DeepSeek Harness\软件自检)`，全程改用 read / write / glob 完成写入与校验。同类问题见技能 `windows-pwsh-sandbox-write-workarounds`。

## 5. 相关文档

- `ddccc86a-5da4-4e61-b096-174780fdc009`：caveman 安装 + description 裸冒号导致静默不加载的原始案例
- `26715c66-afd5-4f5c-905e-e1fb6e3601af`：schannel 故障下装 kepano/obsidian-skills 六件套
- `9f1c0b6a-36af-49c5-845c-615df6eb6ba1`：SkillHub 商店安装与 `~/.dsh/skills` 热加载
