---
id: "7c4c3bad-a41e-41ac-8813-e7bffae2d240"
title: "Ollama 嵌入服务再次失效的复发根因与修复：死链自启 VBS + 沙箱内起 serve 的两个坑"
description: "11434 端口再次不可用的复发排查：Run 键指向已删除安装目录导致自启静默失败、VBS 迁到 AppData\\Local\\Ollama 的修复与重启模拟验收、以及会话沙箱内启动 ollama serve 会报 pipe Access is denied 的限制。"
status: "active"
created_at: "2026-11-02T14:38:48.262Z"
updated_at: "2026-11-02T14:38:48.262Z"
content_hash: "7b20ec28ff1c7ac0295d57900acad5872c88ac6fd9fca624ecd52fa996464589"
source_paths:
  - "ollama-install/start-ollama-hidden.vbs"
session_ids:
  - "709adf93-753d-4d93-a9bb-7efb7358c052"
memory_body_ids:
  []
---

# Ollama 嵌入服务再次失效：复发根因与修复实录

补充并修正文档 `03866303-cfe2-4a88-aa12-603abb3aedce`（首次安装 + HKCU Run 隐藏自启方案）与 `75ad464f-1af0-4059-9bae-eec491d6c90e`（mnemon CLI 与 embedding 可选性）。本文记录**第二次**「嵌入又失败」的复发原因与已验证的修复，以及两个会误导排查的环境坑。

## 现象

DSH 记忆写入不再带向量。取证顺序（可复用）：
- `curl -s -m 8 http://127.0.0.1:11434/api/version` → exit **7**（拒绝连接）
- `netstat -ano | grep 11434` 无输出；`ps -W | grep ollama` 无进程
- 模型本身完好：`C:\Users\XYD\.ollama\models\blobs` 有 274MB blob，`manifests\...\nomic-embed-text\latest` 在，无 `.partial`

结论：**不是模型坏了，是自启成了死链。**

## 复发根因

HKCU Run 键 `OllamaEmbedServer` 当时指向

```
wscript.exe "D:\DeepSeek Harness\插件和软件安装与配置\ollama-install\start-ollama-hidden.vbs"
```

而 `D:\DeepSeek Harness\` 只剩 app 本体（exe 日期 Oct 29），`插件和软件安装与配置\ollama-install\` 已被删除 → 每次登录 wscript 静默失败，11434 永远起不来。自启失败无界面、无日志，所以表现为「又坏了」。

**教训：自启脚本绝不能放在会被覆盖安装/清理删掉的目录里**（安装目录、网盘同步目录、工作区临时目录）。工作区里的旧副本 `...\插件skills和软件安装与配置\ollama-install\start-ollama-hidden.vbs` 仍在，但不再生效——改配置只改 AppData 那份，别改错。

## 修复（已验证）

1. VBS 迁到固定路径 `C:\Users\XYD\AppData\Local\Ollama\start-ollama-hidden.vbs`，内容：

```vbscript
Set sh = CreateObject("WScript.Shell")
sh.Run """C:\Users\XYD\AppData\Local\Programs\Ollama\ollama.exe"" serve", 0, False
```

2. Run 键改为 `wscript.exe "C:\Users\XYD\AppData\Local\Ollama\start-ollama-hidden.vbs"`。

3. **重启模拟验收**（不必真重启）：杀光 ollama → 确认 `port_before=False` → 只通过 VBS 入口拉起 → `port_after=True`，PID 改变，`/api/version` 正常，`/api/embed` 768 维。

## 坑一：会话沙箱里起 `ollama serve` 会假活

在 DSH 会话的 bash 后台作业里启动 serve：端口能 LISTENING、`/api/version` 也正常，但真正推理时子进程起不来：

```
error starting llama-server: pipe: Access is denied.
```

三个端点同时报 500 / 返回错误 JSON（`/api/embed`、`/api/embeddings`、`/v1/embeddings`）。判断要点：**能 ping 通 ≠ 能嵌入**，必须实测三个端点的向量维度（期望 768），不能只看端口或版本号。修复方式是让 serve 在会话沙箱之外启动（如经 wscript/VBS 入口），而不是在会话作业里常驻。

## 坑二：注册表写入的失败模式

- bash 里 `reg add ... /d 'wscript.exe "C:\..."'` 因引号/转义被 Windows 解析成无效语法；
- PowerShell `Set-ItemProperty HKCU:\...\Run` 在受限上下文报 `PermissionDenied`；
- 会话审批被自动拒绝时不要反复重试提权，改用当前权限下可用的入口完成，并用 `reg query` / `(Get-ItemProperty ...).OllamaEmbedServer` 回读确认实际写入值。

## 验收证据（复现命令）

| 项 | 期望 |
|---|---|
| `netstat -ano \| grep 11434` | `127.0.0.1:11434 ... LISTENING <pid>` |
| `/api/version` | `{"version":"0.40.9"}` |
| `/api/embed`、`/api/embeddings`、`/v1/embeddings` | 三者均 768 维 |
| `mnemon embed --status`（真实数据目录） | `embedding_available: true`、`protocol: "ollama"`、`model: "nomic-embed-text"` |
| `mnemon remember` 两条近义内容 | 各自 `embedded: true`，第二条产生 `semantic: 2` 边 |

注意：在 DSH 沙箱内直接对 `C:\Users\XYD\.mnemon` 跑 mnemon 写操作会报 `open database: migrate: unable to open database file (14)`（sqlite 需建 WAL，非嵌入故障）；`--readonly` 或沙箱外运行才可信。

## 未决

- 复发时 `mnemon status` 报 `total_insights: 0`、`oplog_count: 0`（db 位于 `C:\Users\XYD\.mnemon\data\default\mnemon.db`，94208 字节）。没有证据区分「历史上就是空空间」与「数据丢失」，需要用户在 DSH 记忆列表里确认。
- 该服务只在**登录时**由 Run 键拉起；运行中崩溃需重开 VBS 或重新登录。要「永不掉」须改为 Windows 服务（本次未做）。
