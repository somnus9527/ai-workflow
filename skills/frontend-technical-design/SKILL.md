---
name: frontend-technical-design
description: Use when creating frontend technical design from PRD, UX brief, project rules, and frontend constraints.
---

# Frontend Technical Design

## Purpose

把 PRD 和 UX brief 转换成可交给 Codex 或前端工程师执行的前端详设。

## Inputs

- `features/<feature-id>/20-product/prd.md`
- `features/<feature-id>/30-ux/ux-brief.md`
- `AGENTS.md`
- `.agents/project-workflow.md`
- 现有项目技术约束。

## Outputs

- `features/<feature-id>/40-technical/frontend-technical-design.md`
- `features/<feature-id>/40-technical/frontend-ai-review-checklist.md`

## Workflow

1. 先读取 `templates/frontend-technical-design.md`。
2. 提取页面和路由影响、组件拆分、状态管理、接口依赖、权限处理、错误处理、埋点方案、测试方案、风险和回滚方案。
3. 检查 UX 状态是否覆盖空态、加载态、错误态和权限差异。
4. 检查接口字段是否足以支持页面展示和交互。
5. 输出 AI review checklist；改动面大时标记需要人工评审。

## Quality Gate

- PRD 未稳定时不进入前端详设。
- UX 状态不完整时必须列风险。
- 接口字段未明确时输出接口问题清单。
- 组件拆分必须遵守单一职责，不把页面、状态、映射和副作用长期堆在一个文件。

## Safety

- 不写生产发布步骤。
- 不假设已有权限、埋点或接口字段，缺失时显式标记。
