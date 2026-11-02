---
id: "6571048a-5999-4ef7-aa38-bef20f796d23"
title: "「一键休眠」第三阶段：关机即时断电 vs S4 延迟 3 分钟——判别实验结论与 Hyper-V 假设测试（待重启验证）"
description: "2026-11-02 22:00 阶段：关机（S5）对照实测为立刻断电，确认延迟仅发生在 S4；风扇转速在禁用雷电控制器前后由全速转为缓降；用户指认问题始于安装 DSH；已提权执行 bcdedit hypervisorlaunchtype off（待重启复测），含回滚命令与剩余候选。"
status: "active"
created_at: "2026-11-02T14:01:36.234Z"
updated_at: "2026-11-02T14:01:36.234Z"
content_hash: "559addeada3fc7de949bcea1a0edfa1a83c2a4389a3f8c762dab74f1bc085203"
source_paths:
  - "probe9.ps1"
  - "probe10.ps1"
  - "hangwatch.ps1"
  - "hvex.ps1"
  - "launch_hv.ps1"
session_ids:
  - "11a9f62b-5608-4065-9666-fa908ae49ab4"
memory_body_ids:
  []
---

# 第三阶段：关机对照与 Hyper-V 假设

机器：ASUS TUF Gaming F15 `FX506HM`，BIOS `FX506HM.318`（2025-06-17），主板 `FX506HM 1.0`。
症状：桌面「一键休眠」后系统快速进入 S4、屏幕与键盘灯立即熄灭，但要约 **3 分钟**风扇才停、电源灯才灭；期间电源键与 `Win+Ctrl+Shift+B` 全部无响应，断电后按一次电源键即正常恢复。

前序取证见：
- `80ca9b50-1fb8-46d8-8876-f3ce290d3f21`（推翻 hiberfil 缺失、确认真休眠过）
- `4d1c149b-d11e-41ca-ab39-3ef5e6157a41`（20:46 复测：S4 冻结 192 秒，首次电源键被吞）
- `c8fa7bed-0116-484b-b560-0d01199f5f1f`（21:45 阶段：G-Helper / 雷电 / 向日葵已排除）

## 本阶段新增的实测事实

| 动作 | 结果 |
|---|---|
| 开始菜单 → 关机（S5） | **立刻**断电，无 3 分钟空窗 |
| 退出 G-Helper + 禁用 `Thunderbolt(TM) Controller - 9A1F`（`PCI\VEN_8086&DEV_9A1F`）后休眠 | 空窗仍约 3 分钟，**无改善** |
| 同上，风扇行为 | 由「全速狂转」变为「慢慢降速」 |
| 休眠后等待 >3 分钟 | 灯灭、风扇停、屏幕全程未亮；再按一次电源键正常开机 |

推论：延迟是 **S4 特有**，不是这台机「关机就这德行」；EC/平台在 S4 交接处仍有未完成的断电动作，而非 Windows 未进入休眠；用户指认「问题在安装 DSH 之后才出现」（G-Helper、Wand 早于 DSH 已装且无明显异常，Wand 仍存疑）。

## 已执行的改动（可逆，待验证）

`hvex.ps1` 经提权启动，结果 `child_exit=0`：

```
BEFORE  hypervisorlaunchtype = Auto
SET OFF out=操作成功完成。 exit=0
AFTER   hypervisorlaunchtype = Off
```

同时观察到 `vmcompute=Running`、`HvHost=Running`、`vmms=Running(Automatic)`、`WslService=Running(Automatic)`——虚拟化平台处于活动状态，符合「装了 DSH/Docker/WSL 类软件后才出现」的线索。

**回滚**：`bcdedit /set hypervisorlaunchtype auto` 后重启。副作用：WSL2、Docker、安卓模拟器、Windows 沙盒、Hyper-V 虚拟机在 Off 期间不可用。

## 待验证与剩余候选（按嫌疑排序）

1. 重启后复测休眠空窗秒数：若回到秒级 → 虚拟化层为根因；若仍 3 分钟 → 继续下一步。
2. 完全退出 DSH 进程后再测一次休眠（区分「应用本体」与「其拉起的虚拟化平台」）。
3. `WandEnhancerWatcher.exe`（pid 14112）停掉后复测。
4. 禁用 `UCM-UCSI ACPI 设备`（`ACPI\USBC000\0`，energy 报告曾报 code 0x2b）。
5. 查 Intel ME 驱动版本/设备状态（ME 参与 S4/S5 状态机）。
6. BIOS 更新（风险最高，放最后）。
7. 兜底方案：快捷方式改为 **S3 睡眠**——历史上 S3/S4 都能撑数小时至整夜并正常恢复，S3 秒睡秒醒；代价是睡眠期间仍耗电（插电无碍）。

## 已排除

- 休眠被禁用 / hiberfil 缺失（假阴性）
- 「转换卡死」判断（20:46 复测修正为断电延迟）
- G-Helper 干预（完全退出后无变化）
- Thunderbolt 控制器 9A1F（禁用后空窗不变）
- 向日葵：真实服务名为 `AweSunService` / `SunloginService`，均 **Stopped**，未参与

## 复用要点

- 判定休眠是否真发生，看 `Kernel-Power 42 TargetState=5` → `Kernel-Power 107` → `Kernel-General 1`（时钟跳跃量≈冻结时长）→ `Kernel-Boot 27 BootType=2`。
- 秒级计时用 `hangwatch.ps1`（250 ms 写时间戳，后台提权跑 25 分钟）；事件日志与固件信息用 `probe10.ps1`；服务/进程/磁盘快照用 `probe9.ps1`。
- 提权方式：`Start-Process powershell -Verb RunAs -EncodedCommand <base64>`，输出写回工作区 txt 再读（`launch_*.ps1` 模式）。
- 环境坑：DSH 临时目录被清理会导致 `windows-acl-run: --temp is not an existing directory` 与 `EXECUTOR_UNAVAILABLE`；重建该目录即可恢复 shell，不要重试原命令。
