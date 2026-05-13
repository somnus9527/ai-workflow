---
name: api-contract-review
description: Use when comparing frontend and backend technical designs to produce or review an API contract.
---

# API Contract Review

## Purpose

对齐前端详设和后端详设，输出字段差异、接口缺口和联调阻塞项。

## Inputs

- `features/<feature-id>/40-technical/frontend-technical-design.md`
- `features/<feature-id>/40-technical/backend-technical-design.md`
- `templates/api-contract.md`

## Outputs

- `features/<feature-id>/40-technical/api-contract.md`
- `features/<feature-id>/40-technical/integration-blockers.md`

## Workflow

1. 读取前端详设和后端详设。
2. 按接口路径、请求方法、请求参数、响应结构、错误码、权限要求、幂等规则和前后端字段映射生成契约。
3. 对比字段名、类型、是否必填、枚举、时间格式、分页、排序和错误码。
4. 将差异和阻塞项写入 `integration-blockers.md`。

## Quality Gate

- 字段类型不一致时不进入开发。
- 错误码不明确时不进入联调。
- 权限规则不明确时标记为高风险。

## Safety

- 不隐藏契约差异。
- 不用“后续联调再说”替代明确阻塞项。
