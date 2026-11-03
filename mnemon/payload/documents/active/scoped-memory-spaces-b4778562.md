---
id: "b4778562-70c0-4a62-b225-8c0396e11fa0"
title: "记忆空间「存入记忆」失败根因：scoped 策略未开放 memory-spaces 的召回与写入通道"
description: "DSH dsh-mnemon 中点「存入记忆」报「当前视图未开放任何记忆空间写入通道」的根因、scoped 策略 sourceKeys/writableSourceKeys 的约束、A/C 两方案取舍与验收步骤；附带 mnemon CLI 版本门槛 0.2.13 与看门狗 WMI 脱离 DSH 进程树的修复结论。"
status: "active"
created_at: "2026-11-02T15:02:31.864Z"
updated_at: "2026-11-02T15:02:31.864Z"
content_hash: "fc4c0f95d2006c0b900b3ac54fef65500565cd7d50a392e0faaecd51198abc27"
source_paths:
  []
session_ids:
  - "298c4e84-54af-4984-96fe-56b19894f477"
memory_body_ids:
  []
---

# 记忆空间「存入记忆」失败：根因与配置取舍

## 结论摘要

1. **「存入记忆」失败不是嵌入问题**，而是 `dsh-mnemon` 的 **scoped 组合策略**没有把记忆空间 Source 放进召回/写入列表。当前配置里只有 runtime 热记忆与项目文档，记忆空间既不在 `sourceKeys`（召回池）也不在 `writableSourceKeys`（写通道），因此就地 Agent 无工具可写，只能回「当前视图未开放任何记忆空间写入通道，未产生存储」。
2. **记忆空间 Source 并未缺席安装**：`dsh-mnemon-source-memory-spaces`（0.5.24）在包内存在，作为 Memory Spaces 的 `source.durable-evidence` 角色；界面显示「存储正常 0 条记忆」只是空间自身连通性报告。
3. **`writableSourceKeys` 必须是 `sourceKeys` 的子集**，硬性校验，违反会抛错。所以「只加可写、不加召回」不是合法配置。
4. **版本门槛**：DSH 界面要求 `mnemon` CLI ≥ 0.2.13 才做 embedding 检查；0.2.12 时报 "Update the configured CLI and test again"。升级到 0.2.13 后 `embedding_available`/`ollama_available` 均为 true。
5. **看门狗必须脱离 DSH 进程树**：挂在 DSH 进程树里的看门狗会随应用重启被 Windows job 一起杀掉（日志停在原地、端口 False）。改用 WMI `Win32_Process.Create` 后（`WMI create return=0 pid=17196`），ollama 的父进程为 wscript，不在 DSH 树内，服务在应用重启后仍拉起（22:54 日志 `after launch port_up=True`）。该「重启后仍存活」目前是机制推断 + 单次日志证据，未做多轮重启验证，标不确定。

## 证据与路径

- 配置：`C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml`，scoped 策略段（约 56–67 行）：
  ```
  include:mnemon-strategy-scoped:
    config:
      sourceKeys:
        - source:include:mnemon-source-runtime
        - source:include:mnemon-source-documents
      writableSourceKeys:
        - source:include:mnemon-source-runtime
        - source:include:mnemon-source-documents
  ```
  记忆空间 `include:mnemon-source-memory-spaces` 不在其中；`idleReview`（30s 空闲、每会话最多 30 次、`maxContextChars: 24000`、`maxTokens: 10000`、`minIntervalMs: 100000`）与 `recallQuality`（low 0.25 / high 0.6）在同文件靠后位置。
- 校验代码：`C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-mnemon\lib\extension-sdk.js:66`
  ```js
  if (writable?.some((key) => !selected.includes(key)))
    throw new Error("writableSourceKeys must be within selected sourceKeys");
  ```
- Source 角色定义（包内 `provides`）：
  - `dsh-mnemon-source-runtime` → `source.working-context`（USER.md/MEMORY.md 无条件注入）
  - `dsh-mnemon-source-documents` → `source.narrative`（项目文档，按需检索）
  - `dsh-mnemon-source-memory-spaces` → `source.durable-evidence`（召回池，按问题检索后作为证据注入）
- 相关历史文档：`75ad464f-1af0-4059-9bae-eec491d6c90e`（CLI 安装/解析）、`03866303-cfe2-4a88-aa12-603abb3aedce`（Ollama 安装与 embedding）、`7c4c3bad-a41e-41ac-8813-e7bffae2d240`（VBS 死链复发）。

## 召回的含义

「参与召回」= 每次提问时用问题在各来源做一次检索（全文 + 语义，语义依赖 nomic-embed-text 768 维），命中条目作为证据注入上下文，并要求标注出处。把记忆空间加入 `sourceKeys` 即让它进入该检索池。

## 方案取舍

- **A：sourceKeys 与 writableSourceKeys 都加 memory-spaces**
  - 优点：写入可用；空间中的长期证据能被后续会话检索到，功能闭环；写类工具（如 `mnemon_remember`）和 View Action 出现。
  - 代价：召回池变大，记忆空间条目与项目文档竞争 `maxContextChars: 24000` / `maxTokens: 10000` 额度，可能挤掉更相关文档；若自动捕获/idleReview 向空间写入，陈旧偏好可能被反复召回。阈值 0.25/0.6 为硬编码，非自适应。
- **B（只加 writableSourceKeys）**：**不合法**，违反子集校验，加载时抛错，可能连带记忆功能起不来。
- **C（不改）**：召回池干净，但「存入记忆」永远报错；长期证据只能走 USER.md/MEMORY.md（全量注入、写多烧 token）或项目文档（随工作区、跨项目不共享）。

倾向：按 A 改（嵌入已修好，不让空间参与召回等于白修），先跑一段时间观察召回质量，必要时回收。

## 验收步骤（尚未执行，等用户确认 A）

1. 备份 `cordis.patch.yml`，在 scoped 策略的 `sourceKeys` 与 `writableSourceKeys` 各加一行 `- source:include:mnemon-source-memory-spaces`。
2. 完全退出 DSH 再打开（memoryView 在加载期解析，配置热加载不覆盖；bundle 层注释亦说明 Settings 保存会因重复 entry 失败）。
3. 记忆空间 → 存入记忆 → 存一次同样内容；验收：界面显示已存入，且 `mnemon embed --status` 的 `total_insights` 从 0 变 ≥1。

## 不确定点

- Mnemon Native 空间「存储正常」仅为连通性报告，尚未有成功写入样本，写入是否因 `total_insights: 0` 或 CLI 降级失败未实测。
- 加入 `sourceKeys` 后 light-context 的 6000 字符投影是否分摊给空间：`dsh-mnemon-strategy-light-context/lib/index.js:23` 只管 `maxProjectionCharacters`，投影对象大概率仍是 runtime 热记忆，未实跑验证。
- 用户截图中那条 caveman 偏好已存在于 USER.md（每回合注入），按钮存不进去不影响其生效。
