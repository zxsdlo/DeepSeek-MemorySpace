---
id: "1109c4e1-98e9-449a-ab60-790973c561d6"
title: "dsh-skill-router「删除技能」落地：skill-delete.js 回收区 + 四处引用清理 + 拒删白名单（49 断言、23 套件全绿）"
description: "dsh-skill-router 新增 delete-skill 的实现交接：lib/skill-delete.js 回收区移动与跨卷退让、categories/scenes/groups/learned 四处引用清理、node_modules 受保护拒删理由、rpc.js 分支落点、client.js 红按钮与二次确认、测试与双副本同步口径，以及外部浏览器访问 GUI 401 的验收限制。"
status: "active"
created_at: "2026-11-30T14:45:26.835Z"
updated_at: "2026-11-30T14:45:26.835Z"
content_hash: "f206111c4e73a7317c52610ea3122df11b964393015057a3ef140eb38b8f11df"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/skill-delete.js"
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "_router_test/skill-delete.test.mjs"
session_ids:
  - "mnemon-review-v1-bf8c2579-9772-40df-ad33-b4f9b7a28287"
memory_body_ids:
  []
---

# dsh-skill-router：新增「删除技能」（磁盘回收 + 引用清理 + 拒删）

沿用既有面板/通道口径（见 [`041c482c`](041c482c-9f38-44bc-8613-5b8b1c9367fc) 的 client.js 加载格式与 rpc 契约、[`00263619`](00263619-c30c-4a70-ab8e-9652b99b1a55) 的 scene-save/scene-delete 建改合一思路）。本文只记「删除技能」这一次增量。

## 1. 磁盘层（新文件 `lib/skill-delete.js`）

- 删除不是 `rm`：把技能目录 **rename 进回收区** `C:/Users/XYD/.dsh/skills-manager/deleted-skills/<时间戳>-<技能名>`，可人工恢复。
- 备份目录与技能根不同卷时 rename 抛 `EXDEV`，退化为「复制到回收区 + 删源」，仍保证回收区里有一份完整副本。
- 返回结构携带 moved 数量与回收区路径，供 RPC 回给面板显示（`归好 N 个技能` 一类提示沿用 client 既有 `setNotice`）。

## 2. 引用层（四个数据文件 + 学习样本）

删完目录必须同时清引用，否则面板里会留「指向已不存在的技能」的死条目：

- `categories.json`：从各分类的 `skills` 移除，并从 `muted` 移除；
- `scenes.json`：从场景的 `skills` 移除；
- `groups.json`：从分组的 `skills` 移除；
- `aliases.learned.json`（学习/别名库）：清别名、污点（penalty/taint）、屏蔽标记、学习样本中该技能名的记录。
- 清理只针对**目标技能名精确匹配**，不得顺手删掉名字相近的其他技能。

## 3. 拒删白名单（三条）

1. 插件自带（`node_modules` 内随包发布的技能）→ 拒删，理由是「随包发布，删了会回来」，避免用户以为删成功；
2. 目标目录找不到 → 拒删并回明确原因；
3. 非法/坏技能名（路径穿越、空名等）→ 拒删，不做路径拼接。

## 4. 通道与 UI

- `lib/rpc.js`：新增分支 `category-save { op: "delete-skill" }`（约 `rpc.js:790` 附近，紧邻既有 `trashDir: DEFAULT_TRASH_DIR` 配置行 `rpc.js:793`）；成功返回后列表刷新即无该技能。
- `lib/client.js`：红色危险按钮置于「翻译没翻的」右侧；**二次点击确认**（3 秒不点自动回落），`busy` 期间禁用，成功后 `setEditing(null)` 收掉编辑抽屉、清 `picked`/选中态。勾选与取消勾选类操作不关抽屉的既有约定保持不变。

## 5. 验证口径

- 新增 `_router_test/skill-delete.test.mjs`：**49 断言全过**，覆盖真磁盘目录移动（含回收区落地校验）、四个 JSON 真读写、三类拒删、RPC 删除后列表无该技能、面板源码锁（按钮位置/二次确认/busy/清选中态）。
- 全量 **23 个测试套件 fail 0**（含 lock 59、category-detach 30、translate 29 等既有套件回归）。
- 双副本同步：`profiles/desktop/node_modules/dsh-skill-router` → `plugin-sources/dsh-skill-router`，22 个文件写入后 sha256 全同；`router.config.json` 未改动（hash 两侧一致）。同步用 read+write 而非 `cpSync`，避免硬链接同 inode 触发 `ERR_FS_CP_EINVAL`。

## 6. 验收限制（真界面点击这一轮没做成）

- 本机无 Chrome（`C:/Program Files/Google/Chrome/Application/chrome.exe` 不存在），有 Edge（`C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`）。为跑 playwright 去装 chromium 是错误动作，已中止，只留 `~/AppData/Local/ms-playwright` 约 8KB 元数据，无浏览器落地。
- 改用 Edge 打开 `http://127.0.0.1:51842` 也是 **401 Unauthorized**（标题「连接到此 Host」）：该 GUI 入口要桌面 app webview 携带的 token，外部浏览器进不去。结论：外部浏览器自动化无法验收此面板，真机点击必须由用户重启 DSH 后自行完成。
- 因此本次交付为「代码 + 测试 + 双副本同步已完成，界面待用户重启后点击验收」；面板改动需重启 DSH 才生效（同 `00263619` 的 host 端 rpc 结论）。

## 7. 未完成 / 下一步

- 重启后按三步点验：分类抽屉里技能行的红按钮 → 二次确认 → 该技能从列表与分类/场景/分组中同时消失。
- 若日后要自动化点验，需先具备能在桌面 webview 内驱动的手段，而不是外开浏览器。
