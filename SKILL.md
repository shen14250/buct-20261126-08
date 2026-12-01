---
name: methods-reproducibility-completer
description: "Complete the reproducibility elements of an incomplete methods section: reagent sources, instrument models, software versions, randomization and blinding, and data availability. Add only what the text states and mark every missing item with an explicit TODO instead of inventing details."
---

# 方法段可复现性补全 Skill

把一份不完整的方法段补全可复现性要素，只补原文已有的信息，缺失信息标注 TODO 而不虚构。本 Skill 只规定规则与方法，写作由模型完成。

## 四个硬性目标

1. 补得全：试剂来源、仪器型号、软件版本、随机化与盲法、数据可用性五类要素逐项补齐，不遗漏。
2. 补得准：只补原文已出现或可确证的信息，缺的品牌、货号、版本号、种子、命令与链接一律标 TODO，不虚构。
3. 做得着：补齐后的方法段读者能据此复现，试剂来源、仪器型号、软件版本、随机化与盲法、数据可用性给到可执行粒度。
4. 说得住：TODO 显式、可追踪、有归属，明确缺什么、补在哪一处，不把缺项悄悄写成已确定。

## 执行步骤

### 第 1 步 读输入与材料

读 /input/case.json（取 case_id、任务要求、output_contract、材料或材料路径）与 /input/task.md。定位不完整的方法段原文，可能位于 case.json 的 input、methods、method、draft、description、material 等字段，或指向某个材料文件路径。以实际文本内容为准，不凭常识补造。找不到方法段原文则 status=failed。

### 第 2 步 盘点五类要素（补得全）

对原文逐项检查五类要素是否已有，缺项记为待补：

- 试剂来源：试剂、抗体、耗材、培养基的名称与厂商、货号、批号。
- 仪器型号：仪器名称、厂商、型号、关键测量条件。
- 软件版本：分析软件、统计软件、编程语言与包/依赖版本。
- 随机化与盲法：分组方式、随机方法、盲法层级（单盲/双盲/评估者盲）。
- 数据可用性：数据与代码的可获得性声明、仓库/登记号、获取方式。

### 第 3 步 补全已有信息（补得准）

对原文已出现但表述不全的要素（如只有试剂名无厂商货号、只有仪器名无型号、只有软件名无版本），按原文事实补齐可确证部分；原文未出现的部分绝不编造，转入 TODO。不把常见默认值（如默认种子、默认版本）当成原文事实填进去。

### 第 4 步 标注 TODO（说得住）

缺失项统一按 `TODO(类别)：需作者补 [具体缺什么]，建议补在 [位置]` 的格式标注，例如 `TODO(试剂来源)：需作者补 [抗体厂商/货号/稀释比]，建议补在试剂小节`。TODO 必须指明缺什么与补在哪里，不写「信息不全」式空话。

### 第 5 步 随机化与盲法核查（补得准）

确认分组方式与随机方法是否写明、盲法层级是否说明；原文未写则 TODO（随机化与盲法）。若原文明确说未设盲或未随机，如实保留并说明，不擅自改成「双盲」。

### 第 6 步 数据可用性（做得着）

给数据与代码的可获得性声明与获取方式；原文无声明则 TODO（数据可用性）。若原文说明数据受限，如实写明受限原因与申请途径，不虚构公开仓库链接。

### 第 7 步 输出结构化结果

status 由校验结果决定，不由乐观决定：五类要素全部补齐且无 TODO 时为 success；仍有 TODO 时为 partial；找不到方法段原文时为 failed。

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success/partial/failed）、output_contract 中每个字段。
- methods_section：补全后的方法段正文（含 TODO 标注，可编辑）。
- reproducibility：五类要素逐项状态（category、status：present/completed/todo、detail）。
- todos：缺失项（category、item、location、needed、reason）。
- verification：实际执行的检查逐条记录（check、status：pass/fail、note）。
- sources（实际材料路径）、uncertainty、change_log。

## 自检清单

核对并逐条写入 result.json 的 verification：五类要素是否逐项覆盖；补的信息是否都来自原文；缺项是否都 TODO 且指明缺什么与补在哪；是否虚构了品牌、货号、版本号、种子或链接；随机化与盲法、数据可用性是否明确；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id；status 是否与校验结果一致。

## 异常处理

原文完全未提某要素：整项标 TODO，不硬补。只提名称无细节：补名称、细节 TODO。品牌或型号不确定：标 [[待核]]，不硬定。数据不可获得：如实写受限并 TODO 获取方式。多方法混排：逐方法补，不串台。原文自相矛盾：以主文或最新表述为准，并在 uncertainty 说明冲突。

## 资源

templates/methods-repro-schema.json（字段字典、五要素状态表与 TODO 模板）、README.md。核心写作按本文规则完成。
