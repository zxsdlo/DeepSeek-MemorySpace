---
id: "9f1c0b6a-36af-49c5-845c-615df6eb6ba1"
title: "Windows 上安装 SkillHub 商店（安装目录放到 D 盘、绕开 install.sh、DSH 技能热加载）"
description: "SkillHub CLI 2026.8.5 在本机 Windows 的手动安装流程：为何不跑官方 install.sh、用 D:\\SkillHub + ~/.skillhub junction 满足 D 盘安装要求、skillhub.cmd 包装与 PATH、两个技能装到 ~/.dsh/skills、以及 install --dir 必带等使用注意。"
status: "active"
created_at: "2026-10-24T09:26:13.411Z"
updated_at: "2026-10-24T09:26:13.411Z"
content_hash: "d9eff6f6a61608b1a53df90e9b533be6597609aced81bf23cccbe96706f8b650"
source_paths:
  []
session_ids:
  - "92660310-f20a-47f8-b48b-6529413b0451"
memory_body_ids:
  []
---

# Windows 上安装 SkillHub 商店

场景：用户要求「根据 https://skillhub.cn/install/skillhub.md 安装 SkillHub 商店」，并明确要求**安装目录放在 D 盘**。产出为 SkillHub CLI `2026.8.5` 可用 + 两个技能已热加载。

## 1. 结论速查

| 项 | 值 |
|---|---|
| CLI 版本 | `skillhub 2026.8.5` |
| 安装目录 | `D:\SkillHub` |
| 命令入口 | `D:\SkillHub\skillhub.cmd`（已写入用户 PATH） |
| 状态目录 | `C:\Users\XYD\.skillhub` → junction 指向 `D:\SkillHub` |
| 配置 | `D:\SkillHub\config.json`（`client_id` 已生成，`auto_self_upgrade=false`） |
| 技能 | `C:\Users\XYD\.dsh\skills\find-skills\SKILL.md`、`skillhub-preference/SKILL.md` |
| 优先源 | skillhub 优先，无匹配回退 clawhub |
| 原始包 | `D:\SkillHub\_kit\kit.tar.gz`（保留作回滚） |

## 2. 本机环境前提（决定了不能照抄 install.sh）

- `python3`/`python` 在 PATH 中先命中的是 `C:\Users\XYD\AppData\Local\Microsoft\WindowsApps\python*` —— 应用商店存根，不是真解释器。真解释器是 `C:\Python315\python.exe`（Python 3.15.1）。
- `bash.exe` 只有 `C:\Windows\system32\bash.exe` 与 WindowsApps 存根；无 Git Bash（`/bin/bash` 检测为 False），WSL 未装。
- node `v24.22.1`、npm `11.19.1`（npm 前缀 `C:\Users\XYD\AppData\Roaming\npm`）、git `2.56.0.windows.3`、curl `8.13.0`、bsdtar 均可用。

## 3. 三个关键决定及依据

1. **不运行官方 `install.sh`，按它的逻辑手动安装。**
   该脚本用 `command -v python3` 选解释器，会命中 WindowsApps 存根；且只生成 bash 包装器 `~/.local/bin/skillhub`，在 pwsh 里调不到。改为：curl 下载 `latest.tar.gz` kit → 解出 CLI 文件到 D 盘 → 自写 `skillhub.cmd` 包装。
2. **创建目录联接 `C:\Users\XYD\.skillhub` → `D:\SkillHub`。**
   `skills_store_cli.py:52` 硬编码 `DEFAULT_CLI_HOME = "~/.skillhub"`；凭据文件（`:1426`）、会话文件（`:4923`）、自升级读配置（`:4269`）全部走该默认路径，**只有 `config.json` 支持 `SKILLHUB_CONFIG_PATH` 覆盖**。用 junction 后所有状态实际落 D 盘，脚本逻辑一行不改。
3. **两个技能直接复制进 `~/.dsh/skills`，不交给 `install.sh`。**
   它写的是 `~/.openclaw/workspace/skills/`，而 DSH 读取 `C:\Users\XYD\.dsh\skills`。复制后 `skill` 工具当场加载 `find-skills` 全文（74 行），无需重启。

## 4. 安装步骤（可复现）

1. 下载并解包 kit：`curl` 取 `latest.tar.gz` → `tar xzf` 到 `D:\SkillHub\_kit`，得到 `skills_store_cli.py`(226599 B)、`skills_upgrade.py`、`version.json`、`metadata.json`、`cli/plugin/*`、`cli/skill/{SKILL.md,SKILL.skillhub-preference.md}`。
2. 把 CLI 与 `metadata.json`/`version.json` 放到 `D:\SkillHub` 根，首次运行生成 `config.json`。
3. `mklink /J C:\Users\XYD\.skillhub D:\SkillHub`（新建前确认 `~/.skillhub` 不存在）。
4. 写 `D:\SkillHub\skillhub.cmd`：
   ```bat
   @echo off
   setlocal
   set "SKILLHUB_HOME=%~dp0"
   "C:\Python315\python.exe" "%SKILLHUB_HOME%skills_store_cli.py" %*
   ```
5. 把 `D:\SkillHub` 追加进用户 PATH（旧的 PATH 中原本没有它）。
6. 复制 `cli/skill/SKILL.md` → `~/.dsh/skills/find-skills/`，`SKILL.skillhub-preference.md` → `~/.dsh/skills/skillhub-preference/SKILL.md`（frontmatter 需补齐 `name:`，且 `---` 围栏必须成对 —— 已校验两文件各 2 个围栏）。

## 5. 验收（真实输出）

- `skillhub` → `skillhub.cmd` 解析到 `D:\SkillHub\skillhub.cmd`；`skillhub --version` → `skillhub 2026.8.5`，exit=0。
- `skillhub search ppt` 返回 103 行候选（含 `install: skillhub install ppt --namespace ...` 提示），exit=0 —— 注册表 API 连通。
- `skillhub install --help` 正常，含 `--dir` / `--namespace` / `--secret` / `--json`。
- `skill` 工具按名加载 `find-skills` 成功并返回全文。

## 6. 使用注意 / 坑

- **安装技能必须带 `--dir C:\Users\XYD\.dsh\skills`**：默认值是 `./skills`（相对 cwd），不带 DSH 认不到。
  例：`skillhub install <slug> --namespace <ns> --dir C:\Users\XYD\.dsh\skills`；搜索：`skillhub search <kw>`。
- 已设 `auto_self_upgrade=false`：装在非默认目录，自升级只改 `__file__` 指向的文件，与 junction 叠加易出问题；升级方式改为重新下载 kit 覆盖。
- 搜索结果中同名 slug（如多个 `ppt`）靠 `--namespace` 区分。
- 一次 search 调用可能返回 exit=-1 但已有输出（截断/管道）；需要完整结果时重跑并检查行数。

相关文档：Windows 上手动安装第三方 skill 到 DSH 的通用坑见 `ddccc86a-5da4-4e61-b096-174780fdc009`；schannel TLS 故障导致下载失败时的绕行见 `26715c66-afd5-4f5c-905e-e1fb6e3601af`。
