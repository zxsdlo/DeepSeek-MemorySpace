---
id: "312392cf-585f-4514-838b-d8e2dbc2b139"
title: "技能下拉缺项根因（readAllSkills 谎报 complete）+ 排序/分类标签修法与交接文档"
description: "dsh-skill-router 面板技能下拉「两段 P 开头」「新技能缺失」的根因与修法：registry 自称 complete 却漏技能 → 无条件合并磁盘 + localeCompare 统一排序 + catalogCats 下拉标签；含测试被真技能污染与 mock 名字补零两个坑、重启生效条件、以及 20261125 交接文档索引。"
status: "active"
created_at: "2026-11-25T14:06:38.745Z"
updated_at: "2026-11-25T14:06:38.745Z"
content_hash: "6343518625f76b90d3989d7436c4359c988362f6a0d86e10597133473a279bb9"
source_paths:
  - "plugin-sources/dsh-skill-router"
  - "_router_test/translate.rpc.test.mjs"
  - "_router_test/sync-sources.mjs"
  - ".scratch/handoff/20261125-220224-047-技能路由插件.md"
session_ids:
  - "mnemon-review-v1-8e3067b7-d540-48fc-b0ee-7e0bd44bb89b"
memory_body_ids:
  []
---

# 技能下拉缺项与排序：根因、修法、测试坑

承接 [`6e99702b`](6e99702b-ac01-431f-a519-a4c0b91bb95a)（模块/RPC 全表与 HANDOFF 流程）、[`d226943e`](d226943e-3957-4528-8832-a55ce721a367)（场景锁定 Q8–Q12）。本篇只记这一轮新增的事实。

## 1. 症状与误读

面板技能下拉出现「两个 P 开头」：`hindsight-coding-agent` 排在 `windows-*` 之后。用户前后两张截图截在同一长列表的**不同位置**（一张末尾、一张中间段），所以看起来像两批 P。真正的问题是列表被分成两段，且新装的 `ppt-release-gate` **完全不在下拉里**。

## 2. 根因（两个，第二个更根本）

1. **合并方式**：`readAllSkills` 用 `Map` 保序，registry 报的那批本来有序，磁盘补的那批**追加在末尾** → registry 段 + 磁盘段，跨段不再有序。
2. **完整性标志不可信**：磁盘兜底原来只在 registry 报 `complete !== true` 时才跑。实测 registry 返回 `complete: true` 却只有 49 个，磁盘有 50 个——它自称完整却漏掉了 `ppt-release-gate`。所以不能把 `complete` 当门禁。

## 3. 修法（`lib/rpc.js`，host 侧）

- 磁盘扫描改为**无条件合并**，并在日志里打「磁盘补进 N 个」，让下次缺项能从日志直接判定是 registry 漏还是合并丢。
- 合并后统一排一次序，两段合成一条字母线：

```js
const items = [...byName.values()].sort((a, b) =>
  String(a?.name ?? "").localeCompare(String(b?.name ?? ""), "en"),
);
const names = items.map((item) => item.name);
```

- 排序规则拍板：**字母序**（非分类分组、非拖拽、非使用频率）。理由：用户的问题是「找不到」而不是「排得不好」；分类分组会让 `office`（文档）与 `office-pptx`（演示）被拆散，反而更难定位；拖拽顺序需额外页面且装新技能即过期；频率置顶会让新技能永远垫底。

## 4. 分类标签（`lib/rpc.js` + `lib/client.js`）

`scenesPayload` 多返回 `catalogCats: { 技能名: ["编程", "开发环境"] }`（来源 `categories.js` 的 `categoriesOf`），下拉渲染成 `research · 检索`、`ppt-release-gate · 演示`；最多取前两个分类，无分类则只有名字，不出空的「 · 」。样式复用已有 `.sr-badge`，不新增状态。

**取舍**：只用技能名匹配分类，不再读一遍 description / `liveSkills`——`office-pptx`、`ppt-master`、`archify` 的关键词本就在名字里，够分辨。原生 `<select>` 不能做 hover 提示，所以没走「悬停才显示」方案。

## 5. 被排序改动打破的两个测试坑

- `_router_test/translate.rpc.test.mjs`：mock 技能名 `skill-1`…`skill-10` 在 `localeCompare` 下排成 `skill-1, skill-10, skill-2…`，「第一批 8 条」与模型返回的 key 错位 → 补零成 `skill-01`…`skill-10`。
- 另两个 rpc 测试被本机 50 个真技能污染（断言数量对不上）→ 用 `DSH_SKILL_ROUTER_SKILL_ROOTS` 把磁盘兜底指到空目录隔离。

## 6. 验证与生效

- `node --check` 通过；**20 个套件、失败 0**；`_router_test/sync-sources.mjs` 同步 **21 文件，写入 21，hash 相同 21**（必须 hash 相同数 == 文件数）。
- `rpc.js` 是 host 侧、无 watcher；`client.js` 属 client 包，需重建 → **必须重启 DSH** 才生效。重启后核对两点：`ppt-release-gate` 在列表里、P 开头连成一段。用户回「已经可以了」确认闭环。

## 7. 交接文档（本轮 `/handoff` 产物）

`.scratch/handoff/20261125-220224-047-技能路由插件.md`（14,987 字节 / 225 行 / 12 章），面向无本会话记忆的 agent：插件动机（DSH 只有 `/技能名` 一条自动通道，插件在 `agent/pre-step` 拦截）、**七层判定顺序表**（每层标注对应日志 `decision`，两个历史 bug 都出在顺序上）、两份代码必须同步、18 文件职责、七个数据文件在 `C:/Users/XYD/.dsh/skills-manager/`、生效方式对照、测试 20 套件与三条硬规矩、`readAllSkills` 为什么长那样、十个坑按代价排序、未做三件、六条硬提醒、建议技能表。

## 8. 遗留

- `scenes.json` 里 `做PPT` 场景的 `ppt-release-gate` 是当时手工写盘加的；下拉修好后可在面板里删掉重挂，效果相同。
- `_router_test/popover.test.mjs` 的 5 条断言锁死「不许再用 `getBoundingClientRect` 定位浮层」，是防回退护栏，改弹窗位置会被先拦。
- 交接文档「还没做」：Q5 分类软加权、小组自动生成、scene-autofill 不覆盖小组。
