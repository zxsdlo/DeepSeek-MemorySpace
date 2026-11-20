---
id: "f91be7be-4a0e-479d-9fa8-2edf8479107f"
title: "dsh-skills-manager 13 个技能补登记后的更新/漂移/回滚语义与 caveman、grill-me 换上游实测"
description: "补账执行结果（installs 0→13、8 仓库、备份目录），repository-updates.js 的 prepare/replace 控制流（localModified:107、overwrite 拦截:112、备份改名:131-132、rollback 校验:88-94），baoyu-slide-deck 改回本地版后长期 DRIFTED、caveman 三档仅 YAML 折叠差异、grill-me 换上游丢失自动触发，以及开销评估与未装的三档附带技能。"
status: "active"
created_at: "2026-11-09T05:06:28.227Z"
updated_at: "2026-11-09T05:06:28.227Z"
content_hash: "b4a2391bc8630e6fce6c691c91ab7b99a800a3c5b4fa13917aa88e83d6345357"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-0bf89318-5cf8-4656-a274-85bc9140a32a"
memory_body_ids:
  []
---

# 补登记后的更新语义与三处技能换上游的实测差异

承接 [`9669d66d`](documents/active/dsh-skills-manager-caveman-9669d66d.md)（「同名冲突」根因：`installs` 账本为空）与 [`d7ef06c4`](documents/active/14-sha256-a-b-c-d7ef06c4.md)（14 个同名技能的 sha256 分组与 A/B/C 方案）。本文记录该方案执行完成后的真实状态，以及代码级的更新/漂移/回滚语义。

（关键源码位置在沙箱外，无法作为 sourcePaths 附加：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\@michengai\dsh-skills-manager\lib\repository-updates.js`；探测脚本在 `C:\Users\XYD\.dsh\skills-manager\`。）

## 1. 执行结果：installs 0 → 13

`repositories.json` 的 `installs` 由 0 条补到 13 条，8 个仓库订阅不变；每个技能都带 `commit` + `files` 指纹，`complete=true`：

| 技能 | 仓库 | commit | 文件数 |
|---|---|---|---|
| caveman / megacave / ultracave | juliusbrussee/caveman | 1e91f130 | 4 / 1 / 1 |
| baoyu-slide-deck | jimliu/baoyu-skills | ca703c2d | 35（本地版） |
| file-organizer / image-enhancer | composiohq/awesome-claude-skills | be2a4069 | 1 / 1 |
| playwright / security-best-practices | openai/skills | 49f948fa | 9 / 13 |
| defuddle / json-canvas / obsidian-cli / obsidian-markdown | kepano/obsidian-skills | 3ccff533 | 1 / 2 / 1 / 4 |
| grill-me | mattpocock/skills | 4ae2317d | 2 |

校验方式：自写 `_verify.mjs` 拉上游 tree 逐文件 sha256 比对，除 baoyu-slide-deck 外全部 `identical`。旧目录完整副本在 `C:\Users\XYD\.dsh\skills-manager\backup-20261109050423\`（caveman / megacave / ultracave / grill-me / baoyu-slide-deck 五个）。qrcode 已由用户删除，`hexavi8/skills` 订阅回落为「可下载」，冲突消失。

踩坑：`_verify.mjs` 第一版报 `tree.map is not a function`，因为插件的 `readSkillTree` 返回的是以路径为键的 object，比对前需先 `Object.entries` 转数组。

## 2. repository-updates.js 的控制流（后续所有更新行为的依据）

路径：`...\@michengai\dsh-skills-manager\lib\repository-updates.js`（250 行）。

- `selectInstallRecord`（:36）要求 `installs` 里 `id + path + complete && !trashId` 精确且**唯一**匹配，否则报「安装记录不唯一 / 没有可追溯的安装记录」——这是补账本前无法更新的机制原因。
- `prepare`（:81-108）：`localModified = signature(current) !== signature(record.files)`（:107）。`current` 是磁盘实际文件哈希，`record.files` 是登记时指纹。
- `replace`（:109-156）：
  - `input.token !== plan.token` → 「文件或版本已变化，请重新预览」（:111）；token 由 id/path/root/workspace/commit/current/next/rollback 序列化哈希得出。
  - `plan.localModified && input.overwrite !== true` → 抛 `error.repo.modified`「存在本地修改，请确认备份后替换」（:112）。
  - 写入前把现目录 `rename` 进 `repository-backups/<uuid>`，旧记录连同指纹塞进 `backup`（:131-132），即**任何替换都自带一份可回滚备份**。
  - 失败时尽力 `rename` 回滚，回滚失败抛 `error.repo.state`，提示原文件保留在备份目录（:142-149）。
- rollback 分支（:88-94）：校验 `backup.key` 为 UUID、record 的 name/id/path/root/workspace 全等、`commit` 为 40/64 位十六进制、`files` 为数组，再比对 `signature(next) !== backup.fingerprint`，任一不符即「备份内容已变化，拒绝回退」。

可复用结论：**保留本地修改 = 列表长期显示三角（DRIFTED / 同名冲突）+ 每次更新多一步确认覆盖**，没有旁路；但备份永远在，可一键回滚到上一版。

## 3. baoyu-slide-deck：改回本地版后的长期状态

本地 35 文件、`SKILL.md` 23350B；上游 35 文件、`SKILL.md` 19854B。`onlyLocal=[]`、`onlyUp=[]`，`changed` 集中在 10 个文件：`SKILL.md` 与 `references/` 下的 analysis-framework、config/preferences-schema、confirmation、content-rules、design-guidelines、dimensions/presets、layouts、modification-guide、outline-template。

因此 `localModified=true` 恒成立 → 状态恒为 DRIFTED（⚠）。这是用户主动选择的「保留修补」代价，不是故障。回滚命令（随时可退回备份版上游）：

```powershell
$s="$env:USERPROFILE\.dsh\skills"; $b="$env:USERPROFILE\.dsh\skills-manager\backup-20261109050423"
Copy-Item "$b\baoyu-slide-deck" $s -Recurse -Force
```

## 4. caveman 三档：与上游实质相同

逐文件 diff 显示差异仅在 YAML `description` 的写法：旧为单行标量，新为折叠块 `description: >` 折行；文案一字未改。字节差 `caveman` +8B（4670→4678）、`megacave` +38B、`ultracave` +38B。`SKILL.md` 正文相同，触发条件与输出风格不变。新增的 `agents/openai.yaml`、`assets/caveman.svg`、`assets/caveman-small.svg` 只服务 Codex/OpenAI 兼容运行时，DSH 不加载。

## 5. grill-me：唯一有真实行为变化的一个

| | 旧（262B，本地） | 新（157B，上游 4ae2317d） |
|---|---|---|
| description | 长句，含「何时使用」的触发场景 | 砍成一句 `A relentless interview to sharpen a plan or design.` |
| `disable-model-invocation` | 无 → 模型可自动触发 | `true` → **不可自动触发** |
| 效果 | 出现在技能目录 | **从技能目录消失，只能 `/grill-me` 手动调用** |

实测：刷新后技能清单里 `grill-me` 已不在，只剩 `grilling`。要恢复自动触发，删掉 `C:\Users\XYD\.dsh\skills\grill-me\SKILL.md` 里的 `disable-model-invocation: true` 即可，代价是该技能变回 DRIFTED。

## 6. 开销评估

上下文常驻的是技能 name + description，不是 `SKILL.md` 全文。caveman 三档 description 文案未变（差 8/38/38 字节）≈ 0；grill-me 描述变短反而少约 60 token，`agents/openai.yaml` 不入上下文。唯一变大的是 baoyu：本地正文比上游多 3.5KB ≈ 1K token，且仅在实际调用时读入。结论：**几乎没有额外开销**。

## 7. 未完成项

caveman 仓库还有三个技能未装，订阅列表显示「可下载」：`cavecrew`（约 4KB）、`caveman-compress`（约 5.7KB，压缩记忆文件）、`caveman-stats`（约 1.9KB，统计 token 用量与缓存命中）。
