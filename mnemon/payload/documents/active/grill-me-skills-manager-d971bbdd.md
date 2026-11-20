---
id: "d971bbdd-9eb6-4574-9944-6570c44f5ea8"
title: "grill-me 恢复自动触发（本地补丁 + 幂等修复脚本）与 skills-manager 备份/占用实测清理"
description: "把上游 grill-me 改回模型可自动触发的两处必要改动与幂等脚本 restore-grill-me-auto.mjs，以及 skills-manager 备份生成时机（仅 update 写 repository-backups）、手工备份核对后删除的实测数字、各目录占用与安全清理命令。"
status: "active"
created_at: "2026-11-09T05:19:57.907Z"
updated_at: "2026-11-09T05:19:57.907Z"
content_hash: "7097d16f087844f6080a9f60f6738278429776ae6f11ef1ef68ecf5ba3efce5b"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-24477cf2-74a3-499a-8bbf-b56f2b37c0ba"
memory_body_ids:
  []
---

# grill-me 恢复自动触发 + skills-manager 备份与占用

承接 [`f91be7be`](documents/active/dsh-skills-manager-13-caveman-grill-me-f91be7be.md)（13 个技能补登记 `installs` 0→13、`repository-updates.js` 的 prepare/replace 控制流、caveman 三档仅 YAML 折叠差异）与 [`9669d66d`](documents/active/dsh-skills-manager-caveman-9669d66d.md)（「同名冲突」根因）。本文记录其后两步：把 grill-me 改回自动触发，以及备份目录的真实情况与清理。

## 1. grill-me：上游新版本杀掉自动触发，需要两处改动

上游 `mattpocock/skills`（commit `4ae2317d`）的新 `SKILL.md` 是 157B：

```yaml
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---
Call the Skill tool with "grilling".
```

两个变化叠加导致技能从模型可见目录里消失：

1. `disable-model-invocation: true` —— 显式禁止模型自动调用，只留 `/grill-me` 手动入口。
2. description 被砍成一句，去掉了 `Use when ...` 触发场景；自动触发靠 description 与用户话语的语义匹配，缺场景就判不出来。

恢复成自动触发必须**两处同时改**（只删开关、description 仍是短句时匹配面太窄）。目标态 262B：

```yaml
---
name: grill-me
description: A relentless interview to sharpen a plan or design. Use when the user wants to be interviewed before committing to a plan, says "grill me", or asks to stress-test their thinking out loud.
---

Call the Skill tool with "grilling".
```

文件：`C:\Users\XYD\.dsh\skills\grill-me\SKILL.md`。改后本轮技能目录刷新即出现该技能，状态变为 **DRIFTED**（`signature(本地) !== signature(record.files)`），更新时被 `repository-updates.js:112` 拦一次 `error.repo.modified`，确认 `overwrite: true` 后覆盖，覆盖前旧目录自动进 `repository-backups/<uuid>`，可回滚。

## 2. 幂等修复脚本（上游每次更新后重跑）

`C:\Users\XYD\.dsh\skills-manager\restore-grill-me-auto.mjs`

- 作用：删掉 `disable-model-invocation` 行、description 补回长句。
- 幂等：已是目标态时输出 `already patched, nothing to do`，重复执行无害。
- 用法：`node C:\Users\XYD\.dsh\skills-manager\restore-grill-me-auto.mjs`，在插件里更新过 grill-me 之后跑一次。
- 已知无害重叠：`grill-me` 与 `grilling` 的 description 高度重叠，但 grill-me 正文只有一句 `Call the Skill tool with "grilling".`，两者落到同一条拷问流程，行为无差别；要让 grill-me 独占 "grill me" 说法，需改 grilling 的 description。

## 3. 备份只由 update 产生，install 不写

`lib/repository-updates.js:131` 在 replace 成功路径里写：

```js
nextRecord.backup = { key, fingerprint: signature(plan.current), record: previous }
```

配合 `:117` 的 `randomUUID()` 目录与 `:132-134` 的两次 `renameWithRetry`（target→backup、stage→target）。因此：

- **全新安装不产生任何备份**；只有点「更新/覆盖」才在 `C:\Users\XYD\.dsh\skills-manager\repository-backups\<uuid>\` 堆一份完整旧目录。
- 首次检查时该目录**不存在**（0 字节），「历史备份不会自动清理」是行为预告，不是存量。
- 回滚走 `:88-94` 的 rollback 分支，先校验 `<uuid>` 格式、name/id/path/root/workspace、commit 40/64 位，再比对指纹，不符即拒绝（`备份内容已变化，拒绝回退`）。
- 失败恢复：`:142-150` 若已 moved 则把 backup 改名回 target；再失败抛 `error.repo.state` 并保留备份目录，禁止重复操作。

## 4. 手工备份的核对与删除

`C:\Users\XYD\.dsh\skills-manager\backup-20261109050423\`（204K）是重装前手工做的旧目录副本。删除前逐文件比对：

| 检查 | 结果 |
|---|---|
| 与现存技能字节相同 | 36 个 |
| 只存在于备份 | 0 个 |
| 内容不同 | 3 个：`caveman/SKILL.md`、`megacave/SKILL.md`、`ultracave/SKILL.md` |

3 处差异仅为 YAML 单行 `description:` → 折叠块 `description: >`，文案未变，无可救内容 → 已删，`skills-manager` 7.2M → 7.0M。

## 5. 占用清单与哪些别动

```
6.2M   repository-cache        ← 保留：8 个仓库的 git clone，install/update 的数据源，删了要重 clone
676K   repositories.json       ← 保留：插件数据库，含每个技能正文 + files 哈希（baoyu 一份 23K，故偏大）
28K    repositories.json.bak-20261108-2146  ← 加订阅前旧账本，可删可留
~32K   _conflict_*.mjs / _fix_conflict.mjs / _verify.mjs / restore-grill-me-auto.mjs / state.json
0      uploads
```

小尾巴：`C:\Users\XYD\.dsh\skills\dsh-desktop-profile-plugin-install\.trash\`（8K，11-03 清理遗留的 7467B 旧 SKILL.md，对应技能已有项目级 `-copy` 版），删除无副作用。

未来清理（按需，插件不自动清）：

```powershell
Remove-Item "$env:USERPROFILE\.dsh\skills-manager\repository-backups\*" -Recurse -Force
```

要保留最近一份就按目录时间排序留最新、删其余；baoyu-slide-deck 这种 35 文件技能每份备份可达数百 KB。
