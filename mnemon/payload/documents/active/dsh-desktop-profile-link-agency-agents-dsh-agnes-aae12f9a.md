---
id: "aae12f9a-1ec4-4653-a756-3919fb82a248"
title: "DSH desktop profile：清掉悬空 link 插件、升 agency-agents、装 dsh-agnes-studio 并配 AGNES_API_KEY 的实操记录"
description: "desktop profile 维护手册：link 依赖四位置清除法、minimumReleaseAgeExclude 与 pnpm 供应链策略的冲突、dsh-agnes-studio 挂进 bundles、宿主 .env 只在启动时加载 AGNES_API_KEY，以及 loadProfile 验收证据。"
status: "active"
created_at: "2026-10-24T16:04:00.435Z"
updated_at: "2026-10-24T16:04:00.435Z"
content_hash: "e032d93cf1cb37811312ea31389de3d76e2a83a9833af15d84d3e1a098d1c6ad"
source_paths:
  - "_verify-profile.mjs"
session_ids:
  - "99fcf205-8305-4b46-98f1-b3c379b7069a"
memory_body_ids:
  []
---

# DSH desktop profile 维护：卸载悬空 link 插件 / 升级 bundled 插件 / 配置 AGNES_API_KEY

本记录承接安装侧流程（见文档 `3ba8b3de-fafd-49af-a5b3-727d40cfa972`「手动把插件装进 DSH desktop profile」），补齐**卸载、版本升级、密钥配置**三类操作，全部在真机跑过并留下验收输出。工作区 `D:\DeepSeek Harness\插件和软件安装与配置`，profile 目录 `C:\Users\XYD\.dsh\profiles\desktop`。

## 一、卸载 `link:` 依赖必须先清四个位置

现象：`agnes-image-dsh` / `agnes-video-dsh` 两个本地 link 插件被移出 profile 后，插件页仍报错，`loadProfile` 的 `skippedBundles` 里一直挂着这两条。原因是"卸载"只删了一处，而 pnpm + 应用 loader 各看一处：

| # | 位置 | 不清理的后果 |
| --- | --- | --- |
| 1 | `package.json` → `dependencies` | pnpm 下次 install 想重新解析，路径不存在即报错 |
| 2 | `package.json` → `dsh.profile.bundles` | 应用 loader 仍尝试加载，进 `skippedBundles`，插件页红字不消失 |
| 3 | `node_modules/<name>`（pnpm 建的 junction） | 悬空软链，`readManifest` 失败 |
| 4 | `pnpm-lock.yaml` → `importers['.'].dependencies` | `pnpm install` 认为依赖仍在，与 package.json 不一致 |

清理后验收判据：脚本打印 `agnes in lockfile: 0` 且 `loadProfile skipped=[]`。**注意 `pnpm install --frozen-lockfile` 不会替你删 lockfile 里的悬空条目**，必须手改 importer 段。

编辑这些文件前必须先 `read` 一次，否则工具直接拒绝写入（`file has not been read`）。

## 二、bundled 插件升级会被 pnpm 最小发布年龄挡住

`@michengai/dsh-agency-agents` 1.2.11 → 1.2.12 时，`pnpm install` 报供应链策略失败：发布不足最小年龄。`pnpm-workspace.yaml` 里的白名单是**按精确版本**写的，改依赖版本必须同步改白名单，否则安装被拒：

```yaml
minimumReleaseAgeExclude:
  - '@michengai/dsh-skills-manager@1.2.13'
  - '@michengai/dsh-agency-agents@1.2.12'   # 与 package.json 版本保持一致
```

升级成功输出形如 `✓ Lockfile passes supply-chain policies (282 entries)` + `Done in Xs`，随后用 loader 复验 `skipped=[]` 即表示新版本通过 `evaluatePluginCompatibility`（版本告警随之消失）。

## 三、把 `dsh-agnes-studio` 挂进 profile

市场插件装好后只是出现在 `dependencies`，还要进激活列表，否则侧边栏没有入口、`AGNES_STUDIO_GUIDANCE` 也不注入：

1. `package.json` → `dependencies` 加 `"dsh-agnes-studio": "0.7.1"`；
2. `package.json` → `dsh.profile.bundles` 末尾追加 `"dsh-agnes-studio"`；
3. `pnpm install`（无新版本可跳过）→ 跑验收脚本。

验收脚本（工作区 `_verify-profile.mjs`，用应用自己的 `@deepseek-ai/dsh-app-boot` 而非猜规则）关键判读：

- `loadProfile layers=...|@michengai/dsh-agency-agents|@deepseek-ai/dsh-experimental-auto-review|dsh-agnes-studio|dsh-chat-wallpaper`
- `loadProfile skipped=[]`
- `wallpaper layer: [{"insert":[{"id":"chat-wallpaper","name":"dsh-chat-wallpaper"}]}]`

**坑**：在插件页做卸载/重装会把 `dsh.profile.bundles` 里别的条目冲掉（本次 `dsh-chat-wallpaper` 被悄悄移除、`@michengai/dsh-skills-manager` 从 dependencies 消失）。每次改完 profile 都要读一遍 bundles 列表核对，别只信 UI。

## 四、AGNES_API_KEY 落在宿主 `.env`，只在启动时读

插件侧解析顺序（`dsh-agnes-studio\lib\index.js`，`resolveKey` 附近）：

1. `ctx.credentials.resolve('agnes-api-key')`（DSH 凭据）
2. 回落 `process.env.AGNES_API_KEY`

所以两条路都行；走 `.env` 更省事。文件位置 `C:\Users\XYD\.dsh\.env`（即 `DSH_HOME` 下的 `.env`，`dsh-app-boot` 用 `process.loadEnvFile(resolve(dir, ".env"))` 读取，缺文件静默回落 ENOENT）。格式就是一行 `AGNES_API_KEY=sk-...`。

关键副作用：**DSH 只在进程启动阶段 loadEnvFile**，已运行实例里没有该变量 —— 写完必须完全退出（含托盘）再启动，否则面板一直提示"需要 Key"。

验证手段（不扣额度）：

- `node -e "process.loadEnvFile('C:/Users/XYD/.dsh/.env')"` 后检查 `AGNES_API_KEY` 长度（`sk-` + 48 = 51）；`GET https://api.agnes-ai.cn/v1/models` 实测 **200**，返回含 `agnes-2.5-flash / agnes-2.5-pro / agnes-image-2.1-flash / agnes-image-2.5-flash / agnes-video-2.5`。
- 未验证项：真实生成请求（会扣额度）没打，生图/生视频链路仍属未验证。

## 复验口径（本机惯例）

改 profile 后一律按"改文件 → pnpm 实跑 → 应用自带 loader 复验 → 重启后看 UI"四步走，前三步有输出可引用，第四步只能交代给用户执行。备份文件沿用 `<file>.bak2-<yyyymmdd>` 命名，改 `pnpm-lock.yaml` 走手改 importer 段而非 `--frozen-lockfile`。
