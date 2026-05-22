---
name: thesis-feedback-revision
description: Convert teacher comments, Word annotations, review notes, checking reports, AIGC/repetition-risk notes, and user revision requests into precise undergraduate thesis revisions. Use when revising an existing thesis draft, producing a response-to-comments table, lowering generic AI tone, adding missing figures/tables/calculations, or cleaning repeated edit versions.
---

# Thesis Feedback Revision

## Overview

Revise by traceable comments rather than broad rewriting. Each edit should map to a teacher note, detection issue, format requirement, or visible manuscript defect.

## Revision Workflow

1. Identify the latest base file and all comment sources.
2. Convert comments into an action table: issue, location, severity, edit action, evidence needed, status.
3. Group comments by type: structure, content, data/calculation, figure/table, citation, format, language, AIGC tone.
4. Make high-risk edits first: title mismatch, missing required chapter, wrong format, missing evidence, unsupported conclusion.
5. Preserve teacher-approved text and project facts.
6. Produce revised content plus a concise change log or response table.

## Comment Types

- "内容太空": add project constraints, parameters, examples, evidence, and design decisions.
- "格式不对": route to `thesis-format-polisher` and apply template rules.
- "补图/补表": add a figure/table plan first; do not invent unavailable images.
- "逻辑不清": rewrite around cause, method, result, and conclusion.
- "公式不规范": add variable definitions, units, numbering, and result interpretation.
- "降AI": replace generic claims with project-specific facts, shorter sentences, and natural transitions.
- "查重偏高": paraphrase structure, add citations, remove over-copied definitions, and strengthen original project analysis.

## AIGC And Repetition Risk

Do not claim guaranteed detection avoidance. Focus on legitimate revision:

- Add real project details from task book, data, drawings, source images, or manuals.
- Cite sources for borrowed concepts.
- Reduce boilerplate definitions.
- Add limitations and process descriptions that only fit this project.
- Remove inflated adjectives and repetitive sentence frames.

## Output

Return:

- Revision action table.
- Changed sections or file output.
- Remaining blockers.
- Suggested note to teacher or user.

## Reference

Read `references/revision-table.md` for a compact response-to-comments table template.
