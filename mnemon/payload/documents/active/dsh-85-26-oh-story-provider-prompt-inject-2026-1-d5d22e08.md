---
id: "d5d22e08-363e-4c42-a3e0-978d3dd20b38"
title: "DSH 技能目录瘦身实操与调用率基线（85→26 白名单、oh-story provider 补丁、prompt-inject 路由段、2026-11 版本 office/dsh-doc 合并）"
description: "记录 2026-11 对 DSH 技能目录的瘦身操作（85 个 SKILL.md 扫描、26 条白名单、~96 条 disable-model-invocation）、oh-story provider 的 invocation 补丁、prompt-inject.md 加的 SKILL ROUTING 段、1117 个会话的调用率基线（40 次/23 个技能），以及新版 office→单技能+三工具、official-plugins→dsh-doc、personalized-pages 移除的排查结论与回滚方式。"
status: "active"
created_at: "2026-11-15T09:16:36.837Z"
updated_at: "2026-11-15T09:16:36.837Z"
content_hash: "b9979204f64d513dd5d5518614c9642d6e0dbe149564c948204e0edbded33e02"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-1486787d-3014-49e0-aa4e-3c71694d033e"
memory_body_ids:
  []
---

# DSH 技能目录瘦身与"技能真的被用上"推进记录

工作区 `C:\Users\XYD\Documents\deepseek-harness\default-workspace`；改动落点在 `C:\Users\XYD\.dsh`（用户目录）与 `D:\DeepSeek Harness\resources`（安装目录）。机制层（`SKILL_GESTURE`、pre-step 注入、catalog digest 500 字符截断）见文档 `4d600b1b-61fb-4ba3-8dc4-b8ba1da4ed15`；本文只记操作、数据与结论。

## 1. 起点

用户诉求：技能"应该自动被用上"。原 catalog 约 92 条，多数是短剧 / 网文 / 视频解说 / 小说改游戏类重型流程，标题与日常任务无关，摘要又在 500 字处被截断，导致模型从不调用。

硬事实（`D:/DeepSeek Harness/resources/app/dsh/node_modules/@deepseek-ai/dsh-tool-skill/lib/index.js`）：

- `SKILL_GESTURE = /(^|\s)\/([a-z0-9]+(?:-[a-z0-9]+)*)(?=\s|$)/g`（:1108）——只有输入 `/技能名` 才触发。
- `:896-930` 的 `agent/pre-step` 钩子据手势注入整份 SKILL.md。
- 其余全靠模型读 `<available_skills>` 清单后主动调 `skill` 工具，宿主不解析触发词。

## 2. 改动前基线（2026-11-09 实测）

解压 `C:/Users/XYD/.dsh/sessions` 下 **1117 个会话**，解析出 45392 行、**4041 次 tool/call**：

- 只有 **23 个技能**被调用过，累计 **40 次**。
- 排名：grilling 4、domain-modeling 4、diagnose-windows-sandbox-acl 3、office-pptx 2、office-render 2、caveman 1、ppt-master 1，其余 0。
- 历史废弃方案：`skills-router` 3 次、`find-skills` 2 次。

这条基线是后续验收的唯一口径。

## 3. 执行的动作

| 项 | 结果 |
|---|---|
| 扫描 SKILL.md | 85 个（另 7 个 office 由独立 provider 提供） |
| 保留模型可见 | 26 个白名单 |
| 打 `disable-model-invocation: true` | 54 个技能 + oh-story 的 37 个 ≈ 96 条 |
| 首轮复核可见数 | 14（4 类扫描根）+ 7 office + 4 外部 provider ≈ 25 |
| 复测可见数 | 16 + 7 = **23**（此前 92） |

保留的 26 条：caveman、grilling、domain-modeling、code-review、diagnosing-bugs、tdd、research、writing-for-agents、office 七件套、ppt-master、playwright、obsidian-markdown、official-plugins、personalized-pages、hindsight-coding-agent、browser-skill、diagnose-windows-sandbox-acl、dsh-host-plugin-integration、dsh-plugin-async-long-task。

产物：

- 瘦身脚本 `C:/Users/XYD/.dsh/skills-manager/prune-catalog.mjs`，报告 `C:/Users/XYD/.dsh/skills-manager/prune-report.json`（`keptModelVisible: []` 说明白名单技能原本就没有禁用标记，无需改动）。
- oh-story provider 补丁 `C:/Users/XYD/.dsh/skills-manager/patch-oh-story-invocation.mjs`，改 `vendor/oh-story/index.js`：`frontmatterValue(frontmatter, key)` 在 :321 确实存在且签名匹配；`:356/:392/:414` 三处 `invocation` 生成点已改；结果 `patchedParse: true`、`replacedInvocationSites: 2`、`remainingHardcodedTrue: 0`。第三方 provider 技能不读 SKILL.md 的 frontmatter，只改 SKILL.md 无效。
- `C:/Users/XYD/.dsh/prompt-inject.md` 新增 `SKILL ROUTING — 每轮先扫目录` 段，核心句：命中就**先**调 `skill` 工具，别因为"我已经会了"跳过——那正是技能里编码了我会做错的细节的场合。备份 `prompt-inject.md.bak-20261109-skill-routing`。
- oh-story provider 与 prompt-inject 都是**启动时载入内存**，改文件后必须完全退出 DSH 再启动，刷新页面无效。

## 4. 回滚

- 单个技能恢复可见：删掉该 `SKILL.md` 里的 `disable-model-invocation: true` 一行。
- 批量：拷回 `.bak-catalog-prune`（注意该备份后来已消失，见风险 1）。
- oh-story：把 `vendor/oh-story/index.js:356/:392/:414` 的 invocation 改回原样。
- prompt-inject：拷回 `.bak-20261109-skill-routing`。

## 5. 已知风险

1. **`.dsh/skills` 下的标记不抗重装。** `file-organizer`（mtime Nov 14 09:56）与 `image-enhancer`（Nov 14 09:53）在 11/9 改动之后又被覆盖，frontmatter 无 `disable-model-invocation`，`.bak-catalog-prune` 也没了 —— 用户重装技能时整份 SKILL.md 被替换。结论：给用户目录技能打禁用标记只能算一次性动作，重装即失效，要持久化得改 provider 或安装流程。
2. **prompt-inject 的路由段可能被整份重写。** `dsh-purge/lib/core.js:2481 readPromptInjectFileSync` 优先读磁盘上的 `prompt-inject.md`，不会被内置默认覆盖（安全）；但插件设置框里改提示词并点"保存"会按框内容重写整份文件，那一段就没了。`preset-default.js`、`core.js` 多处 `writeFileSync` 是这类写入点。
3. **oh-story 37 条重启后是否真的从目录消失未实测** —— 补丁正确性由代码与计数证明（`remainingHardcodedTrue: 0`），但模块已在内存，重启后的 catalog 未采样。
4. **调用率未验证**：原始诉求是调用次数上升，改动后该数字仍等于基线。

## 6. 2026-11 新版结构变更（"技能丢了"的真相）

| 现象 | 实际状态 | 证据 |
|---|---|---|
| office-render / office-export-pdf / office-recalculate 不在 catalog | 目录仍在 `resources/runtime/office-skills/`（office、office-docx、office-export-pdf、office-pptx、office-recalculate、office-render、office-xlsx 七个），但新版只注册 `office` 一个技能，配 `office_render` / `office_convert` / `office_recalculate` 三个工具；`office/SKILL.md` 明写：先调 `skill` 载入 office 再选工作流 | `office/SKILL.md` 头部与路由段 |
| official-plugins 消失 | 被 `dsh-doc` 取代（覆盖 plugin / tool / skill / Cordis API 查询），且带 references 目录：artwork、composition-reference、compositions、configuration、host-plugin、locate-docs、mcp-bundle | `npx @electron/asar list app.asar` 中 `dsh/node_modules/@deepseek-ai/dsh-agent-preset/skills/dsh-doc/` |
| personalized-pages 消失 | 新版 asar 内 grep 零命中，确实移除；找回只能抄旧 `SKILL.md` 到 `C:/Users/XYD/.dsh/skills` | asar 检索 |
| 多出 dsh-doc | 新版 agent preset 只带 `skills\dsh-doc\SKILL.md` 一条技能 | asar list |

即：期间 DSH 本体升级过，office 从"3 个独立子技能"收敛为"1 个技能 + 3 个工具"，official-plugins 合并进 dsh-doc，personalized-pages 未随新版本发布。

## 7. 2026-11-15 决策

- **验收口径**：按实际调用次数上升验收，不看目录是否变短。窗口两周后重扫 `C:/Users/XYD/.dsh/sessions` 对比 40 次/1117 会话；剔除 grilling、domain-modeling（流程强制，不算自发），其余技能两周内累计 ≥5 次非零调用，不足即承认瘦身无效、换手段。
- **file-organizer / image-enhancer**：保留自动可见，不再打禁用标记（用户要的是自动使用）。
- **"自动使用"方案**：走 pre-step 插件——读用户输入与 23 条描述做匹配打分，命中且过阈值就注入对应 SKILL.md。不恢复 `skills-router` / `find-skills`：多一次模型往返，且关键词/中文匹配准头差。动手前需用户确认。
- **系统内置项不动**：官方内置技能不删不改，缺失的找回。office 保持"单技能 + 三工具"新模型，不恢复三个独立子技能。
- 待办：把 `personalized-pages` 的旧 SKILL.md 抄进用户技能目录。

## 8. 可复用要点

- 判断"技能是否真被用上"必须解压 `~/.dsh/sessions` 统计 tool/call，目录变短不等于调用变多。
- 第三方 provider（如 oh-story、browser-cdp）的可见性只能改 provider 源码里的 frontmatter 解析，改 SKILL.md 无效；browser-cdp 仍挂在目录里，因其不读 frontmatter 且只有一条技能。
- `~/.dsh/skills` 下的 `disable-model-invocation` 标记是一次性动作，重装会丢；`prompt-inject.md` 的自加段落会被插件设置框"保存"整份重写。
- 旧备份目录 `.bak-catalog-prune` 已不存在，回滚依赖 SKILL.md 内的单行标记。
