---
id: "91b45fc3-61ff-4c17-93ed-ddd873d04845"
title: "iQOO 11 常开 VPN「写入成功但不执行」的判定方法：always_on_vpn_app 读回值为真而 force-stop 后 90s 不自愈，守护 tswatch.sh 才是唯一有效防线"
description: "被控机 iQOO 11（10AD6G2F3S002R1）上验证 Android「始终开启的 VPN」是否真的被执行的可复现判定流程与结论（settings 读回 com.tailscale.ipn 但 T+45s/T+90s tun0=0、procs=0），终止脚本 tswatch.sh v3（含 input keyevent 26 自动回睡）的熄屏无人值守实测记录，以及 PowerShell 内联 adb 循环失败、重启不持久、盲点坐标失效等坑；修正\"vivo 拒绝写入\"的旧观察。"
status: "active"
created_at: "2026-11-23T13:30:04.577Z"
updated_at: "2026-11-23T13:30:04.577Z"
content_hash: "fe166d96b1e11f95999a90a7150b5e8b128b7c7991610263f5adff97549cccbd"
source_paths:
  - "tswatch.sh"
  - "tsstop.sh"
  - "tscount.sh"
  - "s11_vpn2.png"
session_ids:
  - "mnemon-review-v1-5fcd4e05-48c6-4eb3-8c57-23fdb7466c83"
memory_body_ids:
  []
---

# iQOO 11 常开 VPN 是否被执行：写入 ≠ 生效

关联文档（不重复其内容）：
- `3c5e48e5-7976-42f9-afef-3c567c61cfa3` —— tswatch.sh 完整实现、单实例、12s 自愈
- `ed0d662a-d27c-4da8-a2e3-0b29fd5dd554` —— adb 白名单/appops 落地与 15 复原、bucket reset 陷阱
- `270ef065-e6ba-4c21-b501-d59e3a584243` —— 双机 Tailscale/scrcpy 链路与 FLAG_SECURE

设备：11 = `10AD6G2F3S002R1`（被控），15 = `10CGA90DX3000SL`（控制端，本议题不涉及）。

## 1. 结论（已由"不确定"升级为定论）

`settings put secure always_on_vpn_app com.tailscale.ipn` 在 11 上**写入是成功的**（`settings get secure always_on_vpn_app` 读回 `com.tailscale.ipn`），但**系统不执行**：停掉守护进程后 `am force-stop com.tailscale.ipn`，`tun0` 与 Tailscale 进程在 90 秒内均未恢复。

因此：**读回值不能用来判断生效**；11 上真正起作用的只有 shell 守护 `/data/local/tmp/tswatch.sh`。该设置留着无害，但不能作为防线。

## 2. 可复现的判定流程（适用于任何机型/任何"系统级自动拉起"）

前提：先停守护，避免它伪装成"系统拉起"。

```bash
# 1) 停守护并核对实例归零
sh /data/local/tmp/tsstop.sh          # 内部用 tscount.sh 汇总，目标 instances=0
# 2) 记录设置现值
adb -s 10AD6G2F3S002R1 shell "settings get secure always_on_vpn_app"
adb -s 10AD6G2F3S002R1 shell "settings get secure always_on_vpn_lockdown"
# 3) 强杀，制造"必须系统介入才能恢复"的现场
adb -s 10AD6G2F3S002R1 shell "am force-stop com.tailscale.ipn"
# 4) 双时间点采样（45s / 90s）
adb -s 10AD6G2F3S002R1 shell "ip addr show tun0 | grep -c 'inet '; ps -A | grep -c tailscale"
```

判据：**90 秒内 `tun0` 计数仍为 0 且进程数 0 ⇒ 系统未执行该设置**（不要继续等，Android 的 always-on 拉起是秒级到十几秒级）。

本机实测：
```
T+45s  tun0=0  procs=0
T+90s  tun0=0  procs=0
always_on = com.tailscale.ipn        ← 设置值确实还在
```

## 3. 守护脚本 v3 的行为边界（610 bytes，/data/local/tmp/tswatch.sh）

一轮 60s：`ip addr show tun0` 探测 → 无 `100.x` 则 `input keyevent 224`（亮屏）→ `wm dismiss-keyguard` → `am start -n com.tailscale.ipn/.MainActivity` → `sleep 4` → `input tap 172 275`（点开关）→ `sleep 8` → 成功则写日志并 `input keyevent 26`（回睡）；失败写 `still down, will retry`。

启动（需 adb，且重启后必须重跑）：
```bash
adb -s 10AD6G2F3S002R1 shell "setsid nohup /data/local/tmp/tswatch.sh >/dev/null 2>&1 &"
```
重复执行会堆多实例，用 `tscount.sh` 统计后按 PID 清理，收敛到 `instances=1`。

## 4. 实测记录（含熄屏无人值守）

| 场景 | 操作 | 结果 |
|---|---|---|
| 亮屏态 | force-stop Tailscale | 12–13s 内 `tun0` 恢复 |
| 熄屏 `mWakefulness=Asleep` | force-stop Tailscale | `tun0=0` → 13s 自愈 → `mWakefulness=Asleep`（脚本自行回睡，不死守亮屏） |
| 熄屏复测（v3） | 同上 | 21:27:39 down → 21:27:52 OK，`instances=1` |

日志格式固定两行，便于事后判定：
```
2026-11-23 21:27:39 tun0 down, reconnect
2026-11-23 21:27:52 reconnected OK
```

## 5. 已知坑与修正

1. **修正旧观察**：早前记为"vivo 拒绝 adb 写 `always_on_vpn_app`"，实际是写得进去、执行层失效。判断依据必须是 force-stop 后的自愈行为，不是 `settings get`。
2. **PowerShell 内联 adb 循环必炸**：`adb shell "for p in $(ls /proc)... tr '\000' ..."` 会被 PowerShell 的引号/转义解析成 `ParserError`，且 `\000` 会破坏后续参数。→ 一律把循环写成 `.sh`，`adb push` 到 `/data/local/tmp` 再执行。
3. **`/proc/<pid>/cmdline` 竞争**：遍历/proc 时进程消失会打 `can't open ... No such file or directory`，属噪声，`2>/dev/null` 或忽略即可。
4. **重启不持久**：守护由 `adb shell` 内 `setsid nohup` 拉起，无开机自启；`/data/local/tmp` 不自动执行。重启后跑第 3 节那一行。
5. **盲点坐标 172,275 写死**：取自 Tailscale 首屏截图量测，App 改版即点偏；失效特征为日志只有 `still down, will retry`。
6. **锁屏密码会废掉守护**：`dismiss-keyguard` 只能解无密码锁屏；有密码时 `input tap` 落在锁屏上无效。11 已去密码，此项才成立。
7. **剩余不确定项**：vivo 是否会清理 `shell` uid 的常驻进程。可观察 `ps -A | grep tailscale` 与 `instances` 是否归零；目前未观测到该行为，但无法保证长期。
8. **不引入无障碍自动化**：MacroDroid 等模拟点击方案被明确排除，代价（常驻无障碍权限）大于收益。
