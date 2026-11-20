---
id: "fdd293f9-9cf1-42a8-9aa5-cf8dcf9c493a"
title: "dsh-skill-router 可视化界面：宿主侧边栏接入证据、主题 token 与设计基线（尚未开工）"
description: "从 agent 侧判定转向 client 侧界面的第一篇：已核实的 DSH 侧边栏注册机制（dsh.client + slots.inject/register + layout.selectPanel）、49 个 --dsw-* 主题 token、frontend-design 技能落点，以及 /grilling 第一轮 Q1–Q4 未决的界面设计基线（判定条主视觉、六 tab、一期只读、不开新包）。"
status: "active"
created_at: "2026-11-15T13:15:03.855Z"
updated_at: "2026-11-15T13:15:03.855Z"
content_hash: "225e905f397a2ce091132d4c37dfe7d973ab6fdebe549f7f18bede7e19e2ca11"
source_paths:
  - "_probe-slots.mjs"
  - "plugin-sources/dsh-skill-router"
session_ids:
  - "mnemon-run-v1-0ae7da47-2f88-4118-ac23-dab79d2704b5"
memory_body_ids:
  []
---

# dsh-skill-router 可视化界面：宿主接入证据与设计基线（尚未开工）

承接 [`e2c5eb7e`](e2c5eb7e-7915-4d47-966a-92574d5f4d8d)（场景表落地）、[`65b5146b`](65b5146b-237e-4e0d-8e76-d5b34504bae7)（8 文件插件与打分参数）、[`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（scenes.json 设计契约）。前三篇都是 **agent 侧**的判定与注入；本篇是第一次转向 **client 侧**——把路由器的判定过程做成侧边栏可视化页面。

## 0. 一句话状态

技术侦察 + 设计计划完成，**零行 UI 代码**。用户在 /grilling 第一轮 Q1–Q4 上表态后才动 `lib/client.js`。任何后续会话不得把这里的提案当成已定决策。

## 1. 已核实：DSH 侧边栏插件怎么挂

宿主自带活模板 `dsh-mnemon`（本机已装、侧边栏有页面），照它抄：

- `package.json` 声明 `dsh.client`：指定 client 入口 + 依赖哪些 client 包；
- `lib/client.js` 导出标准 cordis 形状 `apply(ctx)`；
- 注册链（先嵌套 inject，再 register）：

```js
ctx.slots.inject("main", () =>
  ctx.slots.inject("sidebar.panellist", () => {
    const stop = ctx.slots.register({ name: "sidebar.panellist", id, order }, Icon);
    // 再 register 一个 "main" 面板
  })
);
ctx.layout.selectPanel(PANEL_ID);   // 点图标切面板
```

**复核注意（重要）**：对打包后的 `client.js` 做 `slots.inject(` / `slots.register(` 字面 grep 是**空结果**——bundle 已改名/压缩。上面的调用形态是从 client 导出面反推的：`module.exports` 尾部同时导出 `inject`、`installMemoryComponentUI`、`installMemorySourceUI`、`memorySourcePageEntryId`、`memorySidebarStyles`、`memoryPageStyles`、`memorySettingsStyles`。也就是**导出面已核实、调用签名待用未打包源码再确认一次**；写第一行代码前先确认签名，别照抄推断。

### 另一条可选底座（不混用）

`DSH-better-sidebar`（第三方开放侧边栏底座，v0.4.0 起暴露 `ctx.betterSidebar`，三方插件可注册侧边栏页面与文件预览器，内置 7 tab + 6 viewer 也走同一服务）。它解决的是「做自己的侧边栏宿主」；本轮选的是「往宿主现有 sidebar 注册一页」。两条路不混用。

## 2. 已核实：主题色板不用猜

DSH 暴露 **49 个 `--dsw-*` 语义变量**，深浅色主题自动跟随。按 mnemon 的引用频次（数字＝出现次数）：

| 变量 | 次数 |
| --- | --- |
| `--dsw-radius-md` / `--dsw-radius-sm` / `--dsw-radius-lg` | 67 / 36 / 31 |
| `--dsw-alias-label-tertiary` / `-secondary` / `-primary` | 67 / 44 / 44 |
| `--dsw-alias-state-business-primary` | 33 |
| `--dsw-alias-border-l2` / `-l3` / `-l4` | 19 / 18 / 10 |
| `--dsw-alias-state-error-primary` | 18 |
| `--dsw-alias-bg-module-platform` | 18 |
| `--dsw-focus-ring-color` / `--dsw-focus-ring-width` | 16 / 10 |
| `--dsw-alias-interactive-bg-hover` | 15 |
| `--dsw-alias-state-warn-label` / `-tertiary` / `-primary` | 10 / 6 / 6 |
| `--dsw-alias-brand-primary` | 8 |
| `--dsw-font-family` | 7 |
| `--dsw-alias-bg-base` / `--dsw-alias-bg-layer-1` / `-layer-2` / `-layer-3` | 6 / 7 / 2 / 5 |
| `--dsw-elevation-soft` / `-prominent` | 4 / 2 |
| `--dsw-alias-state-success-primary` / `-idle-primary` | 4 / 2 |
| `--dsw-alias-link` / `-dimmed` / `-caption` / `-markdown-inline-code` | 3 / 3 / 2 / 1 |
| `--dsw-alias-settings-card-stroke` / `-fill` | 5 / 1 |
| `--dsw-radius-xs` / `-xl` / `-panel` | 7 / 6 / 1 |
| `--dsw-static-neutral-00`、`--dsw-specific-menu`、`--dsw-menu-backdrop-filter`、`--dsw-mask-blur` | 各 1 |

结论：配色只走 token 明度阶梯（`label-tertiary → label-secondary → label-primary`），不自己造色板；唯一自由度的强调色留给「判定命中」那一段。既不会撞 mnemon，也不用维护两套深浅色。

## 3. 设计基线（提案，未定稿）

界面讲的是**「判定」不是「数据」**：一句话进来，过四道闸门（场景表 → 别名 → 问模型 → 放弃），决定注不注、注谁。mnemon 那张侧边栏讲存量，这张讲流向。

**主视觉候选 A（推荐，未确认）——判定条**，一条横的流水线，走通那一段满色，跳过那一段画斜纹灰：

```
写一个全新的插件                          → 注入 3 个技能
├─ 场景表  ▌写插件 ✓ 3 skills             2ms
├─ 别名     ─ 未走（场景已截住）
├─ 问模型   ─ 未走
└─ 放弃     ─
```

整页是一摞这样的横条（像 profiler 时间轴），信息密度高、扫一眼知道「这轮为什么注 / 为什么没注」。备选 B＝照 mnemon 卡片墙（零学习成本，但就是第二张 mnemon）；C＝概览用判定条、其余页用列表。

其余已写入计划的约束：

- **导航一次定死**：六 tab —— 概览 / 场景 / 别名 / 自学习 / 日志 / 设置；一期只实现概览、日志、场景（只读），其余显示「这页还差什么」的占位，不隐藏。
- **一期只读**：先打通并验证「宿主数据 → 界面渲染」这条链路（一切的地基）；写回要处理文件锁、两份代码同步、热重载时序，风险独立，单独一期。用户现在手改 `scenes.json` 存盘即生效，本来不痛。
- **节奏**：每期做完截图确认再进下一期（模型看不见界面，样式/拥挤/配色只能靠截图判）。
- **不新开包**：client 入口写进 `dsh-skill-router` 自己的 `package.json`（`dsh.client` + `exports["./client"]`），与宿主端同一包、同一次安装、同一份版本号。
- 字体：`--dsw-font-family` 承正文，分数/耗时/计数用等宽以便纵向对齐。

## 4. 待用户裁决（第一轮 frontier，全部未答）

1. 主视觉：A 判定条 / B 卡片墙 / C 混合 —— 推荐 A。
2. 六个 tab：全留但一期只实现三个 / 一期只挂三个 / 一次全做完 —— 推荐第一个。
3. 一期读写：只读 / 可写 / 只写场景表 —— 推荐只读。
4. 节奏：每期截图确认 / 六期一起给 / 前两期一次 —— 推荐每期确认。

后续会话接手时：先把这四条拿去问用户，不要替用户选。

## 5. 技能与设计规矩

- 本会话显式加载 `tdd` / `grilling` / `diagnosing-bugs`（dsh-mattpocock-skills-deck）；grilling 要求按 frontier 分轮提问、每股给推荐答案，未确认不动手。
- UI 设计技能已落盘：`C:/Users/XYD/.dsh/skills/frontend-design/SKILL.md`（Anthropic 官方 frontend-design，同源 `anthropics/skills/skills/frontend-design`）。技能 catalog 现有 27 条。
- frontend-design 的硬规矩：先出 token 计划（4–6 个色值、字体与角色、ASCII 线框、原则），再自评是否落进「通用默认脸」；行长 <80 字符；少用非用户触发动效；一个页面只留一个记忆点。它显式点名五类 AI 模板脸：暖奶油底＋高对比衬线＋陶土强调；近黑＋单一酸绿/朱红；报纸风细线无圆角密栏；SaaS 卡片墙（统一圆角＋统一阴影＋渐变装饰）；全大写 eyebrow／中点连接／`WORD — fragment`／`→` 后缀那套 chrome。

## 6. 证据清单

- 工作区探测脚本 `_probe-slots.mjs`（slots 调用形态探针；本轮的 grep 为空，原因见 §1 的「复核注意」）。
- `dsh-mnemon` 包：`package.json` 的 `dsh.client`、`lib/client.js` 尾部导出面、`cordis.patch.yml`（bundle 层：`mnemon-bundle` group + 8 个 source/strategy 子项、`recallMode: guided`、`writebackMode: guided`、`idleReviewMs: 30000`、`remoteAccess: read-only`）。
- 主题变量 dump：49 个 `--dsw-*` 及引用计数（§2 表）。
- 外部检索：`DSH-better-sidebar` 仓库与生态介绍、frontend-design 的 `SKILL.md` 全文。
