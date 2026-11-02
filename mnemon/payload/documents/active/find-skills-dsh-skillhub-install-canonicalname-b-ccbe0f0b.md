---
id: "ccbe0f0b-9f91-4430-9475-df4026148319"
title: "find-skills 验证实测：DSH 只加载一层技能目录、skillhub install 落点、canonicalName 去重四个 bug 修复"
description: "对已改造的 find-skills 技能做端到端可用性验证（2026-10-24）：frontmatter 加载、本地 24 技能扫描、三个远程源实搜结果矩阵，以及验证中暴露并已修好的 4 个真 bug（裸 install 装到 CWD、--dir 落成两层导致 DSH 不加载、按 slug 去重压掉不同作者、虾评英文「恒空」结论有误），附证据强度分级与未测通道。"
status: "active"
created_at: "2026-10-24T11:33:50.380Z"
updated_at: "2026-10-24T11:33:50.380Z"
content_hash: "f15376c6c7ae41f14692779b4b3391b66f2d45808323ed2707eae85b404859b3"
source_paths:
  []
session_ids:
  - "d0f6dac2-4b4b-4510-b26c-db7f4008c4b1"
memory_body_ids:
  []
---

# find-skills 可用性验证（2026-10-24 实测）

工作区 `D:\DeepSeek Harness\软件自检`；被验证产物在**工作区外**：`C:\Users\XYD\.dsh\skills\find-skills\SKILL.md`（验证前 196 行 → 验证后 20477 B / 284 行）。相关脚本：`D:\SkillHub\skillhub-dsh.cmd`、`D:\SkillHub\dsh-skill-install.ps1`、`D:\SkillHub\skills_store_cli.py`。

相关文档：
- `a70dee7a-4b23-4da8-bfa5-28af3ee96f1e`：把商店版 find-skills 1.7.0（macOS/WorkBuddy 路径）改写成 Windows/DSH 版的过程（当时 12531 B / 196 行），本次验证的是那之后的状态。
- `9f1c0b6a-36af-49c5-845c-615df6eb6ba1`：SkillHub CLI 在 Windows 的安装与 `D:\SkillHub` 落点、`skillhub.cmd` 包装与 PATH。
- `050145ac-8256-48a0-ac4b-3513435fbb3c`：`~/.dsh/skills` 清理经验、`.trash\<时间戳>-SKILL.md` 算未装的判定口径。

## 1. 验证结果矩阵

| # | 验证项 | 结果 | 实测证据 |
|---|---|---|---|
| 1 | frontmatter 可加载 | 通过 | `YAML_OK keys=name,slug,displayName,description,version,whenToUse`；`20477 B / 284 行`；`name_match=True`、`fences_even=True` |
| 2 | 本地层扫描 | 通过 | 扫出 24 个已装技能；「海报」场景命中 `find-skills`、`dsh-host-plugin-integration` |
| 3 | SkillHub 远程 | 通过 | 搜「海报」得 4 条去重结果；`@indiv-guipi/find-skills` 下载量 1,415,676，**正确判为已装、不重复推荐** |
| 4 | 虾评远程 | 通过（限中文） | 中文「海报」`total=14`；英文 `poster`=0、`stock`=3 |
| 5 | GitHub 仓库搜索 | 通过 | `items=3`，限额剩余 29/30（带令牌；匿名只有 10 次/分钟） |
| 6 | GitHub 代码搜索 | 可用但限英文 | 中文「二维码」`total_count=2592` 但前 3 条（`emergency-card`/`douyin-login`/`lark-calendar`）全无关；英文 `qrcode` 才命中 |
| 7 | `skillhub install` 真装 | CLI 能装、默认落点 DSH 不认 | 见 §2 ①② |

清理后状态：测试装的 `@user_6401b215` 目录、`.skills_store_lock.json`、工作区 `_verify_install` 暂存、临时脚本全部删除；一层技能数仍为 **24**，未污染。

## 2. 验证中暴露、已修进 SKILL.md 的 4 个 bug

**① 裸 `skillhub install <slug> --namespace <ns>` 会装到当前工作目录。** 依据 `skills_store_cli.py` 的 `DEFAULT_INSTALL_ROOT = "./skills"`（相对 CWD，不是 `~/.dsh/skills`）。修法：§6 通道 1 换成「先 stage 到临时目录 → 找到 SKILL.md → 平铺复制到 `~\.dsh\skills\<name>`」，即 `dsh-skill-install.ps1` 的做法（PowerShell 执行策略挡 `.ps1`，所以另有 `skillhub-dsh.cmd` 用 `-ExecutionPolicy Bypass` 包装）。

**② 加 `--dir ~\.dsh\skills` 会落成 `@<namespace>\<slug>\SKILL.md` 两层，DSH 不加载。** 实测装完路径 `C:\Users\XYD\.dsh\skills\@user_6401b215\poster-generate\SKILL.md`，同时 `skill("poster-generate")` 返回 `Error: skill "poster-generate" is unknown or no longer available`，同一时刻一层路径 `C:\Users\XYD\.dsh\skills\poster-generate\SKILL.md` = False。三点互锁，是真证据。已写进 §6 通道 1、坑 12/13、验收第 6 条（必须一层且 `skill()` 能加载）。

**③ 只按裸 `slug` 去重会把不同作者的技能压成一条。** 实测搜「海报」3 条结果的 slug **全是 `poster`**（`@user_865e3592/poster`、`@infimind/poster`、`@user_6401b215/poster-generate`）。改为按 `namespace.canonicalName` 去重 + 按 `downloads` 排序，§4 脚本与 §3.3 判定规则同步改。

**④ 原文「虾评英文恒返回空数组」是错的。** 实测 `poster`=0 但 `stock`=3，已改为「英文命中极少且不稳，以中文为主」，避免以后看到英文 0 条就误判「虾评没东西」。

另：把「代码搜索必须用英文关键词」写进 §4，并新增验收第 6 条。

## 3. 证据强度分级（交付时明确区分）

- **确定**：「两层目录不加载」——`skill()` 报 unknown + 一层路径 False + 两层路径 True，三点同一时刻互锁。
- **半确定**：「DSH 只扫一层」的口径依据是 24 个技能全在一层 + 上述 unknown 实证；`app.asar` 打包后 grep 不到加载器源码，未读源码确认。
- **方向可信、阈值不确定**：「中文代码搜索质量差」只有一次采样（`二维码` 一次、3 条全无关）；`stock`=3 也说明英文不等于必有结果。

## 4. 尚未验证（不得当作已通过）

- 虾评 zip（`/api/skills/<id>/download`）→ 安装通道：只验证检索，没真下 zip 装。
- GitHub clone → 安装通道：同上。
- 插件内置层 glob 只命中 `@tt-a1i/archify-dsh` 一个，其余打包在 `app.asar` 内，扫不到，该层实际覆盖能力未知。

## 5. 可复用的环境事实（本次再次确认）

- `pwsh` 工具实际跑 Windows PowerShell 5.1；无 charset 的 JSON 会被按 Latin-1 解，中文乱码必须用 `WebClient` + `Encoding=UTF8`（或等价写法），改 `[Console]::OutputEncoding` 没用。
- GitHub API 只走 `Invoke-RestMethod`/`Invoke-WebRequest`（走 Windows 证书库、信任本机代理 CA）；`node fetch` 报 `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`。带令牌时 `search` 30 次/分钟、`code_search` 10 次/分钟。
- 令牌只放在用户级环境变量里、代码按 `$env:` → `User` → `Machine` 三级兜底读取；SKILL.md 全文不含任何令牌字面量，这条红线要保持。
- `skillhub` 报「不是内部或外部命令」通常是进程 PATH 旧（文件与注册表 PATH 都在），重载 PATH 即可，别重装。
