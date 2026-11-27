---
id: "350a0c85-7d43-47b4-9865-6290fa4b8ad3"
title: "无 root 下用 Termux 自连 adb(127.0.0.1:5555) 拉起守护：-s 必需、persist.adb.tcp.port 被 SELinux 拒写、重启后点开 Termux 即自愈"
description: "iQOO 11 无 root 场景下，让「重启后不接电脑」也能自动恢复 adb-over-TCP 守护与 tun0 的落地做法：Termux 连自己 127.0.0.1:5555 取得 shell 身份、tswatch/tscount/tsstop 脚本、.bashrc 触发、被杀后 instances=0→1 的验证判据，以及两个硬约束（adb 必须带 -s、persist.adb.tcp.port 写入被拒导致重启丢 5555）。"
status: "active"
created_at: "2026-11-23T16:06:02.242Z"
updated_at: "2026-11-23T16:06:02.242Z"
content_hash: "acf46036656c2dd5048ba9dbfb6b708e9dac8b1f3d66572ebc435d0ef6fd6abc"
source_paths:
  - "s11_tx3.png"
  - "s11_adbv.png"
  - "s11_pair2.png"
  - "s11_selfadb.png"
  - "s11_mdns.png"
  - "s11_tsfix.png"
  - "s11_tsfix2.png"
  - "s11_tsfix3.png"
  - "s11_run.png"
  - "s11_run2.png"
  - "s11_rc.png"
  - "s11_rc2.png"
  - "s11_fix3.png"
  - "s11_autorc.png"
  - "s11_fix6.png"
  - "s11_fix8.png"
  - "s11_dev.png"
  - "s11_sed.png"
  - "s11_sed2.png"
  - "s11_ls.png"
session_ids:
  - "mnemon-review-v1-a5f40a3f-46fd-4179-a82b-76343e1e4c03"
memory_body_ids:
  []
---

# 无 root 下 Termux 自连 adb 的守护方案（iQOO 11）

场景承接：双机远控链路已通（见 `270ef065-e6ba-4c21-b501-d59e3a584243`），本机 iQOO 11 无 root。目标是在**不接电脑**的前提下，让重启后守护进程与 `tun0`（Tailscale）自动恢复。

## 1. 为什么必须绕这一圈

- 守护动作里有 `input tap` 点屏幕，**只有 shell 身份能做**；普通 App（含 Termux 的脚本身份）默认没有 shell 权限。
- 无 root 时唯一合法拿 shell 身份的路径：让 Termux 通过 adb 连**手机自己** `127.0.0.1:5555`。adbd 在 TCP 模式下接受本地回环连接，于是 Termux 内 `adb shell` 即为 shell 身份。
- 结论：Termux 只是「点火器」，真正干活的是 `adb -s 127.0.0.1:5555 shell ...`。

## 2. 落地文件（都在手机上）

- `/data/local/tmp/tswatch.sh`：主守护循环（`adb connect 127.0.0.1:5555` → 查 `tscnt` 计数 → 不在 1 个实例就 `setsid nohup` 重启 → 检查 `tun0` 是否 up，down 则重连）。
- `/data/local/tmp/tscount.sh`：遍历 `/proc/*/cmdline`，用 `tr '\000' ' '` 把 cmdline 转空格后匹配 `tswatch.sh`，输出 `pid=...` 与 `instances=N`。这是**唯一可信的实例计数判据**（`ps`/`pgrep` 在部分 ROM 上不可靠）。
- `/data/local/tmp/tsstop.sh`：同法匹配 `*tswatch.sh*` 后 `kill -9`，用于把计数打回 0 做验证。
- `~/tsfix`（Termux 内，可执行）：连 `127.0.0.1:5555` → 读计数 → `instances=1` 就只打日志，否则启动 watchdog → 再查 `tun0`。
- `~/.bashrc` 最后一行：`[ -x ~/tsfix ] && ~/tsfix`。这是「点开 Termux 就自愈」的全部机制，不需要 MacroDroid、不需要打字。

## 3. 两个真正卡住过的坑（有现场证据）

### 3.1 adb 命令必须带 `-s 127.0.0.1:5555`

Termux 里同时存在两个 adb 设备条目（USB 遗留条目 + 回环条目）时，**不带 `-s` 的 `adb shell` 会静默失败**：退出码非 0、无输出、脚本 `2>/dev/null` 一吞就完全没反应。这解释了前面多次「点了 Termux 但实例没起来」的假象。修法：`tsfix` / watchdog 里每一行 adb 都写死 `-s 127.0.0.1:5555`。

### 3.2 `persist.adb.tcp.port` 写不进去 → 重启后 5555 消失

```
adb shell setprop persist.adb.tcp.port 5555
Failed to set property 'persist.adb.tcp.port' to '5555'.
```

vivo 的 SELinux 策略拒绝对该 persist 属性写入，所以**无法让手机开机自动回到 TCP 模式**。可确认的现场状态：

```
[service.adb.tcp.port]: [5555]      ← 本次会话有效
[persist.adb.tcp.port]: 无此项       ← 重启即丢
[ro.adb.secure]: [1]
[persist.sys.usb.config]: [adb]
```

推论（无 root 的天花板）：重启后 `5555` 不在，Termux 连不上自己，`tsfix` 静默返回。恢复手段只有两条——插一次 USB 由电脑跑 `adb tcpip 5555`，或从对端机器补一次。**想让它开机自恢复只能 root。**

## 4. 验证判据（可复现）

```sh
# 1) 制造失败态
adb -s 127.0.0.1:5555 shell sh /data/local/tmp/tsstop.sh
adb -s 127.0.0.1:5555 shell sh /data/local/tmp/tscount.sh   # -> instances=0
# 2) 手机上点开一次 Termux（触发 ~/tsfix）
adb -s 127.0.0.1:5555 shell sh /data/local/tmp/tscount.sh   # -> instances=1
adb -s 127.0.0.1:5555 shell "ip addr show tun0 | grep inet" # tun0 有 inet
```

实测结果：`instances=0` → 打开 Termux → 约 25 秒内 `instances=1` 且 `tun0` 在线。日志侧 `reconnected OK` 记录可作为旁证（例：`2026-11-23 23:31:33 tun0 down, reconnect` → `23:31:45 reconnected OK`）。

## 5. 走弯路时的错误样本（别再重复）

- 在 Windows PowerShell 里粘贴 heredoc（`cat > ~/tsfix <<'EOF'`）会被当成多个路径参数，一堆 `找不到路径` / `找不到驱动器` 报错；写远端脚本要走 `adb shell` 或本地写文件后 `adb push`。
- 早期只数「进程存在」不数「cmdline 精确匹配」，会把 `tscount.sh` 自身与已退出进程的残留算进去；必须靠 `/proc/$p/cmdline` 精确匹配脚本路径。
- `can't open /proc/<pid>/cmdline: No such file or directory` 是遍历时进程已退出的正常噪声，不影响 `instances` 计数。
