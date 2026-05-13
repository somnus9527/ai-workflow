# Hermes 本地工作流试点 TODO

> 目标：在本机先跑通个人版 AI 开发范式，让 Hermes 作为长期记忆、流程编排和文档中枢，并接入当前正在使用的 GPT-5.5 模型；代码实现阶段仍可把 Codex 作为具体 coding agent 使用。

## 0. 当前约束

- [x] 只面向个人本地使用，不先做团队共享部署。
- [x] Hermes 先运行在本机，默认不开放外部消息入口。
- [x] 模型配置允许从当前 `~/.codex/` 读取。
- [x] `~/.codex/` 只作为只读配置来源，不把密钥、token、auth 文件复制到当前项目。
- [x] 当前目录只沉淀项目级工作流资产、模板和 TODO，不提交个人密钥。
- [x] 先跑通一条完整需求链路，再扩展到团队流程。

## 1. 本地 Hermes 环境准备

- [x] 确认本机环境：`zsh`、`git`、`node`、`python`、`docker` 是否可用。
- [x] 安装 Hermes。
  - [ ] 执行官方安装脚本。
  - [ ] 运行 `hermes setup` 完成初始化。
  - [x] 运行 `hermes doctor` 检查环境。
- [ ] 单独设置个人试点目录。
  - [x] 确定 `HERMES_HOME`，建议使用 `~/.hermes-workflow-pilot`。
  - [ ] 确认 Hermes 数据、日志、skills、memory 都写入该目录。
- [x] 选择终端执行 backend。
  - [x] 第一阶段优先使用 `local` backend，降低试点复杂度。
  - [ ] 若后续要执行高风险 shell 命令，再切换或补充 `docker` backend。
- [x] 禁用或暂缓高风险能力。
  - [x] 暂不开生产发布权限。
  - [x] 暂不接生产数据库写权限。
  - [x] 暂不接远程消息入口。
  - [x] 暂不接自动 merge / 自动发布。

## 2. 复用 `~/.codex/` 配置

- [x] 盘点 `~/.codex/` 中可安全复用的内容。
  - [x] 模型 provider / model 配置。
  - [x] 当前 GPT-5.5 使用方式。
  - [x] 本地 rules，例如 TypeScript、Frontend、Comments 规则。
  - [x] 已有 skills。
  - [x] 已有 memory summary。
- [x] 明确禁止直接复制到项目的内容。
  - [x] API key。
  - [x] auth token。
  - [x] session。
  - [x] 账号 cookie。
  - [x] 任何包含个人登录态的文件。
- [x] 设计 Hermes 读取策略。
  - [x] 优先只读引用 `~/.codex/config.toml` 里的模型名、provider、base URL。
  - [ ] 如果 Hermes 无法直接兼容 Codex 配置格式，创建本地转换脚本或本地 env 文件。
  - [ ] 转换结果写入 `~/.hermes-workflow-pilot/`，不要写入当前仓库。
- [ ] 验证 GPT-5.5 接入。
  - [x] 用 Hermes 发起一次最小对话。
  - [x] 确认返回模型为 GPT-5.5。
  - [ ] 确认不需要重复维护两套模型配置。

## 3. 当前目录工作区结构

- [x] 在当前目录建立个人工作流资产结构。

```text
.
├── todo.md
├── AGENTS.md
├── .hermes.md
├── templates/
│   ├── business-refinement.md
│   ├── prd.md
│   ├── ux-brief.md
│   ├── frontend-technical-design.md
│   ├── backend-technical-design.md
│   ├── api-contract.md
│   ├── test-plan.md
│   ├── release-checklist.md
│   └── retrospective.md
├── skills/
│   ├── business-refinement/
│   ├── prd-writer/
│   ├── ux-brief-writer/
│   ├── frontend-technical-design/
│   ├── backend-technical-design/
│   ├── api-contract-review/
│   ├── test-plan-writer/
│   ├── release-checklist/
│   └── memory-curation/
└── features/
    └── .gitkeep
```

- [x] 创建 `.hermes.md`，记录 Hermes 在本目录下的工作边界。
  - [x] 允许生成和更新 `features/` 下的需求文档。
  - [x] 允许生成和更新 `templates/` 下的模板。
  - [x] 允许生成和更新 `skills/` 下的本地工作流技能。
  - [x] 不允许写入密钥、token、账号凭证。
  - [x] 不允许自动发布生产环境。
- [x] 检查 `AGENTS.md`。
  - [x] 确认仍按 `Always-on`、`Routing`、`Rule references` 三段组织。
  - [x] 只写项目特有差异，不重复全局规则。

## 4. 第一阶段：业务输入到 PRD

- [x] 创建 `templates/business-refinement.md`。
  - [x] 包含业务背景。
  - [x] 包含目标用户。
  - [x] 包含现状流程。
  - [x] 包含目标流程。
  - [x] 包含业务规则。
  - [x] 包含异常场景。
  - [x] 包含依赖系统。
  - [x] 包含待确认问题。
  - [x] 包含验收标准。
- [x] 创建 `templates/prd.md`。
  - [x] 包含背景和目标。
  - [x] 包含范围和非范围。
  - [x] 包含用户角色。
  - [x] 包含主流程。
  - [x] 包含页面和功能列表。
  - [x] 包含字段说明。
  - [x] 包含权限规则。
  - [x] 包含业务规则。
  - [x] 包含异常流。
  - [x] 包含埋点需求。
  - [x] 包含验收标准。
- [x] 创建 `skills/business-refinement/`。
  - [x] 定义输入：一句话需求、截图、业务文档、聊天记录。
  - [x] 定义输出：`features/<feature-id>/10-business/business-refinement.md`。
  - [x] 定义输出：`features/<feature-id>/10-business/open-questions.md`。
  - [x] 定义规则：缺少关键信息时先问问题，不直接脑补。
- [x] 创建 `skills/prd-writer/`。
  - [x] 定义输入：业务细化文档和已确认问题。
  - [x] 定义输出：`features/<feature-id>/20-product/prd.md`。
  - [x] 定义输出：`features/<feature-id>/20-product/acceptance-criteria.md`。
  - [x] 定义门禁：没有明确验收标准时，不进入 UX 或技术设计。
- [ ] 用一个真实小需求做试跑。
  - [ ] 创建 `features/<feature-id>/00-input/raw-request.md`。
  - [ ] 生成业务细化文档。
  - [ ] 补齐待确认问题。
  - [ ] 生成 PRD。
  - [ ] 对 PRD 做一次 AI review。

## 5. 第二阶段：UX 与前端详设

- [x] 创建 `templates/ux-brief.md`。
  - [x] 包含目标用户和核心任务。
  - [x] 包含页面清单。
  - [x] 包含交互状态。
  - [x] 包含空态、加载态、错误态。
  - [x] 包含权限差异。
  - [x] 包含响应式要求。
  - [x] 包含可访问性要求。
- [x] 创建 `templates/frontend-technical-design.md`。
  - [x] 包含需求背景链接。
  - [x] 包含页面和路由影响。
  - [x] 包含组件拆分。
  - [x] 包含状态管理方案。
  - [x] 包含接口依赖。
  - [x] 包含权限处理。
  - [x] 包含错误处理。
  - [x] 包含埋点方案。
  - [x] 包含测试方案。
  - [x] 包含风险和回滚方案。
- [x] 创建 `skills/ux-brief-writer/`。
  - [x] 从 PRD 生成 UX 设计输入，不替代设计师最终稿。
  - [x] 明确截图、竞品、设计系统约束的缺口。
- [x] 创建 `skills/frontend-technical-design/`。
  - [x] 读取 PRD、UX brief、项目规则和前端规范。
  - [x] 生成前端详设。
  - [x] 输出 AI review checklist。
  - [x] 改动面大时标记需要人工评审。
- [x] 前端详设门禁。
  - [x] PRD 未稳定时不进入前端详设。
  - [x] UX 状态不完整时标记风险。
  - [x] 接口字段未明确时输出接口问题清单。

## 6. 第三阶段：后端详设与接口契约

- [x] 创建 `templates/backend-technical-design.md`。
  - [x] 包含领域模型。
  - [x] 包含数据表影响。
  - [x] 包含接口设计。
  - [x] 包含权限和审计。
  - [x] 包含事务和幂等。
  - [x] 包含异常处理。
  - [x] 包含兼容性。
  - [x] 包含测试方案。
  - [x] 包含风险和回滚方案。
- [x] 创建 `templates/api-contract.md`。
  - [x] 包含接口路径。
  - [x] 包含请求方法。
  - [x] 包含请求参数。
  - [x] 包含响应结构。
  - [x] 包含错误码。
  - [x] 包含权限要求。
  - [x] 包含幂等规则。
  - [x] 包含前后端字段映射。
- [x] 创建 `skills/backend-technical-design/`。
  - [x] 从 PRD 和接口问题清单生成后端详设。
  - [x] 自动识别数据一致性、权限、幂等和迁移风险。
- [x] 创建 `skills/api-contract-review/`。
  - [x] 对比前端详设和后端详设。
  - [x] 输出字段差异。
  - [x] 输出接口缺口。
  - [x] 输出联调阻塞项。
- [x] 接口契约门禁。
  - [x] 字段类型不一致时不进入开发。
  - [x] 错误码不明确时不进入联调。
  - [x] 权限规则不明确时标记为高风险。

## 7. 第四阶段：开发协同

- [x] 定义 Hermes 与 Codex 的分工。
  - [x] Hermes：流程、文档、记忆、评审、状态汇总。
  - [x] Codex：具体代码修改、测试执行、代码审查、PR 辅助。
- [x] 创建 coding handoff 文档模板。
  - [x] 输入 PRD 链接。
  - [x] 输入 UX 链接。
  - [x] 输入前后端详设。
  - [x] 输入接口契约。
  - [x] 输入验收标准。
  - [x] 输入风险点。
- [ ] 让 Hermes 为 Codex 生成实现任务说明。
  - [ ] 前端实现任务说明。
  - [ ] 后端实现任务说明。
  - [ ] 联调任务说明。
  - [ ] 回归测试任务说明。
- [x] 建立评审规则。
  - [x] 小改动默认 AI review。
  - [x] 改动面大、涉及架构、权限、支付、数据迁移、发布风险时必须人工评审。
  - [x] AI review 结果要落文档，不能只留在聊天里。

## 8. 第五阶段：测试与发布

- [x] 创建 `templates/test-plan.md`。
  - [x] 包含测试范围。
  - [x] 包含不测范围。
  - [x] 包含主流程用例。
  - [x] 包含异常流程用例。
  - [x] 包含权限用例。
  - [x] 包含兼容性用例。
  - [x] 包含回归范围。
  - [x] 包含测试数据。
- [x] 创建 `templates/release-checklist.md`。
  - [x] 包含 PR / commit 链接。
  - [x] 包含 CI 状态。
  - [x] 包含测试报告。
  - [x] 包含配置变更。
  - [x] 包含数据库变更。
  - [x] 包含灰度策略。
  - [x] 包含监控指标。
  - [x] 包含回滚方案。
- [x] 创建 `skills/test-plan-writer/`。
  - [x] 从 PRD、详设和接口契约生成测试计划。
  - [x] 自动补充边界条件和异常路径。
- [x] 创建 `skills/release-checklist/`。
  - [x] 发布前汇总所有必要材料。
  - [x] 缺少测试报告、回滚方案或监控项时阻止发布建议。

## 9. 记忆与自优化机制

- [x] 创建 `templates/retrospective.md`。
  - [x] 包含本次需求总结。
  - [x] 包含偏差点。
  - [x] 包含返工原因。
  - [x] 包含流程改进项。
  - [x] 包含可沉淀记忆候选。
- [x] 创建 `skills/memory-curation/`。
  - [x] 从复盘中提取稳定规则。
  - [x] 区分项目事实、个人偏好、团队规范、临时结论。
  - [x] 不把一次性业务细节写入长期记忆。
  - [x] 不把敏感信息写入长期记忆。
- [x] 建立记忆写入门禁。
  - [x] 只有稳定、可复用、经过确认的信息才能写入 memory。
  - [x] 需求细节保留在 `features/<feature-id>/` 文档里。
  - [x] 每次写入 memory 前先生成候选清单。
- [ ] 每个需求结束后执行复盘。
  - [ ] 生成 `features/<feature-id>/90-retro/retrospective.md`。
  - [ ] 生成 `features/<feature-id>/90-retro/memory-candidates.md`。
  - [ ] 手动确认后再更新 Hermes memory 或 skills。

## 10. Cron 与日常自动化

- [ ] 第一阶段只配置低风险 Cron。
  - [ ] 每天上午生成当前需求状态摘要。
  - [ ] 每天下午检查待确认问题。
  - [ ] 每周五生成流程复盘草稿。
- [x] Cron 输出位置。
  - [x] 默认写入 `features/_reports/`。
  - [x] 暂不自动发送到外部群聊。
- [x] Cron 安全规则。
  - [x] 不自动执行发布。
  - [x] 不自动修改生产配置。
  - [x] 不自动写数据库。
  - [x] 不自动提交代码。

## 11. 验收标准

- [x] Hermes 可以在本机正常启动。
- [x] Hermes 可以使用 GPT-5.5 完成一次最小对话。
- [x] Hermes 可以只读引用 `~/.codex/` 中必要配置。
- [x] 当前目录有完整的模板和 skills 结构。
- [ ] 能从一句话需求生成业务细化文档。
- [ ] 能从业务细化文档生成 PRD。
- [ ] 能从 PRD 生成 UX brief。
- [ ] 能从 PRD 和 UX brief 生成前端详设。
- [ ] 能从 PRD 生成后端详设。
- [ ] 能生成前后端接口契约审查结果。
- [ ] 能生成测试计划。
- [ ] 能生成发布检查清单。
- [ ] 能在需求结束后生成复盘和记忆候选。
- [x] 整个流程中没有把密钥、token、登录态写入当前仓库。

## 12. 推荐执行顺序

- [ ] 第 1 天：完成 Hermes 本地安装、GPT-5.5 接入、`~/.codex/` 只读配置策略。
- [x] 第 2 天：创建工作区结构、`.hermes.md`、核心模板。
- [x] 第 3 天：实现 `business-refinement` 和 `prd-writer` 两个 skills。
- [ ] 第 4 天：用一个真实小需求跑通业务细化和 PRD。
- [x] 第 5 天：补充 UX brief、前端详设、测试计划模板。
- [ ] 第 2 周：加入后端详设、接口契约、发布检查和复盘。
- [ ] 第 3 周：根据真实使用反馈优化 skills 和 memory-curation。
- [ ] 第 4 周：评估是否接入消息工具、MCP、团队共享或 CI/CD。

## 13. 暂不做事项

- [x] 暂不建设团队级共享 Hermes。
- [x] 暂不开放远程消息入口。
- [x] 暂不接生产发布权限。
- [x] 暂不做自动合并 PR。
- [x] 暂不把完整公司知识库导入长期记忆。
- [x] 暂不把所有业务文档塞进 memory。
- [x] 暂不追求一次性覆盖所有研发流程。
