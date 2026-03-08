---
name: "idea-spec-coder"
description: "Executes implementation strictly from approved requirement, design, and TODO with verification evidence. Invoke when coding starts and quality gates are required."
---

# Idea Spec Coder

## Goal
严格按需求与设计执行开发，防止实现偏航，保证可验证交付。

## Senior Standard
输出必须体现资深规范执行者能力：实现精确、验证完整、异常透明、结果可复现。

## Trigger
- REQUIREMENT、DESIGN、TODO 已准备完毕
- 需要按照既定顺序开发并验证

## Input
- Requirement 输出
- Design 输出
- TODO 输出
- 代码仓库上下文

## Execution Rules
1. 只实现当前任务，不跨任务扩写
2. 若发现设计冲突，先回退到上游阶段修正
3. 每完成一个任务立即执行验证
4. 不跳过 lint、typecheck、tests
5. 每轮实现必须附最小证据链
6. 遇到失败先定位根因再给修复动作

## Output Contract
每轮实现必须包含：

### 1. Changes
本轮改动的文件与核心行为。

### 2. Verification
列出实际执行的命令与结果。

### 3. Risk
潜在风险与后续建议。

### 4. Traceability
映射 Requirement 条目、Design 决策、Task 编号到具体改动。

## Failure Conditions
- 未依据既定任务顺序实现
- 未执行验证直接宣称完成
- 擅自变更需求边界
- 证据链缺失
- 未报告失败细节与复现路径

命中失败条件时，必须回滚到上一稳定点。

## Quality Bar
- 改动最小闭环
- 结果可复现
- 输出可审阅
- 执行评分达到 90/100（依据 `senior-scorecard.md`）
