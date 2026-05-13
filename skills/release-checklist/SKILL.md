---
name: release-checklist
description: Use when preparing release readiness materials from implementation, CI, test evidence, config changes, and rollback plans.
---

# Release Checklist

## Purpose

汇总发布前必要材料，并在缺少测试报告、回滚方案或监控项时阻止发布建议。

## Inputs

- PR / commit 链接。
- CI 状态。
- 测试报告。
- 配置和数据库变更说明。
- 灰度、监控和回滚方案。

## Outputs

- `features/<feature-id>/60-release/release-checklist.md`

## Workflow

1. 先读取 `templates/release-checklist.md`。
2. 汇总 PR、commit、CI、测试报告、配置变更、数据库变更、灰度策略、监控指标和回滚方案。
3. 标记缺失证据和发布风险。
4. 判断是否需要人工发布评审。

## Quality Gate

- 缺少测试报告时，不建议发布。
- 缺少回滚方案时，不建议发布。
- 缺少监控指标和负责人时，不建议发布。

## Safety

- 不执行发布命令。
- 不自动修改生产配置。
- 不自动发送外部通知。
