---
id: "2724aa9c-d088-474a-a384-87878221b5f7"
title: "DSH 内置实验性插件清单与「思考过程机器翻译」成本模型"
description: "DSH 打包版内置 experimental 插件的能力清单、默认关闭状态与推荐启用组合，以及 CoT 翻译（cot-translation-bundle / translator）的默认免费路径、付费 deepseek-flash 路由的 token 与缓存计费边界。"
status: "active"
created_at: "2026-11-06T13:43:22.378Z"
updated_at: "2026-11-06T13:43:22.378Z"
content_hash: "1098ea1923a6496ca0ea3c12609fff1300aa492d8b732d355521ba121a0c14bf"
source_paths:
  []
session_ids:
  - "c1add870-78ac-411f-b5ec-ad9da62a4339"
memory_body_ids:
  []
---

# DSH 内置实验性插件清单与「思考过程机器翻译」成本模型

调查对象：本机打包版 DSH（安装目录 `D:\DeepSeek Harness`）。这些包不是第三方插件，而是随发行版内置、在「插件 → 实验性插件」里按开关挂载的实验性 profile/组合包（bundle），**默认全关**。

## 路径与读取方式（排错要点）

- 运行时给出的实现检出路径 `D:\DeepSeek Harness\resources\app.asar\dsh\` **不是可浏览目录**：`Get-ChildItem` 报 PathNotFound，`rg` 报 os error 3（asar 是归档文件，不是文件夹）。不要在该路径上做枚举/检索。
- 实际可浏览的是 `D:\DeepSeek Harness\resources\app\dsh\node_modules\@deepseek-ai\`（`app.asar.unpacked` 下只有 `dsh` 一项）。
- 用 PowerShell 直接输出这些 README/meta 会出现 UTF-8 被按 GBK 解码的乱码，需要按 UTF-8 读取。
- 每个实验包目录结构一致：`README.zh.md`（能力与实现说明）、`cordis.patch.yml`（挂载 patch）、`locale/zh.json`（标题与描述）、`lib/`。

## 内置 experimental 包分类（按名称可枚举）

共 36 个目录，成组出现：能力实现包（`translator`、`inspector`、`forge`、`session-inspector`、`session-search`、`agent-team`、`worktree`、`speech-to-text` …）+ 对应的 `-profile` / `-bundle` / `client-ui-*` 包装层。用户可见的开关是 bundle/profile 层，例如 `dsh-experimental-cot-translation-bundle` 内部装的是 `dsh-experimental-translator` + `dsh-experimental-client-ui-cot-translation`。

七个可开开关及其定位：

| 开关 | 行为 | 建议 |
| --- | --- | --- |
| 自动授权审查（auto-review） | 每次工具调用前用当前会话模型对照用户要求预审；通过的直接以 Full access 执行，被拒的转人工审批 | 默认关。会真实改变行为且可能误放/误拒，额外烧 token |
| 变更请求与工作树（forge-bundle） | 侧栏聚合 GitHub PR（状态/评审/diff）、本地改动；首条消息前勾选则本会话跑在独立 git worktree | 有 git 仓库、并行改代码才开；GitHub 部分需 `gh` 且 `gh auth login` |
| 个性化推荐（personalized-recommendations） | 回答下方推荐卡片，不点不生成、不启用 | 探索期再开，有多个子开关 |
| 开发者工具（inspector-profile） | 会话数据诊断、统计页签（每轮/每步上下文、耗时、缓存、工具成本）、`Ctrl/Cmd+Shift+.` 打开 NodeJS 诊断 + 未脱敏 Host fetch 采集 | 建议开，是 token/缓存账单明细 |
| 思考过程机器翻译（cot-translation-bundle） | 展开的「思考」行按所选语言机翻，可切回原文；仅影响显示，Session 与模型上下文保留原文 | 默认免费；见下述成本模型 |
| 随对话更新的标题（session-titles-bundle） | 按全部消息生成标题，主任务变化时更新 | 建议开，近零成本 |
| DSH 徽章技能（badge-skill-bundle） | 让 Agent 给文档/PR 加「powered by dsh」徽章 | 纯装饰 |

## 「思考过程机器翻译」成本模型

组合包 `cordis.patch.yml` 的默认配置就是结论：

```yaml
- id: cot-translation
  name: '@deepseek-ai/dsh-experimental-client-ui-cot-translation'
  config:
    provider: bing
    targetLanguage: auto
```

### 1) 默认路径：零 token

`provider` 默认 `bing`，走 `https://edge.microsoft.com/translate/translatetext`（Microsoft Edge 匿名翻译端点，无需登录/密钥）；可选 `google` 走 `https://translate.googleapis.com/translate_a/single`。两者都是纯 HTTP，不经模型，**token 开销为 0**。真实成本只有：

- 网络往返；两个匿名端点「可能限流、不可用或更改响应格式」，且**失败不重试、不切换提供方**，只保留原文加一个重试按钮。
- Session 日志膨胀：每段译文以与提供方无关的 `plugin:translator/request` / `plugin:translator/result` 追加进该 Session 的日志。
- 展开变慢：README 明说每次查找「扫描完整 Session 日志并重建翻译索引」，不保留增量索引，长会话里思考段多时会有延迟。

### 2) 付费路径：`provider: deepseek-flash`

只有显式切到 `deepseek-account` / `deepseek-official` 的原生 Flash 路由才计费，且要求已持久化的 Session：

- 每片段一次独立请求：`thinking` 关闭、仅一条 user 文本、无对话历史、无工具、无 Agent 轮次，因此**不占主对话上下文、不受主 KV cache 影响**。
- 单请求上限：`maxTextChars = 4000`（UTF-16 代码单元，超长思考切片，一片一付）、`deepseekMaxOutputTokens = 8192`；`deepseekTimeoutMs = 60000`；另有 `maxResponseBytes = 1048576`、`timeoutMs = 10000`。
- 量级换算：4000 字符中文思考 ≈ 4K 输入 + 4K 输出 ≈ 8K token/片；英文 4000 字符 ≈ 2.5K token/片。中等会话展开十几段属「几分钱」量级。
- README 明确「失败或重复的请求仍可能产生费用」——失败不等于不计费。
- 精确 `deepseek-flash` 模型 id 才合格，`llm-pi-ai` 不符合；不满足条件抛 `TRANSLATION_UNAVAILABLE`。

### 3) 缓存边界（决定是否重复付钱）

命中需五要素全等：精确原文 + 源语言 + 目标语言 + 提供方 + 翻译配方（配方内含端点指纹/固定模型与提示词修订）。缓存层级：

- 浏览器内存缓存只优化当前展示（折叠再展开不再请求）；
- 持久层是 Session 日志里的插件记录，刷新、重开 Session、重启进程后仍复用，**无需重新激活 Session**（`translate()` 返回前完成持久化刷新）。

会重新计费的场景：改目标语言、换 provider、原文变化。另：格式化错误或引用缺失请求的结果会让该 Session 的所有绑定翻译查找直接以 `TRANSLATION_STORAGE_ERROR` 拒绝（不跳过、不修复）。

### 4) 三个易漏的行为

- **只翻展开部分**：折叠预览保留原文不发请求；流式输出时对已达 4000 字符的前缀异步翻，未完成尾部保留原文。
- **隐私是实打实的外发**：原文明确「翻译会将显示的思考内容发送给所选外部服务，其中可能包含私有代码或对话细节」。思考里常有本机绝对路径、源码片段、报错原文——默认免费档同样外发（发给微软/谷歌）。
- 未激活的子代理 Session 若无已保存译文 → 保留原文并显示翻译失败，普通 Session 激活无法恢复子代理所有权。

## 结论

不动设置 = 免费（只付网速与日志体积）；切成 `deepseek-flash` 才按 token 计费，且同一段只付一次。推荐组合：开发者工具 + 随对话更新的标题，有 git 项目再加变更请求与工作树；两个会静默改变 Agent 行为（自动授权审查、个性化推荐）的先别开。
