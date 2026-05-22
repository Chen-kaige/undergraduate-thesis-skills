# 本科毕业论文 Skills 工作集

> 面向中文本科毕业论文/毕业设计项目的 Codex 技能集：先检索任务书、格式要求和导师意见，再规划、撰写、审校、修订、交付。

[![Codex Skills](https://img.shields.io/badge/Codex-Skills-111827)](#技能集)
[![Workflow](https://img.shields.io/badge/Workflow-Thesis%20Delivery-2563eb)](#完整工作流)
[![Language](https://img.shields.io/badge/Language-ZH%20%2B%20EN-7c3aed)](#使用方式)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

这个仓库把多个本科毕业论文项目中反复出现的流程沉淀为 6 个可复用 skill：从任务书和学校模板开始，逐步完成大纲、正文、公式图表、Word 格式、导师意见修订和最终归档。

## 技能集

| Skill | 解决的问题 |
| --- | --- |
| `thesis-requirements-intake` | 在动笔前收集任务书、模板、格式要求、导师意见、截图、论文参考、说明书、图纸、数据和最终交付清单。 |
| `thesis-structure-planner` | 将任务书转成章节大纲、任务覆盖表、图表/公式计划和写作顺序。 |
| `thesis-writing-core` | 撰写摘要、绪论、方案设计、机械计算、控制系统、数据分析、实验、结论和图表说明。 |
| `thesis-format-polisher` | 审校 Word 格式：字体、标题、段落、公式编号、图表题注、目录、参考文献和 PDF 渲染。 |
| `thesis-feedback-revision` | 将导师批注、修改意见、查重/AIGC 风险提示转成可追踪的修订表和修改稿。 |
| `thesis-final-delivery` | 检查终稿 DOCX/PDF 一致性，并整理归档材料、图纸、代码/数据、答辩 PPT 和提交包。 |

## 完整工作流

```mermaid
flowchart LR
    A["1. 检索任务书/格式要求/导师意见"] --> B["2. 规划章节结构"]
    B --> C["3. 撰写正文与公式图表"]
    C --> D["4. Word格式审校"]
    D --> E["5. 按导师意见修订"]
    E --> D
    D --> F["6. 最终交付包"]
```

## 覆盖项目类型

- 机械结构设计：CAD、装配图、零件图、参数选择、强度/运动/传动计算。
- PLC/自动化控制：工艺流程、I/O 分配、梯形图、硬件选型、联锁与调试。
- 数据分析/实验研究：数据清洗、变量定义、统计分析、图表、可复现脚本。
- 软件/算法设计：需求分析、系统架构、模块实现、测试与截图。
- 导师意见反复修改：补图、补表、降 AI 感、查重风险、格式返修、终稿归档。

## 使用方式

强烈建议从需求收集开始。很多毕业论文项目的问题不是“不会写”，而是还没确认任务书、格式要求、最新版初稿和导师意见就开始写。

```text
Use thesis-requirements-intake to inspect this project folder. Summarize the task book, school format requirements, teacher comments, latest manuscript, missing materials, and next action plan.
```

然后按顺序推进：

```text
Use thesis-structure-planner to build an outline and map every task-book requirement to chapters.
```

```text
Use thesis-writing-core to draft Chapter 3. Keep formulas, units, figure references, and project constraints explicit.
```

```text
Use thesis-format-polisher to audit the final DOCX against the school template.
```

```text
Use thesis-feedback-revision to revise according to the teacher's comments and output a response table.
```

```text
Use thesis-final-delivery to prepare the final DOCX/PDF/package manifest for submission.
```

## 安装

将 `skills/` 下的 skill 文件夹复制到 Codex skills 目录：

```powershell
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.codex\skills\"
```

复制后重启 Codex 或重新加载 skills。

## 工作原则

- 先检索任务书、格式要求、修改要求，再开始撰写。
- 学校/学院模板优先于通用论文格式。
- 最新导师意见优先于旧稿和旧要求。
- 公式必须有变量解释、单位、编号和结果说明。
- 图表必须在正文中被引用，图题在下，表题在上，除非模板另有要求。
- 不编造数据、型号、标准、参考文献、实验结果或图纸内容。
- 终稿交付不是只给一篇论文，而是给一个可提交、可归档的材料包。

## 目录结构

```text
skills/
  thesis-requirements-intake/
  thesis-structure-planner/
  thesis-writing-core/
  thesis-format-polisher/
  thesis-feedback-revision/
  thesis-final-delivery/
```

每个 skill 都包含精简的 `SKILL.md`，复杂清单放在 `references/` 中，便于 Codex 按需读取。

## License

MIT
