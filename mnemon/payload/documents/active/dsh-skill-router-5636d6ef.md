---
id: "5636d6ef-3687-4927-be91-dca66e21891b"
title: "dsh-skill-router：分类页搜索框 + 场景抽屉「新技能找不到」的缓存优先根因与真读兜底修法"
description: "记录同一轮两件落地：(1) 分类页搜索框（sr-cat-search）的搜索/计数/筛选叠加契约与 11 条断言；(2) 用户新装技能在场景抽屉「选一个技能…」下拉里找两遍都没有的根因——skillNames() 优先返回 runtime.skillCache，而该缓存只在 index.js evaluate() 每轮 pre-step 更新，面板读到的是上一轮快照；修法为 rpc.js 三级真读 snapshot、缓存仅兜底且空结果不覆盖缓存，配 catalog.test.mjs 5 条防回退断言；含 host 侧改动必须重启 DSH 的生效判据。承接 38007234 与 ab47da64。"
status: "active"
created_at: "2026-11-25T12:59:10.203Z"
updated_at: "2026-11-25T12:59:10.203Z"
content_hash: "1082f8c3366b1efbfa10ee7789c57e8ba85427934343e2f20ed78d1f69f033d7"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "_router_test/search.test.mjs"
  - "_router_test/catalog.test.mjs"
  - "_router_test/scenes.test.mjs"
session_ids:
  - "mnemon-review-v1-1fe0653c-d6bc-4cee-a0da-b32008989bf5"
memory_body_ids:
  []
---

# dsh-skill-router：分类页搜索框 + 场景抽屉「新技能找不到」根因与修法

承接 [`38007234`](38007234-5bac-4cd1-8874-57d77907ac53)（snapshot 异步契约修正 / 手动输入技能名 / Linear 视觉收敛）、[`ab47da64`](ab47da64-df7b-4f79-9ea7-dbd54908850b)（categories.json 分类设计契约）、[`00263619`](00263619-c30c-4a70-ab8e-9652b99b1a55)（scene-save 建改合一）。

工作目录：`D:\百度网盘下载文件\DeepSeek Harness的工作区\插件创造`；插件双份：`plugin-sources/dsh-skill-router/` 与 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\`（21 文件，hash 逐一相同）。

## 1. 本轮两件事

| # | 需求（用户原话要点） | 结果 |
|---|---|---|
| A | 「给这个场景，加个搜索框能搜索技能的。位置你自己定。」 | 分类页新增 `sr-cat-search`，位于分类胶囊行下、表格上 |
| B | 「我刚刚自己新加了一个技能，都没检测到，而且我还重启过 DSH」／「我想把它手动加入到那个场景里面，发现我没有找到这个技能，我找了两遍」 | 定位为 `skillNames()` 缓存优先导致的陈旧列表，已改为真读优先 |

## 2. 分类页搜索框契约（`lib/client.js`）

- 状态：`state.q` / `setQ`；**搜索词先 `trim()` 再 `toLowerCase()`**——只打空格不算搜索，否则列表会被清空。
- 命中字段四个：`name` / `description` / `text`（中文翻译）/ `categories`（数组需先展开再拼）。大小写不敏感，中英混搜可跨词命中。
- 顺序不可颠倒：**先搜索得 `matched`，再在其上做分类筛选得 `shown`**；`shown` 不得直接引用 `rows`，否则搜索被胶囊筛选覆盖。
- 计数两态：无搜索词显示总数，有搜索词显示「匹配 N / 总数」。
- 「清空」按钮仅在 `q` 非空时出现；容器 `sr-cat-search`；窄屏 `data-narrow="1"` 时输入框占满一行。
- 锚点测试：`_router_test/search.test.mjs` 11 条，其中 2 条专防回退（`needle === q.trim().toLowerCase()`、`shown` 基于 `matched`）。

## 3. 故障现象与已排除的可能

用户 20:44 新建 `ppt-release-gate`，重启 DSH 后：

- 分类页**能看到它**，`categories.json` 的 `texts["ppt-release-gate"].zh` 在 `11/25/2026 12:40:18Z`（北京 20:40）就已写入 → 说明「发现 + 翻译」链路是通的，不是扫描失灵。
- 场景抽屉「选一个技能…」下拉里**没有它**，用户找了两遍。
- 它也没被任何场景收录（`scenes.json` 无此名）；判定器本身认得它（`matched → 做PPT，靠 "ppt"`），随后已手动挂进「做PPT」（`ppt-master, office-pptx, brainstorming, ppt-release-gate`），`scenes.json` 走 mtime 缓存，存盘即生效、无需重启。

## 4. 根因：面板内两条读技能列表的路径不对称

| 页面 / 用途 | 函数 | 读取策略 | 结果 |
|---|---|---|---|
| 分类页 | `liveSkills()` | 每次都真读宿主 `ctx.skills.snapshot()` | 新技能立即可见 |
| 场景抽屉下拉 | `skillNames()` | **优先返回 `runtime.skillCache`** | 返回上一轮快照 → 缺新技能 |

`runtime.skillCache` 只在 `lib/index.js` 的 `evaluate()`（每轮对话的 pre-step）里更新。因此「加完技能 → 下一轮真正跑过之前」这段窗口内，下拉给出的一定是旧列表。面板是全局的、不属于任何会话，`ensure(agent, signal)` 两个参数都拿不到，只能靠 `ctx.workingDirectory.ensure()` 取 cwd 后三级真读。

## 5. 修法（`lib/rpc.js:59-98`）

```js
// **先真读，缓存只兜底。**
// 曾经反过来写（缓存优先）：加完新技能到下一轮 pre-step 之间，缓存还是旧的，
// 下拉里就找不到它 —— 用户为此找了两遍。
const attempts = [
  () => ctx.skills.snapshot({ cwd }),
  () => ctx.skills.snapshot({}),
  () => ctx.skills.snapshot(),
];
// …成功即写回 runtime.skillCache 并返回
// 三级全失败才算兜底：
// if (runtime?.skillCache?.length) return runtime.skillCache;  // 宁给可能过时的完整列表，不给空下拉
```

要点：

1. 真读成功就**顺手刷新** `runtime.skillCache`，缓存从此是产物而不是权威。
2. 缓存只在三次真读全败时使用——空下拉会让用户误判「技能没装上」。
3. **snapshot 正常但返回空数组时不覆盖缓存**（与「全败」区别对待），避免一次瞬时空集把好缓存冲掉。

## 6. 验证

- `_router_test/catalog.test.mjs`（新增，5 条）：真读结果覆盖陈旧缓存 / 缓存被真读刷新 / 三次全败退回缓存 / 退回内容就是缓存那份 / 空结果不覆盖缓存。
- 全量：18 个带计数的套件 **422 项全过（386 + test.mjs 31 + popover 5）**，失败套件 0；`test.mjs` 与 `popover.test.mjs` 只报 exit=0 不报计数，已单独跑过确认（31 过 / 5 过）。
- 写盘后 21 文件 hash 一致；六个配置路径复核全空，落回 `~/.dsh/skills-manager/`。

## 7. 生效判据与未完成项

- `lib/client.js` 改动：面板刷新即可（本轮搜索框属此类）。
- `lib/rpc.js` 改动：**host 侧无 watcher，必须重启 DSH**。重启后打开任意场景抽屉，下拉应直接出现 `ppt-release-gate`（全量 51 个技能按名排序）。**用户尚未回报重启后是否可见**；若仍缺，下一步查 `ctx.skills.snapshot()` 实际返回内容，而不是继续怀疑缓存。

## 8. 顺带确认的事实

- 「一键检测」是两步（grilling Q5 = A「先出清单确认再写盘」）：第一步只出清单（每行标注靠哪几个词判的），第二步「全部加进去」才写 `scenes.json`。只点第一步不会有任何写盘。
- 「实时检测」的准确含义：面板每次打开/刷新都重读宿主 registry，**新技能一定出现在列表里**；但**不会自动归类到场景/分类**。归类仍是人工两步或单点添加。此前把这两件事混说，是表述不严。
- 技能规模：`.dsh/skills` 下 23 个目录含 `SKILL.md`；三处根（`.dsh/skills` 21 + `.agents/skills` 1 + deck bundled 29）合计 51 个；判定器待判定 28 个中多数为 `no-signal`。

## 9. 可复用教训

1. **面板读 runtime 缓存 = 读上一轮**：任何「用户刚改完却看不到」的症状，先查是不是拿了会话期缓存的副本。
2. 同一面板里两条列表路径策略不一致，故障只在其中一个页面出现，最容易让人误判为「扫描/检测没工作」。
3. 兜底缓存必须区分「真读失败」与「真读成功但为空」，否则瞬时空集会污染缓存。
4. host 侧（`rpc.js` / `index.js`）改动一律要重启；client 侧才可能靠刷新。这条要主动写进交付说明，否则用户按「重启过一次」理解，会把因果算到别处。
