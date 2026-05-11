# PRD Writing

Use this before writing full or single-feature PRDs.

## Standard Module Structure

For each module or feature, write:

1. 业务目标
2. 使用角色
3. 使用前置条件
4. 业务流程
5. 功能描述
6. 页面/入口/按钮行为
7. 状态规则
8. 权限规则
9. 数据规则
10. 指标与计算规则
11. AI规则, if applicable
12. 异常与边界
13. 验收标准
14. 待确认问题

## Engineering-Executable Detail

Include details that engineering and QA can act on:

- Button behavior: click result, secondary confirmation, disabled conditions, success/failure feedback.
- State transitions: before/after status and whether historical records are retained.
- Data write policy: what is created, updated, deleted, soft-deleted, logged, or never written.
- Binding impact: whether edits affect bound classes, copied courses, published versions, or tenant configurations.
- Calculation formulas: numerator, denominator, precision, rounding, time range, inclusion/exclusion rules.
- Permission: who can view, create, edit, delete, export, configure, approve, publish, bind.
- Empty/error states: no data, no permission, loading, generation failed, integration unavailable.
- AI behavior: input source, context range, generated content visibility, audit logs, safety fallback.

## Preferred Language

Use precise requirement language:

- `系统应展示...`
- `用户可点击...`
- `当课程为已发布状态时...`
- `若课程已绑定教学班级，则...`
- `教师预览学生端时，系统不得写入真实学习记录。`
- `完成度计算方式为...`

Avoid:

- Vague claims like "提升体验", "智能分析", "支持管理".
- UI-only descriptions without data or rule definitions.
- Unlabeled assumptions.

## Full PRD Outline

```markdown
# [产品/模块名称] PRD

## 1. 文档信息

## 2. 需求背景

## 3. 需求价值判断

## 4. 业务现状与问题

## 5. 用户角色与权限范围

## 6. 业务流程

## 7. 功能范围

## 8. 功能详细需求

## 9. 数据规则

## 10. 指标与统计规则

## 11. AI能力规则

## 12. 非功能需求

## 13. 验收标准

## 14. 风险与待确认问题
```
