---
id: "c520e64b-cf31-4551-935b-bcf2777d9bee"
title: "dsh-skill-router：目录限定场景语义与 RPC 保存修复"
description: "记录目录限定场景契约、RPC 保存修复与验证证据"
status: "active"
created_at: "2026-12-19T18:41:12.035Z"
updated_at: "2026-12-19T18:41:12.035Z"
content_hash: "709168384f5a218c7b593c8f7d40ff4df665ba5479f20e38c9ce7ca3b7a88e15"
source_paths:
  - "_router_test/projects.test.mjs"
  - "_router_test/sync-sources.mjs"
session_ids:
  - "mnemon-review-v1-c97aa7ba-3ffa-4d9e-bc9e-1866ff3a2f7c"
memory_body_ids:
  []
---

# dsh-skill-router：目录限定场景的匹配语义与 RPC 保存收尾

承接 [`6e99702b`](6e99702b-ac01-431f-a519-a4c0b91bb95a)（模块与 RPC 全表、双副本和验证闭环）。本文只记「目录限定场景」的契约与本轮修复；不复制实现源码。

## 场景契约

- 场景可选 `paths`（归一化后的目录数组）；无 `paths` 或数组为空即全局场景。旧场景缺少该键时不凭空补写。
- `normalizeScenePath`：反斜杠转正斜杠、合并重复斜杠、去尾斜杠、统一盘符小写；拒绝空串、纯斜杠、纯标点与超过 260 字符的输入。裸目录名保留为裸名。
- `normalizeScenePaths(raw, cap = MAX_SCENE_PATHS)`：忽略非数组，不去重时混用大小写；按大小写不敏感去重，默认上限 16。用 `cap=Infinity` 可只归一化不去重，由调用方对完整结果做超限判断。
- 目录匹配按路径段边界，不用兄弟前缀（`app` 不命中 `app-old`）；大小写不敏感，裸目录名可匹配同名目录及子目录，相对片段按 `/` 边界匹配。
- 纯项目组（有 `paths`、无 `phrases`）由 cwd 直接触发；同时有限定目录和触发说法的场景，目录是门槛、说法是触发器。同一 cwd 命中多条限定场景时，归一化后最长路径胜出，等长取表里靠前；项目组优先于不匹配说法的场景。会话锁定时只从锁定场景池选择，目录场景不抢锁池。
- `pre-step` 目录命中沿用 `inject-scene`，日志带 `viaProject` 定位命中的限定目录；命中写回 `hits`。`why` 与 `scenes` 工具能报告限定目录信息。

## 本轮修复

涉及运行副本 `C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/lib/rpc.js` 与同目录 `lib/scenes.js`，之后同步到 `C:/Users/XYD/.dsh/plugin-sources/dsh-skill-router/`。

1. **保存回包形状统一**：`rpc.js` 新增 `sceneView(s)`，`scenesPayload` 与 `sceneSavePayload` 共用 `name/skills/phrases/paths/candidates/hits/lastAt` 形状。此前 `sceneSavePayload` 未等待 async `scenesPayload`，写盘成功后的回包反而取 `.scenes.find` 抛错，导致面板误回滚。现保存后直接从内存 `findScene(data, name)` 取已落盘形状；清空目录回传 `paths: []`，磁盘键删除。
2. **16 条目录上限真的生效**：原先 `normalizeScenePaths` 默认静默截到 16 条后再判断 `> 16`，永远为假。现在传 `Infinity` 做全量归一化去重，超过 16 返回 `ok:false` 且不写盘（即使传 17 条去重后只剩 16 也允许）。
3. **说法修改校验**：有目录兜底时允许删光说法；只有说法和目录都为空才拒绝，保存失败不改磁盘。新建纯项目组无需说法，新建时说法和目录都空仍拒绝。

## 测试与生效边界

- 新增 `_router_test/projects.test.mjs`，覆盖路径归一化与边界匹配、场景读写保留未知字段、RPC 增删改/超限拒绝、动态 cwd 下的 pre-step 端到端（门槛、锁池优先、日志、命中计数、工具输出等）。最终 `69 过 / 0 挂`。
- 按 HANDOFF 跑全量回归通过：`scenes/categories/categories.rpc/catautofill/catautofill.rpc/translate/translate.rpc/autofill/limit/layout/reinject/wire/lock/groups/groups.e2e/follow/projects` 等均退出码 0；`test.mjs`、`e2e2.mjs` 实际命名无 `.test`，按真实文件名通过（31、39 项）。旧 `e2e.mjs` 已被 `e2e2.mjs` 取代，未跑。测试用临时文件并在退出时恢复，`router.config.json`、`scenes.json` 未被污染。
- `_router_test/sync-sources.mjs` 成功同步 28 文件到源副本。
- host 插件无文件 watcher；重启或重新加载 DSH 后 `lib/rpc.js`、`lib/scenes.js` 才生效。面板侧 `SceneDrawer` 已有限定目录编辑区，但本轮未实际验收重启后的 GUI 交互。
