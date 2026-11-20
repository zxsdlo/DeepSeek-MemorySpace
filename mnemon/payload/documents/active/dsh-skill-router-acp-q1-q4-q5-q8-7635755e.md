---
id: "7635755e-c11d-4907-a5bb-fe505e5b3b6e"
title: "dsh-skill-router：注入正文到期失效（去重永久化 + ACP 压缩）与分类翻译故障定位，重注入设计 Q1–Q4 已定 / Q5–Q8 待答"
description: "记录 dsh-skill-router 两个真实缺陷的根因与验证证据：①技能正文只注入一次（hash 去重永久 + ACP 压缩吃掉正文），产出「每轮短提示 + 每 10 轮补全文」的重注入设计（Q1–Q4 用户已定，Q5–Q8 已提问未答）；②分类页中文翻译一次都没成功的三层 bug（route 非 null、错误被吞、reasoning 模型 token 被思考吃光）与 maxTokens 8000/三档降级修法。承接 f15f43f3、ab47da64。"
status: "active"
created_at: "2026-11-16T10:55:12.053Z"
updated_at: "2026-11-16T10:55:12.053Z"
content_hash: "748c433274fc4b9e9f64fcffb511c399680a35f70316169e40ee9ef84ea6aee8"
source_paths:
  - "_router_test/translate.rpc.test.mjs"
  - "_router_test/translate.test.mjs"
  - "plugin-sources/dsh-skill-router"
session_ids:
  - "mnemon-run-v1-c9cd5ea7-df35-4473-8f6f-dc227c1ad482"
memory_body_ids:
  []
---

# dsh-skill-router：注入正文失效 + 分类翻译故障

承接 [`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（场景表设计树）、[`ab47da64`](ab47da64-df7b-4f79-9ea7-dbd54908850b)（审计整改 + categories.json 设计）、[`a931d76f`](a931d76f-6c85-4ac6-abc1-c60409311523)（pre-step 注入共识）。本文只记这一轮新出现、可复用的两件事：**技能正文为什么在长会话里等于没注入**，以及**分类页中文翻译为什么一次都没成功**。

## 0. 状态

- 翻译链路已修完并验证：全量 **220 项测试 0 挂**，17 个文件 sha256 全等。**必须重启 DSH**（改的是宿主 `lib/rpc.js`，刷新页面不会重新加载）。
- 重注入功能**尚未动代码**：Q1–Q4 用户答「可以」（全按推荐），Q5–Q8 已提出、checkpoint 结束时未答。

## 1. 问题一：场景技能只注入一次

用户实测：「它按场景调用，但只调用一次，持续工作就不行了」。

注入日志（最近 15 条 inject 类）：

```
13:32:01 inject-scene  场景=写代码  diagnosing-bugs+tdd+implement-spec
（之后 5 小时 19 分钟直到 18:51，一次都没再注入）
stats: {"injected":12,"hinted":0,"considered":32,"corrected":0}
```

### 两层原因（叠加才致命）

1. **去重是永久的**：`isDuplicate(agentId, skill, hash)` 只比对「本会话 + 该技能正文 hash 是否注过」。SKILL.md 不变 → hash 不变 → 永远判重复。当初目的是防止每轮重复塞几千 token，但没留退路。
2. **注入过的正文已被压缩掉**：该会话跑了 60+ 轮，ACP 压缩数十次，13:32 那份 `tdd` / `implement-spec` 正文早已不在上下文里。于是就算不去重，早期内容也留不住。

结论：**长会话里「注入过一次」等于「现在没有」**。

### 体积预算（决定方案取舍的数字）

| 技能 | 字节 | ≈token |
|---|---|---|
| `diagnosing-bugs` | 8664 | 2888 |
| `tdd` | 3629 | 1209 |
| `implement-spec` | 2831 | 943 |
| 三者合计（即 13:32 那次场景注入） | 15124 | **5040** |
| `code-review` / `grilling` / `domain-modeling` | 6721 / 2077 / 3346 | 2240 / 692 / 1115 |

48 份技能：中位 5342 B≈1780 token，平均 7352 B≈2450 token，合计 352919 B≈117639 token，最大一份 `windows-pwsh-sandbox-write-workarounds` 63779 B ≈ **21K token**。

60 轮会话每 10 轮补一次 5040 token ≈ **3 万 token**，相对十万级上下文可忽略 —— 所以「省」不该是主要约束，**覆盖率**才是。

### 三方案对比（曾给用户的 A/B/C）

- A 去重加时间窗 `reInjectAfter`：周期性重注全文；单独用会有窗口盲区。
- B 场景持续命中时每轮补一行 30 token 短提示 `<skill_hint name="tdd" score="0.9">…</skill_hint>`：极省、压缩掉也不心疼，但靠模型自觉去调 `skill` 工具。
- **C = A + B**（已选）：提示衬底 + 全文兜底。

### 已定决策（Q1–Q4，用户答「可以」）

| 问题 | 决策 |
|---|---|
| Q1 补什么形态 | **C**：常态一行提示 + 周期补全文 |
| Q2 什么算「还在干这件事」 | **A**：场景表仍命中即算（不要求动作动词；30 token 提示误报代价远小于漏报） |
| Q3 怎么知道正文不在上下文了 | **B 为主（扫会话看还有没有 `<skill_content name="tdd">`），A 按轮数兜底** |
| Q4 谁决定补 | **C**：自动为主 + 给模型一把钥匙（提示里露面 `skill_router(action="pin", skill="tdd")`） |

**Q3 的 B 分支未验证**：当前会话落盘文件没找到——`sessions/` 下只有旧会话目录，最新 `session.v4.jsonl.zstd` 仅 394 字节、解压 0 KB/5 行、`skill_content` 出现 0 次。因此「扫 `agent.session.surface.nodes` 能否看到被折叠消息」仍是未知，扫不到就只能全靠轮数兜底。

### 待答（Q5–Q8，已提问、checkpoint 结束时无答复）

| 问题 | 推荐 |
|---|---|
| Q5 全文补的轮数窗口 | **10 轮**（均摊 504 token/轮，空窗短） |
| Q6 超大技能（21K token）是否也周期补 | **限 12K token**，超出只给提示不补全文（48 份里中位 1780、最大 21000，差 12 倍） |
| Q7 提示措辞 | **命令式 + 续期入口**：`本会话还在写代码。现在调用 skill 工具重新加载 tdd，然后按它的规矩做。或者调 skill_router(action="pin", skill="tdd") 让我每轮都提醒你。` |
| Q8 开关位置 | **配置 + 面板都放**（`router.config.json` 是底座，面板是快捷方式） |

仍空着的 frontier：补全文时是否同时复制一份到 System 位置（模型对 user/system 消息遵守度不同）；面板是否记录「已注入几次 / 上次补在第几轮」。

### 施工计划（三步）

1. `state.js` 的 `isDuplicate` 加轮次判断，`config.js` 加 `reInjectAfter`（默认 15，推荐值 10）与 `keepHinting: true`。
2. `index.js` handler：去重分支改成「超窗就重注」，另加「已注入但场景仍命中 → 补一行 hint」。
3. 测试三组（窗口到期重注 / 窗口内不重注 / 补 hint 不影响去重计数）→ 跑全量 → 同步两份。

## 2. 问题二：分类页中文翻译一次都没成功

用户问「怎么还没翻译完？」。定位到**三处 bug 叠加，且失败信息全被吞**：

1. **路由判定漏过**：`runtime.route()` 拿不到模型时返回 `{provider: null, model: null}`，不是 `null`；原来写 `if (!llm || !route)` 会被非空对象骗过，然后拿 `provider: null` 去调模型并抛错。
2. **抛错被包成 `{ok:false, error}` 返回**，调用方当返回值处理。
3. **前端吞错**：`.catch(() => {})` + `if (result?.ok && …)`，`ok:false` 什么也不做 → 界面只剩一列「—」，零线索。

修法：

```js
if (!llm) return { ok:false, error:"拿不到 llm 服务，翻译不了", … };
if (!route?.provider || !route?.model) return {
  ok:false,
  error:`拿不到当前模型（provider=${route?.provider ?? "空"} model=${route?.model ?? "空"}）。先随便发一条消息让会话跑起来，再回来点翻译。`,
  …
};
```

```js
.then((result) => {
  if (!result?.ok) { setNotice(`自动翻译没成：${result?.error ?? "原因不明"}`); return; }
  if (Number(result.translated) > 0 || Number(result.direct) > 0) onChanged?.();
})
.catch((error) => { if (alive) setNotice(`自动翻译请求失败：${error?.message ?? error}`); });
```

另加**手动入口**：分类页右上角「翻译没翻的（N）」按钮，一次 8 条，回执「翻好 N 条，抄了 M 条本来就是中文的，还剩 K 条」。自动补全本来每 20 秒试一次、8 条一批。

### 根因二：reasoning 模型把 token 全烧在思考里

修完上面三条后仍显示「拿到 0 字」→ 与早先 `probe-llm` 的 `len=0` 同一症状：`deepseek-flash` 是 reasoning 模型，默认思考档 `max`，`maxTokens: 2400` 全被思考吃掉，正文 0 token。修法：

- `maxTokens: 2400 → 8000`
- 三档依次尝试、任一档成功即停：`{effort:"low", array:true}` → `{effort:undefined, array:true}` → `{effort:undefined, array:false}`（换 content 形状为纯字符串）
- 单次超时 90s → **30s**（最坏三档 90s，按钮不会长期无响应）
- 错误信息带诊断：`模型没吐出能解析的 JSON（拿到 0 字，finish={"kind":"length"}，思考档=low / content=数组，model=deepseek-flash）`

`finish` 的值是判「被截断」还是「完全没输出」的关键。

### 可用参照：distill.js 的成功调用形状

`distillWithLlm(llm, route, items)` 是仓库里已验证能跑通的 llm 用法，翻译模块对齐它：

```js
if (!llm || typeof llm.stream !== "function") return { ok:false, reason:"no-llm" };
if (!route?.provider || !route?.model) return { ok:false, reason:"no-route" };
llm.stream({ provider, model, messages:[{role:"user", content:[{type:"text", text:prompt}]}],
             maxTokens: 2400, temperature: 0.2, signal: ac.signal });
// 逐块读 chunk.type === "text-delta" 取 text，chunk.type === "finish" 取 reason
```

content 形状不对时退回纯字符串 prompt，两种都要能读——测试里因此写了 `promptText(msg)` 同时接受数组与字符串。

## 3. 验证证据与文件落点

- 改的两份宿主文件：`lib/rpc.js`（31757 B）、`lib/client.js`（98926 B），位于 `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\`，另有工作区源目录，需双份同步。
- 测试套件（工作区 `_router_test/`）与结果：`test.mjs 31`、`scenes.test.mjs 23`、`categories.test.mjs 27`、`categories.rpc.test.mjs 21`、`translate.test.mjs 29`、`translate.rpc.test.mjs 24`、`e2e2.mjs 39`、`limit.test.mjs 5`、`layout.test.mjs 21` → **合计 220，0 挂**；同步 17 文件，不一致 0，sha256 全等。
- `translate.rpc.test.mjs` 两条易碎断言：错误文案改成 `/模型|llm/i`（新旧两条分支都要认）；prompt 断言改成同时接受 `content` 数组与字符串。
- **每次改 `lib/rpc.js` 都必须重启 DSH**，刷新页面无效。

## 4. 教训

- 判定「服务不可用」必须逐字段判（`route?.provider && route?.model`），不能判对象真伪。
- 前端 `.catch(() => {})` 等于把排障能力扔掉；失败分支必须把 `error` 显示出来。
- reasoning 模型的 `maxTokens` 预算要按「思考 + 正文」算，2400 在 `effort=max` 下等于 0 输出。
- 去重键只看内容 hash、不看时效，在会被压缩的长会话里必然退化成「一次性注入」。
