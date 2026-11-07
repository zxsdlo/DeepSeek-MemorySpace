---
id: "acf9c966-0ea7-4a77-a3d4-e49f7321846a"
title: "dsh-mattpocock-skills-deck「工作区未初始化」根因：非 git 仓库 + backendId=github（检查项、机制与两条修复路线）"
description: "2026-11-03 实测：插件面板三项检查同红（已关联 GitHub 仓库/仓库可访问/工作区未初始化）的根因是目录无 .git 与 remote 但 docs/agents/workspace.yaml 记录 backendId=github；含检查规则代码位置、setupRun 注入语义、本地 Markdown 与 git init+gh repo create 两条修复路线及手改 workspace.yaml 会被覆盖等风险。"
status: "active"
created_at: "2026-11-03T14:36:33.182Z"
updated_at: "2026-11-03T14:36:33.182Z"
content_hash: "a8169ceee32d15d1d22742dfaefc2401ef9617aa812dc6accc512b6377ddd67c"
source_paths:
  - "docs/agents/workspace.yaml"
  - "gh-login-wizard.sh"
  - "fix-wizard-paths.py"
session_ids:
  - "7474862d-c26a-470a-819a-c1fc415872be"
memory_body_ids:
  []
---

# 工作区未初始化：根因与修复路线

工作区：`D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置`（DSH 文件门禁 workspace-write）。
来源插件：`dsh-mattpocock-skills-deck`（装在 profile `desktop` 的 node_modules 下），技能 `setup-matt-pocock-skills`。
承接：`09f5d424-93aa-4dcc-a7cb-a1c84ca80857`（GITHUB_TOKEN 压过 gh 浏览器流程）与 `501782ce-70e0-4712-990b-ef1a48502521`（gh 登录向导脚本）。

## 1. 症状与结论

面板三项检查一起变红：**已关联 GitHub 仓库**、**仓库在 GitHub 上可访问**、**工作区未初始化**。根因只有一条：

> 这个目录不是 git 仓库（无 `.git`、无 remote），但 `docs/agents/workspace.yaml` 记录 `backendId: github`、`source: user`。

- 前两项检查读不到本地仓库信息（无 git、读不到 `.git/config`）。
- 「工作区未初始化」只缺 `docs/agents/issue-tracker.md`；`docs/agents/` 里只有 `workspace.yaml` 一份文件。

## 2. 实测证据（2026-11-03 22:2x）

| 检查项 | 实测 |
|---|---|
| `git rev-parse --is-inside-work-tree` | `fatal: not a git repository` |
| `docs/agents/workspace.yaml` | `backendId: github`、`pickedAt: 1793713836416`、`source: user` |
| `docs/agents/issue-tracker.md` | 不存在（目录里只有 `workspace.yaml`） |
| `AGENTS.md` / `CLAUDE.md` / `GLOSSARY.md` | 全部不存在 |
| `gh auth status` | ✓ `zxsdlo`（keyring），scopes `gist, read:org, repo, workflow` |
| `%APPDATA%\GitHub CLI\hosts.yml` | 22:26 写入，80 字节 |

gh 登录已在上一轮闭环（A 方案 `--with-token` 成功），插件也识别为已登录；登录成功分支的验证结论补上了 `09f5d424` 的未验证项。

## 3. 机制：为什么「执行初始化」不是一键修复

- 未初始化文案：`lib/client.js:6893` `"check.tracker.initialized.fail": "工作区未初始化"`；检查规则在 `shared/tracker/check-catalog-views.js:87`（`hint: "prompt:setupRun"`，action 为 `INJECT_PROMPT`，按钮文案「执行初始化」）。
- 该按钮只向对话框注入 `/setup-matt-pocock-skills`（`lib/client.js:7776` `setupRun` 为 `STEP_ACTION.INJECT`）；模板 `TEMPLATES_WORKSPACE_INITIALIZATION.setupRun` 要求产出 `docs/agents/issue-tracker.md`、`triage-labels.md`、`domain.md` 及 `AGENTS.md` 的 `## Agent skills` 块。
- `setup-matt-pocock-skills` 技能第 1 步先探查 `git remote -v` / `.git/config`：remote 指向 GitHub 才提议 GitHub，指向 GitLab 才提议 GitLab，否则提供本地 Markdown 等选项；GitHub/GitLab 跟踪器**必须**有可访问仓库（`gh repo view` 能打印本项目），否则停下向用户要仓库 URL（SKILL.md 第 19–51 行）。因此无 git 时流程会停在「要一个 GitHub 仓库 URL」，不会自己变绿。

## 4. 两条修复路线

**路线 1：后端改本地 Markdown（推荐给这类无源码的插件散工作区）**
1. 在面板把「后端」从 GitHub 切到本地 Markdown；
2. 写三份 `docs/agents/*.md` + `AGENTS.md` 的 `## Agent skills` 块；
3. 议题存 `.scratch/<feature>/`，不需要任何 GitHub 仓库。

**路线 2：真的用 GitHub Issues**
1. `git init` + 手写 `.gitignore`（排除 `.dsh/skills/*` 下十余个技能副本、`gh-login-wizard.sh` 等本地产物）；
2. `gh repo create zxsdlo/<名字> --private --source=. --remote=origin`（先不加 `--push`，让用户看首个提交内容）；
3. 再跑 setup 写文档，最后复查面板三项变绿。

选路线 1 的理由：该目录只有技能副本与安装脚本，没有源码可追议题；`workspace.yaml` 和 `${HOME}` 相关路径都是本机事实，推 GitHub 需逐项过滤。

## 5. 未决与风险

- **手改 `workspace.yaml` 不生效**：文件头注释写明「注释由插件生成；你自己加的注释会在下次写入时被替换」，且 `source: user` 表明是面板写的 —— 切后端必须在面板操作。
- **`triage` 是否已装未确认**：面板截图只列 wayfinder / setup-matt-pocock-skills / ask-matt 三项，按截图判为未装；未装则跳过 B 部分与 `triage-labels.md`。落笔前需再查 `bundled-skills/triage`。
- **路线 2 的 `--source=.` 会把整个目录当仓库**：包括 `.dsh/skills/` 的技能副本和临时物，所以必须先写 `.gitignore`。
- **DSH 子进程能否读 `AppData\Roaming` 未实测**：gh 登录成功不等于插件侧可用；若读不到，改用 `GH_CONFIG_DIR` 指向工作区并重启 DSH。
- 截至 checkpoint 结束，两条路线都未执行，等用户选路线。
