---
id: "d97f287e-c84e-49b6-a54b-7fe7edb32834"
title: "dsh-skill-router：分类归属（categories.json）与场景/小组命中是两套数据——取消分类不影响「场景」选项卡"
description: "回答「取消某技能分类后，场景选项卡还能不能命中」的架构边界：muted 只存在于分类表，场景 matchScenes 与 groups 各自独立取名册，lib/index.js 运行时注入链完全不 import categories.js；附行号证据与耦合代价。"
status: "active"
created_at: "2026-11-30T14:24:21.000Z"
updated_at: "2026-11-30T14:24:21.000Z"
content_hash: "a387de120c70cbbf07f6835b8059ce11a70bd9bd7594a926c0f81e1971cd3046"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/scenes.js"
  - "plugin-sources/dsh-skill-router/lib/groups.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/lib/categories.js"
session_ids:
  - "mnemon-review-v1-fda7248c-fb6c-4dd6-99d6-2654323e04cb"
memory_body_ids:
  []
---

# 分类归属 ≠ 场景命中（dsh-skill-router）

承接 [`5fa1463a`](documents/active/dsh-skill-router-manual-guessed-muted-5fa1463a.md)（detach 根因与 `muted` 落盘修法）、[`ab47da64`](documents/active/dsh-skill-router-12-98-categories-json-ab47da64.md)（分类设计契约）。

## 结论

`category.muted` 只存在于**分类**表。取消某技能的分类，只改变「分类」选项卡里的归属，`场景` 选项卡的命中与注入**完全不受影响**。

## 证据（按数据路径分三条）

1. **场景匹配不读分类**：`lib/scenes.js:73 matchScenes(query, data)` 只用场景自带名单 `skills`（`scenes.js:91` `skills: (scene.skills ?? []).slice(0, SKILLS_PER_SCENE)`），数据文件是 `~/.dsh/skills-manager/scenes.json`（`scenes.js:18` 注释），对象里没有任何 category 字段。
2. **小组是另一套 categories**：`lib/groups.js:102 groupsOf()` / `:117` 遍历的是 `data.categories`（groups.json 自己的「分类名 → 组 → 组内写死技能名单」结构），与 `categories.json` 的分类→技能归属无关联。
3. **运行时注入链根本不 import 分类模块**：`lib/index.js` 全文没有 `resolveSkill`、没有 `buildBoard`、不 import `categories.js`，所以分类表在 pre-step 注入路径上没有读取点。

因此三步链条互相独立：

- 分类：categories.json（skills ∪ keywords 推断 − muted）→ 只喂面板 `buildBoard`。
- 场景：scenes.json 的 skills 名单 → 命中即注入。
- 小组：groups.json 的 categories→groups→skills → 命中即注入。

## 实践含义

- 想「取消分类顺带禁止场景/小组命中」目前**没有这条线**。要做必须把分类归属接进 `groups.js` 或场景匹配，属于新增耦合，超出「让取消勾选真正生效」的原始范围。
- 排查口诀：分类页问题看 `categories.js`（`resolveSkill` 的两段拼装 manual ∪ guessed）；注入没命中看 `scenes.js` / `groups.js` / `index.js`，两者不要互相怀疑。

## 用户当时的疑问与答复

用户问「取消了某个技能的分类，场景选项卡里它就不能命中了吧？」——答：不能这么推，两套各管各的。此结论由上述三处代码结构给出，非行为实测；用户未要求把分类接进场景层。
