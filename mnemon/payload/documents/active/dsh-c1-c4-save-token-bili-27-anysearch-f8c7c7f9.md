---
id: "f8c7c7f9-9a9d-4e27-a56a-1f2322718a1e"
title: "DSH 插件冲突审计运行时复核：C1–C4 证伪记录（save-token 不存在 / bili 闸门不匹配 / 27 技能字节相同 / 搜索同为 anysearch）"
description: "对 6a222360 静态审计中 4 条高风险项的运行时复核：C1 save-token 未安装、C2 bili 闸门按精确包名且白名单不含 preset-super-code、C3 27 个同名技能 MD5 相同、C4 两条搜索路径同落 179.255.102.224；附可复现验证方法与静态→运行时的三条前置纪律。"
status: "active"
created_at: "2026-12-07T14:26:12.956Z"
updated_at: "2026-12-07T14:26:12.956Z"
content_hash: "a707629a3a4aecde457e9ed8f57f02f2b2aefb3ad34b227256cf84c912997382"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-78105646-a18e-4655-a467-9d1aa9404b2f"
memory_body_ids:
  []
---

# DSH 插件冲突审计的运行时复核：C1–C4 三条「高风险」全部被证伪

承接文档 `6a222360-a523-44ae-a058-89cd70a3a679`（33 个第三方插件静态冲突审计，C1–C12）。用户要求「把高风险项真的跑一遍验证」，复核结果：**静态推断的 4 条高风险，实测 3 条不成立、1 条降级为死配置**。本文记录可复现的验证方法与原始证据，供后续审计不要再重复同样的误判。

## 0. 结论总表

| 项 | 原判 | 实测 | 关键证据 |
|---|---|---|---|
| C1 压缩治理链三方接管（bili / save-token / dsh-context） | 高 | **作废** | `dsh-plugin-save-token` 在本机不存在 |
| C2 compaction 顶层禁用 + preset 内重挂 → 两套竞争 | 高 | **作废** | bili 闸门按精确包名匹配，且白名单不含 `preset-super-code` |
| C3 27 个 mattpocock 技能双 provider 同名 | 高 | **降为冗余** | 27 个 SKILL.md 字节完全相同 |
| C4 web searchProvider/fetchProvider 被 anysearch patch 覆盖 | 中 | **功能统一，仅剩死配置** | 两条调用路径都落到同一 IP |

## 1. 复核方法（可复现）

- 存在性：在 `C:\\Users\\XYD\\.dsh\\profiles\\desktop` 的 `package.json`、`node_modules` 全树、`cordis.patch.yml` 全文三处搜 `save-token` / `searchProvider` / `fetchProvider`。
- 技能一致性：对每个同名技能目录的 `SKILL.md` 取文件长度 + MD5 比较（不打补丁、不改文件）。
- 源码语义：直接读 `billion-context/dist/chunks/bili-NO2DZWOB.js` 中 `countCompactionRows` / `disableBasicCompaction` / `DSH_WEB_PRESET_IDS` 的函数体，而不是读 README。
- 网络层对账：采样 443 端口连接并做进程归属，再用「不调用时的基线」与「调用时」做同 IP 命中次数对照。
- 路由实际行为：统计 `C:\\Users\\XYD\\.dsh\\skills-manager\\router-hits.jsonl` 中 score 与 rival 并列的条目及其 decision。

## 2. C1 作废：save-token 根本不存在

`dsh-plugin-save-token` 在 profile 的 `package.json`、`node_modules`、`cordis.patch.yml` 三处**零命中**。原文档里「三方接管」的其中一方是把包名写进了结论而没有验证安装状态。教训：**先证明包存在，再讨论它与谁冲突**。

## 3. C2 作废：bili 压缩闸门认不出 super-code 的 compaction

`billion-context/dist/chunks/bili-NO2DZWOB.js` 核心代码：

```js
var DSH_COMPACTION_BASIC_PACKAGE="@deepseek-ai/dsh-compaction-basic";
var DSH_COMMAND_COMPACT_PACKAGE="@deepseek-ai/dsh-command-compact";
var DSH_WEB_PRESET_IDS=["preset-standard","preset-ptc","preset-minimal","preset-cordis"];
function countCompactionRows(rows){let n=0;for(const row of rows){if(row===null||typeof row!=="object")continue;const r=row;if(r.name===DSH_COMPACTION_BASIC_PACKAGE||r.name===DSH_COMMAND_COMPACT_PACKAGE)n+=1;else if(r.group&&Array.isArray(r.config))n+=countCompactionRows(r.config)}return n}
function disableBasicCompaction(rows){return rows.map(row=>{...if(r.name===DSH_COMPACTION_BASIC_PACKAGE||r.name===DSH_COMMAND_COMPACT_PACKAGE){return{...r,disabled:true}}...})}
```

两个致命点：

1. 只按**精确包名**识别。而 `preset-super-code` 里写的是 `name: dsh-super-code/compaction`（`cordis.patch.yml` 三处 L259 / L358 / L420），名字对不上，闸门不会碰这一行。
2. `DSH_WEB_PRESET_IDS` 只覆盖 `standard / ptc / minimal / cordis`，**没有 `preset-super-code`**，所以 `compactionDisablePatchRows()` 也不会给它注入 `inject: [biliBasicCompactionPolicy]`。

两边各在自己 `isolate: {compaction: true}` 的 scope 里运行，互不可见，不构成竞争。附带发现的真实瑕疵（非冲突）：`preset-super-code` 在 `cordis.patch.yml` 被定义三次 —— L239（`presetVersion: 0.4.1`）、L337（英文文案 0.4.1）、L400（`presetVersion: 0.4.2`），后覆盖前，前两份是死配置。

另一个可复用告警文案（同文件 `hostPlaneOverrideLostWarning`）：若后续 patch 层整块替换了 `compaction-basic` 行，`auto` 会回落默认 true 让 dsh 原生自动压缩重新武装；修法是在**最后**一层触碰该行的 patch 里重述 `auto: false`，或彻底移除该 override。

## 4. C3 降为冗余：27 个同名技能字节完全相同

`dsh-mattpocock-skills-deck` 与 `dsh-super-code/lib/.../mattpocock/skills` 各有 27 个同名技能（ask-matt, code-review, codebase-design, diagnosing-bugs, domain-modeling, grill-me, grill-with-docs, grilling, handoff, implement, implement-spec, improve-codebase-architecture, pr, prototype, research, retro, setup-matt-pocock-skills, tdd, teach, to-questionnaire, to-spec, to-tickets, triage, wait-what, wayfinder, wizard, writing-for-agents）。抽样比对：

```
code-review  deck=6721B/338C5015  sc=6721B/338C5015  identical=True
grilling     deck=2077B/431EB49C  sc=2077B/431EB49C  identical=True
tdd          deck=3629B/4AA4D7D7  sc=3629B/4AA4D7D7  identical=True
```

同一批文件被两个插件各放一份，无行为分叉；实测 `skill {name:"code-review"}` 加载 deck 那份并正常返回全文。

## 5. C4 降级：搜索 provider 本来就都是 anysearch

anysearch 的 patch 直接改写 `web` 配置为 `searchProvider: anysearch` / `fetchProvider: anysearch`，而 profile 的 patch 里**没有任何** `searchProvider`/`fetchProvider` 覆盖（全文 grep 零命中）。网络层对账：

```
BASELINE(不调用)        anysearch_ip=0
anysearch_search 调用 → anysearch_ip=19 次  22:20:24~22:20:30
web_search       调用 → anysearch_ip=18 次  22:21:08~22:21:13
```

两条路都落在 `179.255.102.224`。「设置界面显示 A、实际跑 B」不成立——跑的本来就是 A。残留问题仅是官方 web 包仍挂 `enabled: true` 的死配置。

## 6. 同步修正：技能路由「抢注」是误读

`router-hits.jsonl` 中 8 例 score 与 rival **并列**的条目，decision 全部是 `skip`（低于阈值），即路由器并未抢占，而是并列后主动放弃。原文档把「并列」当成「抢注」。该文件真实存在路径是 `C:\\Users\\XYD\\.dsh\\skills-manager\\router-hits.jsonl`（含 `.bak-*` 若干历史副本），不是 `.dsh` 根目录。

## 7. 已比对但确认 0 冲突的维度（沿用并复核）

工具名 92 个 0 重复；命令名（`acp` / `acp-cache` / `enhance` / `deep-ptc-sleep` / `deep-ptc-reset-tools`）0 重复；侧栏与输入框插槽有堆叠无覆盖；事件钩子（`tools/pre|post-execute`、`llm/stream`）多方并存；HTTP 路由按 `/sidebar/*`、`/dsh-market/*`、`/prompt-enhance/*` 命名空间隔离；MCP server 两个且 serverName 不同。

## 8. 仍未验证（下一轮不要凭猜下结论）

- 设置页「网络搜索」面板是否存在：`@deepseek-ai/ui-settings-web-search` 不在 `node_modules`，可能在 `app.asar` 内；本地 `http://127.0.0.1:59384/api/settings` 返回 401。需要从 `app.asar` 抠包确认。
- `sidebar.panellist` 5 个注册者的界面上是否拥挤：只能靠截图判定。

## 9. 方法论教训

静态读配置 + 读源码只能证明「声明层可能冲突」，不能证明「运行时确实冲突」。三条硬性前置：

1. 声称某包参与冲突前，先证明包**已安装且已挂载**（package.json / node_modules / patch 三处命中）。
2. 声称闸门/守卫关得住某个插件前，先读守卫的**匹配条件**（精确包名？白名单？），再看目标插件的实际声明是否匹配。
3. 声称「同名即冲突」前，先比字节（长度 + MD5）；同一批文件被重复注册是冗余而非分叉。
