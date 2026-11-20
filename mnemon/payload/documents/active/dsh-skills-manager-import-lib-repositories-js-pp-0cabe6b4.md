---
id: "0cabe6b4-538b-4eae-825c-335c513b7962"
title: "dsh-skills-manager 批量添加仓库订阅：直接 import lib/repositories.js 的操作流程与 ppt-master 1000 文件上限排除"
description: "把 6 个 GitHub 技能源加进 dsh-skills-manager 的可复用做法：REST 401（桌面版走 Electron IPC）→ 直接 import 插件模块调用 add()/refresh()，备份与校验命令，7 仓库 55 技能的最终状态，以及 hugohe3/ppt-master 因单技能 13090 文件触及 1e3 硬上限被移除的判定依据。"
status: "active"
created_at: "2026-11-08T14:21:27.310Z"
updated_at: "2026-11-08T14:21:27.310Z"
content_hash: "2cc8311b323e73cb5f6f956073505661e1c52714d3538d11d90ff59c3642e311"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-f011ef8e-b20a-4d05-8a9b-13e14b8c4ee4"
memory_body_ids:
  []
---

# 批量添加 dsh-skills-manager 仓库订阅（可复用流程）

目标：不经 UI，把一批 GitHub 技能仓库写成 `dsh-skills-manager` 的仓库订阅并完成首次扫描。

## 1. 为什么不用 HTTP 接口

`http://127.0.0.1:62211/api/michengai/dsh-skills-manager/...` 返回 **401**。桌面版插件走 Electron IPC，不暴露 REST。因此改为在 Node 里直接 import 插件模块：

```js
// lib/repositories.js 导出 createRepositoryManager()
const { createRepositoryManager } = await import('file:///.../lib/repositories.js');
const mgr = createRepositoryManager();
await mgr.add({ owner, name, ref, subdirectory });   // 与 UI「添加并扫描」同一条代码路径
await mgr.refresh(id);                               // 与 UI「刷新」同一条代码路径
```

可用方法（实测）：`installCatalog, list, trashSkill, permanentlyDeleteTrash, rememberCatalogInstall, forgetCatalogInstall, sources, preview, update, rollback, previewMany, updateMany, add, remove, refresh, detail, restoreTrash, uninstall, installMany, uninstallMany, install`。

## 2. 状态文件与备份（动手前必做）

- 状态文件：`C:\Users\XYD\.dsh\skills-manager\repositories.json`（本次已涨到约 **640KB**，因为内含每个技能的 files 摘要）
- 缓存目录：同目录下 `repository-cache/<id>-<commit>`
- 备份命名：`repositories.json.bak-YYYYMMDD-HHMM`
- 校验（PowerShell）：读取后打印 `version`、`repos`、`installs` 数量与每条 `owner/name | sub= | skills= | err=`
- 只加订阅时 `installs` 保持 `[]`，这与「同名冲突」问题的账本概念不同，见 `9669d66d-a64e-4366-ac5e-7f2d90faae82`。

## 3. 缓存/旧状态覆盖的结论（排障第一条）

`read()` 每次直接 `fs.readFile` + `validateStoredState`，`serialize()` 开头把 `stateCache = void 0` 清掉。**不存在插件内存旧状态覆盖磁盘文件的情况**；`list()` 实跑对得上磁盘即算一致。

UI 没变化不是写盘失败：前端列表是页面加载时拉取的，刷新一次「设置 → 技能 → 发现技能」即可，不用重启 DSH。

## 4. 单技能文件数的硬上限（关键约束）

`lib/repositories.js` 的 `scanSkillsFromDirectory` 里：

```js
if (bytes.length > 256 << 10 || skills.length >= 500) throw failure("仓库技能数量或说明长度超限");
if (skillFiles.length > 1e3) throw failure("技能文件数量超限");   // 单个技能 > 1000 个文件即判失败
if (st.size > 32 << 20) throw failure("技能文件过大");            // 单文件 > 32MB
if (skillTotalBytes > 64 << 20) throw failure("技能大小超限");     // 单技能 > 64MB
```

所以失败形态是「该仓库 `skills=0` 且 `error` 非空」，而不是网络错误。

## 5. ppt-master 被移除的判定链（结论与证据分离）

`hugohe3/ppt-master`，main / 子目录 `skills/ppt-master`：

1. 仓库约 **140MB**，`git clone --depth 1` 报 `RPC failed; curl 92 HTTP/2 stream 5 reset by server`，`early EOF`。
2. partial clone 反复报 `could not fetch 2682ae72... from promisor remote`（该 blob 是 `skills/ppt-master/.env.example`，14277 字节）。
3. GitHub tree 实测该技能目录 **13090 个文件 / 38.1MB**（`truncated=false`，`blobs>30MB=0`）。
4. → 触及 `skillFiles > 1e3`，即使网络成功也会被拒。**故移除该订阅**，避免列表里长期显示 `skills=0` + error。本地 `C:\Users\XYD\.dsh\skills\ppt-master` 不受影响，仍可用。
5. 唯一不确定项：插件日后是否放宽 1000 上限；放宽后可重新添加。

教训：判断「是网络问题还是规则问题」时，先算文件数/体积对照源码阈值，别被 clone 报错带偏。

## 6. 本次落地结果（7 条订阅 / 55 技能条目，error 全为 null）

| 仓库 | 分支 | 子目录 | 技能数 | commit |
|---|---|---|---|---|
| juliusbrussee/caveman | main | plugins/caveman/skills | 6 | 1e91f130 |
| JimLiu/baoyu-skills | main | skills/baoyu-slide-deck | 1 | ca703c2d |
| ComposioHQ/awesome-claude-skills | master | file-organizer | 1 | be2a4069 |
| ComposioHQ/awesome-claude-skills | master | image-enhancer | 1 | be2a4069 |
| openai/skills | main | skills/.curated | 39 | 49f948fa |
| kepano/obsidian-skills | main | skills | 6 | 3ccff533 |
| HeXavi8/skills | main | qrcode | 1 | 947e2fcc |

映射要点：
- 同一仓库只能填**一个**子目录 → `openai/skills` 有 playwright、security-best-practices 两个目标，只能整收 `skills/.curated`（39 个）。
- `ComposioHQ/awesome-claude-skills` 全仓库 864 个技能过杂，拆成 `file-organizer`、`image-enhancer` 两条精确子目录订阅。
- `HeXavi8/skills` 的 `qrcode` 仓库地址来自商店包 `_meta.json` 的 homepage。

跳过 3 条：`grill-me`（插件 `dsh-mattpocock-skills-deck\bundled-skills\grill-me` 内置，无 GitHub 上游）、`find-skills` 与 `find-skills-copy`（SkillHub 商店产物，`_meta.json` ownerId 540792 / v1.7.0，无 GitHub 源）。相关账本判定法见 `ed0189e5-57f5-436e-b2f2-5c343a28ca75`。

## 7. 复现步骤

1. 备份 `repositories.json`。
2. 整理 `(owner, name, ref, subdirectory)` 列表；不确定子目录就先用 GitHub tree 看 `SKILL.md` 的位置。
3. 先算候选子目录的文件数与总字节，对照第 4 节阈值，超限的直接剔除。
4. import `lib/repositories.js` → `add()` → `refresh()`，逐条记录返回的 `skills=` 与 `commit=`。
5. `list()` 复核 7 条、`err=null`；必要时清理 `repository-cache` 里 `.stage-*` 残留。
6. 让用户在 UI 里刷新一次「发现技能」。
