---
id: "ba3e2f0e-3986-46f2-ad53-f18f241a8fcf"
title: "ppt-master 技能环境修复与消防维保报告 PPT 项目基线（依赖补齐、样式 token、待裁决数字）"
description: "本机 ppt-master 6.10.0 技能自检与依赖补齐清单（bundled python 3.12.14，已补 pathops/uharfbuzz/PyYAML/mammoth，仍缺 requests/bs4/flask/edge_tts/google-genai），hugohe3/ppt-master-examples 取样式方法与两套可复用配色字号 token，以及南医大顺德校区消防维保 8-10 月报告 PPT 的交付骨架、用户锁定指令与三处待裁决数字冲突。"
status: "active"
created_at: "2026-11-24T14:21:01.585Z"
updated_at: "2026-11-24T14:21:01.585Z"
content_hash: "77ce8644d8d26140362a2dd4cf2bc847714a1565329491efb5344d214b8c57ee"
source_paths:
  - "_ppt/doc.txt"
  - "_ppt/ref/ppt169_fire_control_room_duty_manual_svg_final_01_cover.svg"
  - "_ppt/ref/ppt169_fire_control_room_duty_manual_svg_final_04_section_one.svg"
  - "_ppt/ref/ppt169_jilin_geohazard_rules_beautify_svg_final_01_封面.svg"
session_ids:
  - "mnemon-review-v1-17e65801-861d-424b-99a3-e807a1aa716d"
memory_body_ids:
  []
---

# ppt-master 技能环境修复 + 消防维保报告 PPT 项目基线

工作区 `C:\Users\XYD\Documents\deepseek-harness\default-workspace`，中间产物目录 `_ppt\`（源文本 `_ppt\doc.txt`，参考 SVG `_ppt\ref\`）。

## 1. 技能自检结论（无需重装）

- 技能已装 6.10.0，`D:\ppt-master-skill-v6.10.0.zip` 为同版本安装包；zip 内结构 `ppt-master/skills/ppt-master/{SKILL.md,LICENSE,SPONSORS.md,SPONSORS_CN.md,.env.example}`。
- 技能目录含 `references/ scripts/ templates/ workflows/ .env.example LICENSE requirements.txt SKILL.md SPONSORS*.md`，`scripts/attribution_guard.py` 运行 `EXIT=0` → 结构完整，判定为“能用”，不重装。
- 解释器是 DSH 自带 bundled python：`C:\Users\XYD\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`（3.12.14, MSC v.1944 64bit），pip 26.2.1。脚本落点在该 python 的 `Lib\site-packages`，Scripts 目录不在 PATH（`mammoth.exe` 警告可忽略）。

### 依赖缺口与补齐

| 状态 | 包 |
|---|---|
| 原有可用 | python-pptx 1.0.2、xlsxwriter 3.2.9、Pillow 12.3.0、numpy 2.3.5、openpyxl 3.1.5、python-docx 1.2.0、lxml 6.1.3 |
| 已补装 | skia-pathops 0.9.2（module 名 `pathops`）、uharfbuzz 0.57.0、PyYAML 6.0.4、mammoth |
| 仍缺、本任务不需要 | requests、bs4、flask、edge_tts、google-genai（仅影响网页抓取 / SVG 编辑器 / 旁白音频） |

`scripts/svg_to_pptx.py --help` 正常，关键参数：`-s/--source`、`-o/--output`、`-f` 格式（ppt169/ppt43/wechat/xiaohongshu/moments/story/banner/a4）、`--quick-generate`、`--roundtrip`、`--reflow-text|--merge-paragraphs|--no-merge`、`--pptx-structure {structured,flat,baseline,template,preserve,generated}`、`--native-charts-and-tables`、`--no-image-optimize`、`--image-max-dimension`、`--image-quality`、`-t` 转场、`-a` 动画、`--with-notes`。

## 2. 参考站取样（hugohe3/ppt-master-examples）

- `https://www.hehugo.com/` 的 `viewer.html` 只是外壳，`# Slide Gallery` + 占位文案（LEN=297）；真数据在 `examples/examples.json`（LEN≈278450，stats: 72 examples / 1012 pages / 72 templates）。
- GitHub 取样式：`api.github.com/repos/hugohe3/ppt-master-examples` 的 contents / git trees（tree sha `8f7fe65d739b373b5bbe9930927fbd769bf2f3b1`），按 `ppt169_<id>/svg_final/*.svg` 直接 raw 下载；文件名含中文（如 `05_总体要求.svg`）会 404，需用 trees 里的原始 path。

### 两套可复用的样式 token（1280×720 viewBox）

**A. 政务浅底蓝**（`ppt169_jilin_geohazard_rules_beautify`）：底 `#FFFFFF`，主深蓝 `#0B2A5B`，灰 `#5A6472`，强调 `#FFC000` / `#0070C0`；字号 56/36/28/24/18；字体 `Microsoft YaHei, Arial, sans-serif`。

**B. 深底手册**（`ppt169_fire_control_room_duty_manual`，同为消防题材，16 页）：底 `#0E1B2E`，正文 `#DCE6F0`，次级 `#8FA3BC`，深蓝 `#2A3F5C`，亮蓝 `#4A9FD8`，荧光黄绿 `#D8F04A`；字号 96（大标题）/40/30/24/18/16；字体 `Microsoft YaHei`，封面 `letter-spacing 4`；`Arial Black, Microsoft YaHei` 用于强调数字。

其他同题材可抄版式：`ppt169_china_economy_2025_briefing`（data / `#123B57` / 原生图表+表）、`ppt169_infosec_training_zh_long`（education / `#1F2A37` 长卷课件）、`ppt169_telford_feedback_2023_24_quick`（business / `#1F4E79` 复盘简报）、`ppt169_apple_fy2025_review`（`#2B6CB0` 经营复盘）。

## 3. 目标交付物与已锁定的用户指令

交付：`南方医科大学顺德校区消防监控及维保8-10月工作报告.pptx` + 每页标题/要点清单（Markdown）+ 渲染预览图。走 ppt-master 的 SVG→pptx 路线，14 页骨架（封面/目录/服务范围/标准与人员/数字墙总览/中控值守/两级火情确认/报警系统维修/照明疏散+防排烟防火分隔/供水+漏水+消火栓喷淋/灭火器与测试演练/雷电应急与施工配合/运行现状与遗留/下阶段计划+总结落款）。

用户指令（m00123/checkpoint event 107 后）：
1. 本轮**不要动手**做页面，准备完成先报告。
2. 「康复医学院火灾」「遗留问题清单」两处**留好位置、不要填**（原文即 `待写` / `1.` 空占位）。
3. 原文 [56] 句子截断（“10月2日雷击造成教学楼消防主机联网通讯故障，”）照常写、自行补完。
4. 技能用不了先修技能；图片生成可以不用，但**每项工作必须留图片位**并备注：感烟 2 张、手报/消火栓 2 张、应急照明灯 1 张、疏散指示灯 1 张；也可单开一页放图并注明。

## 4. 源文档事实与未决冲突

`_ppt\doc.txt`：81 段，0 图 0 表（纯文字）。报告期 2026-08-01 至 10-31，维保单位 广州路泰消防装饰有限公司，落款 2026-11-10。结构：项目概况（服务范围/标准/人员）→ 8-10 月 9 类工作 → 运行现状 → 下阶段计划 → 总结。

数字冲突（正文 vs 第五部分总结），**待用户裁决**：
- 探测器：[20] 感烟 51 + 感温 5 = 56 个 vs [77] 51 个（建议取 56）。
- 消火栓门锁：[43] 14 处 vs [77] 21 处（建议取 14）。
- 专项测试：[53] 9 项 vs [77] 7 项（建议取 9）。
- 一致项：声光 3 + 按钮 5 = 8 个、主机维修 8 项、管道漏水 12 处、演练 1 次、13 周次巡检。

另两处待用户拍板：页数（建议 14，压到 9–10 页则信息挤回大段文字）、视觉（建议浅底政务蓝 + 消防红只做风险强调；深底那套投影偏暗）。

## 5. 流程纪律

Gate1 样式 token + 14 页骨架清单 → 用户审 → 写 SVG（图片位留框并标注该放什么照片）→ `svg_to_pptx.py` 出 pptx → `office_render` 逐页渲染自检溢出/压字/对不齐 → 交付。
