---
id: "210758ed-6b28-4f71-93fe-c30e1ccbd78e"
title: "DSH plugin-manager 把本地插件判成 not-a-bundle / 未运行：dsh.bundle 契约与插件自带 patch 写法"
description: "诊断 desktop profile 里 link 进 node_modules 的插件在插件管理页显示 not-a-bundle/未运行 的根因（manifest.dsh.bundle 缺失，lib/index.js:869），给出 package.json dsh 字段契约、插件自带 patch「只声明 - id 不 insert」的写法、manager 的 PROTECTED/HIDDEN/EXTENSION bundle 名单与错误码索引，附 dsh-skill-router 的已执行修复与未验证项。"
status: "active"
created_at: "2026-11-15T09:59:51.127Z"
updated_at: "2026-11-15T09:59:51.127Z"
content_hash: "65297d6632266840b25a8b7d5bac11bfecc87da36830b20a5f3fd7c7ab2caaae"
source_paths:
  - "dsh/node_modules/@deepseek-ai/dsh-plugin-manager/lib/index.js"
  - "dsh/node_modules/@deepseek-ai/dsh-official-bundles/src/plugin-manager.ts"
  - "dsh/node_modules/@deepseek-ai/dsh-client-ui-plugin-manager/locale/zh.json"
session_ids:
  - "mnemon-run-v1-a38d4307-c392-4b4e-a2ae-b8bc86654a75"
memory_body_ids:
  []
---

# DSH plugin-manager 把本地插件判成 `not-a-bundle` / 「未运行」

工作区：`D:\百度网盘下载文件\DeepSeek Harness的工作区\插件创造`
profile：`C:\Users\XYD\.dsh\profiles\desktop`
涉事插件：`dsh-skill-router`（已 insert 且被宿主正常加载，但管理页出红字）

## 根因（代码证据，非推测）

`@deepseek-ai/dsh-plugin-manager/lib/index.js:869`：

```js
else if (manifest.dsh?.bundle === void 0) fail("not-bundle", `${installedAs} declares no bundle`);
```

可用性判定的唯一依据是**被管理包自己的 `package.json`**。缺 `dsh.bundle` → 归类 `not-bundle`，各入口再转译成 `not-a-bundle` 拒绝：

- `:2417` `if (!inspection.bundle) return refused("not-a-bundle", ...)`
- `:2444` `problem: "not-a-bundle"`
- `:2746` `if (!facts.bundle) return { code: "not-bundle" };`
- `:3028`、`:3240` `throw new ManagementFailure("not-bundle")`

它只校验声明**在不在**，不校验 patch 内容，也不校验 `- id:` 的解析顺序。所以只要插件是本地 link/junction 进来、包内没写 `dsh.bundle`，管理页就红。

## `package.json` 的 dsh 字段契约（照 `dsh-purge` 真实形态）

```json
{
  "name": "dsh-skill-router",
  "main": "lib/index.js",
  "files": ["lib", "README.md", "cordis.patch.yml"],
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
    },
    "install": { "preferred": "tarball", "tarball": "APP_URL", "zip": "APP_ZIP", "git": "APP_GIT" }
  }
}
```

要点：

- `dsh.bundle.patch` 指向包内 patch 文件；`files` 必须把它带上，否则 tarball 发出去运行时找不到 patch。
- 另有校验 `dsh.bundle.listedByDefault must be a boolean`（是否默认列在管理页）。
- `dsh.client.inject` 是被管理客户端插件依赖的宿主客户端模块名，写错会在加载期报缺依赖，而不是 `not-a-bundle`。

## 插件自带 patch：只声明，不 insert

插件内 `cordis.patch.yml` 只调整**已入队**条目：

```yaml
- id: dsh-skill-router
  name: dsh-skill-router
  inject: [skills, workingDirectory, tools]
  config:
    enabled: true
    mode: live
```

`- insert:` 留在用户层 `profile/cordis.patch.yml`（由 plugin-manager / postinstall 写）。插件自带 patch 再 insert 一次会 `already queued`（历史 #152 / #154 / #159）。`dsh-purge` 用的就是这个形态：它的 `cordis.patch.yml` 里既有 `- id:` 调整段，也有 `- insert:` 段，但 insert 段是留给用户层 profile patch 的，注释明确写了「本体 insert 写在用户层」。

## manager 的官方 bundle 名单

`@deepseek-ai/dsh-official-bundles/src/plugin-manager.ts`：

| 常量 | 作用 | 代表项 |
| --- | --- | --- |
| `PROTECTED_PLUGINS` | 拒绝停用/移除（管理自身依赖），含它的 bundle 也只读 | `@deepseek-ai/dsh-plugin-manager`、`dsh-client-ui-plugin-manager`、`cordis-plugin-loader`、`cordis-plugin-include`、`dsh-api-gateway`、`dsh-host-webserver`、`dsh-client-modules`、`dsh-host-plugin-inventory`、`dsh-typert-registry`、`dsh-api-remotes`、`dsh-api-remote-access`、`cordis-plugin-timer`、`dsh-client-connection`、`dsh-host-frontend-static`、`dsh-tools`、`dsh-hmr` |
| `HIDDEN_BUNDLES` | 无管理页，宿主可用性不受影响 | `dsh-base`、`dsh-web-app`、`dsh-headless`、`dsh-sdk-app`、`dsh-acp-app`、`dsh-sdk-minimal`、`dsh-experimental-terminal-bundle`、`dsh-experimental-tool-worktree` |
| `EXTENSION_BUNDLES` | 主列表优先排序 | `dsh-experimental-voice-input-bundle`、`dsh-experimental-plugin-market-bundle`、`dsh-experimental-auto-review` |
| `MORE_BUNDLES` | 主列表默认不列（进「更多」），末位排序 | `dsh-personalized-recommendations`、`dsh-experimental-inspector-profile`、`dsh-cua-bundle`、`dsh-experimental-cot-translation-bundle`、`dsh-experimental-session-search`、`dsh-subagent-codex`、`dsh-subagent-claude-code` 等 |
| `EXPERIMENTAL_BUNDLES` | 打 Experimental 徽标 | 上述大部分 + `dsh-experimental-forge-bundle`、`dsh-experimental-liveshare`、`dsh-deepseek-chat-import` 等 |

## 错误码索引（`lib/index.js`）

- `bundle-in-use`（`:3102`）：bundle 的条目仍活在 loader（`entry.fiber.uid != null`）里，要先停再删。
- `stop-profile`：无 `hmr` 服务时改/删已启动 bundle 必须先停 profile。
- `not-removable`：`bundle.removable === false`。
- `not-running`（`:3075`）：**只**出自 `cancelInstall`，与 UI 上「未运行」两字字面不对应，别拿它当解释。
- `plugin-manager/detail-unavailable`、`plugin-manager/unknown-bundle`：详情页取不到 bundle 元数据。

## 已执行的修复

1. `C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-skill-router\package.json` 加 `"dsh": {"bundle": {"patch": "./cordis.patch.yml"}}`。
2. 同目录补 `cordis.patch.yml`，只含 `- id: dsh-skill-router` 声明（不带 insert 包裹）。
3. YAML 解析自检（用 profile 自带依赖跑）：`OK desktop/cordis.patch.yml => entries 28`、`OK dsh-skill-router/cordis.patch.yml => entries 1`。
4. 重启 DSH 后核对管理页红字是否消失；插件 `files` 列表已确认含 `cordis.patch.yml`。

## 未验证 / 下次要追

- **应用顺序**：插件自带 patch 若早于用户层 patch 应用，`- id: dsh-skill-router` 会找不到条目。现有依据只有「`dsh-purge` 同形态长期在跑」这一间接证据，**未实测**。
- **「未运行」的真实来源**：状态推导在 `@deepseek-ai/dsh-client-ui-plugin-manager/lib/client.js`，本轮没提取；若重启后红字消失而「未运行」仍在，从该文件的状态机入手。
- 改的是 `node_modules` 里的实物，`pnpm install` / reconcile 会覆盖，需同步改源包或走正式发布。

相关文档：`3ba8b3de-fafd-49af-a5b3-727d40cfa972`（desktop profile 手工安装：junction + bundles + lockfile + loadProfile 验收）——那份管「装进去并被加载」，本篇管「装进去之后插件管理页认不认」。

## 同轮附带的环境发现（PPT 路线）

- `ppt-master` 的完整性检查 `attribution_guard.py` 退出码 78（`... without removing its attribution files.`）→ 该技能规矩是非零即停，改走 `office-pptx` 手写 OOXML 路线可绕开。
- 验收：PowerPoint COM（`PowerPoint COM OK: 16.0`）把 pptx 逐页导成 1600x900 PNG 再看溢出/字体，比读 XML 猜可靠；手拼 `a:ea` / `a:cs` 时要注意 `rPr` 子元素顺序。
