---
id: "38007234-5bac-4cd1-8874-57d77907ac53"
title: "dsh-skill-router 面板：ctx.skills.snapshot 异步契约修正（坏引用全列误报）、技能手动输入与 Linear 风格视觉收敛"
description: "记录 dsh-skill-router 面板一轮验收后的三项落地：skills.snapshot 异步且返回 {skills} 导致“坏引用”整列误报的根因与修法（skillNames/statusPayload/aliasesPayload 改 async、空集不判坏、runtime.skillCache）、抽屉技能下拉加“手动输入技能名”以支持 catalog 之外的全部技能、左内边距 24→32px 的比例修正，以及按 Linear 设计系统（近纯灰阶+单一强调色）收敛的选中/行高/chips 视觉决策；含 host 端改动必须重启、client 端刷新即可的生效判据。承接 00263619 与 8b2ab99c。"
status: "active"
created_at: "2026-11-15T13:57:18.063Z"
updated_at: "2026-11-15T13:57:18.063Z"
content_hash: "51ded3ada953810656df3f5e452a45e8bbb4ee39fc863f6429e1f939ac002130"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/lib/client.js"
session_ids:
  - "mnemon-run-v1-7ddacbad-37e6-4210-a720-152c4f317f15"
memory_body_ids:
  []
---

# dsh-skill-router 面板：snapshot 异步契约修正 + 视觉收敛

承接 [`00263619`](00263619-c30c-4a70-ab8e-9652b99b1a55)（scene-save 建改合一 / scene-delete / catalog）、[`8b2ab99c`](8b2ab99c-4dba-4afc-b108-f9733069293d)（RPC 相对 URL 405、container-type 宽度塌陷、六色调配色）、[`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（scenes.json 设计契约）。本文只记这一轮增量：一个真 bug 的根因 + 用户提的三项改动。

## 1. 真 bug：坏引用整列误报、顶部技能数为 0

**现象**：面板截图里 10 个场景的每个技能都被标成「本机 registry 里找不到」，一个真的都没有；顶部显示「0 个技能」。用户因此认为整页是假的。

**根因**：`ctx.skills.snapshot({ cwd, signal, scope: agent })` 是**异步**的，resolve 出 `{ skills: [...] }`，不是数组。旧的 `skillNames(ctx)` 既没 `await`，又把返回值当数组用 → `Array.isArray` 判假 → 返回空列表 → 这个空列表被当作「已知技能全集」去比对 → 所有引用都成了坏引用；`learned` 统计同样恒为 0。

**修法**（`lib/index.js` + `lib/rpc.js`）：

- `async function skillNames(ctx, runtime)`：`const snap = await ctx.skills.snapshot({ cwd, signal, scope: agent })`，取 `snap?.skills`，`map(s => s?.name).filter(Boolean)`；任何异常返回 `[]`。
- `statusPayload` / `scenesPayload` / `aliasesPayload` 三个函数改 `async`，四处调用点（约 111 / 159 / 315 行）加 `await`。
- **防御：已知技能列表为空时不判定坏引用**——宁可不报，也不能全报错。空集陷阱的通用结论。
- pre-step 里把全量技能名缓存进 `runtime.skillCache`，面板 `status` 用缓存拿到真名单，不依赖每次快照。

**验收**：重启后顶部「N 个技能」不再是 0，坏引用那一节消失。

## 2. 抽屉技能下拉：支持 catalog 之外的全部技能

用户要求「所有技能都可以添加」，而下拉原来只列 `scenes` payload 的 `catalog`（= 本机 registry 快照里的名字），registry 之外、平时不出现在列表里的技能（如 `implement-spec`）加不进去。

做法：下拉追加第三项 `✎ 手动输入技能名…`，选中后出现输入框，任意名字回车或点「加上」直接写进场景，仍走同一个 `scene-save`（新建场景校验：至少要挂一个技能 + 至少一条触发说法）。

## 3. 比例：左侧与侧边栏太近

`.sr-main` 内边距 24px → **32px**（窄档 20px），标题行、tab 行 padding 与 wrap 负 margin 同步改。历史坑：负 margin 写死 `-24px` 时窄屏 padding 变 14px 会溢出 10px，必须跟着一起变。

## 4. 视觉：按 Linear 设计系统收敛

参考 [Linear 设计系统](https://open-design.ai/plugins/design-system-linear-app/) / [Linear brand](https://linear.app/brand)：整套近乎纯灰阶，只留**一个**品牌强调色（indigo-violet），克制才显专业。落地：

- 行高 9px → 11px，分隔线淡到 55% 透明
- 场景名 500 → **600 / 13px**，场景色点 7px → 8px
- 技能 chips 从实心背景改为**透明底 + 极淡边框**，不抢行的注意力
- **选中不再用场景色染整行**（此前整行一片粉/青，观感廉价）：改主题中性提亮 + 左侧 2px 场景色竖条 + 场景名变色，颜色只出现在三处小地方

## 5. 生效方式（判据）

- 改到 `lib/rpc.js` / `lib/index.js`（host 端）→ **必须重启 DSH 进程**，只刷新页面无效。
- 只改 `lib/client.js` → 刷新页面即可；若刷新无变化再重启（client 包可能缓存）。

## 6. 两侧同步

改的是实际运行目录 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\lib\*`，改完同步回仓库 `plugin-sources/dsh-skill-router`（本轮 16 个文件 hash 全等）。后续改动继续走「先改运行目录 → 同步 → 比 hash」这条链，否则两侧漂移。

## 7. 可复用判据

- 界面出现「所有条目一起报错 / 所有计数为 0」时，先怀疑数据源拿到空集并把它当成全集比对，而不是逐个条目真有问题。
- 异步 API 当同步用 + 空列表当全集，这两件事叠加出的症状永远是「全错」而不是「报错」，最难从界面反推。
