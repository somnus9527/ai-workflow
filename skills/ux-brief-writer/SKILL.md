---
name: ux-brief-writer
description: Use when deriving UX design input from a stable PRD before visual design or frontend technical design.
---

# UX Brief Writer

## Purpose

从稳定 PRD 生成 UX brief，为设计师或前端详设提供页面、状态和交互输入。

## Inputs

- `features/<feature-id>/20-product/prd.md`
- `features/<feature-id>/20-product/acceptance-criteria.md`
- 设计系统、截图、竞品或约束材料。

## Outputs

- `features/<feature-id>/30-ux/ux-brief.md`

## Workflow

1. 先读取 `templates/ux-brief.md`。
2. 从 PRD 提取目标用户、核心任务、页面清单和关键流程。
3. 补齐交互状态、空态、加载态、错误态、权限差异、响应式和可访问性要求。
4. 明确截图、竞品、设计系统约束或文案缺口。
5. 标记哪些内容是设计输入，哪些仍需设计师最终确认。

## Quality Gate

- PRD 未稳定时不生成最终版 UX brief。
- 页面清单和关键交互状态缺失时标记风险。
- 权限差异、错误态和响应式要求不能默认忽略。

## Safety

- 不把 UX brief 写成最终视觉稿承诺。
- 不引入未经确认的品牌、组件库或视觉规范。
