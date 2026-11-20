---
id: "ab47da64-df7b-4f79-9ea7-dbd54908850b"
title: "dsh-skill-router：12 项审计整改落地（98 测试全过）+ 技能分类（categories.json）设计契约"
description: "记录 dsh-skill-router 插件第二轮审计 12 项整改的真实修法与验证结果（configPath/prune/readLog 缓存/MAX_SCENE_SKILLS=8/死代码清零，31+23+39+5 全过、双份 15 文件一致），以及新增「技能分类」功能的前置实测事实（snapshot 与 frontmatter 均无 category 字段）、Q1–Q7 用户已定决策、三个已识别冲突点与三步施工计划。承接 f15f43f3 设计树、e2c5eb7e 场景落地、3cd82fad 重启验收、64dcabb2 自学习层。"
status: "active"
created_at: "2026-11-15T18:49:48.137Z"
updated_at: "2026-11-15T18:49:48.137Z"
content_hash: "417d6a33be17176c91c65242ff479c5a50c2128e88d300a922e631ce88dad7ea"
source_paths:
  - "_router_test/limit.test.mjs"
  - "_router_test/e2e2.mjs"
  - "_router_test/scenes.test.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-run-v1-2aaf6f15-1bfa-4323-95e4-bbf2b1e97c3c"
memory_body_ids:
  []
---

# dsh-skill-router：12 项审计整改 + 技能分类设计契约

承接 [`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（场景表设计树 Q1–Q15）、[`e2c5eb7e`](e2c5eb7e-7915-4d47-966a-92574d5f4d8d)（场景表落地）、[`3cd82fad`](3cd82fad-e917-4b4e-9f11-324db5afcae9)（重启后验收 + archify 坏引用修复）、[`64dcabb2`](64dcabb2-dda3-45d8-b112-1f58fd981cb1)（自学习别名层）。本文覆盖其后两件事：**第二整轮审计的 12 项整改（已完成并全绿）**、**「技能分类」新功能（决策已定、待开工）**。

## 1. 12 项整改：问题 → 修法

| # | 问题 | 修法 | 关键依据 |
|---|---|---|---|
| 1 | `configPath` 永远空白 | 改成 `configPath(runtime.pluginDir)`，外面套 `typeof === "function"` 兜底 | 老调用没传 runtime |
| 2 | `groups` 死而复生 | 从 `DEFAULTS` 删掉，连带 `normalizeGroups` 函数与其调用一起删 | `persistConfig` 用 `{...DEFAULTS, ...raw, ...patch}`，源头干净才不会写回 |
| 3 | `ensure()` 签名拿不到 agent | 加注释写明「面板是全局的，不属于任何会话」；空 `catch` 改打 `console.error` | 正常路径走不到：`runtime.skillCache` 在 `evaluate()` 里已填好 |
| 4–8 | 死代码 | `matchGroup`、`normalizeGroups`、`groups: {}`、`scene-candidate`（endpoint + 函数 + import）、client 里的 `Placeholder` 全删；`grep` 确认零残留 | — |
| 9 | `readLog` 每次全读文件 | 模块级缓存，键 = `path + mtime + size`，命中直接返回上次解析结果 | 日志文件 append-only，三键够判等 |
| 10 | `injected` 去重表只增不减 | 新增 `prune(keepAgentId)`：桶数 > 64 时只留当前会话 | 旧会话去重记录本来用不上 |
| 11 | 空 `catch` 吞错 | `index.js` 那处加 `console.error`；`rpc.js` 的 learn 日志处改走 `note()` | `note` 内部两处**故意保留空 catch**：记账失败时不能再记一条「记账失败」，否则死循环 |
| 12 | 一句话注入 15 份全文 | 加 `MAX_SCENE_SKILLS = 8`，场景路径与漏判路径都卡 | 硬上限，非平分 |

## 2. 整改验证

| 套件 | 结果 |
|---|---|
| `test.mjs`（打分） | 31 / 0 |
| `scenes.test.mjs`（场景表） | 23 / 0 |
| `e2e2.mjs`（端到端） | 39 / 0 |
| `limit.test.mjs`（新增） | 5 / 0 |

合计 **98 项全过**；源码副本与安装目录 **15 个文件哈希一致、0 不一致**。新增 `_router_test/limit.test.mjs` 造 3 场景 × 5 技能（共 15 个），一句话同时命中三个 → 断言注入份数 ≤ 8、互不重复、每份都是全文；**改前 15 份，改后 8 份**。

## 3. 三条已知残留风险（保留判断，未修）

1. **列宽拖拽把手可能点不动**：`<th>` 上 `position: relative` 在 CSS 2.1 里对 table-cell 行为未定义，Chromium 实际支持——**本地无法验证**。失灵时改 `inline-block` 把手 + `getBoundingClientRect()` 算偏移。
2. **`prune()` 可能提前清去重记录**：阈值 64 个会话桶，正常用不到；开大量子代理会话会清掉当前之外的桶 → 同会话同一技能可能被注第二次，后果只是多花 token。
3. **`MAX_SCENE_SKILLS = 8` 是硬切不轮转**：按「场景顺序 + 场景内顺序」取前 8，第 3 个场景可能一个都没进。要按场景平分（3/3/2）需改成轮转取。

## 4. 分类功能的前置实测事实

- `ctx.skills.snapshot()` 返回 `{name, description, whenToUse, invocation, source, provider, resourceBase, path?}`——**没有 category / tags 字段**。
- 27 个 `SKILL.md` frontmatter 字段全集：`name`(27)、`description`(27)、`disable-model-invocation`(20)、`argument-hint`(2)、`metadata`(1)——**没有 category**。
- 面板「可选技能」下拉靠 `runtime.skillCache`（全量名，含 `disable-model-invocation`），它只存名字数组；正文靠 `ctx.skills.get(name)`。
- 结论：**分类必须自己造**，落 `categories.json`；正文可取性未实测，退化方案 = 只用 name + description 归类。

## 5. 分类设计决策（用户已定）

| 问题 | 决策 |
|---|---|
| Q1 用途 | **C 两者都要**：面板分组筛选 + 路由加权 |
| Q2 可否手改 | **B 自动初值，随时能改**（与场景页一致） |
| Q3 多元归属 | **B 一个技能可属多类**（`office-pptx` 既是文档也是演示） |
| Q4 来源 | 用户原话：从本机已装技能来，分类名按 **技能内容** 自动生成归类（「比如做编程的是哪几个技能」列到一起），**另要能手加分类** |
| Q5 参与路由 | **A 软加权**：命中分类词提分，阈值仍生效（不进整类注入） |
| Q6 存储 | **B 新建 `categories.json`**（与 `scenes.json` 生命周期不同：后者频繁写命中，前者只在改类/装新技能时变） |
| Q7 页面形态 | **A 左分类列表 + 右技能清单**（与场景页同构） |

UI 落点：`TABS` 数组里「自学习」之后插「分类」；顶部胶囊 `全部 (27) / 编程 5 / 文档 4 …` 点击筛选；下方表格「技能 / 分类 chips / 一句话说明」；技能可多选改类、可就地新建分类、分类名可改可删。

## 6. 三个已识别冲突点与应对

1. **分类名与别名表撞车**（「文档」「表格」等词已在 `aliases` 里挂着，如 `office-xlsx` 的「表格」）。`score.js` 的 `rank()` 里 `aliasBest` 与 `docScore` 取 `max`，分类是第三个分源，叠加方式必须先定 → **只并入 `docScore` 一侧，不碰 `aliasBest`**，让整串别名命中始终压过分类加权，避免把本该 skip 的判成 inject。
2. **`categories.json` 手改不热生效** → 照抄 `scenes.json` 的 `fs.statSync(...).mtimeMs` 缓存套路（存盘即生效），别只读一次。
3. **自动归类会把「语气/流程」技能塞错桶**：`caveman`、`grilling` 的 description 全是 "use when"，没有领域词 → 这类**手工固定进「流程」桶**，不让模型碰。新技能自动归类复用现成的 `distillWithLlm`。

## 7. 三步施工计划（等用户「做」）

1. **造分类数据**：扫 registry 全量技能（含 `disable-model-invocation`），读 name + description + 正文前 400 字，手工把 27 个技能分进约 12 类（编程 / 插件工程 / 文档 / 演示 / 表格 / 检索 / 设计 / 图像 / 浏览器 / 记忆 / 流程 / 环境），写 `categories.json`；新增 RPC：`categories`（读）、`category-save`（改名 / 加类 / 挂类）、`category-auto`（扫新技能调模型归类）。
2. **面板加「分类」页**：位置在自学习后，胶囊筛选 + 表格 + 行内改类/新建类。
3. **接路由 + 验收**：`score.js` 加 1.15 分类加权（只入 `docScore`）、补 e2e 用例、双份文件同步、README 补一节、重启。

交付物：`categories.json`（可直接改）、分类页面板截图、e2e 结果、README。

## 8. 环境事实

- 插件安装位置：`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router`，模块 `lib/{aliases,client,config,distill,index,learn,log,render,rpc,scenes,score,state}.js`（12 个）。
- **host 插件无 watcher**：改 `lib/*.js` 必须完全退出 DSH 再开，热替换不生效。
- 相关调试产物散在 `D:/tmp/sess/`（如 `patch-grip.mjs`、`t_scene.mjs`、`fix-rpc.mjs`），仅供追溯。
