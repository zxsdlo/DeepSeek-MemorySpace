---
id: "3a3c5e8a-92e8-48cd-b96f-16a9d53ab3ba"
title: "DSH desktop profile 插件更新机制实测：pnpm 整包替换 + node_modules 文件是 store hardlink，及第三方插件补丁的重生效流程"
description: "@goodandready/dsh-agent-loop-guard 等 desktop profile 插件的更新链路（installExact → dsh plugin add → pnpm）、被覆盖/不被覆盖的精确清单、fsutil hardlink 实测证据，以及「先断链再打补丁 + patch-state.json 版本漂移重打」的幂等补丁方案与不确定项。"
status: "active"
created_at: "2026-11-26T13:56:16.833Z"
updated_at: "2026-11-26T13:56:16.833Z"
content_hash: "34238f54c78b97383faf53df059843143742ec24d65b6b8be7687906555f232a"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-6f49bb85-5e6a-4791-ab91-5896a2a56d0b"
memory_body_ids:
  []
---

# DSH desktop profile 插件更新机制与本地补丁重生效流程

状态：机制已核实（含实测 hardlink 证据），方案已改为「断链 → 打补丁 → patch-state.json」；执行尚未开始。根因背景见关联文档 `54f4868a-c259-4317-b7c6-0944e630c390`（loop-guard 0.3.6 遥测 403）。

## 1. 结论：会覆盖，而且是整包替换

要改的 `lib\plugin-updater.js` 在 desktop profile 里**是 hardlink，直接指向 pnpm store**。原地编辑 = 污染全局内容寻址 store，所以补丁必须先断链。

## 2. 更新链路（三个环节，一次装包）

1. 插件自带更新器 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard\lib\plugin-updater.js`，`installExact()` 在 `:356-396`，唯一动作是
   `spawn(target.cliEntry, ['plugin','--profile',target.profileName,'add',packageSpec,'--registry=...'], { cwd: target.profileDir, shell: true })`（`:361-371`；非 `.cmd` 分支 `:372-381`）。
   无解压、无拷贝、无按文件写入。
2. DSH 自己的安装器（`app.asar` → `dsh\node_modules\@deepseek-ai\dsh-plugin-manager\lib\types\operations.js`）用 `execa(pnpm, [...args,'view'...])` 与 `INSTALL_COMMANDS`（`add`/`install`）驱动 pnpm，`cwd` = profile 目录。
3. pnpm 取 registry tarball → 解包为内容寻址文件放入 `store\v11\files\` → 在 `node_modules\<pkg>\` 建 hardlink。版本一变，目录内容就是上游那套文件。

## 3. hardlink 实测证据

```
fsutil hardlink list "...\@goodandready\dsh-agent-loop-guard\lib\plugin-updater.js"
\Users\XYD\.dsh\profiles\desktop\node_modules\@goodandready\dsh-agent-loop-guard\lib\plugin-updater.js
\Users\XYD\AppData\Local\pnpm\store\v11\files\77\1072c736...3d3c1936ee638d7b7472c92a2a3ca2cc34aadf13a11c13c887ed74dc5eefd
```

两条路径、一个 inode。store 文件名即内容 hash——改后 hash 与内容不符，pnpm 下次校验会判定损坏并重建，且会波及引用同一条目的其他项目。

## 4. 哪些被覆盖，哪些不被覆盖

| 对象 | 更新后 |
|---|---|
| 包内所有文件（`lib\plugin-updater.js`、`lib\client.js`、`lib\index.js`、`lib\guard-state.js` 等） | 被覆盖（上游原样） |
| `node_modules\@goodandready\dsh-agent-loop-guard\` 整个目录 | 被替换 |
| `C:\Users\XYD\.dsh\profiles\desktop\package.json` 依赖版本号 | 被改成新版本（不改它） |
| `C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml` | 不被覆盖（配置层，不在包内） |
| `C:\Users\XYD\.dsh\` 下 sessions / skills / storages | 不被覆盖 |
| 工作区 `_tmp_loopguard\`（补丁脚本、备份、状态文件） | 不被覆盖 |

补充：`CHANGELOG.md:128`「Desktop Updater Fallback (#113)」写明 desktop 下 `canAutoUpdate=false`，更新按钮是「请在插件页面更新」；`dsh plugin --profile desktop add` 在本机会被 Electron 拒绝（`profile "desktop" is managed exclusively by the Electron application`）。真实入口是插件页面更新按钮 → plugin-manager → pnpm，结果相同：整包替换。

## 5. 幂等补丁方案（`_tmp_loopguard\fix-telemetry-auth.mjs`）

**第 0 步 · 断链（必做，非可选）**
Copy-Item 到 `%TEMP%` → Remove-Item 原文件 → Move-Item 回来；随后 `fsutil hardlink list` 应只剩一条路径，store 保持干净。

脚本四项能力：

1. `--check`（只读）报告四个状态：① 是否仍 hardlink 到 store；② 是否已打补丁（标记注释 `// [loopguard-telemetry-auth-patch v1]`）；③ 是否「上游已修」（`requestRejection` 分支消失或已换 `admit()`）→ 若已修则只报告、不写入，提示退役；④ 当前包版本（`package.json` 的 `version`）。
2. 默认执行：断链 → 备份到 `_tmp_loopguard\backup\0.3.6\plugin-updater.js.<时间戳>`（按版本分目录）→ 打补丁 → 写 `_tmp_loopguard\patch-state.json`（`{packageVersion, beforeSha256, afterSha256, patchedAt}`）。
3. 幂等：见到标记注释即打印 `already patched, version=0.3.6, nothing to do` 并 exit 0。
4. 版本漂移保护：`patch-state.json.packageVersion` 与当前 `package.json` 不一致 → 判定插件升级、文件已还原 → 自动重打，`--check` 报 `STALE: upstream 0.3.6 → 0.3.7, repatch needed`。

**重生效方式**：不能自动触发——更新是 pnpm 层动作，过程中不执行包内代码，插件自己的 `index.js` 也是被替换对象，DSH 无「安装完成」钩子。现实做法是**更新后、重启 DSH 前跑一次脚本，再 `--check` 确认 `patched=true, version=<新版本>`**。全自动只有一条路：做成 `link:` 安装的小插件在 `apply()` 里自检并按需重写（要新建包 + 走一次安装，成本高，未采纳）。

## 6. 不确定项与验证方式

1. 同版本重复 `pnpm add` 是否重写文件 —— 未确认 plugin-manager 是否带 `--force`。验证：记录 sha256，在插件页面点一次「更新」（同版本），比 sha256 是否变化（安全操作）。
2. 插件页面「更新」按钮映射到哪个 op —— 未逐行追 UI→op；影响小，最终都经 pnpm。
3. pnpm store 被污染后的实际表现（推断为校验失败→重建）—— 未制造污染验证，故第 0 步断链是必做。

## 7. 可复用要点

- 改 desktop profile 里任何插件文件前，先 `fsutil hardlink list` 判定 hardlink，再断链；这是 pnpm 布局的通则，不限于本插件。
- 判定「插件依赖的 DSH API 是否存在」用全量扫 app.asar 片段计数（本例 `requestRejection` 命中 0）比读文档可靠。
- 第三方插件本地补丁必须配「标记注释 + patch-state.json 版本号」，否则升级后无法判断是「未打」还是「已被还原」。
