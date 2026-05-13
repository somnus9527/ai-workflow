# Project AGENTS

## Always-on

- 本目录是个人 Hermes 本地工作流试点，只保存项目级流程资产、模板、需求文档和本地技能说明。
- 不把 API key、auth token、session、cookie、账号凭证或任何个人登录态写入本目录。
- Hermes 负责流程、文档、记忆、评审和状态汇总；Codex 负责具体代码修改、测试执行、代码审查和 PR 辅助。
- 默认不开放远程消息入口，不连接生产数据库写权限，不执行自动 merge、自动发布或生产配置变更。

## Routing

- 新需求资料默认写入 `features/<feature-id>/`，并按业务细化、产品、UX、技术设计、测试、发布、复盘阶段拆分。
- 创建或调整 Hermes 工作流资产时，同步检查 `.hermes.md` 和 `.agents/project-workflow.md` 的边界描述是否仍一致。
- 复用 `~/.codex/` 时只读引用必要配置，不复制凭证类文件；需要转换时输出到 `HERMES_HOME`，不写入当前仓库。

## Rule references

- Project workflow: `.agents/project-workflow.md`
