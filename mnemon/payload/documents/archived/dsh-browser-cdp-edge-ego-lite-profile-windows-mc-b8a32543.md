---
id: "b8a32543-9421-4bb8-a8f5-7709553ca578"
title: "dsh-browser-cdp 代理浏览器与用户本机 Edge 登录态隔离：ego-lite profile 机制、三条打通路径与 Windows-MCP 定位"
description: "dsh-browser-cdp 的 ego-lite 代理浏览器为何看不到用户 Edge 登录态、三条打通路径（login_import / auth_flush / CDP 端点死路）、Windows-MCP 定位与排错入口。"
status: "archived"
created_at: "2026-12-09T14:27:42.494Z"
updated_at: "2026-12-11T13:27:01.288Z"
content_hash: "86521bcba45566fe3b338ee0234f68b79fe636950ba24164c572899ebbb8ec33"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-af2da8d4-19a7-4a62-88b9-570e0682de20"
memory_body_ids:
  - "default"
---

# dsh-browser-cdp 代理浏览器与用户 Edge 登录态的隔离关系（2026-12-09 实测）

场景：用户希望 agent 用「他本机 Edge」的登录态去抓京东商品价格/优惠券。结论是**同一个 msedge.exe，两套 profile，cookie 不互通**，必须显式导入或在新 profile 内登录一次。

## 1. 实测事实（`bcdp_doctor` 输出为证据）

- 浏览器二进制：`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`，Edge 版本 `158.0.4370.61`。
- 实际启动参数（`--class=ego-lite-linux`）：
  ```
  "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --no-first-run --no-default-browser-check \
    --disable-background-timer-throttling --disable-backgrounding-occluded-windows --disable-renderer-backgrounding \
    --remote-allow-origins=* --window-size=1280,900 --force-device-scale-factor=1 --hide-crash-restore-bubble \
    --class=ego-lite-linux --no-startup-window \
    --user-data-dir=C:\Users\XYD\AppData\Local\ego-lite-linux\profile --remote-debugging-port=0
  ```
- 因此 cookie 落在 ego-lite profile（`browser.json`：port=54711 pid=7444 headless=false；state dir `C:\Users\XYD\AppData\Local\ego-lite-linux`），用户日常 Edge 的 `%LOCALAPPDATA%\Microsoft\Edge\User Data` 完全不被读取。
- 插件身份：`dsh-browser-cdp` 驱动的是 **ego-LITE 运行时**（system Chrome/Edge + `--class=ego-lite-linux`），与用户另一个 ego app（space-button UI、独立 cookies）不是同一个程序，工具永不 attach 到后者。
- 工具命名：34 个 `bcdp_*`；旧 `ego_*` 别名关闭（与老 `dsh-ego-browser` 共存）。
- 排错入口：`bcdp_doctor` 一次输出 profile/cookie vault/代理/judge/lightpanda 平台限制等全量状态；短输出只报 backend/space/mode 与可用导入工具。

## 2. 三条打通路径（两条可用 + 一条死路）

**路 1 — `bcdp_login_import`（插件自带）**
按域名从系统浏览器（Chrome/Edge/Brave）cookie 库复制登录态到 ego 浏览器；参数 `source` / `domains` / `dryRun`。**先 dryRun 看可导入项**。前提：ego 浏览器须已在运行；源浏览器需完全退出（含托盘进程），或传 `closeSource=true` 让插件优雅关闭并在下次启动恢复窗口。曾因 Edge 托盘驻留导致失败。

**路 2 — 在代理浏览器窗口内登录一次 + `bcdp_auth_flush`**
ego-lite 窗口是可见的（`headless=false`），导航到登录页由用户扫码/短信登录，随后 `bcdp_auth_flush` 把 cookie 落盘到 ego profile；观察窗登录引导条的「已登录,保存」按钮触发同一动作。长期有效，不碰用户 Edge。cookie vault 位置：`C:\Users\XYD\AppData\Local\ego-lite-linux\cookie-vault.json`。

**路 3 — 把用户真实 Edge 作为 CDP 端点挂进来（走不通）**
设置面板「连接序列」支持 `http://127.0.0.1:9222` 之类 CDP 端点，但 Chromium 136+ 起带 `--remote-debugging-port` 启动时会忽略默认 user-data-dir，调试端口不生效；要接就得指定另一个 user-data-dir（空 profile），仍需重新登录，等于绕回路 2。

## 3. 不要把 Windows-MCP 当浏览器插件

`windows` / Windows-MCP 是桌面控制（截图、UIA 树、真实键鼠），**不读 cookie**。用户主动操作屏幕时 `ControlStatus` 返回 `state=user`，此时发 `alt+tab` 之类会得到 `CONTROL_DENIED`；需要用户停手约十秒不碰键鼠才能接管。与用户「他在操作设备时助手停手」的偏好一致：不要抢输入，改为请求接管或走数据路径导入 cookie。

## 4. 复用要点

- 判断「工具能不能看到我的登录态」只看两件事：`--user-data-dir` 指向哪个 profile，以及 cookie vault 里有没有该域名的条目。
- 需要登录态时优先 dryRun `bcdp_login_import`；被托盘占用就 `closeSource=true`；不愿退出源浏览器就走路 2。
- 相关源码位置（`C:\Users\XYD\.dsh\profiles\desktop\node_modules\dsh-browser-cdp\lib\`）：`launcher-CZAMjNi8.js` 组装 `--user-data-dir`；`index.js` 内含 per-platform 浏览器候选与 userDataDir（Chrome/Edge/Brave，Windows 分支约 118–142 行）、`sourceBrowserPids()` 用 `--user-data-dir=` 过滤命令行、`profilesFromLocalState()` 解析 `Local State`、以及 symlink junction 复用 profile 的逻辑。
