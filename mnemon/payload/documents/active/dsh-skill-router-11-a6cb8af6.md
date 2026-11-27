---
id: "a6cb8af6-b044-4b44-bf22-f84a46e6a6f5"
title: "dsh-skill-router 技能分类页搜索框：四字段检索契约 + 11 条测试（附注入顺序结论）"
description: "记录技能分类页新增搜索框的落点、检索契约（四字段、trim 语义、先搜索后分类、两态计数）、11 条测试与两条防回退断言、21 文件部署与重启要求；并附同轮澄清的「场景多技能注入无先后队列」结论与日志证据。承接 ab47da64（分类设计契约）、7635755e（注入重注入与翻译故障）。"
status: "active"
created_at: "2026-11-25T12:45:17.567Z"
updated_at: "2026-11-25T12:45:17.567Z"
content_hash: "ab047099e4a20405a332b7265e54f68f44582cd94c84df9f9287ef17e543eb91"
source_paths:
  - "_router_test/search.test.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-review-v1-2b9deb57-027f-4213-a944-1ca98b4fd2b4"
memory_body_ids:
  []
---

# 技能分类页搜索框：实现契约 + 测试

承接 [`ab47da64`](ab47da64-df7b-4f79-9ea7-dbd54908850b)（技能分类 categories.json 设计契约）、[`7635755e`](7635755e-c11d-4907-a5bb-fe505e5b3b6e)（注入正文失效与分类翻译故障）。

## 1. 需求与落点

用户要求：「给这个场景加个搜索框能搜索技能的。位置你自己定。」

- 落点：技能分类页 `CategoriesPage`（`lib/client.js`），不是别名页 `AliasesPage`（后者已有「筛技能名…」的单字段过滤，早于本次改动）。
- 位置：**分类胶囊行（`.sr-cat-bar`）下方、技能表格上方**，容器 `.sr-cat-search`。
- placeholder 明写四个可搜字段：`搜技能名 / 作用 / 翻译 / 分类…`。

## 2. 检索契约（真正的设计点）

| 项 | 约定 |
|---|---|
| 状态 | `const [q, setQ] = useState("")`（约 1825 行），与既有 `filter`（分类胶囊）互不覆盖 |
| 归一化 | `const needle = q.trim().toLowerCase()`（约 1937 行） |
| 命中的四字段 | `name`、`description`、`text`（中文翻译正文）、`categories`（数组需展开/拼接后匹配） |
| 计算顺序 | 先由 `q` 算 `matched`，再由 `filter` 在 `matched` 上筛，得到 `shown` |
| 计数 | 两态：`q === ""` 显示「N 个技能」；有搜索词显示「匹配 N / M」 |
| 清空 | 「清空」按钮只在 `q !== ""` 时渲染 |
| 窄屏 | `data-narrow="1"` 时输入框占满一整行（CSS `.sr-cat-search`） |

两条**必须守住**的语义（写测试就是为了锁它们）：

1. `needle` 必须是 `q.trim().toLowerCase()`，不能是 `q.toLowerCase()`。否则只打一个空格就把列表筛空，用户会以为数据没了。
2. `shown` 必须基于 `matched`，不能直接引用 `rows`。否则搜索被分类胶囊筛选覆盖（点「编程」时搜索词形同无效）。

与胶囊的关系是**叠加**：点「编程」→ 只剩编程；再搜 `ppt` → 只在编程里找；清空搜索 → 回到整个编程分类。

## 3. 测试与验证

- 新增 `_router_test/search.test.mjs`，11 条断言全过，覆盖：`q/setQ` 存在、`trim + toLowerCase`、空搜索词直通不额外造数组、四字段都参与匹配、`categories` 数组展开、`.sr-cat-search` 容器存在、placeholder 点名四字段、清空按钮条件渲染、两态计数、搜索先于分类筛选（`matched` 在 `shown` 之前）、CSS 含 `.sr-cat-search` 且窄屏占满整行。
- 全量回归：21 个套件、429 项，**失败套件 0**（`test.mjs` 失败 0 / 31；`e2e2.mjs` 39 过 / 0 挂；`search.test.mjs` 11 ok）。

## 4. 部署与生效

- 同步 21 个文件，写入 21，hash 相同 21。
- 六个配置路径（logPath / statePath / learnPath / sceneFile / categoryFile / groupFile）复核**全空** → 落回 `~/.dsh/skills-manager/`，测试不会污染线上数据。
- 本次只改 `lib/client.js`（渲染层），**重启一次**即可看到，无需其它步骤。

## 5. 同轮澄清：多技能注入没有先后队列

用户连问两次：同时注入 10 个技能时，模型是否自己决定先用哪个。结论（本轮实际行为）：

- 插件把命中技能正文**并列**拼进 `messages`（`makeInjection` 构造，组装点约 1286 / 1374 / 1462 / 1516 行），**不排序、不建队列、不做冲突仲裁**。
- 技能之间的顺序由三样东西决定：①用户当下这句话（权重最大，点名「先按 tdd」最有效）；②技能正文自带的硬规矩（如 `tdd` 先写失败测试、`diagnosing-bugs` 先建反馈环、`implement-spec` 先读 spec，冲突时模型自行调和）；③位置（越靠后注意力略高，属 LLM 通用倾向，本系统未实测，弱影响）。
- 代价：10 份约 7000~10000 token，真正起作用通常 2~3 个。提升确定性的手段依次为：话里点明顺序 > 场景只留 3~4 个技能 > 调场景列表顺序。
- 现场证据（上一轮日志）：`{"decision":"inject-scene","scene":"写代码","skill":"diagnosing-bugs+tdd+implement-spec+browser-skill+diagnosing-superpowers+implement+openspec-apply-change","groups":"improve-codebase-architecture+codebase-design+domain-modeling","groupVia":"重构"}`——「写代码」场景 7 个技能的既有顺序即 `diagnosing-bugs, tdd, implement-spec, browser-skill, diagnosing-superpowers, implement, openspec-apply-change`。
