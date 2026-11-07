---
id: "4cf8e733-5bc0-432b-b5b2-48eacd7db06a"
title: "dsh-skill-explorer 技能开关机制与 grill-me 无法启用问题"
description: "排查技能面板「开关点了没反应」：provider-file 技能的开关存储与幂等语义、disable-model-invocation 的作用，以及 grill-me→grilling 的入口关系和处理选项。"
status: "active"
created_at: "2026-11-04T13:52:08.847Z"
updated_at: "2026-11-04T13:52:08.847Z"
content_hash: "4ff210af1d202b442b8a1c8359183b3d31facd7c45bc544f34d2850cd42aee60"
source_paths:
  []
session_ids:
  - "e2cfbc3d-6837-4577-a46f-451aa15a0490"
memory_body_ids:
  []
---

# dsh-skill-explorer 技能开关机制与 grill-me 无法启用问题

## 现象

用户在 DSH 技能面板（dsh-client-ui-skill-explorer）里尝试「开启」内置技能 `grill-me`，开关没有效果，怀疑插件损坏。实际不是插件故障，而是该技能自身声明了 `disable-model-invocation: true`，且面板对这类插件提供（provider-file）技能的开关语义是「只记录停用」。

## 关键文件与证据

- 技能文件：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-mattpocock-skills-deck\bundled-skills\grill-me\SKILL.md`
  - frontmatter 第 4 行：`disable-model-invocation: true`
  - 正文只有一句：`Call the Skill tool with "grilling".`，即 `/grill-me` 是转到 `grilling` 的斜杠命令入口。
- 同批技能：`grilling` 的 `modelInvocable: true`；`grill-with-docs` 同样是 `disable-model-invocation: true`，正文要求依次调用 `grilling` 和 `domain-modeling`。
- 面板列表接口 `GET /api/dsh-skill-explorer/list` 返回：`grill-me` 为 `modelInvocable: false, userInvocable: true`，`fileState: "provider-file"`；`grilling` 为 `modelInvocable: true`。
- 开关存储：`C:\Users\XYD\.dsh\dsh-skill-explorer\provider-toggles.json`。排查时该文件中没有 `grill-me` 记录，说明「关闭」不是面板写入的，而是 SKILL.md 自己声明的。

## 面板开关的工作方式（源码行为）

插件路径：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\@linxin666\dsh-client-ui-skill-explorer`。

- 对 `provider-file` 技能，客户端 `canToggle` 返回 true（条件为 `skill.path !== undefined || skill.fileState === "provider-file"`），所以行上会出现开关。但这类技能没有可写的本地 path，开关只能写入面板自己的 store。
- 路由 `POST /api/dsh-skill-explorer/set-provider-enabled` 调用 `setProviderSkillEnabled`：
  - 启用 = 从 `disabled` 数组删除该技能的记录；
  - 停用 = 追加记录；
  - 两个方向都幂等；若本来没有记录，「启用」不写文件，是 no-op。
- 因此对从未被面板停用过的 `grill-me` 点「开启」，等于删除一条不存在的记录，列表重算后仍是 `modelInvocable: false`，按钮看起来空转。
- 面板对无 path 的行用 `localFileBadge` 区分「Provided by plugin」（`fileState === "provider-file"`）与「No local file」（真正无文件），两者都不提供文件编辑操作。
- 文案坑：面板提示只说「开关不影响模型」，没有说明 provider-file 技能的「启用」可能根本改不动文件声明。

## 处理选项

- A（推荐，无需改文件）：直接输入 `/grill-me`，或直接 `/grilling`。效果等同于开启，因为 `grill-me` 内部就是转发到 `grilling`。
- B（让模型可自动触发）：把 `grill-me/SKILL.md` 复制到用户级 `C:\Users\XYD\.dsh\skills\grill-me\SKILL.md`，并删除 `disable-model-invocation: true` 这一行。用户级 rank 400 覆盖内置 rank 600。副作用：与 `grilling` 内容重复，模型可能在合适场景自行进入访谈。
- 截至本次排查结束，用户尚未选择 B，文件未改动。

## 复用要点

遇到「技能面板开关无效」先看两处：SKILL.md 是否自带 `disable-model-invocation`，以及 `provider-toggles.json` 中是否已有该技能记录。provider-file 技能的开关不是直接改 SKILL.md，而是面板 store 的停用名单；没有记录时「开启」是空操作。
