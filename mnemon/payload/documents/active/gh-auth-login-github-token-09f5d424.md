---
id: "09f5d424-93aa-4dcc-a7cb-a1c84ca80857"
title: "gh auth login 设备码不出现的根因：GITHUB_TOKEN 环境变量压过浏览器流程（本机实测）"
description: "gh 2.103.3 已装未登录时，浏览器授权不打印一次性代码的实证根因（HKCU GITHUB_TOKEN）、两条可用登录路径、向导脚本改动与剩余风险；承接 501782ce 的登录向导文档。"
status: "active"
created_at: "2026-11-03T14:24:17.989Z"
updated_at: "2026-11-03T14:24:17.989Z"
content_hash: "a5e4e2cbf8894cf7ccda26ac8bfc97bc3b6d4d143493e13b46c6a05b7252fa58"
source_paths:
  - "gh-login-wizard.sh"
  - "fix-wizard-paths.py"
  - "gh-login-stages.sh"
session_ids:
  - "88261377-95c9-440e-be02-be193ec4c0f3"
memory_body_ids:
  []
---

# gh auth login 设备码不出现的根因与处置

承接 `501782ce-70e0-4712-990b-ef1a48502521`（3 阶段登录向导）与 `3842e253-f119-4ca5-9d65-b5da09cb0bf7`（gh 安装）。本文只补登录环节的新证据：为什么浏览器流程从头到尾没有出现 `ABCD-1234` 一次性代码。

工作区：`D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置`，DSH 文件门禁 workspace-write。

## 1. 结论速查

| 项 | 实测值 |
|---|---|
| gh | `gh version 2.103.3`，`C:\Program Files\GitHub CLI\bin\gh.exe`，机器 PATH 已含该目录 |
| 登录态 | `gh auth status` → `You are not logged into any GitHub hosts`（exit 1），无 `hosts.yml` |
| 阻塞根因 | 用户级环境变量 `GITHUB_TOKEN`（classic PAT）存在，gh 直接用它认证并退出，不走设备码 |
| token 是否有效 | 有效。`gh api user --jq .login` 返回账号名（与网页 `Signed in as …` 一致）；值本身未记录、勿复述 |
| DSH 子进程是否继承 | 否。`dsh_env_has_token=0`、PowerShell `GITHUB_TOKEN` 长度 0 |
| 凭据文件 | `%APPDATA%\GitHub CLI\hosts.yml`；本会话 `mkdir` 该目录报 `Access is denied`（沙箱限制） |

## 2. 证据链

1. `gh auth login --web` 在用户 cmd 中未打印任何一次性代码即结束。屏幕原句：`The value of the GITHUB_TOKEN environment variable is being used for authentication. To have GitHub CLI store credentials instead, first clear the value from the environment.`
2. 注册表 `HKCU\Environment` 中确有 `GITHUB_TOKEN`；同键还有 `NODE_EXTRA_CA_CERTS`、`GIT_SSL_CAINFO` 与用户级 Path（含 PortableGit `cmd` 目录、Ollama、npm、D:\SkillHub）。
3. token 有效但从未落盘：`gh api user` 能出账号，`gh auth status` 仍失败，`%APPDATA%\GitHub CLI\hosts.yml` 不存在 —— 说明认证只来自进程环境，插件侧读不到。
4. DSH 启动的子进程环境里查不到该变量，因此「只留环境变量」不能满足插件读取 GitHub 数据的需求，必须写入 gh 自己的凭据文件。
5. 本会话内直接创建 `%APPDATA%\GitHub CLI` 被拒（`Access is denied`），故写入动作只能在用户自己的终端完成。

## 3. 两条处置路径（在用户 cmd 中执行）

**A. 复用现有 token 落盘（推荐，无浏览器）**

```
set T=%GITHUB_TOKEN%
set GITHUB_TOKEN=
echo %T% | gh auth login --hostname github.com --with-token
set GITHUB_TOKEN=%T%
gh auth status
```

第一行备份、第二行临时清空、第三行写 `hosts.yml`、第四行恢复。`echo` 的尾随换行由 gh 读取时 trim；若报 invalid token，改用 PowerShell 管道传值。

**B. 重新走浏览器授权**

```
set GITHUB_TOKEN=
gh auth login --hostname github.com --git-protocol https --web
```

清空后才应出现 `! First copy your one-time code: XXXX-XXXX`，记码→回车开 `https://github.com/login/device`→粘贴→Authorize。一次性代码约 15 分钟失效且只能用一次。

## 4. 向导脚本的对应改动

`gh-login-wizard.sh`（3 阶段，模板库未改）已把登录调用改为：

```bash
env -u GITHUB_TOKEN -u GH_TOKEN "$GH" auth login --hostname github.com --git-protocol https --web
```

依据：只要环境里有 `GITHUB_TOKEN`/`GH_TOKEN`，gh 就短路浏览器流程。另修掉了脚本中 `C:\\Program Files` 的双反斜杠显示问题（`fix-wizard-paths.py` 重写），`bash -n` 通过、已 `chmod +x`。运行需在用户终端，不要放在 DSH 的 bash 里：

```
cd /d "D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置"
"C:\Users\XYD\AppData\Local\Programs\PortableGit\bin\bash.exe" gh-login-wizard.sh
```

Windows 细节：cmd 的 `cd` 不换盘，必须 `cd /d` 或先 `d:`；裸 `bash` 可能命中 `C:\Windows\System32\bash.exe`（WSL 存根，报「没有已安装的分发」），要用 PortableGit 的完整路径。

## 5. 未验证 / 风险

- **登录成功分支未走通**：本会话结束时仍无 `hosts.yml`，两条路径均未由用户实际完成。
- **token scope 未知**：classic PAT 可能缺 `read:org`/`gist`，`gh auth status` 的 scopes 行需人工确认；能读 `user` 不代表 scope 足够。
- **明文存放**：token 同时存在于注册表与 `hosts.yml`，建议确认有效期与 scope，必要时 `setx GITHUB_TOKEN ""` 删除用户变量，登录后仅靠 `hosts.yml`。
- **沙箱边界**：DSH 子进程无法创建/写入 `%APPDATA%\GitHub CLI`，任何自动落盘尝试都会 `Access is denied`；不要反复重试。
- 与 `f52559c4-fb45-486f-babb-6b7b8479c4e2` 的令牌读取口径相关：该文档记录的是 find-skills 的 `Get-GhToken` 三级读取，本文的 token 是同一用户级变量的另一处消费方，处置时勿重复写入。
