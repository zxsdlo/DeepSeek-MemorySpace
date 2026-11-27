---
id: "e65d580d-557e-4592-8bce-7baa5cda1117"
title: "dsh-skill-router 场景锁定 pill 设计定案（Q1–Q7）与输入区 slot / agent-pre-step 挂载事实"
description: "技能路由插件新增「输入区场景 pill」的设计定案：按会话锁定场景、锁定后关闭漏判回收、弹窗与面板呈现；附实测的 conversation.input.left/dock slot 元数据、client 插件注册范式与 agent/pre-step waterfall payload 结构。"
status: "active"
created_at: "2026-11-21T11:30:11.518Z"
updated_at: "2026-11-21T11:30:11.518Z"
content_hash: "fcedc8906551623c86966e977072ced94b6556344750e8c8eb756f3334481c5d"
source_paths:
  - "dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts"
  - "dsh/node_modules/@deepseek-ai/dsh-agent-loop/lib/index.js"
  - "dsh/node_modules/@deepseek-ai/dsh-session/lib/index.js"
session_ids:
  - "mnemon-review-v1-ade9300c-86e0-432f-a298-c740c706490a"
memory_body_ids:
  []
---

# 场景锁定 pill：设计定案（Q1–Q7）+ 落地事实

承接 [`dsh-skill-router-pre-step-skill-md-q1-q11-a931d76f`](documents/active/dsh-skill-router-pre-step-skill-md-q1-q11-a931d76f.md)（打分注入 Q1–Q11 设计共识）、[`65b5146b`](documents/active/dsh-skill-router-8-31-16-65b5146b.md)（8 文件实现落地）、[`3cd82fad`](documents/active/dsh-skill-router-archify-scenes-json-3cd82fad.md)（重启后验收与 scenes.json 契约）。本篇只记**新增的输入区「场景」pill**这一层：位置、交互、锁定语义，以及为它做的源码侦察结论。

## 1. 目标

在输入框工具行加一个紧凑开关，让用户**手动指定本会话技能场景**，覆盖自动打分的选择；不想指定时退回自动。定位与「AI 控制电脑」pill 同级 —— 两者都是同一类「输入区开关」。

## 2. Q1–Q7 定案

| 编号 | 问题 | 定案 | 理由 |
|---|---|---|---|
| Q1 | 按钮形态 | 照 `windows-mcp` 的 pill：28px 高、13px/500、无边框无底色、仅 hover 浮起、只用 `--dsw-*` 主题 token | 同一个 slot 里两个控件形态不一致很突兀，且二者是同一类控件 |
| Q2 | 弹窗位置 | 贴 pill **正上方**浮层，不用居中 Modal | 选场景是轻操作；Modal 会遮住正在输入的文字，而 `conversation.input.dock` 已在上方挂面板，浮层不抢焦点 |
| Q3 | 选中场景后的行为 | **B：锁定场景为本轮必命中，其余判定照旧**（场景 + 小组 + 别名仍可补充） | A（强制注入全部技能）会在问天气时灌 7 份正文；C（仅排序）等于没变。B 准确表达「我现在干这件事」 |
| Q4 | 锁定粒度 | **按会话**，切会话即回自动 | 一个会话在调插件本身，下一个会话可能要写 PPT；pill 所在 slot 本身就是 `scope: session` |
| Q5 | 锁定后漏判回收 | **关闭**（那条会调模型的兜底，每会话封顶 6 次） | 用户已亲手声明场景，再让模型猜一遍是重复花钱，且猜出的场景会与锁定冲突 |
| Q6 | 弹窗内容 | 三列：场景名 + 挂载技能数 + 命中次数（与面板场景页对齐） | 选「现在最该用的场景」时，命中次数说明该场景平时是否真在用 |
| Q7 | 面板联动 | 「概览」加一行「本会话锁定：写代码」，未锁定显示「自动」 | pill 只有 20 来字宽，锁定内容只能靠悬停看；面板是查状态处，一行成本极低 |

## 3. 源码侦察结论（可直接复用的 API 事实）

### 3.1 输入区 slot

- `conversation.input.left`：`kind: list`、`scope: session`，是**紧凑左侧控件**的官方座位（权限 pill 旁边），不挤占 model selector。
- 同 slot 已占用者：`dsh-windows-mcp` 的 `id: windows-mcp-computer-use`，`order: 24`（实现里 `ENTRY_ORDER = 24`，注册 `label: () => copy().pillLabel`、`inject: sessionId => ({ sessionId })`）。
- 其他相关座位：`conversation.input.right`（list/session）、`conversation.input.dock`（list/session，`todo` order 0、`queue` order 20，用于往上挂面板）、`conversation.input.plan` / `.permission` / `.model`（single/session-maybe）。
- `inject(sessionId)` 拿到的会话 id 与 host 端 `agent/pre-step` 里的 `payload.agent.session.id` 是同一个值（均为 `SessionId` 类型），因此「按会话固定场景」在两端天然对齐。

### 3.2 `agent/pre-step` 钩子

- 它是 **waterfall**：`dispatch.waterfall("agent/pre-step", payload, fallback)`。
- payload 结构（从 `dsh-agent-loop` 的 `Agent.preStep` 实读）：`{ messages, ...position(含 turn/step), signal, modelSelection }`；handler 侧实际按 `{ agent, messages, signal, turn }` 解构，说明 host 在调用链上补了 `agent`。
- 返回 `{ kind: "enter", messages }` 继续，`{ kind: "reject" }` 中止本轮；默认 fallback 会把渲染后的上下文段拼进 messages。
- 结论：场景锁定的判定点就是 handler 里读 `payload.agent.session.id` → 查 per-session 锁定 → 命中则直接注入该场景技能、跳过模型兜底。

### 3.3 客户端插件范式（照 `dsh-windows-mcp/lib/client.js`）

```js
window.__ModuleLoader__.load({
  id: "PACKAGE_ID",
  factory: function (require) {
    var React = require("react");
    var inject = ["slots"];                 // 只声明确定存在的服务
    function apply(ctx) {
      ctx.slots.inject(SLOT_NAME, function () {
        return ctx.slots.register(
          { name: SLOT_NAME, id: ENTRY_ID, order: ENTRY_ORDER,
            label: function () { return copy().pillLabel; },
            inject: function (sessionId) { return { sessionId: sessionId }; } },
          function SlotComponent(props) { /* pill + 浮层宿主 */ },
        );
      });
    }
  },
});
```

三条硬纪律（沿用现有 pill）：注册失败必须 try/catch 吞掉，绝不让输入框整行挂掉；状态显示宿主返回的真实值，写入失败要回滚并在 tooltip 说明；颜色只用 `--dsw-*`，不写死 hex。

## 4. 实现要点

1. 状态：`Map<SessionId, sceneKey>` 常驻内存（会话级，不落盘）；同时暴露给 pill 与面板读取，避免两处状态漂移。
2. pill 文案：未锁定显示「场景：自动」，锁定显示场景名；tooltip 给技能数 / 命中次数。
3. 浮层：绝对定位贴在 pill 上方，`Esc` 关闭；列表项点击 = 设定/切换，再点当前项 = 取消锁定。
4. 与打分的交互：锁定优先于分数；其余补充通道（小组、别名）保留；跳过漏判回收分支。
5. 面板「概览」行：读同一份状态，输出「本会话锁定：X」或「自动」。

## 5. 验收判据

- pill 出现在权限 pill 右侧，窄窗下不与 model selector 抢位、不溢出。
- 锁定「写代码」后，问一个无关问题仍注入该场景技能；解锁后恢复自动打分。
- 锁定期间不出现漏判回收的模型调用（可通过日志/计数确认）。
- 面板概览行与 pill 显示一致；浮层打开时输入框内容与焦点不受影响。
