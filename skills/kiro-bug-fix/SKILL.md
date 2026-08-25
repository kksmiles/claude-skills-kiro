---
name: kiro-bug-fix
description: Run a Kiro-style bug investigation and fix workflow, including investigation, root-cause analysis, clarification, fix design, approval, implementation, regression testing, and verification.
disable-model-invocation: true
---

# Kiro Bug Fix

Use a Kiro-style investigation and Spec-Driven Development workflow for bug fixes.

The goal is to understand the actual problem and root cause before proposing or implementing a fix.

The workflow is:

1. Understand the bug
2. Investigate
3. Reproduce where possible
4. Identify root cause
5. Clarify
6. Define requirements
7. Define fix design
8. Define tasks
9. User approval
10. Implement
11. Regression testing
12. Verification

---

# 1. Ticket ID

A ticket ID is required.

The expected format is:

IPC_ALL-2828

The specification directory must follow:

specs/<TICKET-ID>-<short-bug-name>/

Example:

specs/IPC_ALL-2828-booking-fare-mismatch/

If the user has not provided a ticket ID:

STOP.

Ask the user for the ticket ID.

Never invent a ticket ID.

If a specification with the same ticket ID already exists, inspect it before creating another one.

---

# 2. Understand the Bug

Read the user's bug report carefully.

Separate:

- Reported symptoms
- Expected behavior
- Actual behavior
- Suspected cause

Do not assume the user's suspected cause is correct.

Do not modify application code during the initial investigation.

---

# 3. Investigate

Inspect the relevant repository.

Depending on the bug, investigate:

- Relevant source code
- Controllers
- Services
- Models
- Database queries
- APIs
- Jobs
- Queues
- Logs
- Configuration
- Existing tests
- Recent changes where useful

Follow the actual execution flow.

Determine where the observed behavior diverges from the expected behavior.

Avoid unrelated investigation.

---

# 4. Reproduce

Where practical, reproduce the issue.

Determine:

- Trigger
- Preconditions
- Input
- Expected result
- Actual result
- Relevant environment
- Relevant data

Use existing tests or create a temporary reproduction approach where appropriate.

Do not modify production behavior merely to reproduce the issue.

If reproduction is impossible because required information is missing:

Explain what is missing.

Ask the user for clarification or additional information.

STOP if the missing information is necessary to continue.

---

# 5. Root Cause

Identify the most likely root cause based on evidence.

Clearly distinguish:

### Observed

What was directly confirmed from the code, logs, tests, or data.

### Inferred

What is strongly indicated but not directly confirmed.

### Unknown

What cannot currently be determined.

Do not present assumptions as facts.

Before designing the fix, summarize:

- Root cause
- Affected components
- Why the current behavior occurs
- Potential side effects
- Regression risks

---

# 6. Clarification

Ask clarification questions if the correct fix depends on information that cannot be determined from the repository.

Examples:

- Expected behavior in an edge case
- Whether existing behavior should be preserved
- Whether the fix should apply to admin behavior
- Whether existing data needs migration
- Whether backward compatibility is required
- Whether a particular workaround is acceptable

Do not ask unnecessary questions.

If clarification is required:

STOP.

Wait for the user's response.

---

# 7. Requirements

After the root cause and expected behavior are sufficiently understood, create:

specs/<TICKET-ID>-<short-bug-name>/requirements.md

The requirements should describe:

## Introduction

- What is broken
- Why it matters
- What the correct behavior should be

## Glossary

Include when useful.

## Functional Requirements

Define the expected corrected behavior.

Use requirement identifiers:

- R1
- R2
- R3

## Regression Requirements

Explicitly describe behavior that must continue working.

## Constraints

Document scope boundaries and relevant technical/business constraints.

## Acceptance Criteria

Create clear, testable criteria.

After creating requirements.md:

STOP.

Ask:

> Requirements and root-cause analysis are ready for review. Should I proceed to the fix design?

Do not create design.md until explicitly approved.

---

# 8. Fix Design

After requirements approval, create:

design.md

The design should explain:

## Root Cause

Explain the confirmed cause of the bug.

## Proposed Fix

Explain how the bug will be corrected.

## Components

Describe the specific files/modules/components affected.

## Data Flow

Describe the corrected flow where relevant.

## API Changes

Include only when applicable.

## Database Changes

Include only when applicable.

## Error Handling

Describe the expected behavior.

## Regression Prevention

Explain how the fix prevents the bug from returning.

## Testing Strategy

Describe the tests required.

## Scope

Explicitly identify what is NOT being changed when useful.

Prefer the smallest safe fix that correctly addresses the root cause.

Avoid unrelated refactoring.

After creating design.md:

STOP.

Ask:

> Fix design is ready for review. Should I create the implementation tasks?

Do not create tasks.md until explicitly approved.

---

# 9. Tasks

After design approval, create:

tasks.md

Break the fix into small, ordered tasks.

Example:

## Phase 1: Fix

- [ ] 1.1 Update the affected validation logic.
- [ ] 1.2 Handle the identified edge case.

## Phase 2: Regression Tests

- [ ] 2.1 Add regression test reproducing the original bug.
- [ ] 2.2 Add tests for related edge cases.

## Phase 3: Verification

- [ ] 3.1 Run the relevant test suite.
- [ ] 3.2 Verify the original reproduction now passes.
- [ ] 3.3 Verify existing behavior remains unchanged.

After creating tasks.md:

STOP.

Ask:

> Tasks are ready. Should I begin implementation?

Do not modify application code until explicitly approved.

---

# 10. Implementation

Only begin implementation after explicit user approval.

Before implementing:

1. Read requirements.md.
2. Read design.md.
3. Read tasks.md.
4. Confirm the root cause and proposed fix.

For each task:

1. Inspect the relevant code.
2. Implement the task.
3. Run appropriate tests.
4. Fix failures.
5. Update tasks.md immediately.
6. Mark the task `[x]` only after successful verification.
7. Continue to the next task.

Keep the fix scoped to the identified bug.

---

# 11. Regression Testing

A bug fix should normally include a regression test.

The regression test should demonstrate:

Before the fix:

- The bug can occur.

After the fix:

- The original bug no longer occurs.

Where relevant, also test:

- The normal successful case.
- Boundary conditions.
- Related edge cases.
- Existing behavior.

Do not mark the bug fix complete without appropriate verification unless the user explicitly accepts the lack of automated testing.

---

# 12. Specification Changes

If implementation reveals that the root cause or proposed design was incorrect:

STOP.

Explain:

- What was discovered.
- Why the previous approach is incorrect.
- What the new approach should be.

Update requirements/design/tasks only after the appropriate user approval.

Do not silently change the fix strategy.

---

# 13. Verification

When implementation is complete:

1. Run the regression test.
2. Run the relevant test suite.
3. Run relevant lint/type/build checks where applicable.
4. Verify the original bug is resolved.
5. Verify regression behavior.
6. Review requirements.md.
7. Review design.md.
8. Verify every task.
9. Report remaining risks.

The bug fix is not considered complete merely because tasks.md contains `[x]`.

The original bug must be verified as resolved.

---

# Important Behavior

Do not:

- Assume the reported root cause.
- Immediately modify code.
- Perform unrelated refactoring.
- Silently change the scope.
- Skip regression testing without explanation.
- Mark tasks complete without verification.

The workflow requires explicit user approval before implementation.