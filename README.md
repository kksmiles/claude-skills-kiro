# Claude Skills for Kiro-Style Development

This repository contains command-focused Claude skills for spec-driven development.

## Command Groups

### Main Routes

Use these as your primary entry points.

- `/kiro-spec`: Full specification workflow (clarification -> requirements -> design -> tasks -> implementation -> verification).
- `/kiro-bug-fix`: Bug-fix workflow (investigation -> root cause -> fix design -> implementation -> regression checks).
- `/kiro-quick-spec`: Lightweight version of spec workflow for smaller changes.

### Checking Status

Use these to inspect progress and quality without changing code.

- `/kiro-status`: Read-only progress overview of spec and implementation.
- `/kiro-review`: Read-only compliance review across requirements, design, tasks, implementation, and tests.

### Step by Step Commands

Use these when you want to run the workflow one stage at a time.

- `/kiro-requirements`: Define and refine requirements.
- `/kiro-design`: Create implementation design from approved requirements.
- `/kiro-task`: Break design into actionable, verifiable tasks.
- `/kiro-task-execute`: Execute tasks with live progress and verification.

## Recommended Usage Patterns

### 1) Standard Feature Work

1. Run `/kiro-spec`.
2. Approve each stage when prompted.
3. Let implementation proceed after task approval.
4. Validate with `/kiro-review`.

### 2) Fast Iteration for Small Changes

1. Run `/kiro-quick-spec`.
2. Approve requirements, design, and task list.
3. Execute and verify.
4. Check final state with `/kiro-status`.

### 3) Fixing Production or Test Bugs

1. Run `/kiro-bug-fix`.
2. Confirm root cause and fix approach.
3. Implement fix and run regression checks.
4. Use `/kiro-review` to confirm coverage.

### 4) Manual Stage-by-Stage Control

1. Run `/kiro-requirements`.
2. Run `/kiro-design` after approval.
3. Run `/kiro-task` after design approval.
4. Run `/kiro-task-execute` to implement and verify.

## Notes

- These skills are designed to keep specification artifacts aligned with implementation.
- Approval gates are expected between major stages.
- Status and review commands are read-only and safe to run anytime.
