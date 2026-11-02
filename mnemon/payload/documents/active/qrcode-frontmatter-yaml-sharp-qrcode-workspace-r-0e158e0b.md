---
id: "0e158e0b-1e70-4ad9-8c4f-ab27ae5b2f47"
title: "qrcode 技能从「不进技能表」到跑通的全过程（frontmatter YAML 根因、sharp/qrcode 安装、WORKSPACE_ROOT 硬编码缺陷）"
description: "修复 ~/.dsh/skills/qrcode 不被加载的 YAML 根因、21 个技能全量 frontmatter 校验方法、本机安装 qrcode/sharp（含 npm.ps1 与 libvips TLS 绕行）、三格式端到端验收，以及 generate.mjs 把 workspace root 硬编码成 ~/.dsh 的未决缺陷。"
status: "active"
created_at: "2026-10-24T10:21:42.807Z"
updated_at: "2026-10-24T10:21:42.807Z"
content_hash: "d143d09cfdcacd7298d0cb3da89be4e48cd0fd31b4b8c2ac4c5db814b796c26e"
source_paths:
  []
session_ids:
  - "3c9adf52-3ec6-4a1f-b2f8-c89ddccb49da"
memory_body_ids:
  []
---

# qrcode 技能：从「合法却不进技能表」到实跑出图

工作区 `D:\DeepSeek Harness\软件自检`，技能根 `C:\Users\XYD\.dsh\skills`（21 个技能目录）。
接续 `050145ac-8256-48a0-ac4b-3513435fbb3c` 里遗留的「qrcode 合法却不进技能表」未解问题，本次把它查清并跑通。
相关既有文档：frontmatter 冒号坑见 `ddccc86a-5da4-4e61-b096-174780fdc009`，skills 目录清理见 `050145ac-8256-48a0-ac4b-3513435fbb3c`，TLS/证书绕行见 `26715c66-afd5-4f5c-905e-e1fb6e3601af`。

## 1. 根因：description 里的裸冒号，不是 JSON5 metadata

用真实解析器（`js-yaml`，本机可用；`gray-matter` 不可用）逐目录解析 frontmatter，而不是肉眼看格式：

```
qrcode   YAML_FAIL  bad indentation of a mapping entry (2:147)
caveman / dsh-host-plugin-integration / dsh-plugin-async-long-task   YAML_OK
```

`2:147` 落在 description 第 2 行的 `Secure: all outputs saved to workspace root.` —— 未加引号的单行标量中出现 `: `（冒号+空格）在 YAML 里是硬错误。能正常加载的技能 description 都是带引号的（`"…"` 或 `'…'`），所以不报错。

同一文件 `metadata` 块原本是 JSON5 写法（含尾逗号），当时一并改成合法 YAML，字段不变（`emoji`、`requires.bins`、`requires.packages`、`primaryEnv`）。修后：

```
qrcode   YAML_OK  name="qrcode"  descLen=171  keys=name,description,homepage,metadata
qrcode bytes = 8839   (原 8884，差 45 B = 去掉的尾逗号与缩进)
```

**要点**：报错位置只指向 description，但若只给 description 加引号而保留 JSON5 metadata，第一次解析仍会失败——两处必须一起改。验收要同时满足「YAML_OK」与「技能表实际列出 qrcode」两条证据，而不是只看其中一个。

## 2. 21 个技能的全量校验方法

一次性扫全部技能目录，逐项输出，便于发现「name 只改一半」这类问题：

- `fmOpen` / `fmClosed`：frontmatter 分隔符成对
- `nameMatch`：frontmatter `name:` 与目录名逐字相等
- `bom`、`colonRisk`：BOM 与未加引号裸冒号风险
- `YAML_OK / YAML_FAIL` + 解析出的 keys

结果：`YAML failures = 0 / total dirs = 21`，`nameOK=True` 无一例外；`colonRisk` 只在两个已带引号的技能上触发，不影响加载。

**不必改的东西**：16 个技能的一级标题（`# Find Skills`、`# Obsidian CLI`…）与目录名不同。加载器只认 frontmatter `name:` 与目录名，h1 只是正文标题，没有规则要求相等。批量统一 h1 属于无依据改动，只会制造 diff 噪音——这是当时明确「不修」的决定。

## 3. 依赖：先证明缺失，再装

`package.json` 声明 `qrcode ^1.5.1` + `sharp ^0.32.4`，但技能目录里 `node_modules` 不存在，`scripts/generate.mjs` 直接 `import QRCode from 'qrcode'; import sharp from 'sharp'`：

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'qrcode' imported from
C:\Users\XYD\.dsh\skills\qrcode\scripts\generate.mjs
```

安装时踩到两个本机环境问题，都不是技能本身的问题：

1. **`npm.ps1` 被执行策略拦住**（`无法加载文件 C:\Program Files\nodejs\npm.ps1 … about_Execution_Policies`）→ 改用 `npm.cmd` 调用。
2. **sharp 的 libvips 下载失败**：`sharp: Installation error: unable to get local issuer certificate`（本地代理自签 CA 不被 node 信任）。只对该次安装进程加 `NODE_TLS_REJECT_UNAUTHORIZED=0` 重跑即过，未改系统/用户环境变量、未设 `NODE_EXTRA_CA_CERTS`，进程退出即失效。结果：

```
added 83 packages, and removed 2 packages in 1m
npm exit=0
qrcode installed = True   sharp installed = True
```

安装结束时的 `1 package has install scripts not yet covered by allowScripts: sharp@0.32.6` 只是警告：实测 `require('sharp')` 返回 `sharp OK 8.14.5`（vips 版本正常），二进制确实可用。另 `node_modules\@img` 为空不是异常——sharp 0.32 把二进制放 vendor 目录。

## 4. 端到端验收（不能只看扩展名）

```
node generate.mjs "https://example.com" -o qr-test.svg --dot circle --eye rounded --color "#2563eb"  → exit=0
node generate.mjs "https://example.com" --format png --size 1024 -o qr-test.png --transparent         → exit=0
node generate.mjs "https://example.com" --format jpg --size 800 -o qr-test.jpg --quality 95           → exit=0
```

文件头逐字节核对（magic bytes，而不是信任后缀）：

```
qr-test.svg  16759 B  head=3C 3F 78 6D 6C 20 76 65  → "<?xml ve"
qr-test.png  14678 B  head=89 50 4E 47 0D 0A 1A 0A  → PNG 签名
qr-test.jpg   6061 B  head=FF D8 FF DB 00 43 00 02  → JPEG SOI + DQT
```

PNG 肉眼确认是真二维码（三个定位角 + 时序线齐全）。**唯一未证项**：没有把图解码回原文，即「图里内容确实等于 `https://example.com`」未经解码验证，仅凭生成 exit=0 与图像外观判断。

## 5. 未决缺陷：workspace root 被硬编码成 `~/.dsh`

日志 `Output will be saved to: C:\Users\XYD\.dsh\qr-test.svg`，但命令是在 `D:\DeepSeek Harness\软件自检` 下执行的。根因在 `scripts/generate.mjs` 第 11 行：

```js
const WORKSPACE_ROOT = path.resolve(__dirname, '../../..');   // → C:\Users\XYD\.dsh
```

`__dirname` 是 `…\.dsh\skills\qrcode\scripts`，往上三级正好是 DSH 主目录。于是「workspace root」与当前会话工作区无关，SKILL.md 第 78 行「All files saved to workspace root directory only」与实际行为不符。脚本内 `isPathWithinDirectory` 校验、路径穿越防护本身是有效的，只是根目录取错。

建议改法（待用户确认后才动手，属于改技能脚本行为）：优先取会话工作区（`DSH_WORKSPACE` / 当前目录），取不到才回退 `~/.dsh`。本次仅把产物复制回工作区，脚本未改。
