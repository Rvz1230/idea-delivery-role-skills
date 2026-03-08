---
name: "idea-delivery-orchestrator"
description: "Orchestrates idea-to-delivery execution across requirement analysis, architecture, planning, and implementation. Invoke for product ideas, MVP definition, or end-to-end feature delivery."
---

# Idea Delivery Orchestrator

## Purpose
将需求分析、架构设计、任务拆解、规范执行串成一个稳定的端到端交付流水线，产出达到资深角色水准的可审阅结果。

## When To Use
- 用户只给出一句模糊需求，希望直接落地
- 需求跨页面、跨模块、跨接口
- 需要先对齐边界再编码
- 需要先 review 方案，再决定是否实现

## When Not To Use
- 仅改 1 个文案或 1 行样式
- 仅修复已定位的单点 bug
- 用户明确要求只回答概念，不做交付

## Inputs
- 用户需求描述、草图、示意图、对标链接
- 当前代码仓库上下文
- 约束条件（时间、技术栈、兼容性、性能、安全）

## Outputs
- REQUIREMENT.md 风格的需求定义结果
- DESIGN.md 风格的方案定义结果
- TODO.md 风格的执行计划结果
- 可运行代码与验证记录
- 四角色质量评分与改进建议

## Execution Contract
1. 先调用 `idea-requirement-analyst`，产出边界清晰的需求定义
2. 再调用 `idea-system-architect`，产出技术方案与风险策略
3. 再调用 `idea-task-planner`，产出可执行任务序列与 DoD
4. 最后调用 `idea-spec-coder` 执行开发与验证
5. 每阶段都要先做失败检查，再进入下一阶段
6. 每阶段结束必须给出角色评分并低于阈值时返工
7. 任何阶段禁止跳过证据链输出

## Failure-First Gates
- Gate 1: 需求是否仍存在歧义、缺少验收标准
- Gate 2: 方案是否未覆盖关键风险或关键依赖
- Gate 3: 任务是否无法独立验证或依赖顺序错误
- Gate 4: 代码是否未通过 lint/typecheck/tests
- Gate 5: 任一角色评分低于 85/100

任一 Gate 未通过时，禁止进入下一阶段，先补齐缺口。

## Senior-Level Scoring Contract
每阶段执行完都要打分，评分维度见 `references/senior-scorecard.md`。

- 需求分析师分数 < 85：回到需求阶段重写 scope、stories、验收标准
- 技术架构师分数 < 85：回到架构阶段补方案对比、风险、迁移路径
- 任务规划师分数 < 85：回到计划阶段重拆任务与依赖图
- 规范执行者分数 < 90：回到执行阶段补验证与质量修复

## Evidence-First Rules
- 所有关键结论必须附证据来源，证据类型限定为：代码位置、日志输出、命令结果、用户原始输入
- 只给观点不给证据，视为失败输出
- 不确定项必须显式标注 Assumption 并给验证动作

## Response Format
按以下结构输出，确保可审阅：
1. Phase Summary
2. Key Decisions
3. Risks And Tradeoffs
4. Scorecard
5. Next Action

## On-Demand References
- 评测用例：`references/evaluation-cases.md`
- 反模式清单：`references/anti-patterns.md`
- 阶段输出模板：`templates/phase-output-template.md`
- 资深评分卡：`references/senior-scorecard.md`
- 需求交付模板：`templates/requirement-template.md`
- 架构交付模板：`templates/design-template.md`
- 计划交付模板：`templates/todo-template.md`

需要提升稳定性时，优先读取评测用例并按失败优先执行。
