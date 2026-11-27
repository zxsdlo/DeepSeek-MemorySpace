---
id: "38114b45-4004-4a8f-8137-d6508e05c9f4"
title: "iQOO 11 always_on_vpn_app 的时间边界修正：开机 41s 自动连成、运行中 force-stop 90s 不自愈；守护 tswatch.sh 重启不自启与保活路线取舍"
description: "纠正「vivo 不执行 always_on_vpn_app」的旧结论：该设置只在开机阶段生效（重启后 uptime 40.98s 已有 tun0=1、ts_procs=1，而 instances=0 证明守护未回来），运行中被 force-stop 时 90s 不自愈；附重启后手工重拉守护命令、无 root 下开机自启无解的三种路线取舍，以及用户改口要装 MacroDroid 的决策反转。"
status: "active"
created_at: "2026-11-23T15:33:15.445Z"
updated_at: "2026-11-23T15:33:15.445Z"
content_hash: "7d4ebdd82cd3da0bc6b4a3edbfa6326b4adf64f4b999dd44dcc3f631e98006f8"
source_paths:
  - "tswatch.sh"
  - "tscount.sh"
  - "tsstop.sh"
session_ids:
  - "mnemon-review-v1-de883d96-b1dd-4fa5-9202-20b4d809f49c"
memory_body_ids:
  []
---

# always_on_vpn_app 只在开机生效，运行中不生效

## 关联文档（不重复其内容）

- `91b45fc3-61ff-4c17-93ed-ddd873d04845` —— 「写入成功但不执行」的判定方法与 tswatch.sh v3 熄屏实测
- `3c5e48e5-7976-42f9-afef-3c567c61cfa3` —— tswatch.sh 完整实现、单实例、12s 自愈
- `ed0d662a-d27c-4da8-a2e3-0b29fd5dd554` —— adb 白名单/appops 落地与 15 复原

## 1. 修正的旧结论

旧结论「vivo 不执行 `always_on_vpn_app`」**说过头了**。真实行为是分时间段的两件事：

| 场景 | 实测结果 | 证据 |
|---|---|---|
| 开机阶段 | 生效。重启后 `uptime=40.98s` 时 `tun0=1`、`ts_procs=1` | `boot_time=40.98`、`always_on=com.tailscale.ipn` |
| 运行中被 `am force-stop` | 不触发。停守护后 T+45s 与 T+90s 均 `tun0=0`、`procs=0` | `always_on` 读回仍在，说明设置没被清，是系统没执行 |

结论口径应统一为：**always-on 只覆盖开机自连，不覆盖运行期被杀的兜底**。两者必须同时成立，不能拿任一场景的结果去否定另一条。

## 2. 重启不持久已被实测确认

```
uptime 40.98s → tun0=1  ts_procs=1  instances=0   ← 守护没回来
/data/local/tmp/tswatch.sh 仍在（610 字节，权限 -rwxr-xr-x shell shell）
手工 setsid nohup 拉起后 → instances=1  tun0=1  ts_procs=1
```

`/data/local/tmp` 不在开机执行路径上，脚本文件会存活但不会自启。恢复命令可反复用：

```bash
adb -s 10AD6G2F3S002R1 shell "setsid nohup /data/local/tmp/tswatch.sh >/dev/null 2>&1 &"
```

## 3. 无 root 时「开机自启」的死结与三条路线

死结的根因：守护能点开关，靠的是 **shell uid 的 `input` 权限**。任何普通 App（Termux 一类）拿不到，`termux-job-scheduler` 能定时跑脚本却**点不动 Tailscale 的开关** —— 所以「换 Termux 做开机自启」是伪解。没有 root 就没有注册开机 shell 的位置。

| 路线 | 代价 | 判定 |
|---|---|---|
| root + Magisk 开机脚本 | 要解锁/刷机 | 唯一根治 |
| MacroDroid 无障碍点击 | 常驻无障碍权限，风险在点击误触 | 可用，但需解决「已连接时误点开关反而断开」的条件判断（无 root/无 Shizuku 时无法读 `tun0`） |
| 先跑着观察 | 零成本 | **建议先走这条** |

选第三条的依据：vivo 冻的是 cached app，不是 shell uid 的进程；目前未观测到它清 `shell` 进程。可观察点为 `instances` 是否归零与 `/data/local/tmp/tswatch.log` 是否停止追加，真被清了再针对性处理。

## 4. 决策反转

用户此前明确说过不装 MacroDroid，本轮改口要求「装上并配置好」。因此 MacroDroid 不再是禁区，而是候选兜底手段；但装机流程在本轮未完成（Aptoide API 连接被重置，Play 商店跳转落到 `com.bbk.appstore` 的 HtmlWebActivity，产出 `s11_play.png` 截图，仍未取得 APK）。

## 5. 遗留风险（未变）

1. **盲点坐标 `172 275` 写死**，依据 Tailscale 首屏截图量取；改版即点偏，日志留 `still down, will retry` 即为坐标失效信号。
2. **锁屏密码会挡住盲点按**；用户已确认 11 现在无锁屏密码，`wm dismiss-keyguard` 因而有效。
3. **PowerShell 内联 adb 循环反复失败**：`\$(...)`、`\000`、引号会被 PowerShell 解析器吃掉，报「缺少有效的变量名字符」或「重定向运算符」。→ 一律写成 `.sh` 文件 `adb push` 到 `/data/local/tmp` 再执行。
