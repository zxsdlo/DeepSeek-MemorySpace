---
id: "501782ce-70e0-4712-990b-ef1a48502521"
title: "GitHub CLI 登录向导（gh auth login 设备码流程）：本机 3 阶段脚本与验证口径"
description: "gh 2.103.3 已装未登录（gh auth status exit 1）后，用 dsh-mattpocock-skills-deck 的 wizard 模板生成 3 阶段登录脚本：定位 gh、浏览器设备码授权、登录态验证；含命令、凭据落点、未端到端验证的风险。"
status: "active"
created_at: "2026-11-03T14:06:30.220Z"
updated_at: "2026-11-03T14:06:30.220Z"
content_hash: "6db56e7c8fc3c87857c2727f13f50aa813e57be9fcaef3780e7173245ce36e70"
source_paths:
  - "gh-login-wizard.sh"
  - "gh-login-stages.sh"
session_ids:
  - "2c6e7a91-f519-4b28-83ad-dd5dc086d7b7"
memory_body_ids:
  []
---

# GitHub CLI 登录向导（gh auth login 设备码流程）

承接文档 `3842e253-f119-4ca5-9d65-b5da09cb0bf7`（gh 2.103.3 已提权安装到 `C:\Program Files\GitHub CLI\bin\gh.exe` 并写入机器 PATH）。本文只记录其后的「登录」环节与交付的向导脚本。

场景：用户执行 `/wizard`，要求辅助完成 `gh auth login` 并在结束后用 `gh auth status` 确认。

## 1. 起始状态（实测）

| 检查 | 结果 |
|---|---|
| `command -v gh` | 命中（新 shell 已继承机器 PATH） |
| `gh --version` | `gh version 2.103.3 (2026-10-26)` |
| `gh auth status` | `You are not logged into any GitHub hosts. To log in, run: gh auth login`，退出码 1 |

即 gh 可用但未认证；`DSH_GH_PATH` 仍为空，安装文档中「插件读 PATH 还是 `DSH_GH_PATH`」的疑问未解，与本向导无直接关系。

## 2. 向导脚本

- 产物：`gh-login-wizard.sh`（255 行，`bash -n` 通过，已 `chmod +x`）
- 素材：`gh-login-stages.sh`（仅 STAGES 段草稿）
- 模板：`dsh-mattpocock-skills-deck/bundled-skills/wizard/template.sh`，库区未改动，只在 `run_wizard` 内写 3 个 stage
- 未端到端运行：会打开浏览器并阻塞等人输入，静态核对代替执行

### 阶段设计

| 阶段 | 动作 | 依据/说明 |
|---|---|---|
| 1/3 检查 gh | 先 `command -v gh`，失败回退 `C:\Program Files\GitHub CLI\bin\gh.exe`，再打印版本 | PATH 分支实测命中；回退分支本轮未触发，属保险 |
| 2/3 浏览器授权 | 先 `open_url https://github.com/login/device`，再跑 `gh auth login --hostname github.com --git-protocol https --web`；gh 会先打印一次性代码，用户按 Enter 后才开浏览器 | `--web`/`--hostname`/`--git-protocol` 三 flag 跨版本稳定；提示文案可能随版本变化 |
| 3/3 验证 | `gh auth status` 判成败，成功后打印 `gh api user --jq .login` | 失败时 `gh auth status` 非 0，脚本告警退出，提示「重跑向导、别重装」 |

### 运行方式（必须用户自己的终端）

```bash
cd "D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置"
bash gh-login-wizard.sh
# 无 bash 时：
"C:\Users\XYD\AppData\Local\Programs\PortableGit\bin\bash.exe" gh-login-wizard.sh
```

原因：浏览器授权必须由本人完成，不适合放进 DSH 的沙箱 bash。

## 3. 关键事实与注意

- 登录凭据落点：`%APPDATA%\GitHub CLI\hosts.yml`。
- 授权完成后仍需**完全退出并重启 DSH Desktop**，插件才能同时继承新 PATH 与登录态。
- 向导不调用 `write_env`/`set_secret`，`finish` 中空数组在 `set -u` 下安全（PortableGit bash 5.2，`bash -n` 已过）。
- 预防性处理：阶段 2 前显式 `open_url`，避免 gh 不弹浏览器时用户看不到地址；登录失败直接退出，避免误判成安装损坏。

## 4. 未验证 / 风险

- **最可能卡点**：阶段 2 卡在 gh 自己的「先复制一次性代码、再按 Enter」提示上；2.103.3 原句未亲眼确认，以屏幕实际文字为准。
- PATH 回退分支未实际触发过，只是兜底。
- 尚无人真正完成登录，`gh auth status` 成功分支未走通。
