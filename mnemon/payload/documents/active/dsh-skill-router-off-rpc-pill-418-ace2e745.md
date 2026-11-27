---
id: "ace2e745-c140-443b-90d1-ed5f55cfab12"
title: "dsh-skill-router「禁用」第三态实现交接：off 短路、三态互斥、RPC 与 pill 改动（418 用例全绿）"
description: "场景 pill 在「自动 / 锁定」之外新增「禁用」态的落地记录：按会话落盘的 off 表、index.js 短路点位置与日志语义、setOff/isOff 与「开禁用清锁」的互斥契约、scenesPayload/sceneLockPayload 的 off 字段、client 三态 UI 与 pill 文案三档，以及 lock.test.mjs 新增 10–16 组用例后 418 项全绿的验证结论。"
status: "active"
created_at: "2026-11-24T12:39:16.148Z"
updated_at: "2026-11-24T12:39:16.148Z"
content_hash: "c52433e3e083ffcd81c04d6dd1a175b7037988069aa795d67910fcc87a4a09af"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-59d39514-1627-4930-92da-462e3e597a5c"
memory_body_ids:
  []
---

# dsh-skill-router：新增「禁用」第三态（实现已落地，待重启验收）

承接 [`d226943e`](documents/active/dsh-skill-router-q8-q12-scene-lock-d226943e.md)（Q8–Q12 场景锁定：锁定=圈定技能池）与 [`e65d580d`](documents/active/dsh-skill-router-pill-q1-q7-slot-agent-pre-step-e65d580d.md)（pill 的 slot 挂载与 pre-step payload 事实）。
锁定解决「只在这些场景里挑」；本次新增的「禁用」解决相反方向的需求：**整个会话一次都不注**。

## 1. 需求与三态语义

输入区 pill 从两态（自动 / 锁定）扩到三态，**互斥**：

| 状态 | 点「自动」 | 点「禁用」 | 点场景 |
|---|---|---|---|
| 自动 | 保持 | 变禁用 | 变锁定 |
| 禁用 | 变自动 | 取消禁用 | 变锁定 |
| 锁定 | 变自动 | 变禁用（并清锁） | 增减锁 |

- pill 文案三档：`自动`、`已禁用`（警示/琥珀色，与锁定的品牌色区分）、`写代码` / `写代码 +2`。
- 「禁用」既不清空场景表，也不改分组/别名数据；只是不再为这个会话做任何注入决策。

## 2. 「禁用」到底禁什么（短路范围）

短路点在 `lib/index.js`，位置很关键：**拿到用户原话之后、任何判定与打分之前**。

```js
const offSession = String(agent.session?.id ?? agent.id ?? "");
if (runtime.state.isOff(offSession)) {
  appendHit(cfg.logPath, { ...记录原话..., decision: "skip", reason: "disabled" });
  runtime.state.note("considered");
  return decision;
}
```

被一并挡掉的路径：场景表命中、别名打分、小组匹配、**漏判回收（fallbackJudge）——连模型都不调，一个 token 不花**、场景锁。
因此「禁用」是唯一能让本插件零成本静默的开关，也是排查「为什么这轮没注技能」的第一现场（日志有 `decision:"skip" / reason:"disabled"` 且带原话）。

## 3. 状态层契约（`lib/state.js`）

- `setOff(sessionId, true|false)` / `isOff(sessionId)`，按会话存；空 sessionId 不写；落盘在 `router-state.json` 的 `off` 表，重启不丢。
- **互斥由调用方保证**，不写进 setter：开禁用时由上层顺手清掉场景锁；`setLock` 自身不动 `off`。
  这条被单测 11c 明确钉住（`setLock` 不动 off），避免两个 setter 互相隐式写对方字段。
- 上限/去重沿用锁的既有规则（最多 3 个场景、空数组=解锁并删键），禁用没有类似上限。

## 4. RPC 层（`lib/rpc.js`）

- `scenesPayload` 增带 `off` 与 `lockLimit`（=3），前端一次取全三态，不用再单独问。
- `sceneLockPayload` 接收 `off:true|false`：`true` → 落 off 且清空锁；`false` → 解除禁用并按传入 scenes 上锁；**不传 off → 保持当前的解除状态**（避免「只改场景」把禁用态顺手抹掉）。
- `rpc.__test` 暴露纯函数入口，测试不经过真实 IPC。

## 5. 前端（`lib/client.js`）

- 浮层结构固定顺序：`自动` → `禁用`（带 `.sr-pop-note` 文案「这个会话不注入」）→ 分隔线 → 场景列表。
  「禁用」排在「自动」之后是**被测试断言的**（用例 16b/16c），防止以后被人挪走或改文案。
- pill 禁用态用 `data-on="2"` 独立样式（`--dsw-alias-state-warn-primary`），与锁定的 `data-on="1"` 区分。
- 点「禁用」走 `commit([], true)`，即「清锁 + 置 off」一次提交；点自动走 `commit([], false)`。
- 浮层仍是贴按钮上沿的绝对定位浮层（不是居中 Modal），可拖右下角改尺寸并写 `localStorage`。

## 6. 测试与验证结果

`lock.test.mjs` 在原 32 条基础上追加用例 10–16（共 27 条专测禁用）：
`setOff/isOff` 往返与落盘、空 id 不写、**开禁用清锁**、`setLock` 不动 off、禁用后不注任何技能、**场景名命中也照样不注**、日志 skip/disabled 且带原话、静默时无模型调用、解除后恢复、RPC 三态（off:true / off:false / 不传）、`scenesPayload` 带 off、以及 client 源码中「禁用」位置与文案断言。

一次全量跑：`lock 59 过 / 0 挂`，加上 scenes 23、categories 27、categories.rpc 21、catautofill 18、catautofill.rpc 25、translate 29、translate.rpc 24、autofill 14、limit 5、layout 21、reinject 18、wire 12、groups 18、groups.e2e 17、estimate 6、judge 6、popover 5、test 31、e2e2 39，**合计 418 项全绿**。

## 7. 改动清单与体积（便于判断是否已重建）

| 文件 | 字节数 | 备注 |
|---|---|---|
| `lib/index.js` | 75086 | 插入禁用短路；`SYNTAX OK` |
| `lib/client.js` | 125362 | 三态 UI + `.sr-pop-note` + `data-on="2"` 样式 |
| `lib/rpc.js` | 45389 | off / lockLimit 字段 |
| `lib/state.js` | 9176 | `off` 表 |

一次性补丁脚本（可复跑核对插入位置）：`D:\tmp\sess\patch-index-off.mjs`、`patch-client-off.mjs`、`patch-client-css.mjs`、`patch-lock-test.mjs`。
插件安装位置：`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router`（`lib/` 下，测试直接 import 该路径）。

## 8. 测试卫生与线上数据保护

测试会改写 `router.config.json` 的 `sceneFile/logPath/statePath/learnPath/groupFile/categoryFile`，做法是**先备份原配置、进程 exit 时写回**；跑完复核六个路径均为空串（`logPath/statePath/... = ""`），确认没有把用例数据灌进线上统计。
产物侧核对：21 个文件、写入 21、hash 相同 21，目标目录最后写入时间与源一致。

## 9. 未完成 / 下一步

- 只改了 `lib/index.js` 与 `lib/client.js`（`rpc.js`/`state.js` 同批），**必须重启 DSH** 才生效；重启后判据：点「自动」第二项应为「禁用」，勾上后 pill 变琥珀色 `已禁用`，这一轮日志出现 `skip/disabled` 且无任何 skill-invocation 消息。
- 重启前不要把它当已验证特性对外描述。

## 10. 实现时守住的两条既有经验

1. **日志必须说真话**：`record` 只写「打算怎么处理」，每个拦截点（手势/去重/禁用）用真实结果 `commit(over)` 覆盖，否则会出现「从没发生过的 inject」。
2. **短句不判的例外**：`isTooShort` 之前先看 `lockPeek / scenePeek / matchGroups`，任一命中就不受长度限制——否则「做PPT」「修图」「写代码」这类 2~3 字场景词永远注不进去；锁了场景的会话更该照锁走。
