---
id: "d7ef06c4-21b0-47a6-8785-2efaf3d91ff0"
title: "本机 14 个同名技能的逐文件 sha256 审计结果与分组处置方案（A/B/C）"
description: "对 dsh-skills-manager 中 8 个仓库订阅、14 个与本地同名的技能做逐文件 sha256 比对，得出 8 SAME / 6 DIFF 分组（含 qrcode 1530→3、baoyu 10 处本地修补），并论证「不移动文件只补登记」为何不可行（repositories.js:918/484），给出方案 A/B/C 与执行顺序。"
status: "active"
created_at: "2026-11-09T04:48:41.858Z"
updated_at: "2026-11-09T04:48:41.858Z"
content_hash: "5e0c3a53bec74d91473591e79de491e0f2b5b39a59c8d92617abf4bf85b6d1cb"
source_paths:
  - "AGENTS.md"
session_ids:
  - "mnemon-run-v1-a472c6e1-d5e0-435d-aa9e-4f407a99f687"
memory_body_ids:
  []
---

# 14 个同名技能：逐文件 sha256 审计与分组处置

承接 [`9669d66d`](documents/active/dsh-skills-manager-caveman-9669d66d.md)（「同名冲突」根因）与 [`0cabe6b4`](documents/active/dsh-skills-manager-import-lib-repositories-js-pp-0cabe6b4.md)（直接 import `lib/repositories.js` 批量订阅）。本篇是第二批证据：把「冲突」从定性变成可分组处置的定量结果。

## 1. 判定方法

对每个仓库 `repositories.json` 里 `skills[].files`（`{path, hash}` 列表）与本地 `~/.dsh/skills/<name>/` 实际文件逐个算 sha256 对比，而不是只看文件数。字节全等 = SAME（安全覆盖，零内容风险）；任一文件不同 = DIFF（需人工拍板）。

用到的模块 API 形状（踩坑点）：
- `fileIndex(entries)` 的实现是 `Object.entries(entries).map(([path, bytes]) => ({path, hash: hash(bytes)}))` —— **入参必须是 `{相对路径: Buffer}` 的普通对象**。
- 传入 `[{path, hash}]` 数组会得到 `TypeError [ERR_INVALID_ARG_TYPE]: The "data" argument must be of type string or an instance of Buffer...`，报错栈落在 `repository-updates.js:5 hash()` / `:40 fileIndex()`。审计脚本必须自己 `fs.readFile` 成 Buffer 再交给 `fileIndex`。
- `signature(files)` 是把 `[{path,hash}]` 排序后 JSON 序列化再做一次 sha256，可用于整体指纹比较。

## 2. 审计结果（8 仓库 / 14 同名 / 本地目录共 34）

**SAME（8 个，字节完全一致，可无条件覆盖）**

| 技能 | 仓库 | 文件数 |
|---|---|---|
| file-organizer | composiohq/awesome-claude-skills | 1 |
| image-enhancer | composiohq/awesome-claude-skills | 1 |
| playwright | openai/skills (`skills/.curated`) | 9 |
| security-best-practices | openai/skills | 13 |
| defuddle | kepano/obsidian-skills | 1 |
| json-canvas | kepano/obsidian-skills | 2 |
| obsidian-cli | kepano/obsidian-skills | 1 |
| obsidian-markdown | kepano/obsidian-skills | 4 |

**DIFF（6 个）**

| 技能 | 仓库 | 本地 | 上游 | 差异性质 |
|---|---|---|---|---|
| caveman | juliusbrussee/caveman | 1 | 4 | `SKILL.md` 改过；上游多 `agents/openai.yaml`、`assets/caveman.svg`、`assets/caveman-small.svg` |
| megacave | juliusbrussee/caveman | 1 | 1 | `SKILL.md` 改过 |
| ultracave | juliusbrussee/caveman | 1 | 1 | `SKILL.md` 改过 |
| baoyu-slide-deck | jimliu/baoyu-skills | 35 | 35 | **10 个文件本地有实质修补**：`SKILL.md`、`references/{analysis-framework,confirmation,content-rules,design-guidelines,layouts,modification-guide,outline-template}.md`、`references/config/preferences-schema.md`、`references/dimensions/presets.md` |
| grill-me | mattpocock/skills | 1 | 2 | 本地 `SKILL.md` 仅 262B / 7 行，上游是完整版 + `agents/openai.yaml`（本地是残件） |
| qrcode | hexavi8/skills | 1530 | 3 | 本地是商店版（含 `scripts/` 与素材），上游只有 `package.json`、`scripts`、`SKILL.md`；上游 `SKILL.md` 8839B，sha 与本地不同 |

本地单文件技能的体量参考（判断是否为残件）：caveman 4670B/87 行、megacave 2820B/62 行、ultracave 2475B/60 行、baoyu-slide-deck 23350B/387 行、grill-me 262B/7 行。

其余与仓库不同名的本地技能（openai/skills 里 figma 系列、cloudflare-deploy、linear、jupyter-notebook 等 17+ 项，kepano 的 `knap`/`obsidian-bases`，mattpocock 的 `grilling`/`handoff`/`teach`/`to-questionnaire`/`wait-what`/`writing-for-agents`，juliusbrussee 的 `cavecrew`/`caveman-compress`/`caveman-stats`）是「本地没有」，不构成冲突，可直接安装。

## 3. 为什么「不移动文件、只补登记」走不通

- Git 仓库安装路径 `repositories.js:918`：`if (taken.has(lowered)) throw failure("同名技能已存在，不会覆盖本地文件", "error.repo.conflict")`，而 `taken` 只由技能名构成（`:895-900`），**不做内容比对、无按内容放行的旁路**。只有商店/catalog 的 `installCatalog` 有 legacy 复用（`:585-595`，且要求 `signature(local) === signature(files)`，否则 `error.repo.conflict`）。
- 即便手工往 `installs` 补记录，`matched` 因内容不一致判 false（`:484`），DIFF 项照样显示冲突。
- 结论：要让冲突消失，同名本地目录**必须先离开 skills 索引**；SAME 项移走再装是零损失，DIFF 项移走就会有内容损失，所以不能一刀切。

## 4. 三个方案

**A：全部统一处理（14 个一起移走 → `installMany` 批量安装）**
一次清干净、全部进 installs、以后统一更新。代价：6 个本地版本被上游覆盖，qrcode 1530→3 文件，baoyu 的 10 处修补丢失（需先备份可回滚）。

**B：分组处理（推荐）**
1. 8 个 SAME：移到 `~/.dsh/skills/_preinstall-backup-<ts>/` 后安装，装回来的字节与现状 sha256 相同，零内容损失，只补登记。
2. `hexavi8/skills` 订阅整体移除，本地保留商店版 qrcode（来源记在 `_meta.json`），冲突自然消失，1500+ 素材不动。
3. caveman / megacave / ultracave / grill-me：本地都是单文件旧版或残件，上游更完整（多 `agents/openai.yaml`、svg），移走本地后装上游。
4. baoyu-slide-deck 单独处理：先把 10 个改动文件的 diff 摆出来，由用户决定覆盖或保留——它是唯一有实质本地修补的。
代价：多一轮 + baoyu 需用户拍板一次。

**C：最省事留残留**
只给 8 个 SAME 手写 installs 记录（不移动、不复制、不联网），刷新后 8 个变「已安装」，6 个仍冲突。代价：绕过 `importUploadedSkill`，插件升级改 schema 时要重来。

## 5. 执行命令骨架（方案 B 第 1 步）

```powershell
$s="$env:USERPROFILE\.dsh\skills"
$b="$s\_preinstall-backup-$(Get-Date -f yyyyMMddHHmmss)"
New-Item -ItemType Directory $b -Force | Out-Null
"file-organizer","image-enhancer","playwright","security-best-practices","defuddle","json-canvas","obsidian-cli","obsidian-markdown" |
  ForEach-Object { Move-Item "$s\$_" $b -Force; "moved $_" }
```

随后用 `createRepositoryManager()` 调 `add`/`refresh`，对上述 8 个路径调 `installMany`（与 UI 点安装同一函数路径），装完逐个校验 sha256 与移走前一致。

## 6. 环境注意

本次会话里出现 `Error: unknown tool "ops_bash"` 与 `dsh-ops standard mode replaced the official tool pwsh with ops_bash; call ops_bash, or turn off that replacement in the dsh-ops row settings.` —— 即 dsh-ops 标准模式把 `pwsh` 行替换成了 `ops_bash`，写脚本时按 `ops_bash` 调用；审计脚本可先落到 `~/.dsh/skills-manager/_conflict_diff*.mjs` 再执行。仓库规则的 `gh` 垫片与 `git push` 限制见 `AGENTS.md` / `docs/agents/issue-tracker.md`。
