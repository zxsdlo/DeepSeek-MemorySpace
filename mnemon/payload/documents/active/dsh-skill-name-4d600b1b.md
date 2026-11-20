---
id: "4d600b1b-61fb-4ba3-8dc4-b8ba1da4ed15"
title: "DSH 技能触发机制实测：无自动触发，只有 /skill-name 手势注入与模型主动调用"
description: "从 dsh-tool-skill/lib/index.js 反查技能被调用的两条路径（SKILL_GESTURE 正则与 pre-step 注入、模型读目录主动调 skill 工具），catalog digest 去重与 500 字符截断，以及\"技能从不被调用\"的四个成因与压缩目录、改写首句、项目指令强制扫描的处置方案。"
status: "active"
created_at: "2026-11-09T05:55:27.361Z"
updated_at: "2026-11-09T05:55:27.361Z"
content_hash: "628e0270b4cb7f2e44f1970ee0ce121f850cd0366749cb7868db0cb600a88859"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-21fe9e66-1910-4ae1-9d65-1e434523d50f"
memory_body_ids:
  []
---

# DSH 技能触发机制实测：没有"自动触发"

## 结论

DSH 的技能系统只有两条被调用路径，不存在基于语义匹配的自动触发器：

1. **用户在输入框打 `/技能名`** —— 唯一的"自动"通道，由插件在 pre-step 阶段把技能全文注入对话。
2. **模型自己看见技能目录后主动调 `skill` 工具** —— 纯自觉，无匹配器、无 hook、无路由器。

技能 `SKILL.md` 描述里写的"触发方式：/xxx、帮我做 xxx"只是写给模型看的自然语言，宿主不解析任何关键字。因此"大部分技能是自动触发的"是误解：它们只是在描述里写了触发词。

## 证据

代码位置（安装态，非源码 checkout）：`D:\DeepSeek Harness\resources\app\dsh\node_modules\@deepseek-ai\dsh-tool-skill\lib\index.js`，1131 行，37,750 字节。下文行号均指该文件。

### 1. `/name` 手势识别

- `SKILL_GESTURE = /(^|\s)\/([a-z0-9]+(?:-[a-z0-9]+)*)(?=\s|$)/g`（:1108）。空白边界定界，第二个 `/` 或非边界字符即断，刻意排除 `/usr/bin` 这类路径与 `5/8` 这类分数。
- `invokedSkillNames(messages)`（:1116-1129）只扫 `message.source.kind === "user"` 的 text block，按首次出现去重；注释明确 "no other source can forge a gesture"。
- 注入流程在 `agent/pre-step` 钩子（:896-930）：`next()` 后取名字 → `ctx.skills.get(name, lookup)` → 过滤 `isUserInvocable` → 用 `createUserMessage({ source: { kind: "skill-invocation", name, form: "instructions" } })` 拼到 decision.messages 尾部，正文由 `renderSkillContent(skill)` 生成。

### 2. 目录下发与去重

- `skill` 工具 schema 在 :787-895，description 强调 "Call it before acting on a task that names or clearly matches a skill in the session skill catalog"；返回 `{name, provider, resourceBase?, content}`。
- 第二个 `agent/pre-step`（:931-964）负责把目录作为 system-reminder 注入：
  - 先检查 `ctx.tools.get(skillTool.name, agent) === skillTool`，不是该注册实例则视为 `{skills: [], complete: true}`（:935-942）——被限制或被同名 shadow 时目录与调用指引一起消失。
  - `digestCatalogEntries(entries, incomplete)` 与 `catalogHistory(agent).visibleDigest` 比对，相同则不重发（:950-954）。
  - 已发布过则用 `renderCatalogUpdate`（"This complete catalog replaces every earlier available-skills list"），否则 `renderCatalogMessage`（:959）。
- `catalogDescription(value, maxLength)`（:1094-1097）压缩空白并在 `DEFAULT_CATALOG_DESCRIPTION_MAX_LENGTH = 500`（:768）处截断加 `...`。**目录里只有描述前 500 字符 —— 第一句就是全部。**
- `Config = z.object({ catalogDescriptionMaxLength: z.number().default(500) })`（:777），`assertPositiveInteger` 要求 ≥ 3（:1098-1100）。

## 为什么模型经常不调用

- **目录太大**：会话 80+ 条摘要，仅在 digest 变化时重发一次；对话越往后目录沉到上下文深处，注意力衰减成背景噪声。
- **描述场景对不上**：重流水线型技能（short-drama / story / video-* / game-* / office-*）假设项目里已有特定文件结构，空目录调进去就报缺前置文件。
- **加载有成本**：一次工具往返 + 数千 token，而 read/grep/bash 往往已能直接干完。
- **被 pinned memory 占位**：每轮强制先加载某几个技能（如 grilling + domain-modeling），加载完产生"技能已处理"的错觉，其余更不会被想起。

## 让它真被调用（按确定性排序）

1. **显式 `/name` 开头**：`/short-drama 继续 EP003`、`/office-xlsx 建表`。代码写死，100% 生效。
2. **压缩目录规模**：80+ 条砍到 20 条以内；超过约 30 条模型命中率明显下降。`~/.dsh/skills` 与插件 bundled 技能要分开统计，可按插件关。
3. **重写 description 首句**：写成"当用户说 X 时用"，不要写能力清单 —— 目录只保留前 500 字符，首句即全部。
4. **写进项目指令**：在 `AGENTS.md` / prompt-inject 里加"任务开始前先扫技能目录，命中必须先 load"。指令权重高于目录摘要。

## 关联文档

- `4cf8e733-5bc0-432b-b5b2-48eacd7db06a`：`disable-model-invocation: true` 使技能只允许用户 `/name` 调用，以及面板开关对 provider-file 技能的停用名单语义 —— 与本文的 `isModelInvocable` / `isUserInvocable` 过滤是同一套可见性控制。
- `f91be7be-4a0e-479d-9fa8-2edf8479107f`：技能换上游后"丢失自动触发"的现象，本文给出机制层解释（触发完全依赖描述文本与用户输入，宿主不解析触发词）。
