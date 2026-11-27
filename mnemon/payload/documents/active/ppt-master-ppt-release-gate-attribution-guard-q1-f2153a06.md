---
id: "f2153a06-7215-452c-8e98-16e7761512b4"
title: "把 ppt-master 定稿门禁做成独立技能 ppt-release-gate：草案未落地的事实核验、attribution_guard 校验边界与 Q1–Q4 决策树"
description: "记录「记忆系统改进技能→新建 ppt-release-gate 下游技能」这一设计的第一轮取证：ppt-master 6.10.0 SKILL.md 零命中证明草案未落地、attribution_guard.py 对 SKILL.md 只校验三项不校验正文哈希、上游 update_repo.py 会覆盖就地修改，以及 Q1–Q4 四个待答取舍与推荐。承接 b2f20e9f 的导出门禁实操与 210758ed 的插件契约。"
status: "active"
created_at: "2026-11-25T12:25:24.242Z"
updated_at: "2026-11-25T12:25:24.242Z"
content_hash: "e24d169f31b30fef78a549ee67e3fdc58697b8aa41122e22db8658c3a90aa8ca"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-1a103b33-e872-4411-8bca-9af7c5c2ff15"
memory_body_ids:
  []
---

# ppt-release-gate：把「svg_output → release PPTX」门禁独立成技能

适用场景：用户拿到一份「记忆系统改进草案」（改 ppt-master 文档链接形式、在 SKILL.md 加 9 步 Release Gate、版本 6.10.0→6.10.1），问能不能让这条改进**成为一个新技能**。本文记录该轮取证与设计取舍，**尚未创建任何技能文件**。

## 1. 三条已核验事实（决定了方案边界）

1. **草案确实没落地**。本机 `C:\Users\XYD\.dsh\skills\ppt-master\SKILL.md` 为 `version: "6.10.0"`、143 行、10,324 字节；搜 `spec_lock` / `Release Gate` / `svg_quality_checker` 三个词**零命中**。即「改进」全部停留在草案文本。
2. **就地改 ppt-master 的 SKILL.md 不会被完整性检查拦住**（原先以为会）。`scripts/attribution_guard.py` 对 SKILL.md 只校验三项，**不校验正文哈希**：
   - frontmatter 中 `copyright` / `license` / `official_repository` 三个值必须精确匹配（`"Copyright (c) 2025-2026 Hugo He"` / `"MIT"` / `"https://github.com/hugohe3/ppt-master"`）且各出现一次；
   - `sponsors:` 字段存在且出现一次；
   - 全文**恰好一次**出现 gate marker `python3 "${SKILL_DIR}/scripts/attribution_guard.py"`。

   因此加 description 触发词、改版本号、追加章节都安全。会触发退出码 78 的是：删掉 gate marker、改 `LICENSE`（sha256 硬编码 `80cefc23...`）、缺 `SPONSORS.md`/`SPONSORS_CN.md`、或改动 gate 脚本里的入口调用（`_execution_gate_is_valid` 用 AST 要求 `import require_skill_integrity` + 函数体首个非 docstring 语句就是该调用；受检文件含 `console_encoding.py`、`project_manager.py`、`svg_quality_checker.py`、`svg_to_pptx.py`、`register_template.py`、`template_preview_pptx.py` 等）。
3. **但会被上游覆盖**。ppt-master 是第三方技能（`official_repository: hugohe3/ppt-master`），自带 `scripts/update_repo.py`；就地改成 6.10.1 后，下次更新会抹掉。

## 2. 为什么倾向「独立下游技能」而不是给 ppt-master 打补丁

草案里混了两类东西：**修 ppt-master 自身渲染缺陷**（4 个脚本路径从 Markdown 链接改成 `${SKILL_DIR}` 行内代码）与**可复用能力**（9 步定稿门禁）。混在一起时，上游一更新新技能就得跟着改。拆开：ppt-master 负责出稿，新技能只负责「从 `svg_output/` 到 release PPTX」的三段门禁与交付核验，通过产物交接。

门禁本体（三段串联、`blocking: 0` 才是通过判据、`FONT_SIZE_ANCHOR_TOLERANCE_PX = 2.0`、未声明字号 ≤2 次只记 information、flat 结构 postflight、PowerPoint COM 导 1600×900 PNG 目检）见 `b2f20e9f-ea64-49cb-9d8f-a58aaff664ab`，本文不重复。

## 3. Q1–Q4 待答决策（各附推荐，用户尚未回答）

| 问题 | 选项 | 推荐与理由 |
|---|---|---|
| Q1 新技能与 ppt-master 的关系 | (a) 下游门禁技能 / (b) 只作为 ppt-master 补丁（升 6.10.1）/ (c) 两个都做 | **(a)**。补丁部分属于上游自身缺陷，混入会随上游版本漂移 |
| Q2 收录范围 | (a) 只收 9 步 Release Gate 契约 / (b) 加 18 页实操踩坑（阈值、判据、postflight、COM 验收）/ (c) 全量搬某篇 Document | **(b)**。阈值是「照抄就能避坑」的部分；(c) 会把单个项目的专属细节带进来 |
| Q3 脚本引用方式 | (a) 文档只写命令 + `<PPT_MASTER_DIR>` 占位符，开头 `Test-Path` 定位 / (b) 复制脚本进新技能 / (c) 自带 `gate.py` 封装解析根目录再调用 | **(a)**。复制件会与上游漂移，且副本未必能通过 attribution_guard 的 AST 入口校验；单调用方场景下封装是多余一层 |
| Q4 名字与触发词 | 候选名 `ppt-release-gate` | 触发词收「PPT 定稿 / 导出 pptx / 发布门禁 / 质量报告 / spec_lock / blocking」；避开 ppt-master 已占的「做 PPT / 幻灯片 / 演示文稿」，只抢「已画完、要出片」的时刻，防止两技能争同一句 |

顺带的触发词归属事实：`dsh-skill-router` 的 `scenes.json` 场景表里「做PPT / 幻灯片 / 演示文稿 → ppt-master」已成型（见 `f15f43f3-f04d-47db-9ca7-3c0971f9f2f7`），新增技能若抢同一批词会直接冲突，这也是 Q4 收窄触发词的硬约束。

## 4. 后续待问（依赖 Q1）

- Q5：记忆里那条「改进」条目怎么处置（合并进新技能 / 标废弃）。
- Q6：草案那 6 条修正要不要回填 ppt-master（回填 = 接受下次更新被覆盖的风险）。

## 5. 相关

- `b2f20e9f-ea64-49cb-9d8f-a58aaff664ab`：release 导出链路与 final 质量门禁的实操细节（本文的技能内容来源）。
- `210758ed-6b28-4f71-93fe-c30e1ccbd78e`：ppt-master `attribution_guard.py` 退出码 78 的首次遭遇与绕行记录、插件 bundle 契约。
- `f15f43f3-f04d-47db-9ca7-3c0971f9f2f7`：`scenes.json` 场景化技能加载，决定新技能触发词不能与 ppt-master 重叠。
