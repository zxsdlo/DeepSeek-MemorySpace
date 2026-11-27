---
id: "61ad1ef8-b855-4628-b715-4e94e08b6128"
title: "dsh-skill-router：registry 谎报 complete:true 仍少技能——无条件磁盘并集兜底与 17 条 catalog 断言"
description: "记录 dsh-skill-router 第二轮「新技能找不到」根因：registry 报 49 且 complete=true，磁盘 50，缺口为用户新加的 ppt-release-gate；修法为去掉 if(!anyComplete) 改为无条件磁盘并集、SKILL_ROOTS 支持 DSH_SKILL_ROUTER_SKILL_ROOTS 环境变量覆盖以隔离 mock 测试；含 readAllSkills 三组 options 并集语义、items 必须在磁盘兜底之后计算的顺序约束、catalog.test.mjs 第 6 组防回退断言（17 过/0 挂）与 20 套件全绿、host 侧改动必须重启 DSH 的生效判据。承接 5636d6ef。"
status: "active"
created_at: "2026-11-25T13:32:47.745Z"
updated_at: "2026-11-25T13:32:47.745Z"
content_hash: "f09d7ff3e8d85eb13de7c6dbd111cb3f63c326d56abe0ff6dd7a587102af5735"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "_router_test/catalog.test.mjs"
  - "_router_test/catautofill.rpc.test.mjs"
  - "_router_test/categories.rpc.test.mjs"
session_ids:
  - "mnemon-review-v1-abe82179-2ec5-45c6-949e-ef1e38c57a82"
memory_body_ids:
  []
---

# dsh-skill-router：registry 谎报 `complete: true` 仍少技能 —— 无条件磁盘并集兜底

承接 [`5636d6ef`](5636d6ef-3687-4927-be91-dca66e21891b)（同一症状的上一版修法：`skillNames()` 缓存优先 → 三级真读 snapshot，`catalog.test.mjs` 5 条防回退断言）。本篇记录的是**修完之后症状仍在**的第二层根因，以及最终落地的无条件兜底。

## 1. 症状与实测数字

重启后面板技能下拉仍缺用户当天新装的 `ppt-release-gate`，用户明确说"找两遍都没有"。

| 来源 | 数量 | 自报状态 |
|---|---|---|
| `ctx.skills.snapshot()` registry | **49** | `complete: true` |
| 磁盘 SKILL.md 实扫（23 + 1 + 27，去重） | **50** | — |
| 缺口 | `ppt-release-gate` | 即用户新加的那个 |

## 2. 根因：把 `complete` 当成"条数齐"

上一版的兜底条件是 `if (!anyComplete) { 扫磁盘补漏 }`。这一轮 registry **自称 `complete: true`**，于是补漏分支整段没进——它自称数据完整，实际少 1 个。

**结论：`snapshot.complete` 只表示 provider 就绪、不是一次失败的降级态，不保证条数与磁盘一致。** 新技能落在某个未纳入 scan 的 root、或 provider 内部缓存尚未刷新时，`complete: true` 与缺项可以同时成立。任何"用 self-reported 完整性标志决定是否兜底"的写法都会在这里漏。

上一版还有一个方向性误判：以为 `skillNames()` 读 `runtime.skillCache` 是主因。缓存只是二次放大，真正让名字有、条目没有的是 `items` 与 `names` 的计算时机（见 §4）。

## 3. 修法（`lib/rpc.js`，host 侧）

去掉 `complete` 条件，**无条件合并磁盘**：

```js
// registry 返回 complete=true 也不等于条数齐。
// 2026-11-25 实测：registry 报 49 且 complete=true，磁盘 50 个，
// 少的那个正是用户新加的 ppt-release-gate。
{
  const extra = scanSkillDirs(skillRoots());
  let added = 0;
  for (const name of extra) {
    if (byName.has(name)) continue;
    byName.set(name, { name });
    added += 1;
  }
}
```

代价评估：多出来的候选最坏情况是点进去加载失败，而这条路径在 `scene-save` 之外的注入环节天然跳过（拿不到正文就不注），**不会注错技能**。收益是用户永远不用"找第二遍"，因此宁可多给候选。

配套把技能根目录做成可覆盖（`DSH_SKILL_ROOTS` / `DSH_SKILL_ROUTER_SKILL_ROOTS` 这一类环境变量），`SKILL_ROOTS` 默认三处：

```
C:/Users/XYD/.dsh/skills
C:/Users/XYD/.agents/skills
C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-mattpocock-skills-deck/bundled-skills
```

**为什么必须可覆盖**：测试用的 mock 列表若与本机 50 个真技能混在一起，断言全部对不上——这一轮跑测试时正是踩了这个，两个 rpc 直调套件先挂掉。

## 4. `readAllSkills` 的三个顺序/语义约束（改这里时不要动）

`rpc.js:101-160` 是整个面板数据的唯一入口，三条约束是踩坑换来的：

1. **三组 options 全部并集，不许第一个成功就 return**：`snapshot({cwd})` / `snapshot({})` / `snapshot()` 在 provider 分批就绪时各返回一部分，实测同一时刻能差 25 个。
2. **`anyOk` 与 `anyComplete` 分开记**：拿到数组不等于读成功。空数组 + `complete: false` 不能当成"真的没有技能"，否则会把缓存一并抹掉。`list.length > 0 || snapshot.complete === true` 才算一次有效读。
3. **`items` 必须在磁盘兜底之后计算**：分类页用的是 `items`，`names` 只是下拉候选。早算就会出现"名字有、条目没有"——分类页照样看不见刚补进来的技能。

`skillNames()` 与 `liveSkills()` 共用 `readAllSkills`，不许各自实现一份并集逻辑。

## 5. 验证

`_router_test/catalog.test.mjs` 新增第 6 组，专锁"`complete: true` 但条数不齐"：

```
【6】registry 报 complete=true 但条数不齐：照样磁盘兜底
  ✓ complete=true 给的那一个还在
  ✓ 磁盘上的 ppt-release-gate 仍然被补进来
  ✓ 数量明显多于 1
结果：17 过 / 0 挂
```

同轮还有两组值得留存的行为锁：

- 【4】三组 options 各返回一部分 → 三者都在、无重复；
- 【5】registry 报 `complete=false` → 磁盘真技能被补进来、数量明显多于 partial。

另外 `catautofill.rpc.test.mjs` / `categories.rpc.test.mjs` 两个直调套件同步改为走可覆盖的技能根，避免真机技能污染 mock（此前这两个套件 FAIL，改完 0 失败）。

全量结果：**20 个套件、失败 0**；21 个文件写入并校验 hash 全等（`hash 相同 21`）。

## 6. 生效判据

`rpc.js` 是 **host 侧**，没有 watcher。改完必须**重启 DSH** 才生效，client 侧刷新即可。这一轮因为两版修法都错，累计让用户重启了三次——判据就是：重启后自己点开下拉确认 `ppt-release-gate` 在其中，不再靠"代码看着对"下结论。

## 7. 可迁移的教训

- **`complete` / `ready` / `synced` 这类自报完整性标志只能用来降级，不能用来决定是否兜底。** 兜底应当是幂等的并集，执行成本远低于一次误判让用户重来。
- 症状"某个新东西找不到"要同时看**三个数字**：provider 报几个、磁盘实际几个、UI 显示几个。只看前两个中的一个就会把边界条件误诊成缓存问题。
- 一处 25 个的差异说明 provider 是**分批就绪**的，因此任何"取一次快照即全集"的假设都不成立。
