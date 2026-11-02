---
id: "967f0e1d-3c28-4bad-b7bf-a347bb396c94"
title: "skill-merge 并入 skills-router 与 find-skills 1.7.0 在 Windows/DSH 的可用性审计"
description: "第二轮本地技能收口记录：skill-merge 功能迁移进 skills-router（Step 5、whenToUse、删旧目录）并实机验收；同时审计商店版 find-skills 1.7.0 在 Windows/DSH 下三层失效、装到 ~/.workbuddy 不可见的影响。"
status: "active"
created_at: "2026-10-24T11:18:49.612Z"
updated_at: "2026-10-24T11:18:49.612Z"
content_hash: "bef83f884501bf4eb7c2de2d000e987007af8519d61e2c72d2af6d1968206c0b"
source_paths:
  []
session_ids:
  - "b0352271-c07b-4814-81c9-167b62c62f5b"
memory_body_ids:
  []
---

# skill-merge 并入 skills-router 与 find-skills 1.7.0 可用性审计

工作区 `D:\DeepSeek Harness\软件自检`；被改产物在工作区外的技能目录 `C:\Users\XYD\.dsh\skills\skills-router\SKILL.md`。

## 1. 合并结果（2026-10-24）

| 项 | 值 |
|---|---|
| 保留技能 | `skills-router` |
| 最终体积 | 23278 B / 335 行（合并前 19300 B / 280 行） |
| 删除目录 | `C:\Users\XYD\.dsh\skills\skill-merge`（6853 B / 108 行），`exists_now=False` |
| 技能目录数 | 25 |
| frontmatter | `name`、`description`、`whenToUse`；YAML 解析 OK；围栏闭合；`name_match=True`；`desc_quoted=True` |
| 动态验证 | `skill("skills-router")` 真加载返回全文；`skillhub --version` exit 0；`skillhub search excel` exit 0、137 行、首条 `@kunlungrowth/excel 1.0.2` |

## 2. 功能迁移映射（skill-merge → skills-router Step 5）

- **独有并搬入**：功能映射三态表（重叠/独有/可删，Step 5.2）；动笔前先摆方案（5.3）；用实跑结果回补正文（5.7）；`whenToUse` 字段；「跳过映射表直接动笔」「只声明未实跑」两条坑。
- **重叠去重**：列源目录并读全文、frontmatter 三条硬规则、脚本化校验全 True、校验通过才删旧、PATH 重载后探活、收尾交付四项。
- **skills-router 原有内容逐段保留**：与商店版 find-skills 的分工边界表、源偏好 5 条、Step 0 装 CLI 全套、Step 1–4 检索与安装、Python 3.15 `stage` 权限坑、验收 1–8 条。
- 原则固定为「先建新 → 校验 → 删旧」，不允许先删后建。

## 3. 触发词冲突与归属

- `技能装好了吗`：曾同时出现在 `skill-install` 与 `skills-router`，逐字相同、无条件重叠；处理为 `skills-router` 删除、只留 `skill-install` 的完整三层验收。
- `合并技能`：曾同时出现在 `skill-merge` 与 `skills-router`；`skill-merge` 整体并入后，本地合并/自建只由 `skills-router` 负责。
- 现分工：`find-skills` 负责发现/推荐/商店安装；`skills-router` 负责本地落地、合并、自建、重命名、删除与交付前验收，以及 skillhub CLI 排障；`skill-install` 负责 GitHub/zip 第三方技能包的判定→下载→修 frontmatter→落盘→三层验收。

## 4. find-skills 1.7.0（商店版）审计

- 元数据 `_meta.json`：`slug=find-skills`、`ownerId=540792`、`version=1.7.0`、`publishedAt=1792741877254`；`SKILL.md` 6208 B / 160 行。
- 声称「六层联合搜索」，正文实为 3 层（官方内置、本地已装、远程市场）+ 4 个远程源（SkillHub API、虾评、GitHub code/repo、缓存）。
- 依赖路径在本机实测全为 `False`：`~/.workbuddy/skills/`、`.workbuddy/skills/`、`~/.workbuddy/skills-marketplace/skills`；内置层写的是 macOS `/Applications/WorkBuddy.app/.../builtin-skills/`；正文用 bash `ls`/`cp -r`/`if [ -n ... ]`，与本机 pwsh 不符。
- 安装目标固定 `~/.workbuddy/skills/<name>`，不是 DSH 的 `~/.dsh/skills`，因此按其流程装完 DSH 技能表不会变化。
- 影响：看不到本机 25 个已装技能 → 重复推荐已装技能；断网/证书错误时只剩远程层，会把网络故障表现为「没找到技能」；GitHub `filename:SKILL.md` 代码搜索会混入非技能文件（正文自认）；未配 `GITHUB_TOKEN` 时匿名 60 次/小时，可能静默限流。
- 未实测：`lightmake.site` 与 `xiaping.coze.com` 接口可达性；`GITHUB_TOKEN` 是否存在；DSH 是否只从 `~/.dsh/skills` 加载（属半确定推断）。

## 5. 验证方式与边界

- 静态验收：frontmatter 围栏闭合、`name` 与目录名一致、`description` 带引号、YAML 可解析、代码围栏数为偶数。
- 动态验收：`skill(<name>)` 返回全文、`skillhub` 命令 exit 0 且输出行数完整、旧目录 `exists_now=False`。
- 未验证：说一句话能否命中特定技能（无路由日志可观测），触发层结论只能是推断。

## 6. 相关文档

- `87a59871-3fbe-497b-a4c3-31cfe74ca063`：F 组技能合并（find-skills + skillhub-preference → skills-router）与触发词收敛。
- `24bb08fe-97a5-4bdd-92dd-9965c1c593d3`：Python 3.15 下 `skillhub install` 的 WinError 5 与 shim 绕法，含 find-skills 1.7.0 分工收窄。
- `050145ac-8256-48a0-ac4b-3513435fbb3c`：B 组合并为 `skill-install`、技能目录清理与改名校验。
