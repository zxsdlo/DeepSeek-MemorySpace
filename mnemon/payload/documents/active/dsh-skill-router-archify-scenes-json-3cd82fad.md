---
id: "3cd82fad-e917-4b4e-9f11-324db5afcae9"
title: "dsh-skill-router 重启后验收：场景表四条全过、archify 坏引用修复（做图→修图）、scenes.json 编写契约"
description: "记录场景化技能加载插件重启后的真实验收结果（scenes/why 正负样本/status/mtime 热重载实测）、发现并修复的 archify 坏引用缺陷（场景「做图」改名「修图」）、以及 scenes.json 增改场景的字段契约与三个坑。承接 e2c5eb7e 的实现落地与待重启验收状态。"
status: "active"
created_at: "2026-11-15T12:59:05.490Z"
updated_at: "2026-11-15T12:59:05.490Z"
content_hash: "c21ac1c72ca1407728c39194aa8ab106c8e3e207c442ba85047384361b2c5dee"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/scenes.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/README.md"
  - "_router_test/scenes.test.mjs"
  - "_router_test/e2e2.mjs"
  - "_router_test/test.mjs"
session_ids:
  - "mnemon-run-v1-eabb4ae2-2d89-42da-ad76-f0eb2392eae2"
memory_body_ids:
  []
---

# dsh-skill-router：重启后验收 + 一个真实缺陷的修复

承接 [`e2c5eb7e`](e2c5eb7e-7915-4d47-966a-92574d5f4d8d)（场景表落地、groups 退役、inject-scene / inject-judged，状态为「全绿待重启验收」）、[`f15f43f3`](f15f43f3-f04d-47db-9ca7-3c0971f9f2f7)（Q1–Q15 设计契约）、[`64dcabb2`](64dcabb2-dda3-45d8-b112-1f58fd981cb1)（自学习别名层）。

本文只记**重启之后新产生的事实**：验收结论、验收时暴露的缺陷与修法、以及用户追问出来的 `scenes.json` 编写契约。实现内部不再复述。

## 0. 一句话状态

用户重启 DSH 后跑完四条验收，**四条全过**；同一轮 `scenes` 输出暴露一条坏引用 `做图 → archify`（该技能已从机器上消失），改场景表修掉，坏引用清零。场景表改完**确实不用重启**——已实测。

## 1. 四条验收（含证据要点）

| 验收项 | 结果 | 证据要点 |
|---|---|---|
| `skill_router(action="scenes")` | 通过 | 10 个场景、每个场景的技能数/命中次数/全部说法都列全；开头 `场景表 10 个 / 一次最多认 3 个`、`漏判回收 开（本会话已用 0/6）`、`数据文件 C:/Users/XYD/.dsh/skills-manager/scenes.json` |
| `why(text="写一个全新的插件")` | 通过 | 首行 `命中场景：写插件（3 个技能，via「全新的插件」）`；别名表里原本没有「全新的插件」这个词，是场景表认出来的 |
| 负样本 `why(text="今天天气不错，随便聊聊")` | 通过 | `命中场景：无（前置判定没认出场景，回落到打分）` + `判定: 不注入（no-candidate）` + 候选为空 |
| `status` | 通过 | 输出 `场景表 10 个 / 漏判回收 开（本会话 0/6）` |
| mtime 热重载 | 通过（实测） | 改完 `scenes.json` 存盘 → 再调 `scenes`，改后的场景名（「修图」）立刻出现，全程没有重启 |

**易误读点**：`why` 命中场景时，下面那段单技能打分仍会打印 `判定: 不注入（below-threshold）`。那是回落打分的结论，不是场景判定——看首行的「命中场景」行。

## 2. 缺陷：坏引用静默跳过（archify）

- 现象：第一次 `scenes` 末尾报 `坏引用（场景里写了、catalog 里没有）：做图 → archify`。
- 复核：`C:/Users/XYD/.dsh/skills/archify` 与 `~/.agents/skills/archify` **都不存在**，该技能已不在机器上。
- 后果：原「做图」场景挂的是 `[archify, image-enhancer]`。名字写错不抛错、只静默跳过，于是说「画个架构图」时只会注入 `image-enhancer`（图像增强），画不出架构图，而且没有任何提示。
- 修法：场景改名 **做图 → 修图**，只挂 `image-enhancer`，说法换成贴合图像增强的一组：`修图、修一下图、优化这张图、图太糊、图片模糊、提高清晰度、图片变清晰、生成图片、做张图、出张图`。修完坏引用段清零。
- 遗留：想恢复「画架构图」能力必须重装 `archify`；未擅自安装（用户没要求，且原目录已不在）。

当前 10 个场景（名称 / 技能数）：写代码 3、写插件 3、做视频 1、做PPT 2、改文档 3、弄表格 2、查资料 1、审代码 2、拆需求 2、修图 1。

## 3. `scenes.json` 编写契约（场景可以自己加）

数据文件：`C:/Users/XYD/.dsh/skills-manager/scenes.json`。它和 `router.config.json` **分开**——后者是用户手调的阈值，前者会自己长词（候选、命中计数、lastAt）。改完存盘即生效，靠 mtime 重载，不用重启。

新增一个场景就是往 `scenes` 数组里加一个对象：

```json
{
  "name": "写周报",
  "skills": ["office-docx", "research"],
  "phrases": ["写周报", "周报", "写日报", "这周干了什么", "总结一下这周"],
  "candidates": [], "hits": 0, "lastAt": null
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 场景名，出现在日志与 `scenes` 输出里 |
| `skills` | 是 | 挂哪些技能，最多 5 个，按顺序注入；拿不到的静默跳过，不会整组失败 |
| `phrases` | 是 | 触发说法，至少 2 字符、不能全是标点 |
| `candidates` / `hits` / `lastAt` | 否 | 插件自填（候选词、命中次数、上次命中时间），留空即可 |

三个坑：

1. **说法必须是原句里连续出现的一段**。判定用 flatten（去空格与标点）后的整串子串匹配。`"写周报"` 能命中「帮我**写周报**，要正式点」；`"写一个周报"` 命中不了「写个周报」——拆成 `"写周报"` + `"周报"` 两条。
2. **太短的泛词会误伤**。`"周报"` 安全，`"总结"` 会被「总结一下这个报错」命中。宁可多写几条长说法，不放 2 字泛词。
3. **技能名必须真实存在**，写错静默跳过。自查方式：`skill_router(action="scenes")` 底部若有「坏引用」段，列出的就是写错的名字（archify 就是这么被抓到的）。`disable-model-invocation: true` 的技能（如 `implement-spec`、`diagnose-windows-sandbox-acl`）不进 catalog、模型看不见，但 `ctx.skills.get()` 拿得到，**照样能挂场景**，被坏引用段标出时可忽略。

验证一行：`why(text="帮我写个周报")` 首行应为 `命中场景：写周报（2 个技能，via「写周报」）`。

## 4. 边界

- `why` / `scenes` 都是只读查询；真正的注入要等下一条用户消息进入 `agent/pre-step` 才会发生，日志里应出现 `decision:"inject-scene"` 与 `skill:"a+b+c"` 形式。
- 终极验收口径：日志里 `decision:"inject"` 的行数 vs 会话里 `skill` 工具真被调用的次数——前者是路由猜的，后者是模型认的。
- 本轮实测日志里 `skip / below-threshold` 的样本（如「改6次，剩下的三个问题，按推荐的来。」→ diagnosing-bugs 0.0583）说明打分阈值对这类短跟进句确实按设计不触发。

## 5. 交付状态

两份代码目录 14 文件 hash 全等；`scenes.test.mjs` 23 过 / 0 挂，`e2e2.mjs` 39 过 / 0 挂，`test.mjs` 0 失败 / 31。README 已含场景表整节（含「改完不用重启」与封顶 6 次的原理）。
