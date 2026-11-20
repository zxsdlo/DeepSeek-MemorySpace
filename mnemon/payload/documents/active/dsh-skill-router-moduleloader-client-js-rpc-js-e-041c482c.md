---
id: "041c482c-9f38-44bc-8613-5b8b1c9367fc"
title: "dsh-skill-router 一期界面落地：手写 __ModuleLoader__ 的 client.js、rpc.js 七个 endpoint 与 mock 验证口径"
description: "从「界面尚未开工」到一期代码落地的实现记录：client.js 手写加载格式与 exports/name 约定、rpc.js 的 host↔client 通道与 payload 契约（ping/status/scenes/log┬unknown endpoint）、package.json 1.1.0 的 exports[\"./client\"] 与 dsh.client.inject、16 文件同步与 23 用例全绿、runtime.state.penalties 崩溃修复，以及三条真机未验证风险。"
status: "active"
created_at: "2026-11-15T13:29:58.631Z"
updated_at: "2026-11-15T13:29:58.631Z"
content_hash: "e0a4f03f3ac4ac27a3a84c1da07e2f4556d6bf6e84049037e21b5f2ecdbc25c5"
source_paths:
  - "plugin-sources/dsh-skill-router/lib/client.js"
  - "plugin-sources/dsh-skill-router/lib/rpc.js"
  - "plugin-sources/dsh-skill-router/lib/index.js"
  - "plugin-sources/dsh-skill-router/package.json"
session_ids:
  - "mnemon-run-v1-935bf940-12c4-494e-9556-2bfc0b711840"
memory_body_ids:
  []
---

# dsh-skill-router 一期界面：代码落地（待重启真机验收）

承接 [`fdd293f9`](fdd293f9-9cf1-42a8-9aa5-cf8dcf9c493a)（界面设计基线，当时状态是「尚未开工」）、[`65b5146b`](65b5146b-237e-4e0d-8e76-d5b34504bae7)（agent 侧 8 文件插件）、[`3cd82fad`](3cd82fad-e917-4b4e-9f11-324db5afcae9)（场景表与重启验收）。本篇只记**一期界面新增的三个产物**与它们的契约。

## 1. 新增与改动的文件

| 文件 | 规模 | 作用 |
|---|---|---|
| `plugin-sources/dsh-skill-router/lib/client.js` | ~38 KB | 浏览器端面板，**手写** `window.__ModuleLoader__` 模块格式，不用打包器 |
| `plugin-sources/dsh-skill-router/lib/rpc.js` | ~10 KB | host↔client 数据通道，7 个 endpoint |
| `plugin-sources/dsh-skill-router/package.json` | 45 行 | 升到 1.1.0，加 `exports["./client"]` 与 `dsh.client` |

`lib/index.js` 从 8 文件的规模增长到 ~52.9 KB，新增两处接线：
- 第 23 行 `import { registerRpc } from "./rpc.js";`
- 第 1147 行 `registerRpc(ctx, runtime);`（在 pre-step 注册之后，同一 `inject`/`apply` 生命周期里）

## 2. package.json 的必要字段

```json
"exports": { ".": "./lib/index.js", "./client": "./lib/client.js", "./package.json": "./package.json" },
"dsh": { "bundle": { "patch": "./cordis.patch.yml", "listedByDefault": true },
         "client": { "platform": "web",
                     "inject": ["@deepseek-ai/dsh-client-connection",
                                "@deepseek-ai/dsh-client-ui-layout",
                                "@deepseek-ai/dsh-client-ui-sidebar",
                                "@deepseek-ai/dsh-client-ui-renderer"] } }
```

`dsh.client.inject` 这一组包名是**照 `dsh-mnemon` 的 package.json 抄的格式**，不是从加载器源码推出来的——这是三条未验证风险之一。

## 3. client.js 的对外约定（可直接用于新插件）

- `name = "dsh-skill-router/client"`（带 `/client` 后缀，和主入口 `dsh-skill-router` 区分）
- `inject = ["slots", "layout", "connection"]`
- 导出 `apply`（函数）与 `MainPanel`（组件函数）

在宿主 stub 里跑 dispose 链，实测输出：

```
inject(main) / inject(sidebar.panellist)
register(main, key=skill-router, order=-)
register(sidebar.panellist, key=skill-router, order=32)
dispose 链跑完，未抛异常
```

即侧边栏面板靠 `slots.inject(<slot>, () => slots.register(...))` 注册，面板切换走 `layout.selectPanel(...)`；`connection` 通过 `inject: () => ({ connection: ctx.connection, ... })` 传给面板组件。`dsh-mnemon` 里同样的写法是 `ctx.connection` + `ctx.slots.inject/register`，**没有** `ctx.get("connection")`。

## 4. rpc.js 的通道与 payload 契约

通道名 `dshSkillRouter`；mock 里 `ctx.inject = ["connection"]`、`rpc.handle("dshSkillRouter")` 后可直调。

| endpoint | 成功返回要点 |
|---|---|
| `ping` | `{ok:true, at, dir}` |
| `status` | `ok`、`enabled`、`mode:"live"`、`thresholds{threshold 0.3, hardThreshold 0.52, margin 1.45, sceneLimit 3, judgeMax 6, fallbackJudge true, maxPerTurn 1}`、`counts{skills, scenes, sceneSkills, aliases, learned, samples}`、`stats{injected, hinted, considered, corrected}`、`penalties[{skill, weight}]`、`sceneStats[{name, hits, lastAt}]`、`latest`、`paths`、`pluginDir` |
| `scenes` | `{ok:true, limit:3, skillsPerScene:5, version:1, scenes, badRefs, path}` |
| `log` | `{ok:true, total, entries, decisions, path}` |
| 其它 | `{ok:false, error:"未知 endpoint：X"}` |

错误一律走 `{ok:false, error}` 信封，不抛异常；面板侧因此只需要一条错误提示条。

## 5. 踩到的真实缺陷：payload 构造与宿主对象不一致

mock 首跑 `status` 返回 `{"ok":false,"error":"runtime.state.penalties is not a function"}`。定位发现 `state.js` 里 `penalties()` 在（第 114 行），但 `RuntimeState` 实例在测试路径下没挂上同名方法；同一处 `rpc.js:133-134` 还直接读 `runtime.state.data.stats`。同类问题在 `learn.snapshot()`（`learn.js:353`，返回 `{skills, samples, smudges, disabled, ...}`）上也有：`status` 用 `runtime.learn.official(name).length` 求和得 `learned`，而不是读 snapshot 的字段名。

**通用教训**：host 侧 payload 构造函数必须对着运行时对象的**真实方法名**写，并且用「只注入 connection 的最小 ctx + stub slots/layout」跑一遍，否则只有真机才炸，而真机炸的时候面板是一片空白。

## 6. 已验证 / 未验证

已验证：`node --check` 12 个模块全 OK；`registerRpc` 接线在 `index.js:23/1147`；单元测试 **23 过 / 0 挂**；`plugin-sources` → profile `node_modules` 同步 **16 个文件，hash 不一致 0 个**；profile 的 `bundles` 含 `dsh-skill-router`，`dependencies` 为 `file:../../plugin-sources/dsh-skill-router`；mock 下 ping/status/scenes/log/未知 endpoint 全部符合契约。

未验证（三条，真机重启才知道）：
1. `dsh.client` 的 client entry 能否被打包进页面——没读过加载器源码；
2. `ctx.connection` 在手写（非打包产物）client 里拿不拿得到；
3. 真实 RPC 通不通——mock 全过不等于真机过。

排障口径：面板不出现 ≈ 第 1 条（看主进程日志）；面板出现但空白 ≈ 第 2/3 条（错误提示条会显示 `error`）。
