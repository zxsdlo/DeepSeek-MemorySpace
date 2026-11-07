---
id: "e5f5892c-901a-4f09-b0fc-9785b4de67d6"
title: "dsh-workspace-init 工作区初始化套件：用法、步骤、三处 Windows 脚本坑与实跑证据"
description: "一键把普通目录初始化成 dsh-mattpocock-skills-deck 可识别的工作区（git init -b main、docs/agents 三件套+workspace.yaml、AGENTS.md、.gitignore/.gitattributes、gh 垫片同步、五个分诊标签、自检）；含 .cmd 必须纯 ASCII、%~dp0 尾反斜杠、.ps1 必须带 BOM 的实测依据与幂等//push 行为。"
status: "active"
created_at: "2026-11-03T15:05:14.359Z"
updated_at: "2026-11-03T15:05:14.359Z"
content_hash: "b07cd4a27122943056a3aff85b509f5f1ce4432c2fde21e94ecfb5778e41882c"
source_paths:
  - "dsh-workspace-init/README.md"
  - "dsh-workspace-init/init-workspace.ps1"
  - "dsh-workspace-init/init-workspace.cmd"
  - "dsh-workspace-init/templates/AGENTS.md"
  - "dsh-workspace-init/templates/docs-agents/issue-tracker.md"
  - "dsh-workspace-init/templates/docs-agents/triage-labels.md"
  - "dsh-workspace-init/templates/docs-agents/domain.md"
  - "dsh-workspace-init/gh-shim/gh"
session_ids:
  - "12ad0753-2c72-4b09-840f-f4906e26f09f"
memory_body_ids:
  []
---

# dsh-workspace-init：工作区初始化套件

交付物是仓库内一个自包含文件夹 `dsh-workspace-init/`（可整体拷到任意目标工作区双击运行），已提交并推送到 `zxsdlo/dsh-skills`（`ded9f13` 建套件、`16a7086` 补提交）。背景是插件面板「工作区未初始化」检查变红——见相关文档 `acf9c966-0ea7-4a77-a3d4-e49f7321846a`（根因：非 git 仓库但 `backendId=github`）与 `76a96532-82b4-42de-a8af-2f068ff9ef4e`（gh 垫片）。

## 目录结构

- `init-workspace.cmd` — 双击/命令行入口，纯 ASCII，转调 ps1
- `init-workspace.ps1` — 全部逻辑（UTF-8 带 BOM）
- `templates/AGENTS.md`、`templates/docs-agents/{domain,issue-tracker,triage-labels}.md` — 与工作区现状同源
- `gh-shim/gh` — 工作区内携带的垫片副本（SHA256 比对系统那份）
- `README.md` — 用法与踩坑记录

## 用法

| 场景 | 命令 |
| --- | --- |
| 双击 | 文件夹放进目标工作区，双击 `init-workspace.cmd`（默认目标是 `%~dp0`） |
| 指定目录 | `init-workspace.cmd "D:\其他工作区"` |
| 提交并推送 | 追加 `/push`（`init-workspace.cmd . /push`） |
| 不装系统垫片 | PowerShell 调 `init-workspace.ps1 -SkipShim` |

## 九个步骤（幂等：第二次跑全部 `[SKIP]`）

1. 定位 git / gh / bash（git 优先 DSH profile 里 bash-win32-x64 的 ucrt64 git）
2. `git init -b main`
3. 写 `docs/agents/{issue-tracker,triage-labels,domain}.md` + `workspace.yaml`（`backendId: github`）
4. `AGENTS.md`：缺则整份写模板，有则只追加 `## Agent skills` 段（不覆盖用户内容）
5. gh 垫片：放一份到工作区 `gh-shim/gh`；系统 `C:\Program Files\GitHub CLI\bin\gh` 仅在 SHA256 不同时更新（需一次 UAC）
6. 补 `.gitignore`（8 行）/`.gitattributes`（2 行）
7. 仅当已有 GitHub origin 时幂等创建五个分诊标签
8. 自检：git/gh 版本、origin、垫片存在、bash 解析到垫片、四份文档存在
9. `-Push` 时 `git add -A && git commit && git push -u origin HEAD`

## 三处实测翻车点（改脚本时别回退）

1. **`.cmd` 必须纯 ASCII**。先写了中文注释，cmd.exe 按 OEM 代码页解析批处理，UTF-8 中文把行切碎：`'the' 不是内部或外部命令`、`-File 格式…实际参数 "\init-workspace.ps1"`、`FINISHED WITH WARNINGS`。已改为全英文注释。
2. **`%~dp0` 末尾自带反斜杠**。直接 `-Target "%HERE%"` 时反斜杠转义掉闭合引号，ps1 收到带 `"` 的路径 → `Resolve-Path : Illegal characters in path.`，随后 `Join-Path：无法绑定参数 Path（空字符串）`。修复：`.cmd` 与 `.ps1` 两头各 trim 一次（用 `Trim([char]34).TrimEnd([char]92)` 避免转义/不可见字符问题）。
3. **`.ps1` 必须 UTF-8 带 BOM**。无 BOM 时 PS 5.1 按 ANSI 解码，中文注释可能吞掉换行，把下一行整行并入注释（表现为 `$PSScriptRoot` 看似为空、变量变 null）。用 `printf '\xef\xbb\xbf'` 前置 BOM，README 已写明。

另修一个静默 bug：`Ok '垫片在 ' + $shimDst` 缺括号，PowerShell 把 `+ ...` 当成第二个实参，结果只打印「垫片在」。批量改脚本时不要用 Python `re.sub` 直接做替换串（`missing < at position 37` 是 repl 里的 `\` 被当模板转义），要么用函数式 repl，要么写脚本文件跑。

## 实跑证据

- 空白目录首跑：`DONE 全部通过`；`git init -b main` OK；四份配置齐；垫片 `[SKIP] 已是最新`；`bash 解析到 gh：/c/Program Files/GitHub CLI/bin/gh`
- 同目录再跑：全线 `[SKIP]`（幂等，不覆盖已有文件）
- 三种入口都通过：`cmd //c init-workspace.cmd`（模拟双击）、传参 `_selftest3`、`/push` 真推送成功（`b68f509..ded9f13`、`ded9f13..16a7086`）
- 早期一次失败值得记：直接用 `C:\Users\XYD\AppData\Local\Programs\PortableGit\cmd\git.exe` 报 `程序"git.exe"无法运行: Access is denied`（gh.exe / bash.exe 亦然），换成 DSH profile 的 ucrt64 git 与 bash-ipc bash 后正常——与本机「直派生被拒、bash 派生可行」的沙箱特性一致。

## 限制（未变）

- `gh repo view` 不带参数不认 `GH_REPO`，仍需 `-R`
- `gh pr create` 与 `git push` 在 DSH 沙箱内不通（`cannot create standard input pipe for remote-https`），所以 `/push` 是给普通终端用的
