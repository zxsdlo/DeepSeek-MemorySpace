---
id: "74903fab-2131-4412-88a7-9da38d78a5e8"
title: "dsh-skill-router：技能下拉\"两段 P\"根因——并集后必须统一排序（含排序方案选型与 21 文件同步）"
description: "记录 dsh-skill-router 第三轮：场景抽屉技能下拉出现\"上下各有一段 P 开头\"的根因是 registry 批次已排序、磁盘兜底批次被 append 到末尾；修法为 readAllSkills 合并完成后统一 localeCompare 排序；含 mock 技能根目录隔离导致的 translate.rpc 批量断言连带失败与修复、20 套件全绿 + 21 文件 hash 同步、Q1 排序方案（字母/分类/自定义/频次）与 Q2 下拉分类小标签的选型理由与待用户拍板状态。承接 61ad1ef8。"
status: "active"
created_at: "2026-11-25T13:39:56.710Z"
updated_at: "2026-11-25T13:39:56.710Z"
content_hash: "8507e3260d79286660dd0a2501abd39500b2bf635e23fcf0d9fec91fb7577148"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "_router_test/catalog.test.mjs"
  - "_router_test/translate.rpc.test.mjs"
session_ids:
  - "mnemon-review-v1-100cb211-6cc8-428e-b213-f9cf35aaa9e3"
memory_body_ids:
  []
---

# dsh-skill-router：技能下拉"两段 P"——并集之后必须统一排序

承接 [`61ad1ef8`](61ad1ef8-b855-4628-b715-4e94e08b6128)（registry 谎报 `complete: true` → 无条件磁盘并集兜底）与 [`5636d6ef`](5636d6ef-3687-4927-be91-dca66e21891b)（`skillNames()` 缓存优先根因）。本篇是同一功能点的第三层：**候选进得来、但顺序是两段拼的**。

## 症状

场景抽屉「选一个技能…」下拉里，字母序不是一条线：上面已经出现过 P 开头的项，往下又出现一段 P 开头。用户原话："改一下排序吧……上面又有 P 开头的，这下面又有 P 开头的。"

两张截图其实是同一个长列表的不同位置，不是重复项：

- 末尾段：`hindsight-coding-agent`（h）排在 `windows-*`（w）**之后**；
- 中段：`office → using-git-worktrees`（这一段是 registry 批次自己的顺序）。

## 根因

`readAllSkills()` 的结果由两批拼成：

1. registry（`ctx.skills.snapshot` 三组 options 并集）—— 本身带顺序（字母序）；
2. `scanSkillDirs(skillRoots())` 从磁盘补进来的那批（`playwright` / `ppt-master` / `ppt-release-gate` / `hindsight-coding-agent` … 约 10 个）—— 以 `byName.set()` **追加到 Map 末尾**。

`[...byName.values()]` 直接取迭代顺序，于是磁盘批整体沉底，任何以 a–p 开头的磁盘技能都会出现在 registry 批的 z 之后，看起来就是"两段 P"。

## 修法（`lib/rpc.js` `readAllSkills`）

合并（registry 并集 + 磁盘兜底）**全部做完之后**再统一排一次，两批不再分段：

```js
const items = [...byName.values()].sort((a, b) =>
  String(a.name).localeCompare(String(b.name)),
);
const names = items.map((item) => item.name);
```

约束与已有代码一致，别破坏：

- `items` / `names` 必须在磁盘兜底**之后**计算（早算会漏掉补进来的条目，且 `liveSkills()` 分类页用的是 `items`）；
- 排序放在最后一步，不要各自排完再 concat；
- 去重仍由 `byName` 保证（先到先得，registry 条目保留对象形态，磁盘补的只有 `{ name }`）。

## 连带踩到的测试问题：技能根目录没隔离

上一版把技能根目录做成可被 `DSH_SKILL_ROUTER_SKILL_ROOTS` 覆盖，本机 50 个真技能因此可能混进 mock 用例。表现：`translate.rpc.test.mjs` 的"一次最多 8 个"组失败——`translated` 变成 7 / 第二批只剩 1 条，`remaining` 与断言对不上（`{"translated":1,"remaining":1,"done":false}`）。原因是 mock 只放 10 条，而兜底把真磁盘技能也塞进待翻译集合。

修法：用例内把技能根指到空目录/临时目录，并让 `reset(many)` 之后 catalog 只含 mock 名单；改完 `translate.rpc.test.mjs` 23 过 / 1 挂 → 全绿。

**判据**：`_router_test` 全量 20 个套件、失败 0；`catalog.test.mjs` 17 过 / 0 挂（其第 6 组锁的正是"registry 报 `complete=true` 但条数不齐仍要磁盘兜底"）。

## 部署

- 21 个文件同步进 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router`（写入 21 / hash 相同 21，最后写入 `2026-11-25T13:38:57Z`）。
- 六个配置路径（`logPath` / `statePath` / `learnPath` / `sceneFile` / `categoryFile` / `groupFile`）仍全是 `""`，走默认 `~/.dsh/skills-manager/`；`~/.dsh/skills-manager/router.config.json` 实际不存在（读它会 `ENOENT`），说明默认值生效是正常态。
- `rpc.js` 是 **host 侧、无 watcher**：改完必须重启 DSH；`client.js` 侧改动刷新即可。

## 待用户拍板的两问（已给出推荐，不要替用户决定）

**Q1 排序规则**（多选一）：

- A 纯字母序（`localeCompare`，已落地）—— 任意名字一眼定位，零维护；
- B 按分类分组，组内字母序 —— 找"写作类"更快，但同一名字跨分类会断成几段（`office` 在文档、`office-pptx` 在演示），找确定名字更慢；
- C 自定义拖拽顺序 —— 需要新页面存顺序，还得定"新装技能插哪"，50 个技能手工维护会过期；
- D 最近使用/频次置顶 —— 新技能永远沉底，等于回到本次踩的坑。

推荐 **A**：用户的问题是"找不到"，不是"排得不好"。

**Q2 下拉是否带分类标签**：

- A 只有名字；
- B 名字后挂浅色小标签（`research · 检索`、`ppt-master · 演示`），复用已有 `.sr-badge`；
- C 悬停显示 —— **原生 `<select>` 做不到**（系统控件，不能 hover 出提示）。

推荐 **B**：多一个词能省一轮点击，且不新增状态。

## 教训

- 症状"两段同样的字母"先查**拼装顺序**，不要先怀疑重复项或渲染排序——去重是对的，分段是追加造成的。
- 兜底路径（磁盘扫描）必须和主路径（registry）在**同一坐标系**里产出：同一份去重、同一次排序、同一种条目形态。
