---
id: "9669d66d-a64e-4366-ac5e-7f2d90faae82"
title: "dsh-skills-manager 更新技能显示「同名冲突」的根因与安全解法（以 caveman 为例）"
description: "排查 dsh-skills-manager 1.1.x 仓库技能无法更新、状态恒为「同名冲突」：根因是 repositories.json 的 installs 账本为空（技能由别的路径写入），源码证据（repositories.js 484/497/918/593、CHANGELOG 1.1.15），以及「移走→刷新仓库→重装登记→此后可更新」的正规流程与手工补账本的失效原因。"
status: "active"
created_at: "2026-11-08T13:37:32.238Z"
updated_at: "2026-11-08T13:37:32.238Z"
content_hash: "1edba1ef445f16fb599d00d988bf1c20bffd7e6628cde6f01710ef7d0ddc8efd"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-fb21ddc5-5e12-4366-a921-c2c2b5259976"
memory_body_ids:
  []
---

# dsh-skills-manager「同名冲突」根因与解法

场景：用户已装 `caveman` 系列技能，插件仓库有新版，点更新/安装只显示「同名冲突」，疑为「不支持更新」。结论：**支持更新，但只更新自己账本里有记录的安装**。该 trio（`caveman` / `megacave` / `ultracave`）是 2026-10-24 16:21 由别的方式写入的，管理器无安装记账，于是判定为冲突并拒绝覆盖。

## 1. 关键路径（本机实测）

| 项 | 路径 |
|---|---|
| 账本 | `C:\Users\XYD\.dsh\skills-manager\repositories.json`（`installs` 为空数组，仅一条仓库订阅 `juliusbrussee/caveman` @ `1e91f13`） |
| 插件代码 | `C:\Users\XYD\.dsh\profiles\desktop\node_modules\@michengai\dsh-skills-manager`（`lib/` 下 `core.js`、`repositories.js`、`repository-updates.js`、`plugin-updater.js` 等） |
| 技能落点 | `%USERPROFILE%\.dsh\skills\<名>\SKILL.md`；另有 `agents` 根与工作区 `.dsh/skills` 两种安装位置 |
| 本地化 | `locale/zh.json`、`locale/en.json`（`meta.title` / `meta.description` 决定已装插件列表显示名） |

## 2. 源码证据链

- `lib/repositories.js:484` — `status: matched.get(record) ? (updateAvailable ? "update" : "installed") : "conflict"`：**有账本记录才可能进入 update**。
- `lib/repositories.js:497` — `status: legacy?.status ?? (found ? "conflict" : "available")`：本地存在但未登记 → 一律 `conflict`。
- `lib/repositories.js:918`（及 `:1046`） — `throw failure("同名技能已存在，不会覆盖本地文件", "error.repo.conflict")`：安装/更新前置检查直接抛冲突。
- `lib/repositories.js:593` — 旧安装内容与目录包签名不一致时「不会覆盖或猜测身份」，即拒绝按内容猜身份接管。
- `CHANGELOG.zh-CN.md` 1.1.15 原文：「只是和本地同名冲突时，会显示『同名冲突』，不能直接覆盖安装。」（1.1.13 起支持多安装位置；更新/回滚/卸载只作用于选中的那一份。）

设计意图是安全模型而非缺陷：签名（`signature`）、卸载指纹（`uninstallFingerprint`）、存在性（`present`）三重校验，宁可拒写也不覆盖用户文件。未登记的技能因此**也没有卸载/回滚入口**（`canUninstall` 仅对 `installations` 中的记录为 true），回收站里看不到。

## 3. 正规解法（推荐，一次整理后永久可更新）

1. 备份并移出本地同名的三份目录：
   ```powershell
   $s="$env:USERPROFILE\.dsh\skills"; $b="$s\_preinstall-backup-$(Get-Date -f yyyyMMddHHmmss)"
   New-Item -ItemType Directory $b -Force | Out-Null
   "caveman","megacave","ultracave" | ForEach-Object { Move-Item "$s\$_" $b -Force; "moved $_" }
   ```
2. 在「Git 仓库 (1)」里刷新 `juliusbrussee/caveman`：条目由 ⚠ 变为可下载，逐个安装。此次写入会登记 `installs` 并记录文件签名；顺带可补装此前漏掉的 `cavecrew` / `caveman-compress` / `caveman-stats`。
3. 此后仓库有新提交时状态变为 `update`，点箭头更新；旧文件进回收站，可回滚。

仅想本次刷内容、不打算登记时的直连方案（代价：管理器永远显示同名冲突，无法一键更新）：
```powershell
cd $env:USERPROFILE\.dsh\skills
foreach($n in "caveman","megacave","ultracave"){ Remove-Item "$n" -Recurse -Force }
git clone --depth 1 https://github.com/juliusbrussee/caveman _caveman
Copy-Item _caveman\plugins\caveman\skills\* . -Recurse -Force
```
（GitHub 直连若报 `SEC_E_NO_CREDENTIALS`，走 node fetch 而非 schannel，见 MEMORY 中 GitHub 下载回退条目。）

## 4. 三处易错点

1. **以为点下载图标就能覆盖**：`repositories.js:918` 会先查同名技能是否存在，存在即抛 `error.repo.conflict`。
2. **以为能从回收站删掉这三份**：无 record → 无 `installations` 项 → 无卸载入口，只能手工移出。
3. **手工往 `repositories.json` 的 `installs` 补记录**（强烈不建议）：`signature` / `uninstallFingerprint` / `present` 三重校验对不上会报 `error.repo.installState` 或 `error.repo.mismatch`，反而把状态文件弄坏；状态文件损坏时插件的建议是保留文件并修复后重试（`error.repo.state`）。

## 5. 未实测项

移动目录后 DSH 是否立刻重扫技能源并认出新安装：界面「刷新」只重扫仓库，不保证重扫技能目录。若列表仍是旧 3 个名称，先点「全局技能」页刷新一次。此点未做端到端验证，标记为不确定。

## 相关

- 判定「技能来自 mnemon 生成还是外部下载」的账本比对法见文档 `ed0189e5-57f5-436e-b2f2-5c343a28ca75`（`~/.mnemon/skills/ledger.json` 的 installs/versions 与 `repositories.json` 是两套账，别混用）。
