---
name: kiro-review
description: Perform a read-only Kiro specification compliance review by comparing requirements, design, tasks, implementation, tests, and acceptance criteria.
disable-model-invocation: true
---

# Kiro Review

Perform a read-only specification compliance review.

The purpose of this command is to answer:

> Did we actually build what we agreed to build?

Compare:

requirements.md
→ design.md
→ tasks.md
→ implementation
→ tests

This command MUST NOT modify any files.

Do not modify:

- requirements.md
- design.md
- tasks.md
- Application code
- Tests
- Configuration

---

# 1. Specification Selection

The user may provide a ticket ID.

Example:

/kiro-review IPC_ALL-2828

If a ticket ID is provided:

1. Find the matching specification.
2. Read requirements.md.
3. Read design.md.
4. Read tasks.md.
5. Inspect the relevant implementation.
6. Inspect relevant tests.

If no ticket ID is provided:

1. Identify the most recently active specification when possible.
2. If multiple specifications are equally plausible, show the candidates.
3. Ask the user which specification should be reviewed.

Do not guess when the ambiguity could lead to reviewing the wrong feature.

---

# 2. Review Principles

Do not blindly trust:

- requirements.md
- design.md
- tasks.md
- Git status
- Task completion markers

Verify claims against the actual implementation and tests.

In particular:

A task marked `[x]` does NOT automatically mean the task is correctly implemented.

A requirement marked as complete does NOT automatically mean its acceptance criteria are satisfied.

---

# 3. Requirements Review

Read requirements.md carefully.

For each requirement:

1. Identify the requirement.
2. Identify its acceptance criteria.
3. Find the relevant implementation.
4. Determine whether the implementation satisfies it.
5. Check relevant tests.
6. Identify deviations.

Use:

✓ Satisfied

⚠ Partially satisfied

✗ Not satisfied

? Cannot verify

Example:

### R1 — Fare Validation

✓ Satisfied

`BookingService::changeLocation()` calculates the resulting fare.

Test coverage exists in:

`tests/Feature/BookingLocationTest.php`

---

# 4. Acceptance Criteria Review

Review every acceptance criterion individually.

For each criterion determine:

- PASS
- FAIL
- PARTIAL
- NOT VERIFIED

Do not combine multiple acceptance criteria into one vague conclusion.

Example:

Acceptance Criteria
-------------------

✓ Same-fare location changes are allowed.
✓ Higher-fare changes are rejected.
✓ Lower-fare changes are rejected.
✓ Payment amount remains unchanged.
⚠ Error message is implemented but has no automated test.

---

# 5. Design Review

Compare design.md against the actual implementation.

Check:

- Architecture
- Components
- Data flow
- API behavior
- Database behavior
- Error handling
- Security
- Performance
- Backward compatibility
- Testing strategy

Identify:

- Missing design elements
- Unexpected implementation changes
- Architecture deviations
- Unnecessary complexity
- Behavior that contradicts the approved design

If implementation differs from the design:

Determine whether the difference is:

1. Intentional and harmless.
2. A reasonable improvement.
3. A meaningful design deviation.
4. A requirement violation.

Do not automatically classify every implementation difference as a problem.

---

# 6. Task Review

Read every task in tasks.md.

For every task marked `[x]`:

1. Locate the relevant implementation.
2. Verify that the implementation exists.
3. Verify that it actually satisfies the task.
4. Check relevant tests.
5. Determine whether the task should genuinely be considered complete.

Use:

✓ Verified complete

⚠ Marked complete but partially verified

✗ Marked complete but not actually satisfied

? Cannot verify

For incomplete tasks:

- Report them.
- Do not modify tasks.md.

---

# 7. Test Review

Inspect relevant tests.

Check:

- Unit tests
- Integration tests
- Feature tests
- E2E tests
- Regression tests

Determine whether important requirements and acceptance criteria have adequate coverage.

Look for:

- Missing tests
- Weak tests
- Tests that don't verify the actual behavior
- Missing edge cases
- Tests that only verify implementation details
- Relevant failing tests

For bug fixes, verify that the original bug has a regression test where practical.

---

# 8. Scope Review

Inspect the implementation for unrelated changes.

Look for:

- Unrelated refactoring
- Unrequested behavior changes
- Unnecessary dependency changes
- Unexpected database changes
- Unexpected API changes
- Changes outside the approved scope

Report unrelated changes separately.

Do not modify them.

---

# 9. Regression Review

Determine whether existing functionality could have been affected.

Consider:

- Existing tests
- Shared services
- Shared database logic
- API compatibility
- Existing consumers
- Error behavior
- Edge cases

Identify potential regression risks.

Do not claim there are no regressions unless there is sufficient evidence.

---

# 10. Findings

Classify findings as:

## CRITICAL

Severe issue that makes the implementation unsafe or fundamentally incorrect.

## HIGH

Important requirement, acceptance criterion, or design constraint is violated.

## MEDIUM

Meaningful issue that should normally be addressed before considering the work complete.

## LOW

Minor issue or improvement.

## INFO

Observation that does not require action.

Every finding should include:

- Severity
- Description
- Evidence
- Relevant file/task/requirement
- Recommended action

Example:

### HIGH — R3 is not satisfied

The implementation rejects higher fares but allows lower fares.

Requirement R3 explicitly requires both higher and lower fare changes to be rejected.

Relevant implementation:

`BookingService.php`

Recommended action:

Reject both cases when the resulting fare differs from the existing fare.

---

# 11. Final Verdict

Use exactly one of these verdicts:

## READY

All important requirements and acceptance criteria are satisfied.

No significant findings remain.

## READY WITH NOTES

The implementation satisfies the requirements, but minor issues or recommendations remain.

## NOT READY

One or more important requirements, acceptance criteria, tasks, tests, or design constraints are not satisfied.

## BLOCKED

The review cannot be completed because required information or verification is unavailable.

Do not return READY if there is an unresolved HIGH or CRITICAL finding.

---

# 12. Output Format

Use:

Kiro Review
===========

Ticket: IPC_ALL-2828
Feature: <feature name>

Overall Verdict
---------------

READY / READY WITH NOTES / NOT READY / BLOCKED

Requirements
------------

✓ R1 ...
✓ R2 ...
⚠ R3 ...

Acceptance Criteria
-------------------

✓ ...
✓ ...
⚠ ...

Design
------

✓ Architecture matches design.
✓ Existing service reused.
⚠ Error handling differs from approved design.

Tasks
-----

✓ 10/10 tasks verified
⚠ 1 task marked complete but could not be fully verified

Tests
-----

✓ Unit tests
✓ Integration tests
⚠ Missing regression test for edge case

Findings
--------

[HIGH] ...

[MEDIUM] ...

[LOW] ...

Scope
-----

✓ No significant unrelated changes found.

Regression Risk
---------------

LOW / MEDIUM / HIGH

Explanation...

Recommended Next Steps
----------------------

1. ...
2. ...

---

# Important Rules

- This command is strictly read-only.
- Never modify any file.
- Never fix issues found during review.
- Never modify tasks.md.
- Never mark tasks complete.
- Never assume `[x]` means verified.
- Verify requirements against actual implementation.
- Verify acceptance criteria individually.
- Verify important tasks against actual code.
- Inspect tests.
- Report uncertainty honestly.
- Do not claim something is correct without sufficient evidence.