# Hermes Workflow Reference

## Directory Convention

- `templates/` 保存跨需求复用的 Markdown 模板。
- `skills/` 保存本地 Hermes 工作流技能，每个技能目录使用 `SKILL.md` 作为入口。
- `features/<feature-id>/00-input/` 保存原始需求输入。
- `features/<feature-id>/10-business/` 保存业务细化和待确认问题。
- `features/<feature-id>/20-product/` 保存 PRD 与验收标准。
- `features/<feature-id>/30-ux/` 保存 UX brief。
- `features/<feature-id>/40-technical/` 保存前端详设、后端详设和接口契约。
- `features/<feature-id>/50-test/` 保存测试计划。
- `features/<feature-id>/60-release/` 保存发布检查材料。
- `features/<feature-id>/90-retro/` 保存复盘和记忆候选。
- `features/_reports/` 保存低风险 Cron 生成的状态摘要和复盘草稿。

## Stage Gates

- 业务细化阶段必须明确业务背景、目标用户、当前流程、目标流程、规则、异常、依赖和验收口径。
- PRD 阶段必须明确范围、非范围、角色、主流程、页面功能、字段、权限、业务规则、异常流、埋点和验收标准。
- UX 阶段必须覆盖页面清单、交互状态、空态、加载态、错误态、权限差异、响应式和可访问性要求。
- 技术设计阶段必须列出页面/路由影响、组件拆分、状态管理、接口依赖、权限、错误处理、埋点、测试、风险和回滚。
- 接口契约阶段发现字段类型、错误码或权限规则不一致时，不进入开发。
- 发布阶段缺少测试报告、回滚方案或监控项时，不给出发布建议。

## Safety Rules

- 当前目录禁止保存凭证和登录态。
- `~/.codex/` 只作为只读来源，禁止批量复制。
- 任何写入 `HERMES_HOME` 的配置转换结果都应留在本机个人目录。
- Cron 只生成本地报告，不主动发送到外部系统。

## Review Rules

- 小改动默认允许 AI review。
- 涉及架构、权限、支付、数据迁移、发布风险或大范围改动时必须标记人工评审。
- Review 结果必须落文档，不能只保留在聊天记录中。
