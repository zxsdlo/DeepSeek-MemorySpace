---
id: "b2f20e9f-ea64-49cb-9d8f-a58aaff664ab"
title: "ppt-master release 导出链路：spec_lock 数值字号、final 质量门禁与 PPTX 交付核验"
description: "用 ppt-master 把 svg_output 导出 release PPTX 的三段门禁实操：spec_lock schema 与 typography 裸数字约束、svg_quality_checker --stage final 的 blocking 判据与 2px 锚点/2 次稀疏规则、flat 结构构建与 postflight 指标、CJK 字体与配色 token 的机器自检方法、PowerPoint 导出核验，附两条工具坑。"
status: "active"
created_at: "2026-11-24T14:36:07.216Z"
updated_at: "2026-11-24T14:36:07.216Z"
content_hash: "b3620dc33f08e492b9f8bf88b72e3f56a874522cf68ae2780d9b8353b501b866"
source_paths:
  - "projects/ppt169_shunde_fire_report_2026_20261124"
  - "projects/ppt169_shunde_fire_report_2026_20261124/validation/南方医科大学顺德校区消防维保工作报告_2026Q3.report.json"
session_ids:
  - "mnemon-review-v1-5a07970d-91cd-4b65-b3e6-49d279c966f1"
memory_body_ids:
  []
---

# ppt-master 定稿导出链路：spec_lock 校验、final 质量门禁与交付核验

适用场景：用本地 ppt-master 技能（v6.10.0，`C:\\Users\\XYD\\.dsh\\skills\\ppt-master`）把 `svg_output/` 里的 SVG 页面导出成 release PPTX。以下全部来自 18 页实盘（南医大顺德校区消防维保 2026Q3 报告），按失败顺序排列，可直接照着走。

## 1. release 导出是三段串联门禁，缺一段就 SIZE=0

`export` 失败时不会产出半成品，只回一行 `Error: ...` + `SIZE=0`。依次卡三关：

1. **spec_lock 存在性** — `Error: spec_lock.md is required for release SVG export`。spec_lock 必须带首行 schema 标记 `<!-- ppt-master-schema: spec-lock/v1 -->`，章节固定：canvas / communication / mode / visual_style / colors / typography / icons / page_rhythm / pptx_structure / forbidden。
2. **spec_lock 字段类型** — `Error: spec_lock.md typography title must be a numeric px value: '<原文>'`。`typography` 下除了 `font_family` 和 `*_family` 结尾的键，其余值必须是**裸数字**（px，不带 `px`、不带字体名、不带斜杠组合）。反例（都被拒）：`SimSun bold 41px / 副标 22px / 数字 SimSun bold 46-86px`，甚至只写 `41px` 也被拒。正解：`title: 41`、`body: 15`。schema 见 `templates/schemas/spec_lock.schema.json`：`font_family/title_family/body_family/subtitle_family/annotation_family/footer_family/footnote_family/data_family/emphasis_family/quote_family/code_family` 为 string，`body/title` 为 number。
3. **final 质量报告** — `Error: default release export requires a passing final SVG quality report for the current svg_output/; found not-provided.` 必须先跑：

```
python3 skills/ppt-master/scripts/svg_quality_checker.py "<PROJECT_DIR>" --canonical-authoring --stage final --json
```

通过判据不是「errors==0」而是 `blocking: 0`：本次输出 `{"total": 18, "passed": 0, "warnings": 18, "errors": 0}` + `blocking: 0`，仍然是 allowed（每页 `[WARN] xx.svg - Passed (with warnings)`）。

## 2. 字号门禁的真实判定逻辑（`scripts/svg_quality/checker.py`）

- `FONT_SIZE_ANCHOR_TOLERANCE_PX = 2.0`：spec_lock 里声明的每个字号是**锚点**，±2px 内的实际字号都算落在 band 里。
- `SPARSE_UNDECLARED_FONT_SIZE_MAX_OCCURRENCES = 2`：未声明字号在整份 `svg_output/` 里出现 ≤2 次只记 information；第 3 次起变成 review/warn。
- `_declared_typography_size_anchors()` 只接受正则 `^(?=.*[1-9])(?:[0-9]+(?:\.[0-9]+)?|\.[0-9]+)$`；任何非数值行进 `invalid_sizes`，于是**该文件一个锚点都没有**，所有字号都算未声明（这也是为什么第 2 关的报错必须先修）。
- 结论性做法：把设计中真正用到的每个字号段（标题 41、正文 15、标注 12/13、大数字 46–86…）都按裸数字写进 spec_lock；确实需要反复出现的展示字号，必须在 Design Spec 与 spec_lock 里同时声明成具名 role，否则 checker 提示「Structural text must return to its declared role band」。
- 本次实盘的字号分布（页数/出现次数）供参考：41px 出现在 17 页（标题），15px 76 次，16px 35 次，13px/34 次，12px 34 次，30px 9 次，46/50/52/54/62/68/78/80/86 各 1–6 次（大数字 hero）。

## 3. PPTX 构建与 postflight

- 结构选 `pptx_structure: mode: flat`，产物：`Flat structure: project-owned Master + Blank Layout (10 stock layout(s), 2 stock content shape(s) removed, 6 system footer hook(s) retained)`，`unselected Layout prototype carriers: 0`。扁平母版的好处是主题字体/配色改一处全篇跟随。
- 页面为原生可编辑形状（每页 `Converted NN elements, skipped 0, promoted 1 background`），不是位图。
- 画布 12192000 × 6858000 EMU（16:9），`out-of-bounds shapes: 0`。
- postflight：`status=passed-with-warnings quality_gate=passed slides=18 warning_categories=1 quality_introduced_warnings=72` —— 72 条同属 1 类 warning，不阻断交付；报告落在 `projects/<project>/validation/<name>.report.json`。

## 4. 交付前的三项机器自检（比肉眼可靠）

1. **CJK 是否被西文字体接管**：解析 `ppt/theme/theme1.xml|theme2.xml`，本次 `majorFont -> SimSun`、`minorFont -> Microsoft YaHei`；run 级统计 `('Arial','Microsoft YaHei') 282`、`('+mj-lt','+mj-ea') 90`、`('Arial','Arial') 58`，关键指标 **`CJK runs with ea=Arial: 0`**。只要这个数 >0，中文一定会掉字形。
2. **配色是否只用声明的 token**：按 `schemeClr` 与 `srgbClr` 分别计数。本次 scheme：accent1 155 / accent2 117 / dk1 95 / lt1 24；srgb：`8A8578` 150、`D8D2C4` 93、`EAE5D9` 14、`2B4A63` 13、`2E7355` 9、`FFFFFF` 4。出现计划外色值就是有页面跑了偏色。
3. **真实渲染**：本机 `POWERPNT 16.0` 可用（`SOFFICE` 为空，不要指望 LibreOffice 兜底），走 PowerPoint 导出 18 张 PNG + 同版 PDF（≈572KB），再拼 contact sheet 逐页看溢出/压图/断行。python-pptx 侧另扫 `slides: 18 size: 12192000 6858000 / out-of-bounds shapes: 0 / notes chars: [...] total 1764`，确认每页备注都在。

## 5. 踩坑记录（值得记住的两条工具行为）

- PTC runtime 里对超大目录跑 `grep` 会 `ToolCallError: tool call timed out after 30000ms`（`dsh-ptc-runtime-node/lib/process.js`）——技能目录几百个 py 文件时，先把搜索范围收到 `scripts/svg_quality/`。
- `re.findall` 配「带分组交替」的模式会返回 3 元组，`for a, b in ...` 直接 `ValueError: too many values to unpack (expected 2)`；取色值要用 `(?:...)` 非捕获组或统一元组长度。

## 6. 本次交付物（同版三件）

- `C:\\Users\\XYD\\Desktop\\南方医科大学顺德校区消防维保工作报告_2026Q3.pptx`（18 页，91973 B）
- `C:\\Users\\XYD\\Desktop\\南方医科大学顺德校区消防维保工作报告_2026Q3.pdf`（573193 B）
- `C:\\Users\\XYD\\Desktop\\南方医科大学顺德校区消防维保工作报告_2026Q3_页面清单.md`（6819 B，逐页标题/要点/图位/待补）

项目工作目录：`C:\\Users\\XYD\\Documents\\deepseek-harness\\default-workspace\\projects\\ppt169_shunde_fire_report_2026_20261124`；中间产物（PNG、contact sheet、探针脚本）在 `default-workspace\\_ppt\\`。

相关文档：`ba3e2f0e-3986-46f2-ad53-f18f241a8fcf`（同项目的技能依赖补齐、样式 token 与数字口径裁决），本文只补 release 导出链路与交付核验。
