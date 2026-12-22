---
id: "bf76939e-dbea-43a2-9d42-178cf5ae5677"
title: "dsh-skill-router UI 重设计参考册：三套概念方向、取舍依据与验收交接"
description: "记录 dsh-skill-router 独立 UI 概念稿《先看，再决定》的三套设计方向、推荐理由、离线交互验收证据及待用户选型的下一步；不代表生产界面已改动。"
status: "active"
created_at: "2026-12-20T06:27:30.724Z"
updated_at: "2026-12-20T06:27:30.724Z"
content_hash: "f7111609495e1ac03c26cd4e6d179ffc3b0ee63ce10f5ad1aee708854ee51d3c"
source_paths:
  - "技能路由UI重设计方案/先读我.md"
  - ".oil-ui/ui-refresh/final-gate.mjs"
  - ".oil-ui/ui-refresh/atlas/built.html"
session_ids:
  - "mnemon-review-v1-9f745085-e413-41f2-a2eb-757e5c7300c8"
memory_body_ids:
  []
---

# dsh-skill-router UI 重设计参考册：三套概念方向与验收交接

## 1. 范围与状态

- 目标是重设计 `dsh-skill-router` 技能路由插件的界面；本轮交付的是**可离线操作的独立概念稿**，不是生产界面改动。检查点的交付说明记录：生产插件客户端未改动，概念稿使用示例数据，未接真实路由。
- 交付入口：[先看，再决定 · UI 重设计参考册](<技能路由UI重设计方案/先看，再决定 · UI 重设计参考册.html>)，配套说明见[先读我](<技能路由UI重设计方案/先读我.md>)。
- 参考册收录 **8 张官网参考截图**：Linear、Raycast、Notion、Figma、Stripe、Supabase、Vercel Geist、Apple HIG Motion。点开可看大图、观察要点及其对技能路由的启发；离线交付，无外部资源依赖。
- 本轮没有用户选型结论。下一步是由用户选 A、B、C 或混搭，例如「A 的排版 + B 的路径动效」，之后再进入生产插件 UI 实施。以下推荐是助手建议，不是已定案。

## 2. 三套方向与取舍

| 方向 | 视觉语言 | 动效与交互 | 取舍 |
| --- | --- | --- | --- |
| **A · 纸上中庭** `paper-atrium` | 暖米白纸面、墨绿正文、陶土橙；衬线标题配无衬线正文；细线、页码、索引卡构成工具书式秩序 | 页签下划线滑移、选中索引浮起、命中印章落下、详情翻页；只做事件驱动的短促转场，无环境循环 | 三套中助手首推。场景索引、试路由、规则详情各有明确位置，陶土橙只给命中印章与主操作，密集规则阅读和产品辨识度更稳 |
| **B · 夜航中继** `night-relay` | 墨蓝黑、信号青、少量琥珀；保留深色使用习惯，但把原有的一堆彩色圆点收束成有含义的信号色 | 光脉冲沿「输入 → 命中场景 → 推荐技能」流动；可暂停、重播 | 适合想保留深色工作台的人；用路径动效解释路由过程，同时提供暂停控制 |
| **C · 日光温室** `garden-glass` | 薄荷白、磨砂乳白、松绿、暖杏；圆润、轻盈、亲和 | 背景柔光缓慢呼吸、选中项小芽轻移、页签胶囊滑移；可暂停 | 气质最柔和，但密集规则阅读的对比度弱于 A；适合偏爱柔和浅色时再选 |

三套交互稿各自独立：`directions/paper-atrium.html`、`directions/night-relay.html`、`directions/garden-glass.html`（均在[交付目录](<技能路由UI重设计方案/先读我.md>)所述 `directions` 下）。对应静态预览为 `方案预览/A-纸上中庭.png`、`B-夜航中继.png`、`C-日光温室.png`。

## 3. 已验证的交互与离线能力

- 三套方向均用示例输入演示命中/未命中、场景与页签切换、规则与说明面板；**示例数据不代表真实路由结果**。
- 参考册本身：可筛选深色参考、打开大图并左右键切换、Esc 关闭；路由示意可暂停/继续，`prefers-reduced-motion: reduce` 时默认静止并禁用暂停按钮，偏好恢复后回到可控状态。
- B/C：点击动效控制后进入暂停态，标签分别变为「继续」「继续呼吸」；恢复路径由交付说明记录为已验证。A 无环境循环；减少动态偏好下转场时长收敛为近零。
- 离线最终检查（检查点中的 Playwright/浏览器结果）：
  - 三方向 × `1440×900`、`1280×800`、`1024×768`、`768×900`、`390×844` 共 **15 项全部 PASS**：文档宽度等于视口，`clipped=0`，`errors=0`。
  - 参考册在 `320`、`390`、`768`、`1024` 宽度均 `scrollWidth === clientWidth` 且无文本裁切；桌面 `1440×1000` 下深色筛选得到 2 项，图库打开 Linear，方向键右键到 Raycast，Esc 可关闭，清空筛选回到 8 项，方向卡共 3 项。
  - 方向 B/C 的暂停控制存在且可切换；参考册暂停前为 `data-motion=on`、点击后 `off/pressed=true/继续演示`，减少动态下 `off/disabled/已减少动态`，偏好转回 `no-preference` 后恢复 `on`。8 张参考图完成加载（`allLoaded=true`）。
- 复核入口是工作区内的 `.oil-ui/ui-refresh/final-gate.mjs`；最终交付文件已由宿主呈现。测试都在独立概念稿内完成，不能当作真实插件接线或生产 UI 回归的替代。

## 4. 相关项目知识与集成边界

- 路由行为、场景锁定和分类契约见既有文档：[场景锁定 pill 定案](<documents/active/dsh-skill-router-pill-q1-q7-slot-agent-pre-step-e65d580d.md>)、[锁定 Q8–Q12 与 scene-lock 交接](<documents/active/dsh-skill-router-q8-q12-scene-lock-d226943e.md>)、[审计整改与技能分类契约](<documents/active/dsh-skill-router-12-98-categories-json-ab47da64.md>)。它们约束真实功能语义，不等同于本轮视觉定案。
- 进入生产实施时，先取得用户的方向选择，再把选定视觉映射到真实场景、技能推荐结果及现有控制项；当前三套稿中的文案、命中数据、动效节奏为概念演示值，不应直接当作生产数据契约。
