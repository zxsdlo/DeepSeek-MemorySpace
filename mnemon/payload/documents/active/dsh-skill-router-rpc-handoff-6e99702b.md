---
id: "6e99702b-ac01-431f-a519-a4c0b91bb95a"
title: "dsh-skill-router 模块与 RPC 端点全表 + HANDOFF 交接与低成本续作流程"
description: "dsh-skill-router 插件整体架构清单：14 个 lib 文件行数与职责、21 个 RPC endpoint 全表、双副本同步与验证闭环、运行期证据读法、MCP 截图自查流程、HANDOFF.md 交接文件与低成本续作方式、写作时复核出的数字错误。"
status: "active"
created_at: "2026-11-21T12:39:39.935Z"
updated_at: "2026-11-21T12:39:39.935Z"
content_hash: "b0747f8404fe39cdfd646089d48ad94c7de50923354795fd3254c0628690449f"
source_paths:
  - "_router_test/sync-sources.mjs"
  - "_router_test/popover.test.mjs"
session_ids:
  - "mnemon-review-v1-f44c5740-e671-41b1-b169-98ba5c173772"
memory_body_ids:
  []
---

# dsh-skill-router：模块清单、RPC 端点全表与交接流程

承接 [`3d8167fa`](3d8167fa-fbb3-4b4c-b8f2-30000f467125)（场景弹窗 JS 坐标三次失败 → CSS 结构定位定稿）、[`00d88820`](00d88820-cd49-4277-a059-f67964b04072)（slot 落点裁决与居中弹窗）、[`e65d580d`](e65d580d-557e-4592-8bce-7baa5cda1117)（场景锁定 pill 设计定案）。那几篇讲**单点怎么改**；本文记录插件**整体长什么样**、怎么验证、以及怎样把后续开发从 600 条历史里解耦出来。

## 1. 路径与双份副本

| 角色 | 路径 |
|---|---|
| 运行副本（DSH 实际加载） | `C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router` |
| 源副本（可读可改的工作副本） | `C:/Users/XYD/.dsh/plugin-sources/dsh-skill-router` |
| 同步脚本 | `_router_test/sync-sources.mjs`（直接 walk `SRC` → 写 `DST`） |

两份是**独立文件**，不是软链。同步脚本内部用 `fs.readFileSync` + `fs.writeFileSync` 逐文件复制并回读校验 sha256，注释里写明原因：`read+write` 会断掉硬链接，`cpSync` 遇到同 inode 会报 `ERR_FS_CP_EINVAL`。跑完输出形如 `文件 21 个，写入 21，hash 相同 21` + 目标目录 mtime，hash 不一致时 `process.exit(1)`。

**改动后必须两件事都做**：改完 `lib/client.js` → 重启 DSH（client 侧代码只在启动时 build）；改完任何文件 → 跑一次 sync-sources，否则 `plugin-sources` 会落后。

## 2. 模块地图（14 个 lib 文件，8188 行）

| 文件 | 行数 | 职责 |
|---|---|---|
| `lib/client.js` | 2793 | 全部 UI：场景 pill、弹窗、面板、样式注入、RPC 调用 |
| `lib/index.js` | 1594 | 插件主体：`agent/pre-step` 判定链、注入、锁、状态机 |
| `lib/rpc.js` | 1210 | 21 个 endpoint 的路由与参数校验 |
| `lib/categories.js` | 633 | 技能分类、分类自动填充 |
| `lib/learn.js` | 391 | 自学习：从日志蒸馏技能→场景映射 |
| `lib/scenes.js` | 262 | 场景表读写与匹配 |
| `lib/score.js` | 208 | 打分：阈值、负反馈、hint |
| `lib/state.js` | 205 | 会话级状态（锁、已注入记录） |
| `lib/config.js` | 199 | `router.config.json` 读写与默认值 |
| `lib/distill.js` | 194 | 日志蒸馏辅助 |
| `lib/groups.js` | 156 | 小组（多技能捆绑） |
| `lib/aliases.js` | 149 | 中文别名表 |
| `lib/render.js` | 121 | 注入正文/提示文本渲染，**四种形状**（含 `renderGroupHint`） |
| `lib/log.js` | 73 | jsonl 日志追加 |

测试目录 `_router_test/`：23 个 `.mjs`（`e2e.mjs` / `e2e2.mjs` 命名不带 `.test`，按 `<name>.test.mjs` 拼路径的批量脚本会漏掉它们）。

## 3. RPC endpoint 全表（21 个）

`alias-add` `alias-enable` `alias-remove` `aliases` `categories` `category-autofill` `category-save` `config-save` `learn-run` `learned` `log` `ping` `reload` `scene-autofill` `scene-delete` `scene-lock` `scene-save` `scenes` `status` `translate-missing` `tune`

按用途分组：别名 4、场景 5（`scenes`/`scene-save`/`scene-delete`/`scene-lock`/`scene-autofill`）、分类 3、学习 2、配置 2（`config-save`/`reload`）、可观测 3（`log`/`status`/`ping`）、其他 2（`translate-missing`/`tune`）。

> 写 HANDOFF 时踩到的第一个坑：凭印象写「13 个 endpoint」，`grep case` 数出来是 21。这类**数字类陈述必须用命令复核**，不要凭记忆。

## 4. 验证闭环（改完必跑）

1. **单测**：`_router_test` 全量跑，末态是 `pass=394 fail=0`（弹窗专项 `popover.test.mjs` 5 项：绝对定位子元素 / 容器 relative / JS 不再算 left·bottom / 尺寸仍内联 / 尺寸记忆与关闭方式仍在）。
2. **同步**：`node _router_test/sync-sources.mjs`，必须是 `hash 相同 == 文件数`。
3. **重启 DSH** 后看运行证据，而不是问用户「好了吗」。

## 5. 运行期证据怎么读

- 锁文件：`{"session-<uuid>": ["写代码"]}` —— 键是 session id，值是锁定场景列表。
- 统计行：`stats: {"injected":28,"hinted":3,"considered":63,"corrected":0,"reinjected":0}`。
- 日志尾部关键行：`12:32:14 inject-locked locked-default scene=写代码 skill=diagnosing-bugs+tdd+implement-spec` —— `inject-locked` 说明场景锁生效并压过了默认判定；`scene=-` 的行是未锁定的常规打分。

## 6. UI 位置自查：用 MCP 自己点，别让用户点

排查「弹窗飞到别处」时，直接 `windows_desktop` 截图 + 点击比让用户描述快一个数量级：

- 截图可只截区域（如 `(380,560,1420,1040)`），省 token 且放大细节。
- 结果里的 `Screenshot Coordinate Scale: 1.333333` 是**预览缩放**，所有 loc 参数要乘回去；区域坐标是虚拟桌面坐标。
- 流程：截图定 pill 位置 → `Click` 点开 → 再截图，用「预览坐标 × 1.333」量出元素边缘做对比。定稿时量得 pill 左沿 823 / 弹窗左沿 820、pill 上沿 971 / 弹窗底边 973，差 2px 属抗锯齿误差。
- 第一次点击可能被 `USER_CONTROL` 挡下（用户正在操作），等 10–15 秒重试即可。

## 7. HANDOFF.md：交接文件

写在运行副本根目录：`C:/Users/XYD/.dsh/profiles/desktop/node_modules/dsh-skill-router/HANDOFF.md`，`8446 字节`，八节：这是什么 / 文件地图 / 判定链六步 / 数据文件（哪个存盘即生效、哪个要重启）/ 七个代价最高的坑（现象→原因→绕过）/ 跑测试 / 已知边界（五条做不到）/ 还没做的（Q5 软加权、小组自动生成、`scene-autofill` 覆盖不到小组）。已随 sync-sources 同步进 `plugin-sources`。

**续作成本控制**：本次会话已 600+ 条消息，每次请求都要重算整段历史，三次返工后用户明确抱怨花费。后续新需求开新会话，只让它读 `HANDOFF.md` + 对应源码即可，不带旧历史。交接文件的写法就是为此：不写过程，只写结论、路径、命令、坑。

## 8. 交接写作时自查出的错（说明为什么要复核）

- `rpc.js`：印象 13 个 endpoint → 实际 21 个，已改为清单。
- `render.js`：印象「三种形状」→ 实际四种（多一个 `renderGroupHint`）。
两处都是**同一类错**：把「大概记得」写成了「确定」。凡是数字、文件名、endpoint 名，交付前用命令数一遍。
