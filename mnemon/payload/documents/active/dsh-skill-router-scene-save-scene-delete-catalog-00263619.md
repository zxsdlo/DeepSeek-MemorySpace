---
id: "00263619-c30c-4a70-ab8e-9652b99b1a55"
title: "dsh-skill-router 面板手动增删场景/技能：scene-save 建改合一、scene-delete、catalog 下拉（rpc.js 落点与重启要求）"
description: "记录 dsh-skill-router 面板「场景和技能手动添加」这一次落地：lib/rpc.js 中 scene-save 建改合一语义、新增 scene-delete、scenes payload 增 catalog 字段、SceneDrawer 内技能与说法可增删即刻写盘、mock runtime 自测结果、以及改 host 端 rpc.js 必须重启 DSH 才生效的验收前提。承接 e2c5eb7e 的场景表后端落地。"
status: "active"
created_at: "2026-11-15T13:46:00.258Z"
updated_at: "2026-11-15T13:46:00.258Z"
content_hash: "930f2de6ac6dfc6aefa1ee33a40cce2ab0cc60000b22a66d51ca47a633c2adaf"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
session_ids:
  - "mnemon-run-v1-cdf99229-3ac8-4b31-aee4-0d3c0cc3603f"
memory_body_ids:
  []
---

# 面板手动增删场景与技能（dsh-skill-router）

来源：用户在场景页验收通过后提出「场景和技能应该能手动添加」。本文只记这一次增量（场景/技能的增删入口 + RPC 契约），场景表本身的设计与匹配语义见 [`e2c5eb7e`](e2c5eb7e-7915-4d47-966a-92574d5f4d8d)，最初的方案共识见 [`a931d76f`](a931d76f-6c85-4ac6-abc1-c60409311523)。

## 1. 落点

| 项 | 位置 |
|---|---|
| 运行中插件（host 端 RPC + 内嵌 UI） | `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\lib\rpc.js` |
| 工作区源码镜像 | `plugin-sources/dsh-skill-router/lib/rpc.js`（本次共 16 文件同步，hash 全等） |

UI 是 `h()` 手写 vdom，直接内嵌在 `lib/rpc.js` 里（`SceneDrawer`、`ScenesPage`、`AliasDrawer`、`LearnPage`、`SettingsPage` / `NumField`），不是独立前端包。

## 2. RPC 契约（场景 CRUD）

- `scene-save { name, phrases }` —— **建改合一**：
  - 名字不存在 → 新建，返回 `{"ok":true,"name":…,"changed":["created"],"created":true,"scene":{…}}`
  - 名字已存在 → 走更新（**重名不覆盖，是改**），返回 `changed:["phrases"], created:false`
  - 校验失败（新建时）：缺技能 → `{"ok":false,"error":"新场景至少要挂一个技能"}`；缺说法 → `{"ok":false,"error":"新场景至少要一条触发说法"}`
- `scene-delete { name }` → `{"ok":true,"name":…,"removed":true}`
- `scenes` payload 新增 **`catalog`**：全量技能名（供抽屉下拉，含平时不出现的技能）。

`scenesPayload(ctx, runtime)` 现有返回结构：`ok / limit / skillsPerScene / version / scenes[{name, skills, phrases, candidates[{phrase,count}], hits, lastAt}] / badRefs / path`（`path` 为 `runtime.cfg.sceneFile`）。

## 3. UI 行为

- 场景页左上「新建场景」→ 右侧抽屉切成新建表单：填名字、挂技能、写触发说法、「建这个场景」。
- 点任一场景行 → 抽屉里**技能可加可删**（下拉源为 `catalog`）、触发说法可加可删。
- 每次改动立即 `rpcCall` 写盘：存盘即生效，宿主自己重读 `scenes.json`，不用重启插件。
- 说法至少保留一条（删到最后一条时前端拦「至少保留一条触发说法」）。
- 抽屉底部「删掉这个场景」，带二次确认。

## 4. 自测（mock runtime 直调，全过）

```
新建场景      → {"ok":true,"created":true,...}
重名走更新    → {"ok":true,"changed":["phrases"],"created":false}
缺技能        → {"ok":false,"error":"新场景至少要挂一个技能"}
缺说法        → {"ok":false,"error":"新场景至少要一条触发说法"}
catalog       → ["tdd","diagnosing-bugs","office-pptx"]
删除          → {"ok":true,"removed":true}
```

## 5. 运维要点与坑

- **改 `lib/rpc.js` 必须重启 DSH**：host 端代码没有 watcher，面板里仍是旧 endpoint 表，点「新建场景」会直接报错。改纯 UI/CSS 之外的任何 host 代码都要走「改源码 → 同步 `plugin-sources` → 重启 → 面板复验」。
- 改完先 `node --check`（本次每步都输出「语法 OK」）再同步，避免把语法错的 rpc.js 推到运行目录。
- Windows 下用 `node -e` 读临时脚本时，写入路径写 `D:\tmp\sess\x.js`，脚本内 `readFileSync` 必须写 `D:\\tmp\\sess\\x.js`；写成 `/tmp/...` 会被解析到 `C:\tmp\...` 并报 ENOENT。

## 6. 未完成

- 「技能」侧的手动新增尚未做（当前只能从 `catalog` 里选已有技能挂到场景），下一步大概率是技能条目的手动登记/纠错。
