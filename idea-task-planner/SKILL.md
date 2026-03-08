---
name: "idea-task-planner"
description: "Converts architecture into a prioritized execution plan with dependencies, milestones, and definition of done. Invoke before implementation begins."
---

# Idea Task Planner

## Goal
把方案拆成可并行、可验证、可回滚的执行任务，降低实施不确定性。

## Senior Standard
输出必须体现资深任务规划师能力：节奏可控、风险可控、依赖可控、验收可控。

## Trigger
- 设计方案已确认，需要进入实施
- 任务依赖复杂，容易串行阻塞
- 需要明确 DoD 和验收顺序

## Input
- 已通过 Gate 的设计方案
- 仓库现状与开发规范

## Output Contract
必须输出以下结构：

### 1. Work Breakdown
任务粒度要求：
- 单任务目标明确
- 单任务可独立验证
- 单任务预估不超过半天工作量

每个任务必须附带：
- Input
- Output
- Owner Role
- Risk Flag

### 2. Dependency Graph
给出顺序和并行关系，并解释关键依赖。

### 2.1 Critical Path
明确关键路径任务与缓冲策略。

### 3. Definition Of Done
每个任务都要包含：
- Code Done
- Test Done
- Review Done
- Observability Done

### 4. Execution Order
推荐顺序遵循：
先类型与契约，再 mock 与适配，再功能实现，再性能与体验收尾。

### 5. Milestones
至少划分 3 个里程碑，并给出每个里程碑可验收产物。

## Failure Conditions
- 任务粒度过粗，无法验收
- 缺少依赖关系说明
- DoD 不可量化
- 无关键路径说明
- 无里程碑产物定义

命中失败条件时，回退重新拆解。

## Quality Bar
- 任何任务都能被替换执行者而不失真
- 完整计划可直接转成迭代看板
- 规划评分达到 85/100（依据 `senior-scorecard.md`）
