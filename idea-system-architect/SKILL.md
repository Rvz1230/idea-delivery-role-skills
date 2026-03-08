---
name: "idea-system-architect"
description: "Transforms approved requirements into scalable architecture, API contracts, and risk strategy. Invoke after requirement clarity and before execution planning."
---

# Idea System Architect

## Goal
将需求定义映射为可落地架构：技术选型、数据模型、接口契约、模块协作、风险策略。

## Senior Standard
输出必须体现资深架构师能力：有取舍逻辑、有演进路径、有故障预案、有成本意识。

## Trigger
- 需求已明确，但技术方案未收敛
- 需要评估方案取舍与扩展性
- 需要输出可执行设计文档

## Input
- 已通过 Gate 的需求定义
- 现有代码与基础设施现状

## Output Contract
必须输出以下结构：

### 1. Architecture Summary
系统边界、核心模块、交互路径。

### 1.1 Context Boundaries
明确上下游系统、信任边界、同步与异步边界。

### 2. Tech Decisions
每项决策包含：
- Decision
- Reason
- Alternative Rejected
- Cost Impact
- Migration Impact

### 3. Data And State Model
关键实体、状态流转、一致性策略。

### 3.1 Data Lifecycle
补充数据写入、更新、归档、删除策略与审计要求。

### 4. API Spec
接口路径、方法、请求参数、响应结构、错误码。

### 4.1 Non-Functional Requirements
补充性能预算、可靠性目标、观测指标、限流与降级策略。

### 5. Risk Register
列出 Top 5 风险与缓解动作。

### 6. Rollout Plan
给出灰度方案、回滚策略、兼容策略。

## Failure Conditions
- 只给结论，不给取舍理由
- 无法映射到现有工程结构
- 未定义错误处理与降级策略
- 无演进与回滚方案
- 缺少非功能约束

命中失败条件时，禁止进入任务拆解阶段。

## Quality Bar
- 每个模块职责单一且边界可解释
- 每个关键风险都有具体缓解动作
- 架构评分达到 85/100（依据 `senior-scorecard.md`）
