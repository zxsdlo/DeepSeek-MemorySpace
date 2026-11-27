---
id: "cde1d64d-8262-4759-885c-829ca42018ca"
title: "DSH Windows Computer Use（cua-windows）服务未注册：npm 包缺 native helper 的根因、源码构建与 helperPath 钉定流程"
description: "desktop profile 里 cuaAccess 服务从不注册（设置页 cuaAccess/* 全 unavailable、PTC 执行方式与 applicationIcons 一起失效）的根因判定链：dsh-cua-windows npm 分发不含 native/bin/win-x64 helper，apply() 在注册服务前 reject；含 .NET 10 SDK 用户级安装、按 tag sparse clone 源码 dotnet publish、cordis.patch.yml 钉 helperPath 的具体写法与重启后验收方法。"
status: "active"
created_at: "2026-11-24T12:39:17.929Z"
updated_at: "2026-11-24T12:39:17.929Z"
content_hash: "c05df5f7675d2b257a0cc73a0936aac35c1774339612b9a2f2ef94eef33829ef"
source_paths:
  - "_tmp_cua/build-cua-helper.ps1"
  - "_tmp_cua/restart-and-verify-cua.ps1"
session_ids:
  - "mnemon-review-v1-c5fe0fb1-e601-45e6-906e-1da4340d76c3"
memory_body_ids:
  []
---

# DSH Windows Computer Use（cua-windows）helper 缺失的定位与构建

场景：2026-11-24，desktop profile（Windows 11）。现象是设置页所有 `cuaAccess/*` 调用返回 unavailable，PTC 执行方式、`applicationIcons` 等整组开关失效，Computer Use 完全不可用。结论：**不是权限/证书/TLS 问题，是 `@deepseek-ai/dsh-cua-windows` 通过 npm 分发时 `native/bin` 目录为空，helper.exe 根本不存在**。

## 判定链（为什么是「包缺文件」而不是别的原因）

1. `dsh-cua-bundle` 自带 patch 会 insert 三行 provider：`cua-provider-registry`（`@deepseek-ai/dsh-computer-use`）、`cua-macos`（darwin 才启用）、`cua-windows`（win32 才启用，`config: { agentPreset: ptc }`）。见 `D:\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-cua-bundle\cordis.patch.yml`。
2. provider 的 `apply()` 里先 `await prepared`（构造 native helper 客户端、拿 readiness）再注册 `cuaAccess` 服务。helper 路径按 `app.asar.unpacked/.../native/bin/win-x64` 解析；包内无该目录 → 构造阶段 reject → **服务从未注册** → 所有依赖它的 remote 全部 unavailable。这解释了「整组设置一起坏」而不是单点报错。
3. 手工起 helper（独立 smoke test）是成功的，说明 native 侧没被应用控制策略拦：
   `{"type":"ready","protocol":1,"runtimeKey":"061498d3…","pid":27680,"instanceId":"…","launcherId":"…","endpoint":"\\\\.\\pipe\\dsh-cua-…"}`
4. 协议一致性核对（避免构建出「能起但握手失败」的 helper）：
   - helper 侧 `SharedRuntime.cs:48` 输出 `type = "ready", protocol = 1`；
   - provider 侧 `pkg/lib/index.js:225` 是 `protocol: z.literal(1)`，并且校验 `runtimeKey` == helper sha256、`launcherId` == instanceId、帧尾无多余字节。同 tag 构建即一致。

## 构建步骤（可复用脚本 `_tmp_cua/build-cua-helper.ps1`）

前置：**.NET 10 SDK 用户级安装**到 `C:\Users\XYD\AppData\Local\dotnet10`（10.0.404），不动机器 PATH。

1. 按 tag sparse clone `deepseek-harness`，只取 `packages/experimental/cua-windows`：tag `dsh-v0.2.3-alpha.2`。
2. `dotnet publish packages/experimental/cua-windows/native/entry/CuaWindows.csproj -c Release -r win-x64 --self-contained true -o <dir> -p:EnableWindowsTargeting=true`
3. 产物放 `C:\Users\XYD\AppData\Local\DeepSeekHarness\cua-windows\native\bin\win-x64\dsh-cua-windows.exe`：274 个文件、约 206 MB（依赖里 `Microsoft.Windows.SDK.NET.dll` 24.8 MB、`System.Private.CoreLib.dll` 16.0 MB、`PresentationFramework.dll` 15.8 MB 等）。
4. 产物 sha256 = `061498d328b552908e1535a07191b16ef709d19f70d91358192d896dc87d1ce7`，该值同时就是运行时 `runtimeKey`，可用于核对「用的是这份 DLL 集合」。

DSH 升级换 tag 后：改 `-Tag` 重跑构建，再更新 profile 里的 `helperPath`。

## profile 钉定 helperPath

`C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml` 末尾追加（**patch 会整块替换 `config`，所以 `agentPreset` 必须重述**）：

```yaml
# >>> cua-windows: point the Windows Computer Use provider at a locally built helper >>>
- id: cua-windows
  config:
    agentPreset: ptc
    helperPath: 'C:\Users\XYD\AppData\Local\DeepSeekHarness\cua-windows\native\bin\win-x64\dsh-cua-windows.exe'
# <<< cua-windows <<<
```

两个易误判点，均已核实不是问题：

- **该行只有 `id` 没有 `name`**：同文件里 `windows-mcp-bridge` 行也是 id + disabled + config 的形态，且那个桥的工具当前可用 → 这种写法在本 profile 里成立。`yaml.parse` 全文通过（顶层数组 34 项），`id: cua-windows` 行解析出的 helperPath 正确。
- **`config` 缺少其余字段**：`CuaConfigFields`（`config.ts:44-69`）除 `helperPath` 外都带 default，缺失不破坏 Schema。

另外确认：desktop profile 由 Electron 应用独占管理，`dsh --profile desktop ...` 会直接报 `profile "desktop" is managed exclusively by the Electron application`，所以不能靠 CLI 起 profile 来验证，必须重启应用本体。

## 验收

服务在**启动期**注册，改完 patch 必须完全退出并重启 DSH。`_tmp_cua/restart-and-verify-cua.ps1`（配 `.cmd` 双击）做三件事：杀并用 `--force_high_performance_gpu` 重启 `DeepSeek Harness.exe`、轮询 `dsh-cua-windows.exe` 进程、检查 `\\.\pipe\dsh-cua-*` 命名管道，结果写 `_tmp_cua/cua-verify.log`；`-VerifyOnly` 只做后两步。

未重启时的基线实测是红的，可用来区分「补丁没生效」与「补丁生效但另有问题」：

```
20:38:11  helper sha256: 061498d328b552908e1535a07191b16ef709d19f70d91358192d896dc87d1ce7
20:38:15  FAIL: helper process not observed
20:38:15  no dsh-cua named pipe observed
20:38:15  RESULT: still down.
```

## 尚未验证的部分

重启后是否还卡在别处无法在不重启的情况下实测，需要看同一份日志：Windows Graphics Capture 对该窗口的可截性、`requireSystemInputApproval` 在真实会话里的授权流程（会话级 Computer Use 授权只能人工点开，相关结论见 `fe83293a-2f29-4b9e-bea4-c972348f9d9e` 里 windows-mcp/Computer Use 会话开关那一节）。
