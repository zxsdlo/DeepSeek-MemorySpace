---
id: "3ba8b3de-fafd-49af-a5b3-727d40cfa972"
title: "手动把插件装进 DSH desktop profile（Electron 版）：junction + bundles + lockfile + loadProfile 验证"
description: "dsh plugin CLI 装不了 desktop profile 时的等价手工安装流程（node_modules junction、package.json link 依赖、dsh.profile.bundles、pnpm-lock importer 条目、备份），用 @deepseek-ai/dsh-app-boot 的 loadProfile 验收，含 skippedBundles 容错行为与 agnes 双插件链接失效残留。"
status: "active"
created_at: "2026-10-24T14:38:18.934Z"
updated_at: "2026-10-24T14:38:18.934Z"
content_hash: "5f5e28691bb8fe1d3c96aaf561af088bf9cbc1f395503ed65722688a0992948e"
source_paths:
  - "dsh-chat-wallpaper/package.json"
  - "dsh-chat-wallpaper/cordis.patch.yml"
  - "_verify-profile.mjs"
session_ids:
  - "dee7ac0a-95b2-49fa-9cfe-494c7ffd030b"
memory_body_ids:
  []
---

# 手动把插件装进 DSH desktop profile（Electron 版）

场景：把本地插件（本例 `dsh-chat-wallpaper`）装进 DSH 桌面应用的 `desktop` profile，并让它重启后激活。
`dsh plugin --profile desktop install` 在 Electron 分发里不可用（CLI 是 npm 包形态，desktop profile 由应用独占），因此做**等价手工安装**。

## 关键路径

| 项 | 值 |
| --- | --- |
| 工作区 / 插件仓库 | `D:\DeepSeek Harness\插件和软件安装与配置` |
| desktop profile | `C:\Users\XYD\.dsh\profiles\desktop` |
| DSH 实现 checkout | `D:\DeepSeek Harness\resources\app.asar\dsh\` |
| npm 版 CLI（含 dsh-plugin-manager） | `C:\Users\XYD\AppData\Roaming\npm\node_modules\@deepseek-ai\dsh\` |

## 四处改动（缺一不可）

1. **junction**：`<profile>\node_modules\<包名>` → 仓库绝对路径，用 `New-Item -ItemType Junction`。
   与 pnpm `link:` 依赖装出来的 node_modules 产物等价。
2. **`<profile>\package.json`**：
   - `dependencies` 加 `"<包名>": "link:D:/DeepSeek Harness/插件和软件安装与配置/<repo>"`（**正斜杠**绝对路径）；
   - `dsh.profile.bundles` 数组末尾追加包名（顺序即层叠顺序，追加即在栈尾）。
3. **`<profile>\pnpm-lock.yaml`**：`importers: .: dependencies:` 下补该包，`specifier` 与 `version` 都写同一个 `link:` 路径。照抄同文件里已有 `link:` 条目（如 agnes）的形态即可，`lockfileVersion: '9.0'`。
4. **备份**：同目录留 `package.json.bak-<日期>`、`pnpm-lock.yaml.bak-<日期>` 以便回滚。

## 验收（用应用自己的 loader，而不是猜）

写 `_verify-profile.mjs`，直接 `import` `@deepseek-ai/dsh-app-boot` 并调用 `loadProfile(dir, ...)` / `loadProfileDirectory(...)`，检查：

- `layers` 末项是新增包名（整条链：`@deepseek-ai/dsh-base | @deepseek-ai/dsh-web-app | ... | @deepseek-ai/dsh-experimental-auto-review | dsh-chat-wallpaper`）；
- 新包层里能看到它自己 `cordis.patch.yml` 解析出的 patch（本例 `[{"insert":[{"id":"chat-wallpaper","name":"dsh-chat-wallpaper"}]}]`）；
- `require.resolve` 能到包 `main`（`lib/index.js`）与 `dsh.client` 导出（`lib/client.js`）；
- `skippedBundles` 里**没有**新包。

`loadProfile` 返回 `keys=name,dir,layers,patchPath,patches,skippedBundles`；`loadProfileDirectory` 的关键逻辑在 `@deepseek-ai/dsh-app-boot` 的 `lib/index.js`（约 1015 行）：逐 bundle `resolveBundleDir` → 读 `dsh.bundle` → `evaluatePluginCompatibility` → 收集 `bundlePatchPaths`，任一 bundle 抛错只进 `skippedBundles`，**不影响其它层**。

## 行为要点与坑

- **必须完全退出应用再启动**（托盘退出，确认进程全关）。只刷新页面不够：改了 `lib/*.js` 类文件后会出现 `web boot: 1 entry did not activate`。
- `skippedBundles` 的报错文案：`dsh: cannot resolve profile bundle "<名>" from the dsh installation or <profile>; run 'dsh plugin --profile desktop install' if its dependency is not installed`。
- **已知残留**：`agnes-image-dsh` / `agnes-video-dsh` 的 `link:` 目标目录已不存在，desktop profile 每次 boot 都会 skip 这两个（不致命）。修法二选一：给仓库来源重灌，或把它们从 `dependencies` + `dsh.profile.bundles` 一起清掉。参见 `57c4e049-ab98-46e4-b013-b3e85bc6549f`（agnes-image-dsh 实现与接入排错）。
- 手写的 lockfile 条目是照 `link:` 形态抄的，未实跑 pnpm 验证：下次在应用内装插件触发 lockfile `reconcile` 时可能被重算。备份在手，最坏重跑一次应用内安装。
- 插件装了也可能"没效果"：`dsh-chat-wallpaper` 零媒体默认无视觉变化，媒体目录
  `C:\Users\XYD\.dsh\boot-animation\videos\`（开场视频）与 `C:\Users\XYD\.dsh\chat-wallpaper\`（聊天底图，jpg/jpeg/png/webp/gif/avif/bmp，可多张）。
