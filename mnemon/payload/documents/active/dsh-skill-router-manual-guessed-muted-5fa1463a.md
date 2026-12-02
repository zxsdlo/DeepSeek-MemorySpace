---
id: "5fa1463a-8250-4bbe-be8e-4a1b6bbc6e93"
title: "dsh-skill-router：技能「取消勾选分类」摘不掉的根因（manual∪guessed）与 muted 落盘修法"
description: "记录技能分类抽屉取消勾选无效的根因（归属=显式 skills∪关键词推断 guessed，detach 只删 skills）、muted 字段落盘、前端 belongs 复选框与 hint/notice 分离、30 条断言的 category-detach 套件与 38 对线上只读冷演练。承接 ab47da64 分类契约。"
status: "active"
created_at: "2026-11-30T14:18:30.722Z"
updated_at: "2026-11-30T14:18:30.722Z"
content_hash: "632284fc58c00e6daec1473f765aab8ac5018e0d11fbd36e7570048b5cc044d6"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/categories.js"
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "_router_test/category-detach.test.mjs"
  - "_router_test/_live-detach-rehearsal.mjs"
session_ids:
  - "mnemon-review-v1-8117e7b0-2b30-486b-ad63-1b46a7288b52"
memory_body_ids:
  []
---

# 技能「取消勾选分类」摘不掉：根因与修法

承接 [`ab47da64`](ab47da64-df7b-4f79-9ea7-dbd54908850b)（categories.json 分类设计契约）、[`5636d6ef`](5636d6ef-3687-4927-be91-dca66e21891b)（分类页缓存/真读、面板数据源）。

## 1. 症状与根因

用户在分类抽屉点复选框取消某技能的分类，左列 chip 不消失、刷新后又回来。

根因是**归属由两段拼成，取消勾选只删了其中一段**：

```js
// lib/categories.js resolveSkill()
manual  = categoriesOf(data, skillName)   // category.skills 显式数组
guessed = 分类 keywords 命中 name/description/whenToUse 的结果
// buildBoard 分类桶筛选： s.categories.includes(category.name)，categories = [...manual, ...guessed]
```

- 只靠关键词进来的技能：detach 时 `skills` 里本没有它 → 返回 `action:"unchanged"`，什么都没改（RED 实测：`assignSkill(data,"tdd","编程",false)` → `unchanged`，board 里仍是 `["编程"]`）。
- 显式挂过的技能：删了 `skills`，下一轮推断立即塞回 `guessed`，刷新即复活。
- 前端第二层：抽屉复选框写 `checked: mine.includes(cat.name)`（只认 manual），chip 却显示 `row.categories`（manual∪guessed），于是「自动命中」的分类表现为「chip 在、勾是空的」，点一下 attach、再点 detach 又掉回 guessed，**永远摘不掉**；且 `save()` 成功一律 `setEditing(null)` 关抽屉，用户看不到结果。

## 2. 改动（lib/categories.js）

- `:45-51` 新增 `normalizeSkillNames()`（去空去重，上限 2000）。
- `:81-84` `loadCategories` 每类多读 `muted`，过滤与 `skills` 重复的名字。
- `:204` `resolveSkill` 的 keywords 循环前加 `if ((category.muted ?? []).includes(name)) continue;` —— 推断阶段直接跳过被摘技能。
- `:227` `addCategory` 新建对象带 `muted: []`。
- `:260-289` 重写 `assignSkill`：attach → push `skills` 并清 `muted`；detach → splice `skills` 并 push `muted`，返回 `detached / unchanged / muted`。
- `lib/rpc.js:775` 未改：`op:"detach"` 本来就调 `assignSkill(...,false)`，改的是它真正生效。

## 3. 改动（lib/client.js 面板）

- `:1827` 新增独立 `hint`（成功了绿字），与红色 `notice` 分离。
- `:1921-1945` `save()`：attach/detach 成功**不关抽屉**，写「已从「X」摘掉，关键词也不会再把它算进来。」；其他 op 仍关；失败只 `setNotice`，不动本地状态。
- `:2298 / 2340-2352` 抽屉里的 `skill` 改为按 name 从最新 `data.skills` 取（`editing.skill` 是打开那刻快照，会「已摘掉还勾着」）；`belongs = mine ∪ guessed`；toggle 用 `belongs` 决定 attach/detach。
- `:2368-2371` 复选框与 `data-on` 全走 `belongs(cat.name)`，标签区分「自动命中 / 手动」；`:2244-2250` 开抽屉清空 hint/notice；`:2199-2200` 空态文案；`:2409` 抽屉底部显示红色错误。

## 4. 验证（实测数字）

- 新套件 `_router_test/category-detach.test.mjs` 9 段：修复前 **17 过 7 挂（RED）**，修复后 **30 过 0 挂**（关键词 detach / 改关键词不复活 / 落盘读回 / attach 恢复 / 显式 detach 不被补回 / 坏参数 / RPC `category-save` detach / 面板源码锁 belongs 且不关抽屉）。
- 全量 **21 个 `*.test.mjs` 全 ok，套件失败数 0**；跑完 `router.config.json` md5 前后一致 `09d63b8a…`，六条线上路径没被测试污染。
- 线上只读冷演练 `_router_test/_live-detach-rehearsal.mjs`（真实 `categories.json` 副本）：**38 个「分类→技能」关联逐个摘一遍，违规 0**，其他分类不少、落盘重读不复活。
- 双份同步：`node sync-sources.mjs` → `文件 21 个，写入 21，hash 相同 21`。
- 未做：真界面点击（client.js 无 watcher，必须完全退出 DSH 再启动）。

## 5. 遗留决策（已向用户提出，未定）

- 恢复「纯自动」无入口：muted 只能靠再 attach 清掉（同时写入 skills 变成手动归属）。建议加 `op:"unmute"` 小按钮。
- 空分类形态、失败提示是否 toast、勾/摘后是否关抽屉 —— 默认：淡灰一行字、红字不自动消失、抽屉留着。

## 6. 复现要点

- 排查顺序：先看 `resolveSkill()` 的两段来源，再看面板 checkbox 绑的是 manual 还是 manual∪guessed；两者不一致就会「勾了没反应/摘了又回来」。
- 任何「取消」类功能都必须落在**推断源**上，只删显式数组等于没删。
