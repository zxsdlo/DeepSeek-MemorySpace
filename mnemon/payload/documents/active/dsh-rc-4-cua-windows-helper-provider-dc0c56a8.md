---
id: "dc0c56a8-6488-4bfb-bbce-abeb1a12c388"
title: "DSH rc.4 CUA Windows：旧手工 helper 与内置 provider 握手失配的修复与验收边界"
description: "DSH rc.4 Windows CUA 的旧 helperPath 与新内置 helper 握手失配：症状、根因证据、最小修复、验证边界与回滚。"
status: "active"
created_at: "2026-12-19T00:26:33.190Z"
updated_at: "2026-12-19T00:26:33.190Z"
content_hash: "4ce3b2374ec757152ce27ad1303ccf97956ce3c3f9fcef921fb0b991ac6b7dcd"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-3739395b-a589-44fb-8d54-268fd02f16ea"
memory_body_ids:
  []
---

# DSH rc.4 Windows Computer Use：旧 helperPath 与内置 helper 失配

## 结论

2026-12-19 的桌面环境里，新 provider 配到了 11 月 24 日手工编译的旧 helper：旧二进制能启动，但 `--serve` 不满足新 provider 的启动约束，握手报 `The native handshake did not match this helper`，界面侧表现为 `NATIVE_IO: Writing a helper request failed`。安装包自带的新 helper 可用，修复是把 desktop profile 的 `cua-windows.helperPath` 从旧构建改指内置 helper；不需要重建 .NET 二进制。

本文记录新故障与修复。更早的「npm 分发不含 helper、需要源码构建」背景见 [cde1d64d-8262-4759-885c-829ca42018ca](cde1d64d-8262-4759-885c-829ca42018ca)。

## 证据

- 旧版报告里的失败约束：`INVALID_ARGUMENT: The helper must be launched by the dsh Windows provider`；随后是管道请求写入失败 `NATIVE_IO: Writing a helper request failed`。
- 安装包自带 helper：`D:\DeepSeek Harness\resources\app.asar.unpacked\dsh\node_modules\@deepseek-ai\dsh-cua-windows\native\bin\win-x64\dsh-cua-windows.exe`，808432 字节，12 月 17 日构建。
- provider 实现证据在当时的解包副本 `C:\Users\XYD\AppData\Local\Temp\dsh-cua-inspect\dsh\node_modules\@deepseek-ai\dsh-cua-windows\src\native-runtime.ts`：启动 helper、读取 ready、用 runtimeKey 鉴权连接命名管道、hello/ready 验证、close 帧确认。`@deepseek-ai/dsh-cua/lib/config.js` 中 `helperPath` 可覆盖原生 helper 路径。
- helper 日志尾部：更早一次启动报 `DeepSeek.Cua.Protocol.NativeFailure: The native handshake did not match this helper`；修复探针触发的启动则正常显示共享服务器 PID。

## 已做的修改

- 编辑 `C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml` 的 `cua-windows` 条目，只替换过时的 `helperPath` 与旧注释。保留 `agentPreset: ptc`；该 patch 会整块替换 config，不能只写 helperPath 而丢掉 preset。`ui-cua` 段未改。
- 备份：`C:\Users\XYD\AppData\Local\Temp\cordis.patch.yml.bak-cua-20261219-082356`（原始 40985 字节）。回滚为复制回原路径并重启 DSH。
- YAML 是有自定义标签的 profile；验证时须使用支持这些标签的解析方式，单靠普通 YAML parser 的报错不能判定补丁损坏。回读为顶层 49 项，`cua-windows` 仅一处，helperPath 已是内置路径，与原始文件 diff 只落在目标条目。

## 验证边界

- 以临时探针 `C:\Users\XYD\AppData\Local\Temp\probe_cua_pipe.mjs` 实测内置 helper：ready 的 runtimeKey、launcherId 与 provider 计算一致；命名管道 hello 被接受，runtimeKey 与 instanceId 匹配；`getCapabilities` 返回 `accessibility=true`、`screenRecording=true`、`sessionLocked=false`；close 后管道干净关闭。
- 探针在汇报时仍观察到 helper 进程四秒内未退出，因此「握手与查询通过」不等于已验证整个进程生命周期；不要据此宣称所有退出路径都无残留。
- 没有强制终止托管本会话的 DSH 宿主。`cordis.patch.yml` 在 DSH 启动时重读，因此设置页是否已消除报错、重启后是否加载新 helper，属于留给用户的复验；若仍失败，应取新的报错和启动时配置，而不是继续改别的字段。

## 排查顺序（复用）

1. 对照实际 DSH 版本与安装包内置 helper，避免沿用历史手工构建路径。
2. 先查 profile 补丁是否钉死了旧 helperPath，再查进程/管道层；helper 启动成功不代表 provider 握手兼容。
3. 用同版 provider 的 ready/runtimeKey/命名管道流程做最小探针，不把弱于真实握手的 `--version` 或进程存在当验收。
4. 修改时保留整个 config 的其他字段，备份后回读；最后明确区分已实测的协议层与需要重启才能验证的宿主集成层。
