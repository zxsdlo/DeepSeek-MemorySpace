---
id: "59df79ab-e245-4bc9-b4ef-9cdb9e83fca9"
title: "Agent Loop Guard 配置为何拦不住 reasoning 退化循环：25 项逐条审计、strictTools 唯一硬闸门与 reasoning-delta 覆盖缺口"
description: "对照 0.3.6 界面 25 个配置项与 guard 源码，解释为何「单回合 150 次工具调用 / 思考块碎片重复」零违规：productive 清零语义、输出守卫只取 type==='text'、stopPatterns 只扫末条 user 消息；给出 strictTools 唯一硬限制及其代价，以及约 20 行 reasoning 覆盖改法的风险点。"
status: "active"
created_at: "2026-11-26T14:16:08.457Z"
updated_at: "2026-11-26T14:16:08.457Z"
content_hash: "7fb848ba488d9988def3daa5cbe2bbd7f53042784f862935e347e310c2773fba"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-25ec8331-f42d-4f22-a1de-2a20369e83b4"
memory_body_ids:
  []
---

# Agent Loop Guard 配置层为何拦不住 reasoning 退化循环

状态：**只读诊断完成，未改任何文件**（等用户在 a/b/c 三方案中选择）。插件 `@goodandready/dsh-agent-loop-guard` v0.3.6，界面预设「平衡」。源码路径均在实现 checkout 下：`@deepseek-ai/dsh-agent-loop-guard/lib/{index.js,guard-state.js,guard-helpers.js,assistant-output-state.js}`；配置落点 `C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml:477-505`。

关联：遥测 403 根因 `54f4868a-c259-4317-b7c6-0944e630c390`；补丁实施面 `1685a158-d727-40ee-9a66-7e1aa535a917`；断链/pnpm 覆盖 `3a3c5e8a-92e8-48cd-b96f-16a9d53ab3ba`；as-built 落地记录 `1b7c1d24-6693-47d0-a369-aee3fc114e2e`。本文只补这些文档都未覆盖的一段：**25 个配置项对该故障是否有效**。

## 1. 故障现象（被测会话实测）

被诊断会话位于 `D:\百度网盘下载文件\DeepSeek Harness的工作区\插件创造`（用户称「思考方式出现退化循环」）。

- 单 turn 21 步（seq 13098–13206，t112），每步 Reason 极短、反复「做。/edit。/做。/GO」；另一 turn 累计 150 次工具调用。
- 全会话统计：tool/result 事件 1619 条；reasoning 块 1729 个（p50=271 字符，max=132,773 字符）；assistant text 合计 170,266 字符；`LOOP_GUARD` 命中 **0 次**。

## 2. 三个根因（源码行号）

1. **`maxToolAttemptsPerTurn`（界面「单回合最大工具尝试次数」=16）名不副实。**
   `guard-state.js:474` 判 `attemptsSinceProgress >= maxToolAttemptsPerTurn`；但 `574-578` 每次 productive 就清零 `attemptsSinceProgress`、`progressEpoch+1`、清空 `repeatGroups`/`exactGroups`/`recentCallSequence`。productive = 有成功结果且指纹/进度令牌变化（`566-570`）。长链探索每步都拿到新结果 → 永远清零 → 不触发。这就是 150 次调用零违规的原因。
2. **输出守卫看不见思考链。**
   `assistant-output-state.js:30-40` 的 `assistantTextFromMessage` 只 `filter(block.type === 'text')`；`index.js:436-455` 只监听 `text-delta`。全库 `grep reasoning` 在 guard 内 0 命中。故 `maxRepeatedAssistantLines/Blocks` 调到 1 也管不到 reasoning 碎片。DSH 侧确实发 `reasoning-delta`（asar 内 33 个文件命中），**不发 `reasoning-start`（0 命中）**。
3. **`stopPatterns` 用途不匹配。**
   `guard-helpers.js:182-202` 的 `hasStopRequest` 只取**最后一条 user 消息**（`msg.source?.kind === 'user' || role === 'user'`），是「用户说停就停」的语义（`index.js:414` 在 `beginTurn` 调用），与助手输出无关。

## 3. 唯一有实质作用的旋钮：strictTools

`guard-state.js:419-420`：

```js
const isStrictTool = this.strictTools.has(String(name));
const maxRepeats = isStrictTool ? this.config.strictToolLimit : this.config.maxCallsPerRepeatGroup;
```

这是全套配置里**唯一**能硬限制「单回合某工具用几次」的地方（其它阈值都被 productive 清零绕开）。机制：名单内工具单回合最多 `strictToolLimit`（当前 2）次，超出直接拒绝并触发 `LOOP_GUARD_REPEAT`。

建议值 `mcp__windows__Screenshot,mcp__windows__Click`（被测会话 t112 正是 Screenshot→Click→Screenshot 连刷，正常核对 2 次够用）。

**代价**：一回合内第 3 次截图/点击被拒，需用户下一轮发话才继续；常在单回合滚屏截图核对会打断。

落点：`cordis.patch.yml:477-505` 加 `strictTools: [...]`，**重启 DSH 生效（不走热加载）**。

其余各项判定：`maxCallsPerRepeatGroup 3→2` 可选（收益有限、会误伤同工具不同参数的正常连用）；`maxToolResultChars 65536` 无需动（实测 1619 条 result：p50=1216、p99=9293、max=21,173，从未触及 32K）；`审计模拟模式` 必须保持未勾（勾了等于关掉拦截）；`交替循环拦截` 判据是工具指纹序列，t112 的 Screenshot→Click→grep→read→edit 长链不是 2–4 步乒乓，触发不了；`单文件读改配额`（3/6/8/12）与 `连续报错熔断 4`、`伪工具调用阈值 3` 在本会话均 0 命中。

## 4. 根治需改代码（约 20 行）

1. `index.js:436-455` 的 `session/event` 增加 `chunk.type === 'reasoning-delta'` 分支。
2. `assistantTextFromMessage` 纳入 `type === 'reasoning'`，或新增独立入口。

**风险点（自检三项）**：
- `updateConfig`（`assistant-output-state.js:50-58`）共用同一字段，直接复用会让 reasoning 与 text 共享阈值 → 正常思考里重复短语会误伤，必须新增独立字段（如 reasoning 阈值 6，不共用 3）。
- 事件名必须用 `reasoning-delta`，`reasoning-start` 不存在。
- `assistant-output-state.js` 仍与 pnpm store 硬链（store-links=1，`plugin-updater.js` 已断链但此文件未断），原地改会污染 store，**必须先断链再改**。

## 5. 未实现需求

「单 turn 步数上限」这类需求插件未实现，无法用配置模拟；`strictTools` 只是替代品，非等价物。
