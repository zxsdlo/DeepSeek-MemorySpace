---
id: "ed0189e5-57f5-436e-b2f2-5c343a28ca75"
title: "本机技能来源盘点：dsh-mnemon 生成 vs 外部下载的账本判定法（用户级 35 + 项目级 10）"
description: "以 ~/.mnemon/skills/ledger.json 的 installs/versions/suggestions、SHA256 与账本版本哈希比对、_meta.json 商店元数据、repositories.json 跟踪仓库、.trash 时间戳为证据链，判定 ~/.dsh/skills 下每个技能是 mnemon 演化生成、外部下载，还是混血；含三处易错点。"
status: "active"
created_at: "2026-11-08T13:26:47.515Z"
updated_at: "2026-11-08T13:26:47.515Z"
content_hash: "d9b6ac367cd1cf4b76cec5e20200fbab7c5de039acb5157d56d0c7178f062117"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-f4f8fbab-18c4-4baf-9ba9-8ba6619d5dca"
memory_body_ids:
  []
---

# 技能来源判定：账本优先，不靠目录名猜

工作区 `D:\百度网盘下载文件\DeepSeek Harness的工作区\插件skills和软件安装与配置`；盘点对象是 `C:\Users\XYD\.dsh\skills`（用户级）与 `<workspace>\.dsh\skills`（项目级 10 个 `-copy`）。所有证据路径均为本机绝对路径，不在工作区内，仅供引用。

## 证据优先级（决定性 → 辅助）

| 证据源 | 能证明什么 | 强度 |
|---|---|---|
| `C:\Users\XYD\.mnemon\skills\ledger.json` | `installs`（外部安装流水，含 owner/name/ref/path）、`versions`（reason = install / evolution / original，含内容哈希）、`suggestions`（create/update 提案） | **决定性**：mnemon 自己记的账；`installs: []` + 无 versions 记录 = 不归 mnemon |
| SKILL.md 的 SHA256 vs ledger versions 哈希 | 当前加载态是否就是某个账本版本（`user-dsh:<name>|evolution`） | **精确命中**才可断言"mnemon 生成且未被改动" |
| `C:\Users\XYD\.dsh\skills-manager\repositories.json` | skills-manager 跟踪的外部仓库（当时只剩 `juliusbrussee/caveman`，`installs: []`） | 能补上游来源，不能判 mnemon 来源 |
| 技能目录 `_meta.json` | SkillHub 商店安装（ownerId、version，如 find-skills 1.7.0、qrcode 1.0.1） | 商店来源标记 |
| 目录内 LICENSE / homepage / 会话记录 | 上游仓库归属（ppt-master → `hugohe3/ppt-master`，LICENSE "Hugo He"） | 归属证据，非来源类别证据 |
| `~/.dsh/skills/.trash/<epochms>-SKILL.md` | 根目录已无 SKILL.md ⇒ DSH 不再加载，但**文件未删除** | 判"不在加载"，不可写成"已删除" |

文件名/目录名的命名风格（`windows-`、`dsh-`、`ollama-`、`skills-router`）只能当线索，不能当证据。

## 结论口径

- **A. mnemon 生成/进化**：哈希与某条 evolution 版本精确一致的加载态技能（用户级 6 个：anysearch-event-research、dsh-host-plugin-integration、dsh-mnemon-memory-space-setup、dsh-plugin-async-long-task、windows-gui-drive-powershell-screenshot、windows-pwsh-sandbox-write-workarounds-copy-copy）。
- **项目级 10 个 `-copy`**：2 个哈希精确 = `project-dsh:*|evolution`（find-skills-copy、windows-github-download-mirror-fallback-copy）；其余 7 个与用户级 `.trash` 原件行级一致 96%–100%，判"mnemon 派生"；**skill-install-copy 例外**：与其 `.trash` 原件 98% 一致，但账本里没有 `skill-install` 这个 skillKey（只有 `dsh-skill-pack-install`），只能标"不确定"。
- **B. 外部下载**（活动态 15 个）：baoyu-slide-deck（JimLiu/baoyu-skills）、file-organizer 与 image-enhancer（ComposioHQ/awesome-claude-skills）、playwright 与 security-best-practices（openai/skills 的 `.curated/`）、qrcode（SkillHub 商店，homepage HeXavi8/skills）、caveman/megacave/ultracave（juliusbrussee/caveman）、obsidian 四件套 defuddle/json-canvas/obsidian-cli/obsidian-markdown（kepano/obsidian-skills，字节数与既有文档记录一致）、ppt-master（hugohe3/ppt-master）、grill-me（插件 `dsh-mattpocock-skills-deck` 的 `bundled-skills/grill-me`，262B shim，正文让 Skill 工具调 `grilling`）。
- **C. 混血**：find-skills（商店装 1.7.0 → 被 mnemon 演化改写多次，当前加载态是项目级 `find-skills-copy`）；baoyu-slide-deck 装后未被 mnemon 动过（哈希 = install 版本）。
- **账本有 evolution 但目录不存在**（已删/已合并）：dsh-skill-pack-install、dsh-skill-pack-install-verify、skill-merge、windows-dns-hijack-residue-cleanup、windows-edge-unpacked-extension-verify、wsl2-docker-repair、wsl2-docker-windows-repair。

一句话：mnemon 生成的是用户自己踩坑踩出来的 Windows/DSH 故障排查技能；外部下载的是通用创作/办公/浏览器类。

## 三处易错点（都出自本轮实测）

1. **"装过又被 mnemon 改过"不能算单一来源**。find-skills 同时有 `_meta.json` 与多条 evolution 版本记录，必须单列混血。
2. **`.trash/` 不等于已卸载**。13 个目录只剩 `.trash/<epochms>-SKILL.md`、根目录无 `SKILL.md`，DSH 按约定不再加载；恢复只需把文件移回根目录。
3. **同名近似 ≠ 同一技能**。`skill-install` 与 `dsh-skill-pack-install` 主题相近但无字节级对应时，标"不确定"，不写成结论。

## 相关文档

- `26715c66-afd5-4f5c-905e-e1fb6e3601af`：schannel HTTPS 故障下的下载绕行 + kepano/obsidian-skills 六件套（obsidian 四件套的字节数来源）
- `f52559c4-fb45-486f-babb-6b7b8479c4e2`：find-skills 的 GitHub 配额与令牌接入（混血第一段）
