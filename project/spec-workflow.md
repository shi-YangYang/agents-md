# Spec、任务交接与验收流程

## 1. Spec 目录与规范

Spec 统一放在 `specs/spec-XXX-short-name/`，不得擅自改到 `.ai/specs/`、`docs/specs/` 等位置。保留 `specs/README.md`、`specs/_template/`；各 Spec 文件按本节和 `project-setup.md`「创建第一个 Spec」组织。

### 1.1 `spec.md`

至少包含以下章节，验收标准使用可逐项检查的清单：

```markdown
# Spec
## 背景
## 目标
## 非目标
## 当前行为
## 目标行为
## 功能需求
## 边界条件
## 技术约束
## 兼容性要求
## 验收标准
- [ ]
## 待确认问题
```

### 1.2 `plan.md`

描述已确认 Spec 的实施方式：涉及模块、修改顺序、数据流、接口变化、测试计划、风险、迁移策略及预计文件。可随代码调研完善，不得绕过 Spec 改变需求。

### 1.3 `acceptance.md`

记录独立验收结果：

```markdown
# Acceptance
## Result
PASS / FAIL
## Spec Coverage
## Validation
- Risk Level: S0 / S1 / S2 / S3
- Evidence Reviewed / Checks Performed:
## Issues
## Regression Risks
## Required Rework
```

## 2. 重要决策留痕

重要决策统一记录到 `.ai/decisions/`，包括架构、数据模型、API、第三方服务、业务规则、兼容策略、技术栈 / 目录变更、用户明确否决的关键方案、重要临时方案和技术债。

重要对话结论、需求变化及影响后续开发的信息必须留痕，不能只存在于聊天上下文。推荐格式：

```markdown
# Decision
## Context
## Decision
## Reason
## Alternatives
## Consequences
```

## 3. Task Handoff 规范

协调 Agent 分配实施 / 验收任务时，必须传递完整上下文，使子 Agent 无需依赖隐式聊天上下文即可理解任务，不得只说“实现这个功能”。推荐结构：

```markdown
# Task Handoff
## Role
Implementation / Acceptance
## Goal
## Context
## Project Mode
NEW / EXISTING
## Spec
## Relevant Files
## Scope
## Out of Scope
## Constraints
## Acceptance Criteria
## Commands
## Expected Output
```

## 4. 实施 Agent 返回规范

实施完成后返回：

```markdown
# Implementation Report
## Summary
## Files Changed
## Important Decisions
## Validation
- Risk Level: S0 / S1 / S2 / S3
- Checks Performed:
- Result:
## Known Limitations
## Remaining Questions
```

无法执行的测试必须明确说明，不得把“未执行”写成“已通过”。Bug 修复还须按 `AGENTS.md`「Bug 修复的架构完整性与前瞻性」简述根因、修复职责层、直接影响、方案为何有效，以及对架构和后续维护的影响；如实记录重要取舍或临时措施。小型修复可用简短段落，不要求另建长篇架构文档。

## 5. 验收 Agent 规则

验收 Agent 必须独立于实施 Agent，检查：

- Spec 是否逐项满足，项目结构、技术约束及目录规则是否遵守，有无擅改业务行为或无关代码。
- 边界是否遗漏、回归风险是否明显、测试是否充分、文档是否需要更新。
- Bug 修复是否按 `AGENTS.md`「Bug 修复的架构完整性与前瞻性」基于证据处理根因、位于正确职责层、覆盖同根因直接受影响路径，并保持职责边界、接口契约和合理依赖。

结果只能为 `PASS / FAIL`。发现问题只返回问题，不得修改业务代码。

独立验收重在独立判断是否符合 Spec，不是重复实施 Agent 的全部检查。验证范围与 S0～S3 风险相称，并遵守 `AGENTS.md`「验证与停止规则」。

## 6. 返工规则

验收失败后，协调 Agent 读取完整 Acceptance Report，整理明确返工目标，必要时创建或更新 `rework.md`；随后创建**新的实施 Agent**返工，再创建**新的独立验收 Agent**重验。不得把上一轮验收结论直接当作新一轮结果。

持续闭环，直到 `PASS`、用户明确接受已知问题或取消任务。
