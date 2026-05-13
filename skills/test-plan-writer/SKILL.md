---
name: test-plan-writer
description: Use when generating a test plan from PRD, technical design, API contract, and acceptance criteria.
---

# Test Plan Writer

## Purpose

从需求和详设生成覆盖主流程、异常路径、权限、兼容性和回归范围的测试计划。

## Inputs

- `features/<feature-id>/20-product/prd.md`
- `features/<feature-id>/20-product/acceptance-criteria.md`
- `features/<feature-id>/40-technical/frontend-technical-design.md`
- `features/<feature-id>/40-technical/backend-technical-design.md`
- `features/<feature-id>/40-technical/api-contract.md`

## Outputs

- `features/<feature-id>/50-test/test-plan.md`

## Workflow

1. 先读取 `templates/test-plan.md`。
2. 将验收标准转换为主流程用例。
3. 从异常流、权限规则、接口错误码和技术风险补充异常路径。
4. 明确兼容性范围、回归范围和测试数据。
5. 标记无法测试或依赖外部系统的项目。

## Quality Gate

- 每条核心验收标准必须有对应测试用例。
- 权限用例不能只覆盖成功路径。
- 测试数据必须说明创建方式和清理方式。

## Safety

- 不使用真实生产敏感数据作为测试数据。
- 不建议自动写生产数据库。
