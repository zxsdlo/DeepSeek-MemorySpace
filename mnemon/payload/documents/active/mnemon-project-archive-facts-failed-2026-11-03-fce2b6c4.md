---
id: "fce2b6c4-386a-4840-902f-f3f7bdeb8f93"
title: "Mnemon 记忆系统 project-archive「facts() failed」根因：工作区路径失效（2026-11-03 排查）"
description: "定位 dsh-mnemon 0.5.37 在旧会话里打开「项目档案」报 facts() failed 的机制：documents 源把 workspaceId 当真实目录校验抛错、外层吞掉原始消息；附失效 cwd 清单、探针脚本与待确认的三步修复方案。"
status: "active"
created_at: "2026-11-03T12:49:15.257Z"
updated_at: "2026-11-03T12:49:15.257Z"
content_hash: "9cb18f1c9ddcbbe4cda02c21dbd476dd45f8c36efb98c9d62237d44a69ce95a3"
source_paths:
  - "ollama-install/probe-docs-ws.mjs"
  - "ollama-install/probe-session-cwds.mjs"
session_ids:
  - "b965e7e5-bdb9-4405-8391-f9bee04a725b"
memory_body_ids:
  []
---

# Mnemon「项目档案」facts() failed 根因（2026-11-03）

## 症状
在 DSH 旧会话中打开 Mnemon 记忆系统 → 「项目档案」（Project archive）标签，页面上只显示 `facts() failed`，没有其他可用信息。

## 根因链（已用探针复现）
1. `dsh-mnemon-source-documents/lib/index.js` 的 `DocumentController` 构造函数把 `scope.workspaceId` 当**文件系统路径**直接使用，并做 `existsSync` / `isDirectory()` 校验；不成立就抛 `document workspace is unavailable: ...`。
2. 记忆系统按**当前会话 cwd** 推导工作区路径：`dsh-mnemon/lib/index.js` 中 `const workspaceId = route.selectedWorkspace?.path ?? sessionWorkspace`，即 `workspaceId` 实际承载的是目录路径，而不是 registry 里的 UUID。
3. 本机工作区注册表（`C:\Users\XYD\.dsh\storages\workspace.json`）里有工作区指向**已被删除**的目录。任何 cwd 落在这些目录的旧会话，都会命中失效路径。
4. `facts()` 抛出的原始错误被上层吞掉（`runtime-zuuBe8x1.js` 约 818 行只做通用失败处理），Web 端因此只剩 `facts() failed`。

## 实测证据
`probe-session-cwds.mjs` 遍历各工作区的会话 cwd，结果：

| 状态 | 会话数 | 最后活动 | cwd |
| --- | --- | --- | --- |
| OK | 51 | 2026-11-03 12:48 | D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置 |
| OK | 142 | 2026-11-02 14:50 | D:\DeepSeek Harness\电脑疑难杂症修复 |
| MISS | 743 | 2026-11-02 14:29 | D:\DeepSeek Harness\插件和软件安装与配置 |
| MISS | 37 | 2026-10-24 13:15 | D:\DeepSeek Harness\软件自检 |
| OK | 10 | 2026-10-24 03:18 | C:\Users\XYD\Documents\deepseek-harness\default-workspace |
| MISS | 1 | 2026-10-23 12:25 | C:\Users\XYD\Downloads\ppt-master-install |

`probe-docs-ws.mjs` 对同一 documents 源分别请求 facts()：当前有效工作区返回 `ready`；上述 MISS 路径直接抛 `document workspace is unavailable`。因此**不是嵌入/iframe 渲染问题**，而是 documents 源的数据层前置校验失败。三个 MISS 路径均为已删除目录。

涉及的插件版本：dsh-mnemon 0.5.37、dsh-mnemon-source-documents 0.5.11、dsh-mnemon-source-memory-spaces 0.5.24。

## 待确认的修复方案（尚未执行，等用户拍板）
1. 重建两个空目录：`D:\DeepSeek Harness\插件和软件安装与配置`、`D:\DeepSeek Harness\软件自检`（不改动任何旧文件）；`C:\Users\XYD\Downloads\ppt-master-install` 视需要一并重建。
2. 用 `probe-docs-ws.mjs` 把注册表里 5 个路径全部重跑一遍 facts()，确认全部 `ready`。
3. 让用户重开记忆系统 → 项目档案，确认红字消失；若仍存在，说明还有其他失效路径，继续用探针定位。

## 不推荐的替代路径
直接编辑 `workspace.json` 删除失效工作区记录：DSH 运行中可能回写覆盖，且那 780+ 个旧会话的 cwd 仍是死路径，治标不治本。仅在确认无回写风险时才考虑。

## 复用要点
- 判断同类问题时，先看 `scope.workspaceId` 是否被当作路径使用，再看会话 cwd 是否真实存在；不要先怀疑 Web 嵌入或前端渲染。
- 复现脚本：`ollama-install/probe-session-cwds.mjs`（列会话 cwd 与存在性）、`ollama-install/probe-docs-ws.mjs`（直接对 documents 源调 facts()）。可改路径后复用。
