---
name: business-refinement
description: Use when turning an initial business request, screenshot, chat excerpt, or rough document into a structured business refinement package.
---

# Business Refinement

## Purpose

把一句话需求或零散业务材料整理成可进入 PRD 阶段的业务细化文档，并显式输出待确认问题。

## Inputs

- 一句话需求。
- 截图或录屏描述。
- 业务文档。
- 聊天记录或会议纪要。

## Outputs

- `features/<feature-id>/10-business/business-refinement.md`
- `features/<feature-id>/10-business/open-questions.md`

## Workflow

1. 先读取 `templates/business-refinement.md`。
2. 识别已确认事实、推断信息和缺失信息。
3. 按业务背景、目标用户、现状流程、目标流程、业务规则、异常场景、依赖系统和验收标准整理内容。
4. 将无法从输入材料确认的信息写入 `open-questions.md`。
5. 如果缺少关键目标、用户、规则或验收标准，先提问，不进入 PRD 生成。

## Quality Gate

- 不把猜测写成事实。
- 每条关键业务规则都要标明来源或置信度。
- 待确认问题必须说明影响范围和建议负责人。
- 验收标准为空时标记为阻塞。

## Safety

- 不写入密钥、token、账号凭证或客户敏感原文。
- 引用聊天记录时只保留完成需求理解所需的最小片段。
