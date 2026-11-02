---
id: "87a59871-3fbe-497b-a4c3-31cfe74ca063"
title: "F 组技能合并：find-skills + skillhub-preference → skills-router（触发词迭代与实机验证）"
description: "把 find-skills 与 skillhub-preference 合并为 skills-router 的过程记录：功能映射、触发词三轮收敛（删裸「技能」、装技能→安装 skillhub 技能）、Step 0 PATH 陈旧与 Step 4 缺 --namespace 两处缺陷修复、实机验证证据与未测分支。"
status: "active"
created_at: "2026-10-24T10:57:09.787Z"
updated_at: "2026-10-24T10:57:09.787Z"
content_hash: "2583955971eb09feb754421a2710b1c3dd2dc7371d5bebf07553c795edbad651"
source_paths:
  []
session_ids:
  - "f57c6ed2-e4d5-4613-b6ee-bed04802d70e"
memory_body_ids:
  []
---

# F 组技能合并：find-skills + skillhub-preference → skills-router

工作区 `D:\DeepSeek Harness\软件自检`；产物在工作区外的技能目录 `C:\Users\XYD\.dsh\skills\skills-router\SKILL.md`（最终 174 行 / 10618 B / 13 节）。

## 1. 结论速查

| 项 | 值 |
|---|---|
| 新技能 | `skills-router`（`~/.dsh/skills/skills-router/SKILL.md`） |
| 被合并 | `find-skills`（8729 B / 155 行）、`skillhub-preference`（724 B / 16 行） |
| 旧目录 | 直接 `Remove-Item -Recurse -Force` 删除，不进回收站（用户明确「直接杀，和上次合并一样」） |
| 技能目录数 | 合并后 21 个，两个旧名 `exists_now=False` |
| frontmatter | `YAML_OK name="skills-router" descLen=217`（description 必须整段加双引号，含 `：` 否则不加载） |
| 相关文档 | `050145ac-8256-48a0-ac4b-3513435fbb3c`（B 组合并为 skill-install 的同类流程）、`9f1c0b6a-36af-49c5-845c-615df6eb6ba1`（SkillHub 安装与本机 PATH 布局） |

## 2. 合并映射（原功能不丢）

| 原 `find-skills` | 新位置 |
|---|---|
| Priority Rules | 「优先级规则（Mandatory）」1-3 |
| Chinese Optimization Policy | 与 skillhub-preference 的 5 条策略去重后合并为「源偏好策略」1-5 |
| Step 0 引导安装 CLI | 「Step 0 确保 skillhub CLI 存在」全套命令保留，深排障只留一句指向 `skillhub-store-windows-install` |
| Step 1-4、没找到技能、8 条坑、验收 5 条 | 同名章节逐条保留 |

`skillhub-preference` 的 5 条策略（skillhub 优先 / clawhub 兜底 / 装前汇总来源版本风险 / 不排他 / 真跑命令）与 find-skills 的中文优化策略是同一件事，是唯一真正去重的地方。

## 3. 触发词三轮收敛（用户决策，勿回退）

1. 初版含裸「技能」→ 用户：**「技能这个词太宽泛了，不要」**。从 description 与触发词表删除，并新增「明确不算触发词」段：单说「技能」不触发，必须带动作/场景（找 / 装 / 搜 / 有没有 / 商店 / 装好了吗）。
2. 「装技能」与 `skill-install` 的触发词撞车 → 用户：**改成「安装 skillhub 技能」**。description 与正文中文触发表同步替换；正文里的非触发词表述（`装技能商店`、`新装技能`）保持不动。
3. 最终 description 关键词：找技能 / 安装 skillhub 技能 / 有没有现成的技能 / 技能商店 / skillhub 命令不存在 / find-skills / install skill / search skill。英文表另含 find-skill、skill discovery、capability extension、skill store。

边界分工写进正文：GitHub/zip 第三方 DSH 技能包 → `skill-install`；商店 CLI 深度排障 → `skillhub-store-windows-install`；搜网页查资料 → 不相关。

## 4. 验证时发现并修掉的两个真实缺陷

- **PATH 陈旧导致假报「CLI 缺失」**：`D:\SkillHub` 已在用户 PATH（`skillhub.cmd` 存在，`skillhub --version` → `2026.8.5`，exit 0），但 DSH 进程启动早于该 PATH 项写入，会话内 `Get-Command skillhub` 为空。原 Step 0 会误判为未安装并重装。修复：探测前先按注册表重载 PATH 再判缺；判定口径 = 文件在只是看不见 → PATH 陈旧，重载重测，不要重装。
- **Step 4 安装命令漏 `--namespace`**：实测搜索输出为 `skillhub install excel --namespace kunlungrowth`，`skillhub install <slug>` 装不上；已按实测格式改正。

## 5. 实机验证证据

- 加载层：`skill` 工具返回完整 skill-instructions；会话技能表出现 `skills-router`，两个旧名消失。
- 搜索链路：`cmd /c "skillhub search excel"` → exit 0、138 行、真实候选（`@kunlungrowth/excel`、`@clawhub_oomdal/excel-xlsx` 等）。
- 安装命令：`skillhub install --help` → usage 含 `[--namespace NAMESPACE]` 与位置参数 `slug`。
- 兜底策略：`clawhub on PATH = False`，本机无该 CLI，兜底分支属「不可用」而非损坏；实际搜索走 skillhub，优先策略生效。

## 6. 未完成 / 待决

- **未实测分支**：真装一个商店技能再删除（会往 `~/.dsh/skills` 写第三方代码，需用户点头）；clawhub 兜底；Step 0 从零安装 skillhub。
- **未实测触发**：只做了 js-yaml 静态解析，没有真实对话命中，触发行为属推断。
- **遗留不一致**：`skillhub-store-windows-install` 的 description 仍写着「最后把 find-skills / skillhub-preference 装进 ~/.dsh/skills」，两个名字已不存在；已向用户提出改指向 `skills-router`，未答复。
- 试验产物（qrcode/sharp 验证）留在 `C:\Users\XYD\.dsh\qr-test.{svg,png,jpg}` 与工作区副本，用户说「不用」改脚本，未清理。
