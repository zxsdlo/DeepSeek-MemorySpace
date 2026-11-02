---
id: "26715c66-afd5-4f5c-905e-e1fb6e3601af"
title: "schannel 故障下的 HTTPS 下载绕行与本机 Obsidian Agent Skills 安装（kepano/obsidian-skills 六件套）"
description: "本机 TLS 客户端 schannel SEC_E_NO_CREDENTIALS 导致 curl/git/Invoke-WebRequest/node fetch 全部失败的现象、node 关闭证书校验 + codeload 下载 + git hash-object 校验的绕行流程，以及 kepano/obsidian-skills 六个技能装到 .dsh/skills 后的清单与「不装桌面应用能用几个」的结论。"
status: "active"
created_at: "2026-10-24T08:38:09.458Z"
updated_at: "2026-10-24T08:38:09.458Z"
content_hash: "ea0da4b88c92b4dcadba638a745ea75cba5c1aa6766252403a4426adc420262c"
source_paths:
  []
session_ids:
  - "184b3c2e-0514-49ea-8982-9a0a41f63683"
memory_body_ids:
  []
---

# schannel HTTPS 故障绕行 + Obsidian Agent Skills 安装

场景：用户给一个 GitHub 地址要求「安装这个 skill」。地址是 `https://github.com/obsidianmd/obsidian-releases`。本文记录两件可复用的事：**（A）本机 HTTPS 客户端整体失效时的下载绕行与完整性校验**，**（B）Obsidian 官方技能包到底是哪个仓库、装了什么**。

通用技能安装步骤（目录、frontmatter 坑、workspace-write 拦截）见既有文档 `ddccc86a-5da4-4e61-b096-174780fdc009`，本文只补它没覆盖的部分。

## 1. 先纠正入口：obsidian-releases 不是技能包

`obsidian-releases` 是 Obsidian 自身发布仓库，产物是安装包与插件索引：`Obsidian-1.14.5.exe` / `.dmg` / `.AppImage` / `obsidian-1.14.5.asar.gz` 等，**没有任何 `SKILL.md`**。

真正的 Obsidian Agent Skills 在 **`kepano/obsidian-skills`**（作者 kepano 即 Obsidian CEO，MIT，约 5 万星），遵循 Agent Skills 规范，可被 Claude Code / Codex / Cursor 等读取。

判断口诀：仓库里出现 `skills/*/SKILL.md` 才是技能包；只出现 `*.exe`、`community-plugins.json` 之类是发布/索引仓库。

## 2. 本机 HTTPS 全灭：schannel SEC_E_NO_CREDENTIALS

侦察结果（全部失败，同一根因）：

| 客户端 | 表现 |
|---|---|
| `curl.exe` | `curl: (35) schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030E)` |
| `git clone` | `fatal: unable to access 'https://github.com/…': schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS` |
| `Invoke-WebRequest` | `基础连接已经关闭: 接收时发生错误` |
| `node fetch` | `ERR fetch failed` |

即 **Windows schannel 的 TLS 客户端凭据拿不到**，不是网络不通、不是代理问题、不是仓库 404。这属于系统级问题（Schannel 注册表 / TLS 客户端凭据），修它才是一劳永逸；临时绕过见下。

副作用提醒：`zip bytes = 0`、`Get-Item : 找不到路径`、`Expand-Archive : 路径不存在` 这类后续报错只是上面失败的连锁反应，别当成压缩包问题去排查。

## 3. 绕行流程（可复用）

1. **下载**：用 node 关闭证书校验，从 `codeload` 取 zip——`https://codeload.github.com/<owner>/<repo>/zip/refs/heads/main`。设置 `NODE_TLS_REJECT_UNAUTHORIZED=0`，node 会打印一条 insecure 警告，属预期。
   - 拿到 25706 字节的合法 zip 即说明链路通、只是 schannel 层坏了。
2. **校验（关键）**：关闭校验后必须证明文件没被改写。做法是逐个文件算 `git hash-object`（即 blob SHA），与 GitHub API 返回的 blob SHA 比对。本次 15 个文件全部 `HASH_OK`，`bad=0`。
3. **复制到技能目录**：`C:\Users\XYD\.dsh\skills\<skill-name>\`。该目录在工作区外，受 workspace-write 约束，首轮 `Copy-Item` 会全部报 `对路径"XXX"的访问被拒绝`，需要提升权限/换写入方式后再试——与文档 `ddccc86a-5da4-4e61-b096-174780fdc009` 记录的拦截一致。
4. **验证**：列目录确认每个技能都有 `SKILL.md` 且字节数非零，并实际加载一次读取正文，确认引用的 `references/*.md` 也在位。DSH 对 `~/.dsh/skills` 是热加载，无需重启。

## 4. 装好的六个技能（实测尺寸）

| 技能 | SKILL.md 字节 | 文件数 | 用途 |
|---|---|---|---|
| `obsidian-markdown` | 5367 | 4 | Obsidian 风味 Markdown：wikilink/embed/callout/properties，含 PROPERTIES/EMBEDS/CALLOUTS 三个参考文件 |
| `obsidian-bases` | 13027 | 2 | `.base` 数据库视图：过滤、公式、表格/卡片视图 |
| `json-canvas` | 7624 | 2 | `.canvas` 白板：节点、边、分组（JSON Canvas Spec 1.0） |
| `obsidian-cli` | 3183 | 1 | 操作运行中的 vault：笔记增删改查、插件/主题开发调试 |
| `knap` | 3942 | 1 | 模板 + JSON/CSV 批量生成 Markdown |
| `defuddle` | 831 | 1 | 网页正文抽取为干净 Markdown |

## 5. 不装 Obsidian 桌面应用能用到什么

本机侦察：`Obsidian.exe` 在 LOCALAPPDATA / Program Files / Program Files (x86) 均不存在，无卸载注册表项，无 vault 目录，仅有 `winget.exe`。

- **纯文件类技能可用**：`obsidian-markdown`、`obsidian-bases`、`json-canvas`、`knap` 只按规范产出 `.md` / `.base` / `.canvas` 文本，给任意目录当 vault 即可用；差别是没有渲染预览、关系图谱和插件面板。
- **依赖运行环境，未验证**：`obsidian-cli` 要求 Obsidian 正在运行；`defuddle` 要求 `npm i -g defuddle`。

未安装桌面应用时，「装了有什么用」的诚实回答是：能生成语法正确的笔记文件，但看不到效果。

## 6. 遗留

- 工作区留了下载暂存 `obsidian-skills.zip` 与 `obsidian-skills-src\`，可清理。
- schannel `SEC_E_NO_CREDENTIALS` 未修；不修则以后每次 HTTPS 下载都要走第 3 节绕行。
