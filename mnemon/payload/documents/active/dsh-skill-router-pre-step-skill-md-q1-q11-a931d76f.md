---
id: "a931d76f-6c85-4ac6-abc1-c60409311523"
title: "dsh-skill-router 设计共识：pre-step 关键词匹配并注入 SKILL.md（Q1–Q11 决策、护栏与实测依据）"
description: "为“技能从不被自动调用”设计的本地插件 dsh-skill-router 的方案共识：通道强度、目录取数、匹配引擎、可选范围、去重配额、护栏观测、目录同步与手动新增技能识别，含 7+4 题取舍、代码落点与三条未验证风险。承接 4d600b1b 的机制实测。"
status: "active"
created_at: "2026-11-15T09:33:49.367Z"
updated_at: "2026-11-15T09:33:49.367Z"
content_hash: "0ff3cdad56ae889208a36adc24c5fb18ce3fe3d357091aaa04494c1d9600ac69"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-dc111793-cd36-42a3-a240-bc383d093452"
memory_body_ids:
  []
---

# dsh-skill-router：把“关键词→技能”补成插件

承接 [`4d600b1b`](documents/active/dsh-skill-name-4d600b1b.md)（实测：DSH 无自动触发，只有 `/技能名` 手势注入 + 模型自觉调 `skill` 工具）。本文记录的是 **grilling 设计树收敛出的方案共识**，尚未落地任何代码——用户明确“先不要动”，要切“创造模式”后才执行。

## 根因（实测证据，勿重复调查）

- 唯一自动通道：`@deepseek-ai/dsh-tool-skill/lib/index.js:896-930`，在 `agent/pre-step` 里把 SKILL.md 全文当 user message 注入（`source.kind = "skill-invocation"`），等价于用户手打 `/name`。
- `:931-964` 另有一个 pre-step 钩子只注入技能目录，并靠 `history.visibleDigest === digest` 去重。
- 目录瘦身实测：1117 个会话、45392 行、4041 次 tool/call，仅 23 个技能被调用过、累计 40 次；历史 catalog 出现过 116 个不同技能名。结论是“目录过大 + 描述不匹配日常任务”，不是模型懒。

## 已定决策（用户已答）

| 题 | 决定 | 关键理由 / 代价 |
|---|---|---|
| 通道强度 | (c) 三档：高分硬注入全文、中分只塞一行提示、`mode: shadow` 只记日志 | 软提示就是现状，catalog 已在上下文里照样不被用，核心档必须硬注入；影子档用真实流量校准阈值 |
| 目录取数 | (c) 优先宿主 registry，拿不到回落自扫 | 自扫须覆盖 5 处来源；**硬约束：能被注入的技能必须存在于宿主 catalog，否则模型没有加载入口** |
| 匹配引擎 | (a) 纯本地打分（描述 token + IDF + 中文别名表 + 绝对阈值 + 与次高者倍差） | 每轮调小模型有延迟/凭据/超时卡死/不可复现问题；打分器做成可替换接口 `judge(candidates, text)`，日后接级联不用改架构 |
| 可选范围 | (a) 当前可见约 24 条，显式拉黑 oh-story vendor 与 office 子技能目录 | `disable-model-invocation` 是用户明确的退出信号，插件必须尊重，否则瘦身被一轮推翻；oh-story 37 条描述高度同质，中文极易误触 |
| 去重配额 | (a)+(c)：键为「会话 + 技能」，每轮最多注入 1 个，注入前先扫历史已有 `skill-invocation` 同名则跳过 | 否则同话题连续多轮重复塞 SKILL.md，token 爆炸且模型每轮被重置回流程第一步 |
| 护栏观测 | (a) pre-step 全程 try/catch + 命中 jsonl + 阈值/白名单/mode 外置配置 + 影子档 | pre-step 抛错会直接毁掉整轮对话，不可接受 |
| 本会话边界 | (a) 只到设计共识 + 文件清单，确认后另起一轮写码 | 装进 profile 必须完全重启 DSH，会打断当前会话 |

## 用户追加的两条需求

1. **技能更新后插件同步更新** → 选“每轮 stat 全部文件（mtime+size 指纹），变了才重读”，不用 TTL（改完最多晚 30s，用户会以为坏了），不用 `fs.watch`（Windows 深目录/多进程写不可靠、句柄泄漏、重启要重挂）。85 个文件 stat 约几毫秒。
2. **手动添加技能后能被扫到** → 存在绕不过的硬限制：**插件自己扫到 ≠ 宿主已注册**。正确形态是每轮比对「磁盘集合 vs catalog 集合」，对“磁盘有、catalog 没有”记 `pending-registration` 并在状态里告警“N 个技能已落盘但未注册，重启后生效”，绝不假装能用。宿主是否热扫待查。

## 建议追加的功能（按性价比）

1. **注入内容带固定前缀**（必做，零成本）：开头 `[skill-router] 已自动加载技能 X（命中分 0.83）`——界面会显示成“用户说的”，不加前缀用户会误以为自己说过；模型也能区分机器注入与用户命令。
2. **去重键带 SKILL.md hash**（必做）：否则改了技能本会话仍沿用旧内容，是最难查的 bug。
3. **`/router` 诊断三件套**：`status`（扫到 N / 可见 M / 配置路径 / 日志路径 / 最近 5 次命中）、`why`（上轮为何未命中或命中了谁、次高多少）、`on|off`。强制通道不用另造，原生 `/技能名` 就是。
4. **首次启动自检行**：`[skill-router] skills=24 visible=24 mode=shadow threshold=0.62`。
5. **注入后是否被采纳的追踪**（可缓）：区分“匹配错”与“匹配对但模型不听话”，判断只能启发式、有噪音。
6. **暂缓**：负反馈学习（标注接口模糊，标错污染分数）、按 workspace 分域（配置复杂度翻倍）。

## 待定（已给推荐，等用户答复）

- **Q8 目录同步**：(a) 每轮 stat 指纹 → 推荐，理由同上。
- **Q9 改过技能后是否允许重注**：(b) 去重键带 hash，文件变了允许重注一次 → 推荐，是需求①的直接后果。
- **Q10 是否做 `/router`**：(a) 做三件套 → 推荐；实现依赖“插件能否注册斜杠命令”，注册不了就退化为配置文件 + 日志。
- **Q11 负反馈现在做**：(b) 先不做，靠影子数据人工调参。

## 架构骨架（切模式后照此实现）

```
C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/
  index.js        ctx.on("agent/pre-step", ...)   // 同 @deepseek-ai/dsh-tool-skill 的钩子位置
  match.json      // 每条技能的中文触发词补丁，不改原 SKILL.md
  router.json     // 阈值 / 白名单 / 黑名单 / mode
```

- 取当轮用户输入（`step.messages` 最后一条 user text）。
- 与可见技能 `name + description` 做 token 重合打分（中英混合先切词），分数 ≥ 阈值且高于次高者 1.5 倍才算命中。
- 命中后读 SKILL.md 全文，按 `source.kind = "skill-invocation"` 通道注入 user message，模型看到的内容与手打 `/name` 完全一致。
- 命中日志：`C:/Users/XYD/.dsh/skills-manager/router-hits.jsonl`（时间、输入摘要、候选分、最终决定），验收即“命中数 vs 真实 skill 调用数”。
- 安装/生效：写 → `node --check` → `dsh plugin add link:` 注册 → **完全重启 DSH** → 影子档跑一轮看日志。

## 三条未验证风险（用户已知，勿当结论）

1. **外部插件能否注册同名 `agent/pre-step` 钩子**未验证；钩子名对（`dsh-tool-skill` 就这么用），但那是插件私有注册。切模式后第一步就试注册，失败立刻报。
2. **注入是否被 `history.visibleDigest === digest` 去重挡掉**未验证；若注入被合进同一 digest，第二次不生效。
3. **中文输入对英文描述命中率低**：`file-organizer` 描述全英文，“帮我整理下载文件夹”靠 token 重合几乎打不中——这正是旧 `skills-router` 被废弃的原因；缓解靠 `match.json` 触发词表。

## 相关环境事实（设计依赖）

- 技能 5 处来源：`~/.dsh/skills`（20）、`~/.agents/skills`（1）、`dsh-mattpocock-skills-deck/bundled-skills`（27，支持 `disable-model-invocation`，provider 在 `lib/bootstrap.js:113-116`）、`dsh-agnes-studio/vendor/oh-story/*`（37，provider 硬编码 `modelInvocable: true`，原 `:355/:391/:413`）、`resources/runtime/office-skills`（7，`@deepseek-ai/dsh-skill-office/lib/index.js:68-71` 硬编码）。
- filesystem provider 读 frontmatter：`@deepseek-ai/dsh-skill-filesystem/lib/index.js:864-870`，`:866` 取 `disable-model-invocation`，`:870` `modelInvocable: disableModelInvocation !== true`。
- 瘦身产物：`prune-catalog.mjs`（KEEP 白名单 26 条，54 个技能改写为手动调用，`.bak-catalog-prune` 备份）、`prune-report.json`、统计脚本 `scan-skill-usage.mjs` + `skill-usage.json`，均在 `C:/Users/XYD/.dsh/skills-manager/`；`patch-oh-story-invocation.mjs` 待运行。
