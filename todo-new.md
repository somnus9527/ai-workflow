# Hermes 逐节点实测 TODO

> 目标：先把当前目录收缩成可解释、可验证、可冻结的 Hermes 本地工作流骨架；之后按节点从上游到下游逐个实测。每个节点必须先证明接口可用，再进入下一个节点设计，避免一次性铺开大量模板和技能文件。

## 0. 执行原则

- [ ] 不再一次性初始化完整研发链路。
- [ ] 每次只设计、生成、实测一个节点所需的最小文件。
- [ ] 每个节点都必须说明：文件用途、谁调用、什么时候调用、输入是什么、输出是什么、失败时怎么处理。
- [ ] 每个节点未达到“可用”前，不创建下游节点的模板或 skill。
- [ ] 每个节点达到“可用”后，冻结该节点相关文件，再进入下一个节点。
- [ ] 清理文件前必须先列出删除清单并人工确认，避免误删后续还要参考的内容。

## 1. 基础文件收缩

### 1.1 确认保留的 Hermes 基础文件

- [ ] 保留 `AGENTS.md`：约束 Codex / Hermes 在当前项目里的行为边界。
- [ ] 保留 `.hermes.md`：定义 Hermes 在当前目录允许写什么、禁止写什么、如何复用配置。
- [ ] 保留 `.agents/project-workflow.md`：定义项目级工作流目录和阶段门禁。
- [ ] 保留 `features/.gitkeep`：保留需求实例目录入口。
- [ ] 保留 `features/_reports/.gitkeep`：保留未来状态报告目录入口。
- [ ] 保留 `todo-new.md`：作为新的逐节点推进清单。

### 1.2 处理已有铺开的文件

- [ ] 生成当前文件清单，标记每个文件属于“基础文件”还是“旧阶段设计”。
- [ ] 人工确认是否删除旧 `templates/`。
- [ ] 人工确认是否删除旧 `skills/`。
- [ ] 人工确认是否删除旧 `todo.md`，或临时保留为历史参考。
- [ ] 清理完成后重新运行文件清单，确认当前目录只剩基础文件和必要空目录。

### 1.3 基础规则校准

- [ ] 检查 `AGENTS.md`、`.hermes.md`、`.agents/project-workflow.md` 是否仍然一致。
- [ ] 明确当前仓库只保存流程资产，不保存密钥、token、cookie、session 或登录态。
- [ ] 明确 Hermes 负责流程、文档、记忆、评审和状态汇总。
- [ ] 明确 Codex 负责代码修改、测试执行、代码审查和 PR 辅助。
- [ ] 明确默认不开放远程消息入口、不自动 merge、不自动发布、不写生产数据库。

## 2. 每个节点的固定循环

> 后续所有阶段都按这个循环推进。

### 2.1 初始化节点

- [ ] 定义节点目标。
- [ ] 定义上游输入。
- [ ] 定义下游消费者。
- [ ] 定义本节点最小文件集合。
- [ ] 定义本节点不处理的范围。

### 2.2 录入节点规则

- [ ] 创建或更新该节点的最小模板。
- [ ] 创建或更新该节点的最小 skill。
- [ ] 写清楚触发时机。
- [ ] 写清楚输入路径。
- [ ] 写清楚输出路径。
- [ ] 写清楚缺少信息时必须提问，不能脑补。
- [ ] 写清楚可用性验收标准。

### 2.3 进行真实业务实测

- [ ] 选择一个真实、低风险的小需求。
- [ ] 写入 `features/<feature-id>/00-input/raw-request.md`。
- [ ] 运行当前节点。
- [ ] 检查输出是否完整、稳定、可读、可被下游使用。
- [ ] 记录输出缺口和规则缺口。

### 2.4 优化规则并重跑

- [ ] 根据实测问题调整模板。
- [ ] 根据实测问题调整 skill。
- [ ] 使用同一个需求重跑节点。
- [ ] 对比重跑结果是否改善。
- [ ] 必要时继续循环，直到达到可用标准。

### 2.5 冻结节点

- [ ] 冻结本节点模板。
- [ ] 冻结本节点 skill。
- [ ] 冻结一份成功样例输入。
- [ ] 冻结一份成功样例输出。
- [ ] 记录已知限制。
- [ ] 记录是否允许下游读取，以及下游读取哪些文件。
- [ ] 未经明确需求，不再改动已冻结节点；后续优化以新版本或新任务处理。

### 2.6 进入下一个节点

- [ ] 确认上游冻结文件足够支撑下游设计。
- [ ] 根据旧 `todo.md` 的节点顺序选择下一个节点。
- [ ] 只为下一个节点创建最小必要文件。

## 3. 节点 1：业务细化

### 3.1 初始化

- [ ] 确认本节点目标：把一句话需求、截图、聊天记录或业务文档转成可进入 PRD 的业务细化材料。
- [ ] 上游输入：`features/<feature-id>/00-input/raw-request.md`。
- [ ] 输出文件：`features/<feature-id>/10-business/business-refinement.md`。
- [ ] 输出文件：`features/<feature-id>/10-business/open-questions.md`。
- [ ] 输出文件：`features/<feature-id>/10-business/stage-evaluation.md`。
- [ ] 下游消费者：PRD 节点。

### 3.2 规则与文件

- [ ] 创建 `templates/business-refinement.md`。
- [ ] 创建 `skills/business-refinement/SKILL.md`。
- [ ] 模板必须覆盖业务背景、目标用户、当前流程、目标流程、业务规则、异常场景、依赖系统、验收口径、待确认问题。
- [ ] skill 必须要求区分“已知事实、合理推断、待确认问题”。
- [ ] skill 必须要求缺少关键信息时优先提问，不直接补全事实。

### 3.3 实测与可用标准

- [ ] 用一个真实小需求试跑业务细化。
- [ ] 检查是否能暴露关键业务缺口。
- [ ] 检查是否能产生可回答的待确认问题。
- [ ] 检查是否能让人判断“是否可以进入 PRD”。
- [ ] 达到可用后冻结业务细化模板、skill、样例输入和样例输出。

## 4. 节点 2：PRD

- [ ] 前置条件：业务细化节点已冻结。
- [ ] 输入：`10-business/business-refinement.md` 和已处理的 `10-business/open-questions.md`。
- [ ] 输出：`20-product/prd.md`。
- [ ] 输出：`20-product/acceptance-criteria.md`。
- [ ] 输出：`20-product/stage-evaluation.md`。
- [ ] 创建 `templates/prd.md`。
- [ ] 创建 `skills/prd-writer/SKILL.md`。
- [ ] 实测 PRD 是否能明确范围、非范围、角色、主流程、页面功能、字段、权限、业务规则、异常流、埋点和验收标准。
- [ ] PRD 没有稳定验收标准时，不进入 UX 或技术设计。
- [ ] 达到可用后冻结 PRD 节点。

## 5. 节点 3：UX brief

- [ ] 前置条件：PRD 节点已冻结。
- [ ] 输入：`20-product/prd.md` 和 `20-product/acceptance-criteria.md`。
- [ ] 输出：`30-ux/ux-brief.md`。
- [ ] 输出：`30-ux/ux-open-issues.md`。
- [ ] 输出：`30-ux/stage-evaluation.md`。
- [ ] 创建 `templates/ux-brief.md`。
- [ ] 创建 `skills/ux-brief-writer/SKILL.md`。
- [ ] 实测 UX brief 是否覆盖页面清单、核心任务、交互状态、空态、加载态、错误态、权限差异、响应式和可访问性要求。
- [ ] UX 状态不完整时，必须标记阻塞或风险。
- [ ] 达到可用后冻结 UX 节点。

## 6. 节点 4：前端技术设计

- [ ] 前置条件：PRD 和 UX brief 已冻结。
- [ ] 输入：`20-product/prd.md`、`20-product/acceptance-criteria.md`、`30-ux/ux-brief.md`。
- [ ] 输出：`40-technical/frontend-technical-design.md`。
- [ ] 输出：`40-technical/frontend-review-checklist.md`。
- [ ] 输出：`40-technical/frontend-open-issues.md`。
- [ ] 创建 `templates/frontend-technical-design.md`。
- [ ] 创建 `skills/frontend-technical-design/SKILL.md`。
- [ ] 实测是否能明确页面/路由影响、组件拆分、状态管理、接口依赖、权限、错误处理、埋点、测试、风险和回滚。
- [ ] 接口字段不明确时，必须输出接口问题清单，不直接进入开发。
- [ ] 达到可用后冻结前端技术设计节点。

## 7. 节点 5：后端技术设计

- [ ] 前置条件：PRD 已冻结，接口问题清单已明确。
- [ ] 输入：`20-product/prd.md`、`20-product/acceptance-criteria.md`、`40-technical/frontend-open-issues.md`。
- [ ] 输出：`40-technical/backend-technical-design.md`。
- [ ] 输出：`40-technical/backend-open-issues.md`。
- [ ] 输出：`40-technical/backend-stage-evaluation.md`。
- [ ] 创建 `templates/backend-technical-design.md`。
- [ ] 创建 `skills/backend-technical-design/SKILL.md`。
- [ ] 实测是否能明确领域模型、数据表影响、接口设计、权限和审计、事务和幂等、异常处理、兼容性、测试、风险和回滚。
- [ ] 权限、幂等、迁移或数据一致性不明确时，必须标记高风险。
- [ ] 达到可用后冻结后端技术设计节点。

## 8. 节点 6：接口契约审查

- [ ] 前置条件：前端技术设计和后端技术设计已冻结。
- [ ] 输入：`40-technical/frontend-technical-design.md` 和 `40-technical/backend-technical-design.md`。
- [ ] 输出：`40-technical/api-contract.md`。
- [ ] 输出：`40-technical/api-contract-review.md`。
- [ ] 输出：`40-technical/integration-blockers.md`。
- [ ] 创建 `templates/api-contract.md`。
- [ ] 创建 `skills/api-contract-review/SKILL.md`。
- [ ] 实测是否能发现字段差异、接口缺口、错误码缺口、权限规则冲突和联调阻塞项。
- [ ] 字段类型、错误码或权限规则不一致时，不进入开发。
- [ ] 达到可用后冻结接口契约节点。

## 9. 节点 7：开发协同 handoff

- [ ] 前置条件：PRD、UX、技术设计和接口契约已冻结。
- [ ] 输入：已冻结的 PRD、UX brief、前后端详设、接口契约、验收标准和风险点。
- [ ] 输出：`40-technical/coding-handoff.md`。
- [ ] 输出：`40-technical/codex-task-list.md`。
- [ ] 创建 `templates/coding-handoff.md`。
- [ ] 实测 Hermes 是否能为 Codex 生成可执行任务说明。
- [ ] 任务说明必须区分前端实现、后端实现、联调、回归测试。
- [ ] 任务说明必须包含验证命令和人工评审条件。
- [ ] 达到可用后冻结开发协同节点。

## 10. 节点 8：测试计划

- [ ] 前置条件：PRD、技术设计和接口契约已冻结。
- [ ] 输入：PRD、验收标准、前后端详设、接口契约。
- [ ] 输出：`50-test/test-plan.md`。
- [ ] 输出：`50-test/test-cases.md`。
- [ ] 输出：`50-test/test-evidence.md`。
- [ ] 创建 `templates/test-plan.md`。
- [ ] 创建 `skills/test-plan-writer/SKILL.md`。
- [ ] 实测是否能覆盖测试范围、不测范围、主流程、异常流程、权限用例、兼容性、回归范围和测试数据。
- [ ] 缺少关键验收标准时，不生成通过结论。
- [ ] 达到可用后冻结测试计划节点。

## 11. 节点 9：发布检查

- [ ] 前置条件：测试计划和测试证据已冻结。
- [ ] 输入：实现结果、PR / commit、CI 状态、测试证据、配置变更、数据库变更、监控项。
- [ ] 输出：`60-release/release-checklist.md`。
- [ ] 输出：`60-release/rollback-plan.md`。
- [ ] 输出：`60-release/release-decision.md`。
- [ ] 创建 `templates/release-checklist.md`。
- [ ] 创建 `skills/release-checklist/SKILL.md`。
- [ ] 实测是否能检查测试报告、配置变更、数据库变更、灰度策略、监控指标和回滚方案。
- [ ] 缺少测试报告、回滚方案或监控项时，不给出发布建议。
- [ ] 达到可用后冻结发布检查节点。

## 12. 节点 10：复盘与记忆候选

- [ ] 前置条件：需求已完成发布检查，或明确终止。
- [ ] 输入：全链路文档、测试证据、评审记录、发布决策、实际偏差。
- [ ] 输出：`90-retro/retrospective.md`。
- [ ] 输出：`90-retro/memory-candidates.md`。
- [ ] 创建 `templates/retrospective.md`。
- [ ] 创建 `skills/memory-curation/SKILL.md`。
- [ ] 实测是否能区分项目事实、个人偏好、团队规范、临时结论和一次性业务细节。
- [ ] 只有稳定、可复用、经过确认的信息才能写入长期 memory。
- [ ] 达到可用后冻结复盘与记忆节点。

## 13. 节点 11：低风险 Cron 与日常自动化

- [ ] 前置条件：手动全链路已至少跑通一次。
- [ ] 只允许生成本地报告，不主动发送外部消息。
- [ ] 输出目录：`features/_reports/`。
- [ ] 实测每日需求状态摘要。
- [ ] 实测待确认问题检查。
- [ ] 实测每周流程复盘草稿。
- [ ] 不自动执行发布。
- [ ] 不自动修改生产配置。
- [ ] 不自动写数据库。
- [ ] 不自动提交代码。
- [ ] 达到可用后冻结 Cron 规则。

## 14. 当前优先级

- [ ] 第一步：确认基础文件保留清单。
- [ ] 第二步：确认旧 `templates/`、`skills/`、`todo.md` 的删除或保留策略。
- [ ] 第三步：清空非基础文件。
- [ ] 第四步：校准基础规则。
- [ ] 第五步：只实现并实测业务细化节点。
- [ ] 第六步：业务细化节点冻结后，再开始 PRD 节点设计。

## 15. 暂不做事项

- [ ] 暂不一次性恢复所有模板。
- [ ] 暂不一次性恢复所有 skills。
- [ ] 暂不接团队共享 Hermes。
- [ ] 暂不开放远程消息入口。
- [ ] 暂不接生产发布权限。
- [ ] 暂不做自动合并 PR。
- [ ] 暂不把完整公司知识库导入长期记忆。
- [ ] 暂不把所有业务文档塞进 memory。
