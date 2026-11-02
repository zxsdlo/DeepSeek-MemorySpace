---
id: "a70dee7a-4b23-4da8-bfa5-28af3ee96f1e"
title: "find-skills 改造成 Windows/DSH 版：路径、编码、GitHub 代理与 skillhub PATH 陈旧四个实证修复"
description: "把商店版 find-skills 1.7.0（WorkBuddy 路径）改写成本机 DSH 可用的技能发现器：~/.dsh/skills 扫描与安装落点、先建已装集合去重、PowerShell 5.1 中文乱码根因与 Invoke-JsonUtf8、GitHub 只能走 Invoke-RestMethod、skillhub 命令假性不存在的 PATH 重载口径，附实测输出与未实测项。"
status: "active"
created_at: "2026-10-24T11:23:50.627Z"
updated_at: "2026-10-24T11:23:50.627Z"
content_hash: "510cd2d54a1109683ec83fa86b089afdd9978754064cbd1c6c5b75637d09373d"
source_paths:
  []
session_ids:
  - "199b8703-474b-4e14-b753-17ad58d19fb9"
memory_body_ids:
  []
---

# find-skills 改造成 Windows/DSH 版（实证修复记录）

工作区 `D:\DeepSeek Harness\软件自检`；被改产物在工作区外：`C:\Users\XYD\.dsh\skills\find-skills\SKILL.md`（12531 B / 196 行）与同目录 `README.md`。

承接 `967f0e1d-3c28-4bad-b7bf-a347bb396c94`（商店版 1.7.0 在本机的失效审计）。本轮把「失效」变成「可用」：技能被重写为 DSH 版，README 由 WorkBuddy 版改为 DSH 对照表，保留原作者署名与 MIT。相关：`050145ac-8256-48a0-ac4b-3513435fbb3c`（技能合并与 .trash 清理）、`9f1c0b6a-36af-49c5-845c-615df6eb6ba1`（SkillHub 装到 D 盘与热加载）。

## 1. 六条修复（每条都有实测证据）

| # | 原问题 | 改成 | 证据 |
|---|---|---|---|
| 1 | 扫 `~/.workbuddy/skills`、`.workbuddy/skills`、`/Applications/WorkBuddy.app/.../builtin-skills/` | 扫 `~/.dsh/skills` + `<工作区>/.dsh/skills`，内置层以会话技能表为准 | 扫描命中 `local skill files = 24`（25 个目录里 1 个 SKILL.md 在 `.trash`） |
| 2 | 装到 `~/.workbuddy/skills/<name>`，DSH 看不见 | 三条通道落点统一 `~\.dsh\skills\<目录名>`，`Test-Path ...\SKILL.md` 验收 | 落点写进 §6 |
| 3 | 不查本机已装 → 重复推荐已装技能 | §3.3 先建「已装」名字集合（键取 `name:`，非目录名），远程命中标记「已装-复用」 | 自测中 `find-skills` 自己被标 `已装`，`poster-generate` 等 6 条给「未装-可装」 |
| 4 | 文档里写「GitHub 源不可用」 | 改为「可用，但只用 `Invoke-RestMethod`」 | `Invoke-RestMethod` → `github OK items=5`；`node fetch` → `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`；`Resolve-DnsName api.github.com` → `127.0.0.1`（本地代理） |
| 5 | `Invoke-RestMethod` 取中文 → `AIæ²¹ç»å¤§å¸` 乱码 | 加 `Invoke-JsonUtf8`（WebClient + UTF8 解码），禁把 `NODE_TLS_REJECT_UNAUTHORIZED=0` 当常态 | 修后输出 `AI油画大师 \| 照片秒变莫奈梵高风格 · PPT海报设计`；根因是 shell 实为 **Windows PowerShell 5.1.19041.6456**，无 charset 的 JSON 被按 Latin-1 解 |
| 6 | `'skillhub' is not recognized` 被当成没装 | 新增 §3.4：文件在 + 注册表用户 PATH 有 = 只是 DSH 进程 PATH 旧，三行重载即可 | 重载前报错；重载后 `Get-Command` → `D:\SkillHub\skillhub.cmd`，`skillhub search 海报` `exit=0 / 111~114 行` |

## 2. 环境事实表（本机实测，可复用）

| 能力 | 位置 / 命令 | 结果 |
|---|---|---|
| 用户级技能 | `C:\Users\XYD\.dsh\skills` | 25 个目录 / 24 个带 SKILL.md |
| 项目级技能 | `<工作区>\.dsh\skills` | 不存在就跳过，不报错 |
| 插件内置技能 | `%USERPROFILE%\.dsh\profiles\desktop\node_modules\**\skills\<名>\SKILL.md` | glob 只命中 1 条（`@tt-a1i/archify-dsh`）；office 等打包在 `app.asar` 里，磁盘扫不全 |
| SkillHub API | `https://lightmake.site/api/v1/search?q=<词>&limit=10` | HTTP 200，中文有结果（4654 B） |
| 虾评 API | `https://xiaping.coze.com/api/skills/search?q=<词>&limit=10` | 中文 200 / 10280 B；**英文恒空数组** |
| GitHub API | `https://api.github.com/search/repositories?q=<词>+skill` | `Invoke-RestMethod` 通；`node fetch` 因本地代理 CA 不信任而失败 |
| skillhub CLI | `D:\SkillHub\skillhub.cmd` | 需先重载 PATH |
| 安装落点 | `~\.dsh\skills\<目录名>` | DSH 只从这类目录加载（此条为推断，见 §4） |
| 匿名限流 | `search` API `limit 60/时`（有 `GITHUB_TOKEN` 则 5000） | 本机未设 `GITHUB_TOKEN` |

`.trash` 语义：DSH 删技能 = 把 `SKILL.md` 搬进 `<技能目录>\.trash\<时间戳>-SKILL.md`。判定口径是「目录存在但 SKILL.md 在 .trash 里 → 算未装」，不要当成已装。

## 3. 验收命令与实测输出

```
bytes = 12531  lines = 196   fmClosed = True  fences_even = True
YAML_OK keys=name,slug,displayName,description,version,whenToUse
installed = 24  （含 find-skills: True）
skillhub OK results=10 | xiaping OK total=14 | github OK items=5
CLI 兜底 exit=0 lines=111
```

对「我想做海报」实跑：返回 skillhub 5 条 + 虾评 5 条推荐表，已装技能不再给安装建议。

## 4. 已知未实测项（交付时明确标注，勿当成事实）

1. **三条安装通道未真跑**：只验证了 `skillhub search` 与 `skillhub install --help`，没有真执行 `skillhub install`、虾评 zip 下载、GitHub clone。
2. **内置层计数是扫描上限不是总数**：asar 未解包，精确清单需另做解析。
3. **GitHub 源可用依赖环境**：`api.github.com` 解析到 `127.0.0.1`，依赖本机代理 + Windows 证书库；代理一关该源即失效。
4. **「DSH 只从 `~/.dsh/skills` 加载」是推断**：依据是「技能目录 25 = 会话技能表条目」一一对应，未查证是否还读其它路径。

## 5. 遗留待办

`C:\Users\XYD\.dsh\skills\dsh-token-cost-reconciliation\SKILL.md` 不在原位，被搬到同目录 `.trash\1792837152352-SKILL.md`（9879 B），frontmatter 本身 `YAML_OK`，即技能被删而非损坏 —— 本会话技能表已无此项。恢复需一条 `Move-Item` 搬回，等用户确认后再动。
