---
name: backend-technical-design
description: Use when producing backend technical design from PRD and known API or data questions.
---

# Backend Technical Design

## Purpose

从 PRD 和接口问题清单生成后端详设，提前暴露数据一致性、权限、幂等和迁移风险。

## Inputs

- `features/<feature-id>/20-product/prd.md`
- `features/<feature-id>/40-technical/frontend-technical-design.md`
- 接口问题清单或字段差异。

## Outputs

- `features/<feature-id>/40-technical/backend-technical-design.md`

## Workflow

1. 先读取 `templates/backend-technical-design.md`。
2. 建模领域对象、数据表影响、接口设计、权限审计、事务边界、幂等策略、异常处理、兼容性、测试方案和回滚方案。
3. 检查是否存在数据迁移、跨系统一致性、权限绕过或重复提交风险。
4. 对每个高风险点给出缓解方案和人工评审标记。

## Quality Gate

- 权限和审计为空时不能进入接口契约。
- 涉及写操作时必须说明事务和幂等。
- 涉及数据结构变化时必须说明迁移和回滚。

## Safety

- 不生成生产数据库写操作命令。
- 不建议自动发布或自动执行迁移。
