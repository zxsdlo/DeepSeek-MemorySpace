---
id: "ddccc86a-5da4-4e61-b096-174780fdc009"
title: "在 Windows 上安装第三方 Agent Skill 到 DSH（以 caveman 三件套 + Edge 扩展为例）"
description: "DSH 手动安装第三方 SKILL.md 的完整步骤与坑：技能目录在工作区外受 workspace-write 拦截需 elevated 写入、frontmatter description 含冒号导致技能不加载、DSH 无 hook 故非默认常开、官方 npx 安装器不支持 DSH；另含 D 盘 caveman 浏览器扩展（Edge 手动加载）与「扩展≠skill」的辨别方法。"
status: "active"
created_at: "2026-10-24T08:22:35.130Z"
updated_at: "2026-10-24T08:22:35.130Z"
content_hash: "86f3c207b2eb33d7824f20c444664f7cd4e482755c4b2bc9c2bf7ac06c961aa1"
source_paths:
  - "caveman-staging/caveman/SKILL.md"
  - "caveman-staging/ultracave/SKILL.md"
  - "caveman-staging/megacave/SKILL.md"
session_ids:
  - "3d24fa89-6ed4-4894-aac8-078cbbdda662"
memory_body_ids:
  []
---

# 在 Windows 上安装第三方 Agent Skill 到 DSH

场景：用户给出一个第三方 skill 仓库地址 + 本地安装包，要求「装到我这个 agent 里」。以 2026-10 安装 `JuliusBrussee/caveman`（caveman / ultracave / megacave 三件套）为实例。

## 1. 先辨别产物类型，别把扩展当 skill

同一仓库常见两种完全不同的产物：

| 产物 | 判据 | 安装方式 |
|---|---|---|
| Agent skill | 目录含 `SKILL.md`（YAML frontmatter：`name` / `description`，可选 `whenToUse`、`disable-model-invocation`） | 复制到 `C:\Users\XYD\.dsh\skills\<name>\SKILL.md` |
| 浏览器扩展 | 含 `manifest.json`（`manifest_version`、`content_scripts.matches`、`background.service_worker`） | 浏览器「加载解压缩的扩展」 |

实例：用户说「安装包在 D 盘根目录」，实际是 `D:\caveman-browser-1.3.0.zip`（已解压为 `D:\caveman-browser-1.3.0`），那是 MV3 扩展，作用于 `chatgpt.com` / `chat.openai.com` / `claude.ai` / `gemini.google.com`，与 skill 无关；真正的 skill 在仓库 `skills/caveman/`、`skills/ultracave/`、`skills/megacave/` 三个目录。

## 2. DSH skill 安装路径与沙箱冲突

- 生效目录：`C:\Users\XYD\.dsh\skills\<skill-name>\SKILL.md`（每个技能一个目录）。
- 该目录在会话工作区之外，`workspace-write` 策略直接拒绝写入，探针报错形如
  `WRITE_FAIL: 对路径“C:\Users\XYD\.dsh\skills\.write-probe-...”的访问被拒绝。`
- 处理顺序：先把源码 `SKILL.md` 抓到工作区内落地（本实例 `D:\DeepSeek Harness\插件和软件安装与配置\caveman-staging\<name>\SKILL.md`）→ 修正 frontmatter → 再以 elevated 权限写入 `~/.dsh/skills`。delegated 子会话权限固定，越权操作不要重试，交回外层。
- 写入后**无需重启 DSH**：技能列表实时刷新，安装完成即可在技能列表看到。

## 3. 最易踩的坑：frontmatter 里的冒号

`description` 用未加引号的单行标量时，值里出现 `:` 会让 YAML 解析失败，结果是**该技能静默不出现**（其他技能正常，极易误判为「没装上」）。

- 失败写法：`description: Terse caveman voice: answer first, fluff gone. ...`
- 可用写法：`description: Terse caveman voice. Answer first, fluff gone, every technical fact kept. ...`（改用句号分隔）
- 其他规避：`description: >` 折叠块；或整行加引号。
- 验证：安装后检查技能列表是否出现 `<name>`，并 `head` 一遍 frontmatter 确认三行结构（`---` / `name:` / `description:` / `---`）。

## 4. 触发方式：DSH 没有 hook 机制

- caveman 系列设计上依赖 hook 常开（Claude Code / OpenCode 读持久化模式状态），DSH 无同类 hook，因此**只能被点名触发**（说「caveman mode」「说话简短」「省 token」，或 `/ultracave`、`/megacave`）。
- 想让某风格默认常开，只能往 `MEMORY.md` 写一条偏好规则——属于用户决策，需先征询，不要自行添加。
- 技能自带 `/caveman status`，在无 hook 的宿主上应回报 `(not tracked by this host)`，不要臆测模式。

## 5. 官方一键安装器不覆盖 DSH

`npx @caveman-ai/cli` 支持 30+ agent，但清单里没有 DSH，所以必须走「手动放 SKILL.md」这条路径。凡是「官方 installer 支持列表」不含目标宿主时，默认方案就是手动拷贝 + 校验 frontmatter，而不是反复试 installer。

## 6. 浏览器扩展侧（Edge）

本机只有 Edge（`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`，156.0.4314.42，默认浏览器 `MSEdgeHTM`），无 Chrome。

1. 校验包：`manifest_version=3`、引用的 9 个文件齐全（`src/`、`icons/`、`popup.*`）。
2. 打开 `edge://extensions/` → 左下开启「开发人员模式」→「加载解压缩的扩展」→ 选 `D:\caveman-browser-1.3.0`。
3. **加载目录不可移动或删除**：Edge 每次启动都从该路径读取，路径一变扩展即失效；原始 zip 可删。
4. 这一步必须人工点选，脚本无法代劳；交接时明确写出「剩下这三步需要你手动完成」。
5. 商店版替代：Chrome Web Store 的 Caveman Mode 页面，Edge 侧需先允许「来自其他商店的扩展」。本地 1.3.0 与商店版功能相同，隐私声明称零联网（仅 `storage` 权限，本地在发出的消息前追加固定指令）。

## 7. 复用清单

```
1. 判类型：SKILL.md（skill）还是 manifest.json（扩展）
2. skill：抓 skills/<name>/SKILL.md → 工作区 staging → 修 frontmatter（查冒号）→ elevated 写入 ~/.dsh/skills/<name>/
3. 验证：技能列表出现该 name；frontmatter 三行合法
4. 扩展：校验 manifest → 人工 edge://extensions 加载解压目录 → 提示目录不可移动
5. 说清边界：无 hook 即非常开；官方 installer 无 DSH 即手动装
```
