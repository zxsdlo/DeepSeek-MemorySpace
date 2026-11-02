---
id: "24bb08fe-97a5-4bdd-92dd-9965c1c593d3"
title: "Windows + Python 3.15 下 skillhub install 报 WinError 5 的成因与 shim 绕法（附 find-skills 装载与 skills-router 分工收窄）"
description: "skillhub install 在本机因 Python 3.15.1 tempfile 的 mkdir(mode=0o700) 生成真实 ACL、创建者反被锁出而失败；给出 runpy+os.mkdir 强制 0o777 的 shim、工作区 staging 后再提权复制到 ~/.dsh/skills 的两段式装载，以及商店版 find-skills 1.7.0 与 skills-router 的触发词分工收窄、YAML 双引号反斜杠导致技能静默消失的证据。"
status: "active"
created_at: "2026-10-24T11:10:40.516Z"
updated_at: "2026-10-24T11:10:40.516Z"
content_hash: "e1223e697809fdaedd1fbdc2a14bc59780d2f2caecaa25567aa9fc0b9486e8e8"
source_paths:
  - "skillhub-shim.py"
  - "backup-skills-router-SKILL.md"
session_ids:
  - "9c2de4d1-dc2b-4dad-8d80-155d3804a89c"
memory_body_ids:
  []
---

# Windows + Python 3.15：skillhub install 的 WinError 5 与两段式装载

场景：按 https://skillhub.cn/install/skillhub.md 安装 `@indiv-guipi/find-skills`（`skillhub 2026.8.5`，Node v24.22.1，Python 3.15.1）。CLI 已在 `D:\SkillHub\skillhub.cmd`，但 `skillhub install --dir <目标>` 直接失败。相关背景见 [windows-skillhub-d-install-sh-dsh](documents/active/windows-skillhub-d-install-sh-dsh-9f1c0b6a.md)。

## 1. 根因（可复现的最小证据）

报错形态：

```
PermissionError [WinError 5] 拒绝访问。: '...\skills-store-cli-*\stage'
```

不是目标目录不可写，而是 CLI 自己 `mkdtemp()` 出来的临时目录建子目录失败。逐项对照探针：

| 探针 | 结果 |
|---|---|
| 手动 `mkdir` / 嵌套 `mkdir`（默认 mode） | 通过 |
| `os.mkdir(mode=0o700)` + 嵌一层 | **FAIL WinError 5** |
| `mkdtemp()` + 默认 mode 子目录 | 通过 |
| `mkdtemp()` + `makedirs`（默认） | 通过 |
| `mkdtemp()` + `mkdir(mode=0o700)` | **FAIL WinError 5** |

即：**凡是显式 `0o700` 就失败**。Python 3.15 在 Windows 上把 `os.mkdir(mode)` 的权限位落成真实 ACL（而非历史行为里的 no-op），创建出来的目录连创建者自己被拒——`icacls ...\m0700` 直接返回 `Access is denied`，而 `probe-manual`（默认 mode）的 `icacls` 正常输出 Everyone(DENY) + 当前用户 Allow 的继承链。

旁证：会话处于 `Mandatory Label\Low Mandatory Level` + `Everyone:(I)(CI)(DENY)(S,DC)` 的沙箱化目录上，问题只在 `0o700` 分支出现，说明触发点是 mode 映射而非沙箱策略。

## 2. 修法：shim 把 mkdir 的 mode 钉死为 0o777

写入工作区 `skillhub-shim.py`（约 313 B），用 `python.exe <shim> <skillhub 子命令...>` 替代直接调 `skillhub.cmd`：

```python
import os, runpy, sys
sys.path.insert(0, r"D:\SkillHub")
_orig = os.mkdir
os.mkdir = lambda path, mode=0o777, **kw: _orig(path, 0o777, **kw)
runpy.run_path(r"D:\SkillHub\skills_store_cli.py", run_name="__main__")
```

两个必要点：`sys.path.insert` 让相对导入的 `skills_upgrade` 等模块可解析（否则 `ModuleNotFoundError: No module named 'skills_upgrade'`）；`run_path(..., "__main__")` 才能走 CLI 的 argv 入口。

## 3. 两段式装载：先 staging，再一次性提权复制

`~/.dsh/skills` 的写入探针返回 `DENIED`（workspace-write 策略下工作区外不可写），因此：

1. `shim install find-skills --namespace indiv-guipi --dir <工作区 staging>` —— 退出码 0，落盘 `@indiv-guipi/find-skills/{SKILL.md 6208 B, README.md 3074 B, _meta.json 104 B}` 与 `.skills_store_lock.json`。
   注意命令名与 `--namespace` 必须用商店搜索结果里原样给的那一行（社区技能 slug 与 namespace 分离，`info: resolved community skill (@indiv-guipi/find-skills), internal slug=find-skills`）。
2. 校验 `SKILL.md`：6208 B / 160 行 / 首字符是 fence / frontmatter 闭合 / `name` 与目录名一致。
3. 全权限会话下复制到 `C:\Users\XYD\.dsh\skills\find-skills\`，逐文件比字节：`src=dst` 三份全等。
4. 收尾删掉 staging 与临时目录，仅留 `backup-skills-router-SKILL.md` 作回滚点。

结论：**能否直接写 `~/.dsh/skills` 取决于会话当时的文件策略**（本次中途变为 danger-full-access），纯 workspace-write 下只能 stage 再提权，不能当作"以后随便装"。

## 4. 商店包的平台偏差（未改，改完会被 upgrade 覆盖）

find-skills 1.7.0 的「官方内置层」写死 macOS/WorkBuddy 路径：

```
ls /Applications/WorkBuddy.app/Contents/Resources/app.asar.unpacked/resources/builtin-skills/
```

本机 `/Applications` 命中 1 次、`.claude/skills` 0 次、`.dsh` 0 次 —— 六层搜索里第一层在 Windows 上是空跑。要么本机改成扫 `~/.dsh/skills`，要么接受该层无效；改商店包不持久。

## 5. 与本地 skills-router 的触发词撞车及收窄

现象：`skills-router` 原触发词含「找技能 / 安装技能」，新版 find-skills 主打同一批词，同类请求会双触发。

处置（改的是本地 `skills-router/SKILL.md`，17561 B → 19300 B / 280 行）：

- `description` 收窄为"本地技能生命周期 + 商店 CLI 本体"，写明"搜索 / 推荐 / 安装商店技能一律交给 find-skills，本技能不抢这些"。
- 正文新增「分工边界（与商店版 find-skills 1.7.0 共存时的优先级）」分流表；「坑」节补入 Python 3.15 这条。
- 自查：`fmClosed / name_match / desc_quoted / has_boundary / starts_with_fence` 全 True。

## 6. YAML frontmatter 的静默失败坑（本次踩中并修复）

第一版 `description` 里写了 `D:\SkillHub`。YAML **双引号标量内 `\S` 是非法转义**，技能被静默移除 —— 技能列表里 skills-router 一度消失，catalog 里查不到。改为单行纯文本 + 无反斜杠后恢复（`fm_backslashes=0`、`ascii_dquote_count_in_fm=2`、`bytes=18590`）。

因此 frontmatter 自查应加两条：`backslashes_in_fm == 0`（或改用单引号/块标量），以及描述里若出现 `: `（冒号+空格）必须整体加引号（另见 [windows-agent-skill-dsh-caveman-edge](documents/active/windows-agent-skill-dsh-caveman-edge-ddccc86a.md)）。

## 7. 验收口径

不只报"装着待确认"：CLI 版本（`skillhub 2026.8.5`）、`skillhub search find-skills` 退出码 0 且 101 行、安装目录绝对路径、三份文件字节数、`SKILL.md` 字节/行数、调用名 `find-skills`、以及 **DSH 技能列表需重载/重启后才可见** 的明确结论。

后续若重做同类安装，先按 §1 的四行探针判断是不是同一个 `0o700` 坑，再决定要不要起 shim。
