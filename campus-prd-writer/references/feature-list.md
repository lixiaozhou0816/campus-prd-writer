# Feature List

Use this to convert opportunities into modules, functions, and subfunctions.

## Feature Decomposition

Break down by:

1. 业务对象：课程、班级、资源、学情、知识图谱、AI智能体、租户、配置。
2. 用户角色：管理员、教师、学生、教务、实施。
3. 操作类型：查看、新建、编辑、删除、发布、绑定、复制、导入、导出、配置、生成、审核、统计。
4. 状态规则：建设中、已发布、已绑定、未绑定、生成中、失败、禁用。
5. 数据规则：真实数据、模拟数据、历史数据、统计数据、AI日志。

## Prioritization

Use:

- P0：主流程闭环必需，没有它需求不可用。
- P1：提升效率或降低风险，建议当前版本包含。
- P2：体验优化或管理增强，可后续迭代。
- P3：低频、定制或探索项。

## Feature List Output

```markdown
## 功能清单

| 模块 | 功能 | 子功能 | 角色 | 用户故事 | 优先级 | 依赖 | PRD状态 |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

## Readiness Check

A feature is ready for PRD only when these are known or explicitly assumed:

- 用户角色
- 入口
- 前置条件
- 主流程
- 异常流程
- 权限规则
- 数据读写规则
- 对已有业务对象的影响
- 验收标准

If not ready, mark `PRD状态` as `待澄清`.
