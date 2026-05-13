---
name: prd-writer
description: Use when producing a PRD from a business refinement document and confirmed open questions.
---

# PRD Writer

## Purpose

基于业务细化文档生成可评审的 PRD，并同步拆出验收标准。

## Inputs

- `features/<feature-id>/10-business/business-refinement.md`
- `features/<feature-id>/10-business/open-questions.md`
- 已确认的问题答复。

## Outputs

- `features/<feature-id>/20-product/prd.md`
- `features/<feature-id>/20-product/acceptance-criteria.md`

## Workflow

1. 先读取 `templates/prd.md`。
2. 检查业务细化文档是否包含目标、范围、流程、规则、异常和验收口径。
3. 生成 PRD，覆盖背景目标、范围和非范围、用户角色、主流程、页面功能、字段说明、权限规则、业务规则、异常流、埋点需求和验收标准。
4. 将验收标准单独整理到 `acceptance-criteria.md`，便于后续 UX、技术设计和测试复用。
5. 输出 AI review notes，指出不一致、缺口和风险。

## Quality Gate

- 没有明确验收标准时，不进入 UX 或技术设计。
- 范围和非范围必须分开写。
- 权限规则、字段说明和异常流不能留空；缺失时必须列为阻塞问题。

## Safety

- 不复制输入材料中的密钥、token、账号凭证或完整敏感对话。
- 对未确认内容使用“待确认”，不使用确定性措辞。
