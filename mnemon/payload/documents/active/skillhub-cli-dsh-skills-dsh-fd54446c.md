---
id: "fd54446c-0ada-4b01-9fd8-1beb8cbe4b4b"
title: "修补 SkillHub CLI 安装落点：社区/企业/批量三条路径扁平化到 ~/.dsh/skills（根因在 DSH 加载器只扫一层）"
description: "2026-10-24 实测：DSH 技能加载器每根只 readdir 一层，故 skillhub 落成 @namespace/slug 两层永远不加载。记录 CLI 补丁（默认根改为 ~/.dsh/skills、新增 _dsh_flat_install_dir、安装与 update 共用）的改点、端到端验收输出、回归结果，以及升级覆盖/显式 --dir 保留/锁文件被删三条风险。是 find-skills 文档体系的根因修复版。"
status: "active"
created_at: "2026-10-24T11:41:55.761Z"
updated_at: "2026-10-24T11:41:55.761Z"
content_hash: "d47f223c23caf87a89e2f6d04cf12c6cd195ac99ec7ec2d1a205ed7ea711cfb7"
source_paths:
  - "patch-skillhub-flat.py"
session_ids:
  - "ec401bbf-1917-429c-ab77-293f9be98cb6"
memory_body_ids:
  []
---

# 修补 SkillHub CLI 安装落点（2026-10-24 实测）

工作区 `D:\DeepSeek Harness\软件自检`；被改产物在工作区外 `D:\SkillHub\skills_store_cli.py`（226599 B → 233735 B，py_compile OK）。承接 `ccbe0f0b-9f91-4430-9475-df4026148319`（那轮只把「先 stage 再平铺」写进 find-skills 文档），本轮改为**直接修 CLI 落点**，文档随之降级为兜底。

## 1. 根因（读加载器源码，非推测）

`@deepseek-ai/dsh-skill-filesystem/lib/index.js` 的 `discoverRoot()` 对每个根只做一次 `readdir(root.path, { withFileTypes: true })`，目录条目固定取 `join(entry.path, "SKILL.md")`。因此 DSH 只认 `~\.dsh\skills\<名>\SKILL.md` 一层；`<根>\@<namespace>\<slug>\SKILL.md` 两层**永远不加载**，`skill("<slug>")` 报 `unknown or no longer available`。

同时 CLI 原默认根 `DEFAULT_INSTALL_ROOT = "./skills"`（第 37 行）意味着不带 `--dir` 会装到**当前工作目录**，DSH 同样看不到。

## 2. 补丁改点（三处）

| 位置 | 改动 | 作用 |
|---|---|---|
| 第 37 行 | `DEFAULT_INSTALL_ROOT` → `~/.dsh/skills` | 裸调用即落 DSH 根 |
| 第 52 行（新增） | `_dsh_flat_install_dir(install_root, key)` | 安装根 == DSH 技能根时剥掉 `@<namespace>` 一层；其它根原样保留 |
| 第 3049、3403 行 | 改用该函数 | 安装与 `update` 定位共用，保证装得上也升得动 |

关键设计选择：**剥层只对 DSH 默认根生效**，显式 `--dir <其它目录>` 仍保留嵌套结构——`D:\SkillHub\skillhub-dsh.cmd` 的 stage→平铺包装器依赖原行为，不能一刀切。补丁脚本：工作区 `patch-skillhub-flat.py`（最终回复记为 `D:\SkillHub\dsh-flat-patch.py`），可重放；备份 2 份在 `D:\SkillHub\_backup\`（如 `skills_store_cli.py.20261024-193959.bak`）。

## 3. 端到端验收（裸装，模拟直接调用）

```
✓ Installed: @user_6401b215/poster-generate -> C:\Users\XYD\.dsh\skills\poster-generate
flat=True   @user_6401b215 中间层=False   SKILL.md 3013 B
lockfile installDir = C:\Users\XYD\.dsh\skills\poster-generate
skill("poster-generate") → 真加载，base dir 即平铺目录，会话技能表当场出现
```

lockfile 仍以 `namespace.canonicalName`（`@user_6401b215/poster-generate`）为键，同时记录 `internalSlug`/`publicSlug`/`installDir` —— 去重口径与 `ccbe0f0b` 一致，未被本次补丁改动。

## 4. 回归

- `skillhub --version` = 2026.8.5；`skillhub search 海报` 102 行；`list` exit 0 且能读新默认根。
- 显式 `--dir` 路径：`D:\...\_dir_test\@user_6401b215\poster-generate`，嵌套保留 = True。
- 清理：测试装的 `poster-generate`、`.skills_store_lock.json`、`_dir_test`、探测脚本全删，技能数回 24。

## 5. 三条风险（按证据强度）

1. **补丁会被升级覆盖**（较强依据）：`skills_upgrade.py` 与 `skills_store_cli.py` 同目录同 kit，`skillhub upgrade` 解包即覆盖。缓解：留可重放 patcher + 备份，装完落点不对就先重放。
2. **剥层仅对默认根生效**（实测）：以后有人手写 `--dir ~\.dsh\skills` 又会回到两层，文档需保留 stage→平铺兜底段。
3. **不确定**：删掉的 `.skills_store_lock.json` 判断为本次测试产物；若此前真用 CLI 装过别的技能，其安装记录一并不存在了（`list` 会空）。

## 6. 收尾现状

- `find-skills` §6 通道 1 改为「裸 `skillhub install` 即可」，stage→平铺降为未打补丁机器兜底；坑 12/13、验收第 6 条同步；文件 21120 B / 295 行，`YAML_OK name=find-skills descLen=367`。
- GitHub **代码搜索用中文关键词**仍返回假结果（`filename:SKILL.md 二维码` → `total_count=2592` 全无关），英文词正常；已在坑 15 写明为使用约束，非 bug。
- 未决：`.trash` 里的 `dsh-token-cost-reconciliation`（9879 B，frontmatter 正常）是否恢复需用户决定；GitHub 令牌建议撤销重发（待用户操作）。

相关文档：`a70dee7a-4b23-4da8-bfa5-28af3ee96f1e`（find-skills Windows/DSH 改造）、`9f1c0b6a-36af-49c5-845c-615df6eb6ba1`（SkillHub 在 D 盘的手动安装）。
