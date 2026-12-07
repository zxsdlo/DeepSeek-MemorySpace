---
id: "aa88e80d-e671-41db-aa5b-d2175b434882"
title: "RustDesk 自建服务器《Windows 纯手工部署手册》成品结构与真机界面事实"
description: "33 页手工施工手册的章节/图位布局、RustDesk 1.5.3 手机端真实设置入口与四框填法（API 留空、Key、四个 P2P 开关）、双手机 Tailscale IP、docx 代码块溢出与图注校验的修复手法。"
status: "active"
created_at: "2026-12-06T13:34:06.043Z"
updated_at: "2026-12-06T13:34:06.043Z"
content_hash: "59f48c52a26cc75cc32b22ee8002197e51c153f7d809ffad265a81f103faba2b"
source_paths:
  - "rustdesk-server-deploy/RustDesk自建服务器-手工部署手册.docx"
  - "rustdesk-server-deploy/figures/图4-tailnet设备列表.png"
  - "rustdesk-server-deploy/figures/图6-真实弹窗.png"
session_ids:
  - "mnemon-review-v1-28902d28-0d60-484f-ab6f-d36c1c420f31"
memory_body_ids:
  []
---

# RustDesk 自建服务器《Windows 纯手工部署手册》交付记录

手工施工版（不用任何脚本）的 33 页 Word/PDF 手册：把 `hbboot.bat` / `hbtest.bat` / `hbstatus.bat` / `hbremove.bat` 的全部动作逐条改写成可点击、可复制的步骤，每一步同时给图形界面与命令行两条等价路径。

前置根因（Android 被控端被官方 ID 服务器拒绝）见 `6f024488-95b7-4a3d-9921-6630f5ecaa58`；脚本实现与批处理实测坑见 `6b43fc76-36bc-4b19-8087-80e5ed6d6d0a`。本文档只记录**手册本身的成品结构、真机核对后的界面事实、以及 docx 排版/溢出修复手法**。

## 交付物

- `rustdesk-server-deploy/RustDesk自建服务器-手工部署手册.docx`（2273 KB，33 页）
- `rustdesk-server-deploy/RustDesk自建服务器-手工部署手册.pdf`（1790 KB）
- `rustdesk-server-deploy/figures/` 8 张 PNG 原始图（图1-三条路线.png 235KB / 图2-架构拓扑.png 191KB / 图3-部署流程.png 199KB / 图4-tailnet设备列表.png 109KB / 图5-目录结构.png 157KB / 图6-真实弹窗.png 152KB / 图7-手机四框.png 245KB / 图8-排错决策树.png 201KB）
- 正文源稿 522 行 / 21290 字；docx 内 8 张表、约 386 段

## 手册结构（17 章 + 3 附录）

第 0 章 背景（为什么必须自建）→ 1 准备与六项自检 → 2 装并登录 Tailscale → 3 取 TSIP → 4 建目录 → 5 下载 rustdesk-server 1.1.16 → 6 解压摆 exe → 7 首次运行生成密钥 → 8 读公钥 → 9 Defender 目录排除 → 10 防火墙四端口 → 11 两个启动器 bat → 12 开机自启（计划任务）→ 13 电源（睡眠/休眠/快速启动）→ 14 手机端怎么填 → 15 重启验收 → 16 排错 → 17 完整卸载；附录 A 命令速查（按执行顺序，43 行，带 [管] 标管理员）、附录 B 脚本与本文对应关系、附录 C 与脚本的差异。

图位置：1、2 在第 0 章；3 在第 1 章开头；4 在第 3 章；5 在第 6 章；6 在第 14 章开头；7 在 14.2 表格后；8 在第 16 章。

## 真机核对后修正的界面事实（RustDesk Android 1.5.3）

- 原稿写「设置 → 网络 → ID/中继服务器」，实际 1.5.3 **没有「网络」子项**：设置页往下就是「ID/中继服务器」「Socks5/Http(s) 代理」「部署」，点「ID/中继服务器」直接弹深色对话框，标题同名，四个框自上而下 ID 服务器 / 中继服务器 / API 服务器 / Key，底部「取消」「确认」。字段名是 `Key`，不是「公钥 Key」。
- 「中继服务器」留空可由客户端自动取 ID 服务器；填上更稳。
- **API 服务器必须留空**：自建的是 rustdesk-server，不是 rustdesk-api，填了 TSIP 会让登录/通讯录报错（它找 21114 端口的 API 服务，而部署只跑 21115–21117）。
- 新增 14.3：同页四个 P2P 开关（启用 TCP 打洞 / 启用 UDP 打洞 / 启用 IPv6 P2P / 启用 WebRTC P2P）保持打开；「IP 直接访问」默认关且**不要为排错去开**（会绕过 ID 服务器直连，更易失败）；「使用 WebSocket」仅在确认 TCP 21116 被封时才考虑。
- 新增 14.4：填完必须从最近任务里划掉 App 彻底重启，不是退到后台；重启后主页 ID 变成新数字才算连上自建服务器，两台手机都会变。ID 未变则查：ID 服务器是否多打空格 / 手机 Tailscale 是否 Connected / 能否 ping 通 TSIP。
- 第 3 章实测表：v2505a = `100.100.121.104`（主控 iQOO 15）、v2243a = `100.79.156.76`（被控 iQOO 11），电脑那行写「待定，装完 Tailscale 由 `tailscale ip -4` 得到」。文档中明确标注**别把手机的 100.79.156.76 当 TSIP 填进电脑端**。

## 端口与依赖（手册正文口径）

hbbs 负责介绍：21116 TCP+UDP、21115 TCP；hbbr 负责兜底中继：21117 TCP。打洞成功画面 P2P 直连不经这台电脑，服务器 CPU/显卡基本无关，只有走中继才吃上行带宽；电脑必须长期开机。无公网 IP → Tailscale 给固定 100.x.x.x，不碰光猫。

## docx 生成与排版踩坑（可复用）

- 长命令行在代码块里会横向溢出页边距：先量 run 宽度（`OVER L{n} {w}mm {font}pt | {text}` 形式打印），再按行拆成独立段落，而不是整段缩字号。最终 `overflow: 0`。
- 图片插入后必须逐张核对实际尺寸（`16.00 x 9.06 cm` 这类输出）：图 6 单独收到 8.8×5.43 cm，图 7 为 8.00×11.85 cm，其余约 16 cm 宽。
- 图 7 曾在 14.2 出现重复，需按锚点删掉重复项并把图移到 14.2 表格之后；插入图/表统一用「找锚点段落 → 在其后 insert」的方式，避免顺序错乱。
- 每次改动后校验：图片内联数与 caption 数各为 8（`total captions: 8 expected: 8`）、表数 8、`PAGES`/`DOCX`/`PDF` 体积，最后清理临时渲染目录。
- 页数 34 → 33 的变化来自图 7 去重与位置调整，不是内容删减。

## 仍待确定

电脑侧 TSIP 未知（等装完 Tailscale 登录同一账号 xu310457963@163.com 后出现在 tailnet）。手册里所有填写点仍是 `100.x.x.x` 占位符；跑 `hbboot.bat` 会自动读取本机 Tailscale IP 回填。
