---
id: "9ea01237-647f-4377-8105-324e7ae5e33f"
title: "DSH credits 消耗归因：workbuddy、claude-code 工具前缀、缓存重算与输出（2026-12-19）"
description: "12-19 workbuddy credits 消耗归因、实测用量、缓存压缩权衡与降耗建议，含不确定项和复查入口。"
status: "archived"
created_at: "2026-12-19T12:22:27.605Z"
updated_at: "2026-12-27T14:16:50.806Z"
content_hash: "5eb80e05976e6edab3df7c79ff6e4d1d224983f5989095f722fd6089f3245cdb"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-37ffbc51-1d5d-4c82-ad89-5d809f7887c1"
memory_body_ids:
  - "default"
---

# DSH 12-19 credits 消耗归因（workbuddy / claude-code）

## 范围与结论

2026-12-19 截至 20:15 的只读用量排查；对象为 `C:\Users\XYD\.dsh\sessions` 与 desktop profile。相关但不同口径的早期调查见 `071e9b51-8220-4e44-bbed-26afdf490ab2`（余额/events/会话 usage 对账）。本次没有修改配置、插件、技能或会话文件。

**主因是计费通道和工作模式抬高每步输入规模，长任务反复携带大上下文，再叠加高权重输出；主会话缓存命中率并不低。** 以下区分历史实测、回归估算与未证实推断，不把 credits 当人民币。

## 实测账本（12-19 截至 20:15）

| 项目 | 3 个主会话 | 14 个 Mnemon 自动子会话 |
|---|---:|---:|
| steps（模型请求） | 636 | 20 |
| credits | 249.7 | 24.7 |
| 新输入 credits | 115.2 | 17.2 |
| 缓存读 credits | 57.4 | 0.2 |
| 输出 credits | 77.3 | 7.3 |
| tokens 加权缓存命中率 | 96.1% | 36.7% |

合计 274.4 credits；全口径新输入 48%、输出 31%、缓存读 21%。Mnemon 占 9.0%，各自动子会话约 1.25–2.92 credits。本次排查自身当时累计约 29.1 credits（含 12-12 旧账）。上述是历史 usage 聚合，不是官方账单结算。

- `a25e056e`「修复侧栏取消固定失效」：528 步、168.1 credits、命中 97.0%；仅第 4 turn 连续 304 步即 88.2 credits。会话上下文从约 78K 增到 160K+；输出 315,273 tokens。
- `88cfea88`「启动慢诊断」：91 步、71.9 credits、命中 91.5%；输出 203,645 tokens。
- 30 个低命中步骤（输入 ≥20K 且命中 <80%）占主会话 636 步的 4.7%，却花 82.1 credits，约主会话 credits 的 33%。整体命中率会掩盖间歇性整段重算的代价。

## 因素与证据

1. **计费通道切换（已证实配置变化，非官方单价结论）**  
   当前 `C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml:4–8` 默认 `provider: workbuddy`、`model: deepseek-v4.1-flash`；12-10 旧备份仍是 `deepseek-account / deepseek-flash`。历史中 `deepseek-account/deepseek-flash` 1109 个会话的 workbuddyCredits 均为 0，`workbuddy/deepseek-v4.1-flash` 86 个会话中 18 个产生 credits。只能说明切换后开始看见 credits，不能从该数据推出订阅实际扣款或人民币换算。目录中该模型 `creditMultiplier: 0.11`、`contextWindow: 1000000`、`maxTokens: 128000`、`defaultEffort: high`（patch 约 :612–625）。

2. **工作模式增加工具前缀与输出倾向（实测工具规模，节省为估算）**  
   `cordis.patch.yml:197–201` 的 `selectedDefault: claude-code`；当天三大户 preset 为 claude-code、effort high。按历史请求头统计：claude-code 平均 129 个工具、定义约 168 KB（140–190 KB）；standard 10 个/11.7 KB，ptc 21 个/28 KB，cordis 16 个/20.8 KB。当天大户首步输入约 75.7K–78.4K tokens、单步约 2.8–3 credits。工具数及体积是实测，字节/token 折算与切轻 preset 能省多少是静态估算；输出质量需实测。127? 不应把估计说成精确值；以会话实测 tools/header 为准。

3. **缓存：总体命中高，但压缩或前缀重写会触发整段重计费**  
   `a25e056e` 有 15 次 compress；压缩后 cacheRead 可重置，step23 `inputTokens=93990, cacheRead=0, credits=3.5`。新 turn 动态工具集变化（例如 125→104、移除 21 个工具及 skill-catalog 更新）可让 72K 级上下文命中降至约 1.7%；短消息也可维持 99–100% 命中。  
   排查会话 `acp_cache` 显示 fold #1 后重付 86.8K tokens、fold #2 已回本；是否 compress 应比较预计后续节省与重计费。部分 cacheRead 骤降发生于普通 pwsh 步骤前，上游 TTL/驱逐/relay/尾部重写等归因不确定。`acp_cache` 的 abort-correlated misses 属相关性；临时日志未匹配到相应 abort 行，不应当成已证实触发原因。

4. **输出高权重**  
   从 637 个有 credits 的步骤拟合出等效权重（R²=0.99998、最大误差约 0.005 credits）：新输入约 0.0363 credits/K token、缓存读约 0.00073/K、输出约 0.145/K。即输出约 4×新输入、约 200×缓存读。该式是历史用量反推，不是官方价目表；`usage.outputTokens` 是否含全部内部思考 token 未由 provider 文档确认。按该式，`a25e056e` 输出约 45.7 credits（其 27%），`88cfea88` 约 29.5（其 41%）；`88cfea88` 单步 #12 输出 10,308 tokens 且新输入 117,017，合计 5.75 credits，#64 输出 22,123 tokens 约 3.95 credits。

5. **技能与插件：次要固定开销和后台任务**  
   技能按目录路由，约 20K chars 的 catalog 会重写；调用时注入全文，例如 diagnosing-superpowers 约 6.9K chars、systematic-debugging 约 9.7K chars。当前 125 个技能，精简目录非主因。  
   `cordis.patch.yml:95–123` 的 Mnemon `idleReview.enabled: true`、`provider: spawn`、`maxPerSession: 30`、`minIntervalMs: 90000`、技能 `evolution: true`。14 个自动子会话出现时间与主会话空闲高度吻合，但无直接触发日志，因果属高概率推断；关闭收益未 A/B。  
   `billion-context` 压缩费用见上。翻译事件走 bing，非模型 token；标题生成有少量请求（样例每会话 2–10 次）。没有对全部 UI 插件逐项计量。

## 可执行建议（均未在本排查中改配置）

1. 新任务新会话；长任务设停止条件并拆分，避免单 turn 连续数百步累积上下文。
2. 重任务 A/B `claude-code` → `standard` 或 `ptc`，核对任务质量；降低 reasoning effort 只能试验，不应盲降。
3. 如不需要空闲后台整理，评估关停/降频 Mnemon idle review 与 skills evolution；先备份配置并验证实际生效，别把 24.7 credits/日当作已验证节省。
4. 小膨胀别急 compress，按 FOLD ECONOMICS 的回本阈值决定。
5. 精简不用技能/工具插件；查计费时看 usage 明细与 credits，不将回归权重或 credits 当官方人民币账单。

## 复查入口与证据边界

- 配置：`C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml`；历史备份 `cordis.patch.yml.bak-before-claude-code-env-20261210-223241`。
- 会话数据：`C:\Users\XYD\.dsh\sessions`；分析请求 `request/header`、`assistant/message.usage`、compress、skill-catalog/skill-invocation 事件。
- 临时只读分析脚本（位于 `C:\Users\XYD\AppData\Local\Temp\`，属可丢弃工具，不保证长期保留）：`dsh_usage_creds.js`、`dsh_reset.js`、`dsh_check4.js`、`dsh_more.js`、`dsh_preset.js`。`bili-proxy-18790.log` 只有 64 行、约 13 KB 的局部样本，不能据此排除全部 abort。
- 会话内可用 `acp_cache` 或 detail full 看 GRAND LEDGER、LINE ITEMS、CACHE INVALIDATION、FOLD ECONOMICS；区分 provider-side 未归因、host prompt rewrite 与真实历史重写。
- 证据优先级：成功的历史聚合与 token/credits 明细高于解释性推断；官方 credits↔余额/人民币、Mnemon 实际触发和关闭收益、部分失配的根因均未直接验证。
