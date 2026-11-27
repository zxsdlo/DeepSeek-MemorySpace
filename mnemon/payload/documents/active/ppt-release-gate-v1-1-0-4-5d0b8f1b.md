---
id: "5d0b8f1b-91bb-49c1-ad56-779428b6112d"
title: "ppt-release-gate 技能 v1.1.0：自查修掉的 4 个致命缺陷、门禁契约源码锚点与升级复核清单"
description: "记录 ppt-release-gate 技能（C:\\Users\\XYD\\.dsh\\skills\\ppt-release-gate）定稿自查的结论：原草案四种情形全部撞 ModuleNotFoundError、漏掉 BCP-47 与 theme contract 两道门、判据路径误写顶层 blocking、回读一行命令跑不通；附 svg_to_pptx cli.py 精确行号的 8 分支短路判定表、本机 fixture 端到端放行证据，以及升级 ppt-master 后必须重新核对的源码位置与未验证边界。"
status: "active"
created_at: "2026-11-25T12:46:02.763Z"
updated_at: "2026-11-25T12:46:02.763Z"
content_hash: "b9ab801342a3abfe4a3b41b41bb8a4c50bf5fc0a0651731b1db5202a959ac1d2"
source_paths:
  - "_tmp_gate/proj"
session_ids:
  - "mnemon-review-v1-040bf3e4-cbb0-4a7b-b2f0-7760ffad03a8"
memory_body_ids:
  []
---

# ppt-release-gate 技能自查：契约锚点、真实缺陷与升级复核

适用场景：要判断「ppt-master 定稿导出到底卡在哪一道门」，或要修改/信任 `C:\Users\XYD\.dsh\skills\ppt-release-gate` 这份技能（version 1.1.0，`verified: 2026-11-25，Windows + Python 3.15.1 + python-pptx 1.0.2，最小 fixture 端到端放行`）。技能本体（SKILL.md 182 行 + references/ 三份）是权威副本，本文只记**为什么它可信、它的锚点在哪、以及升级会不会把它打回原形**。

## 1. 契约核心事实（行号对应 ppt-master 6.10.0）

- **依赖是第 0 道门，且报错会被吞掉**：`svg_to_pptx\pptx_package\builder.py:28` 是 `from pptx import Presentation`，import 阶段就崩，终端里连 `Error: spec_lock...` 都看不到。前置检查：`python -c "import pptx, yaml, PIL, xlsxwriter"`，缺则 `pip install python-pptx PyYAML Pillow XlsxWriter`。
- **解释器**：本机 `python3` 是 Store 的 App Execution Alias 存根（`--version` 无输出），`python` → `C:\Python315\python.exe`（3.15.1）。导出器自己吐的 `Run:` 行写的是 `python3 <相对路径>`，照抄必挂。
- **spec_lock 存在性**：`cli.py:2488-2499`，非 `--quick-generate` / 非 diagnostic source / 非 compatibility export 时不豁免。首行 schema `<!-- ppt-master-schema: spec-lock/v1 -->`；必填段 `canvas`、`communication`、`mode`、`visual_style`、`colors`、`typography`、`icons`、`page_rhythm`、`forbidden`。
- **字号只能是裸数字**：`theme_fonts.py:255-261` 用 `float(raw)`，只对 `title` / `body` 调用（`287-288`）。`41px` → ValueError；`"41"` 带引号**能过**（`float("41")` 成功）。`*_family` 是字体字符串，不参与字号解析。
- **质量报告判定是 8 分支短路**（`cli.py:1318-1347`）：`status != 'loaded'` → 直接返回 `not-provided`/`unreadable`/`unsupported-schema`；`stage != 'final'` → `non-final`；`blocking_count` 非 int → `unverified`；`> 0` → `failed`；`source_match == 'mismatch'` → `stale`；`!= 'passed'` → `unverified`；否则 `passed`。
- **判据路径**：`blocking_count` 取自 `categories.blocking.count`。报告顶层 keys 只有 `schema/stage/target/source_fingerprint/summary/issue_types/categories/drift/carrier_receipt/project_issues/files`——**顶层没有 `blocking` 字段**。
- **exit 0 不等于放行**：checker 退出码只看 `errors`，导出器另看 `blocking==0`、`stage==final`、指纹新鲜；三者是导出器的独立判据。

## 2. 自查修掉的 4 个真实缺陷

1. 缺依赖前置检查（最致命）：原文档一条都没提，导致四种 spec_lock 情形报的是同一个 Traceback，五道门一道没走到。已加「段 0」。
2. 漏两道门：`primary_language` 必须是合法 BCP-47（`cli.py:1711-1714`，scaffold 里是 `[fill]`，照抄必红）；flat 导出要当前项目 theme contract，缺段报 `missing: colors`（`cli.py:2628`）。原文档写「三段门禁」，实为五段。
3. 判据路径写错：教人读 `blocking: 0`，实际得 `None`，会把失败误判成通过。改为 `categories.blocking.count`。
4. `commands.md` 5.3 回读命令用了私有属性 `p.slides.__iter__.__self__._sldIdLst` 并在 `print` 上切片，跑不通；改成 `len(p.slides)` 版。

附带修正：`"41"` 带引号能过（原文档说反了）、「8 种拒导」→ 8 种判定 7 种拒导、一条龙脚本原来只判 `$LASTEXITCODE` 与硬规则自相矛盾 → 改判 `categories.blocking.count`。

## 3. 实盘证据（fixture）

`_tmp_gate\proj`（可复跑）：`deps exit=0` → `checker --canonical-authoring --stage final --json exit=0, final blocking=0` → `export exit=0`，产物 `exports\proj_20261125_204449.pptx` 12,634 B；回读 `slides 1 / 1 [30.8]`（41px → 30.75pt）。一次通过的形状：`{"total": 18, "passed": 0, "warnings": 18, "errors": 0}` 且 `blocking.count == 0` → 放行、postflight `passed-with-warnings`；`passed: 0` 不是失败。

## 4. 升级 ppt-master 后必须重核的位置

`cli.py` 2488-2499（spec_lock）、1270-1315/1318-1347/3160-3186（报告读取·判定·强制点）、1711-1714（BCP-47）、2628（theme contract）、2729（viewBox）；`theme_fonts.py` 255-268/287-288（字号）；`svg_quality\cli.py` 209-214（`--canonical-authoring` 与 `--roundtrip` 硬互斥）；`builder.py` 5307 与 `checker.py` 576/603（theme contract 文案）。行号漂移则先核对这些行还在不在。

## 5. 未验证边界

`skia-pathops` / `uharfbuzz` 未安装，复杂矢量布尔与复杂排版未验证；`missing:` 后同时缺多段时是否逐段列出、只实测了单段 `missing: colors`。

## 6. 相关文档

- `f2153a06-7215-452c-8e98-16e7761512b4`：技能立项前的取证与 Q1–Q4 决策。
- `b2f20e9f-ea64-49cb-9d8f-a58aaff664ab`：18 页实盘导出链路（spec_lock 数值、final 门禁、postflight、CJK 自检）。
