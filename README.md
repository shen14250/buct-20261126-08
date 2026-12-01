# 方法段可复现性补全 Skill（methods-reproducibility-completer）

把一份不完整的方法段补全可复现性要素：试剂来源、仪器型号、软件版本、随机化与盲法、数据可用性；只补原文已有信息，缺失处标注 TODO 而不虚构。

## 解决的四个难点

| 难点 | 机制 |
|-|-|
| 补得全 | 五类可复现性要素逐项覆盖，不遗漏 |
| 补得准 | 只补原文可确证信息，不虚构品牌/货号/版本/种子/链接 |
| 做得着 | 补齐后可复现，来源、型号、版本、随机化与盲法、数据获取给到可执行粒度 |
| 说得住 | TODO 显式可追踪，指明缺什么、补在哪 |

## 目录

```
SKILL.md                           Skill 本体（规则、工作流、异常处理）
templates/methods-repro-schema.json 字段字典、五要素状态表与 TODO 模板
README.md                          本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract + 不完整方法段）与 /input/task.md。
2. 盘点五类要素是否已有，缺项记为待补。
3. 按原文事实补齐可确证部分，未出现的绝不编造。
4. 缺失项按 `TODO(类别)：需作者补…` 格式标注。
5. 随机化与盲法、数据可用性逐项核查，未写则 TODO。
6. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、methods_section（补全后正文）、reproducibility（五要素逐项状态）、todos、sources、uncertainty、change_log。

## 限制

- 缺失信息一律 TODO，不虚构厂商、货号、版本号、种子、命令或公开链接。
- 品牌或型号不确定标 [[待核]]，不硬定。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
