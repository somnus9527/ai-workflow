---
name: memory-curation
description: Use when extracting memory candidates from a feature retrospective after delivery or process review.
---

# Memory Curation

## Purpose

从复盘中提取可长期复用的记忆候选，并区分项目事实、个人偏好、团队规范和临时结论。

## Inputs

- `features/<feature-id>/90-retro/retrospective.md`
- 评审记录。
- 测试和发布结果。

## Outputs

- `features/<feature-id>/90-retro/memory-candidates.md`

## Workflow

1. 先读取 `templates/retrospective.md`。
2. 提取稳定、可复用、经确认的信息。
3. 为每条候选标注类型、证据、稳定性、适用范围和建议写入位置。
4. 将一次性业务细节、未确认猜测和敏感信息排除。
5. 生成候选清单，等待人工确认后再写入 memory。

## Quality Gate

- 没有证据或只出现一次的临时判断不写入长期 memory。
- 个人偏好必须有明确用户信号。
- 团队规范必须来自规则文档或重复执行结果。

## Safety

- 不自动写入 Hermes memory。
- 不写入密钥、token、客户隐私或完整业务敏感材料。
