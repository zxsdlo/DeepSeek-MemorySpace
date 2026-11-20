---
id: "b7aa9a28-b19c-49c3-8611-079a77dbaac7"
title: "dsh-skill-router 技能组（groups）上线 + 日志真实性重构：inject-group、隐藏技能可注入、commit(over) 拦截点回写"
description: "记录「一句话带出多个技能」的技能组机制落地：groups 配置与匹配口径、绕过 maxPerTurn:1、经 ctx.skills.get 注入 disable-model-invocation 隐藏技能、inject-group 日志形状；以及日志会撒谎的顺序 bug 根因与 commit(over) 修法、distill 预算 2400 诊断；含实测数字与三个待验点，承接 64dcabb2。"
status: "active"
created_at: "2026-11-15T12:09:19.856Z"
updated_at: "2026-11-15T12:09:19.856Z"
content_hash: "b7701f0a61f4b06510c61f1945c569c152013914c04e56ac01c047d4cb099b3c"
source_paths:
  - "plugin-sources/dsh-skill-router"
  - "_router_test/e2e2.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-run-v1-be772a9b-b5fc-4add-91eb-2fab1a09b840"
memory_body_ids:
  []
---

# dsh-skill-router：技能组 + 日志真实性（已写盘，待一次重启验收）

承接 [`64dcabb2`](dsh-skill-router-hint-21-31-64dcabb2.md)（自学习层已落地、21/0 与 31/0、重启后待验三点）。本文只记这一轮新增的两件事：**技能组（groups）** 和 **日志真实性重构（commit(over)）**，外加一个诊断预算的修正。所有改动需重启 host 才生效（插件无 watcher）。

## 1. 需求来源

用户原话（m00727 前后）：「写代码必须要启用我所打的三个技能。把它记住自学习的里面。」即 `/diagnosing-bugs` `/tdd` `/implement-spec` 要能由一句话（「帮我写代码」「改代码」）一次性全带出来。硬约束是 `maxPerTurn: 1`，靠 `teach` 加别名永远做不到——每轮只注分最高那一个。所以必须有「组」这一层概念，而不是继续堆别名。

## 2. 技能组机制

`router.config.json` 新增 `groups`，实测生效值：

```json
"groups": {
  "写代码": ["diagnosing-bugs", "tdd", "implement-spec"],
  "改代码": ["diagnosing-bugs", "tdd", "implement-spec"]
}
```

- 归一化：`config.js` 的 `normalizeConfig` 接受 `groups`，非法项回落成 `{}`，绝不让配置错误炸掉 pre-step（与既有坏值策略一致）。
- 匹配口径：组名走 `flatten()`（去标点、小写、只留 `0-9a-z` + CJK）。「写代码」= 三个连续汉字，只有句子里真的连着出现才命中，因此「重写代码注释」也会命中——已知过宽边界。
- 命中后**不走单技能打分**、也不受 `maxPerTurn: 1` 约束，一次性把组内每个技能的 SKILL.md 全文注入。
- 取技能用 `ctx.skills.get(name)`，**不看 catalog**。所以 `disable-model-invocation: true` 的 `implement-spec`（不在 catalog、模型看不见也路由不到，但打 `/implement-spec` 能加载）也能被组注入拿到——这正是「平时不占地方、要的时候必须到」的用法。
- 跳过规则与其他路径一致：用户已用 `/技能名` 手势打过的跳过；同会话同 hash 已注入过的跳过；组内某个技能 `get` 拿不到则静默跳过，不整组失败。
- 日志：`decision: "inject-group"`、`reason: "group"`、`skill` 记成 `tdd+implement-spec` 形式；此时 `score/eff/rival/alias` 为 `null`（没走打分）。

## 3. 日志会撒谎：根因是顺序，不是逻辑

现象：用户打了 `/tdd` 手势，`status` 里却出现一条 `inject tdd q=/diagnosing-bugs /tdd /implement-spec`。

根因：`record.decision` 在**早退判据之前**就写好并 `appendHit` 落盘（约 756/757 行「打算注入」），真正的手势拦截在 9 行之后（766 行）才发生。于是**实际没注入，日志却记了 inject**。`state.json` 的 `injected: 2` 才是真值，因为 `Note("injected")` 在拦截之后才调用。

修法：改成 `commit(over)` 闭包，把「落盘 + `runtime.lastDecision` + 返回 decision」绑在一起，每个拦截点用自己的真实结果覆盖 `record` 再提交：

```js
const commit = (over) => { const row = over ? { ...record, ...over } : record;
  appendHit(cfg.logPath, row); runtime.lastDecision = row; return decision; };
if (!verdict.ok) return commit();
if (gestureNames(incoming).has(top.name)) return commit({ decision: "skip", reason: "already-gestured" });
if (cfg.mode === "shadow") return commit();
if (!skill || typeof skill.content !== "string" || !skill.content) return commit({ decision: "skip", reason: "skill-unavailable" });
if (runtime.state.isDuplicate(agent.id, top.name, hash)) return commit({ decision: "skip", reason: "duplicate" });
// 成功路径在 noteTurn 之后提交 inject/hint
```

已删掉那条伪 inject 行（备份 `router-hits.jsonl.bak-fakeinject-<ts>`）。e2e 新增 12b 断言「手势拦截时日志写 skip/already-gestured 而不是 inject」。

配套教训（可复用）：**日志要记录已提交的结果，不能记录打算。** 任何「先写日志、后判早退」的结构都会产出不可归责的假数据，尤其在 `status`/统计直接读日志时会把假的「全文=3」当真。

## 4. distill 预算：probe 的 len=0 不是失败

诊断探针 `maxTokens: 96` 对 reasoning 模型（`deepseek-flash`）不够——预算全被思考吃掉，正文没开始就 `finish={"kind":"stop"}`、返回长度为 0。生产路径 `distill` 用 `maxTokens: 2400`，实测凭真模型产出中文别名：

```
distill: {"ok":true,"aliases":{"caveman":["原始人模式","像原始人说话","原始人语气","野人说话","少废话","别废话","越短越好"]}}
```

`extractJson` 全部解析成功，**自学习闭环打通**，此前「不确定 llm 通不通」的标记作废。

## 5. 委派消息污染的实测确认

之前只做了代码与 mock 测试；重启后实测生效：日志计数 23 → 12，日志里不再出现 `[dsh-mnemon:delegated ...]`；样本采集同样不采委派消息（用例 11/11b/11c）。

## 6. 状态与验收数字

- `e2e2.mjs`：**31 过 / 0 挂**（新增 13 / 13b / 13c / 13d / 13e：组命中注入多个技能、组里有 tdd、组里有 catalog 之外的 implement-spec、每个都是全文、日志记 inject-group）。
- `test.mjs`：**31 过 / 0 挂**。
- 两份代码目录 13 文件 hash 全等（`synced, ALL IDENTICAL (13 files)`），README 11558 B（新增「技能组」整节）。
- 中途一次 `Error: old_string was not found` 属编辑定位失误，重定位后成功，不影响结论。

## 7. 待验与已知边界

1. **`ctx.skills.get("implement-spec")` 真机是否给**——`disable-model-invocation: true` 的技能在 registry 里，但 `get()` 会不会因「不可见所以不给」而拒绝，未实测（e2e 是 mock，`get` 无条件返回）。拿不到就改成直读 `SKILL.md` 兜底。
2. **`status` 尚未显示组信息**——`groups` 只进了 config 与注入逻辑，输出文案没改；不是没生效，是没写显示。有意留到下轮一起补，不为它单独重启。
3. **组名匹配过宽**——「重写代码注释」会命中「写代码」。跑几天看日志里 `inject-group` 的 query 再调。
4. **多手势只拦当前 top**：`gestureNames()` 返回 Set，`has(top.name)` 只判当前第一名。一行打三个手势、top 是其一所以拦住；若 top 换成没打的第四个技能，照样注入。**这是设计如此**（只保证「打过的」不重复注入），若改成「一行里出现任何手势就整轮不注入」需用户确认。
5. `commit()` 重构若漏了某条 return 路径，那一轮会在日志里静默消失（不报错）。验证方式：下一轮真实对话看日志行数是否等于对话轮数。

## 8. 重启后验收命令

```
skill_router(action="probe-llm")   # 期望 finish={"kind":"stop"} 且 返回 非空
skill_router(action="learned")     # 3 条手势样本 + 空别名表
skill_router(action="teach", skill="office-xlsx", phrase="数据表")
skill_router(action="status")      # 阈值行下应有「技能组 2 个」；别名表应显示「24 个技能（手写）+ 1 条学到」
skill_router(action="why", text="帮我写代码")   # 判定应显示走技能组
```

然后自然说一句「帮我写代码，先写测试」，该轮应一次性出现三张技能卡片。
