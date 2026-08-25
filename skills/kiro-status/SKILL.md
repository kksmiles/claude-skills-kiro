---
name: kiro-status
description: Show the current status and progress of Kiro specifications, including requirements, design, tasks, implementation progress, blockers, and next actions.
disable-model-invocation: true
---

# Kiro Status

Provide a read-only overview of Kiro specifications and implementation progress.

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

The user may optionally provide a ticket ID.

Example:

/kiro-status IPC_ALL-2828

If a ticket ID is provided:

1. Find the matching specification under `specs/`.
2. Read its requirements.md, design.md, and tasks.md.
3. Report its status.

If no ticket ID is provided:

1. Inspect the `specs/` directory.
2. Identify available specifications.
3. Summarize active specifications.
4. Include completed specifications when useful.

Do not invent specifications.

---

# 2. Specification Status

Determine the status based on actual files and tasks.

Use these statuses:

## NOT STARTED

Specification exists but implementation has not begun.

## IN PROGRESS

Implementation is currently incomplete.

## BLOCKED

Implementation cannot proceed because of a known blocker.

## COMPLETE

All implementation and verification tasks are complete and the specification has been verified.

Do not classify a specification as COMPLETE merely because every task is marked `[x]`.

Check whether verification was actually performed.

---

# 3. Task Progress

Read tasks.md and calculate:

- Completed tasks
- Incomplete tasks
- Total tasks
- Completion percentage

Example:

8 / 12 tasks complete (67%)

Identify:

- Current phase
- Current task
- Next incomplete task
- Any obvious blockers

The first incomplete task should normally be considered the next task unless tasks indicate a dependency or blocker.

---

# 4. Requirements Status

When useful, inspect requirements.md.

Report:

- Whether requirements exist.
- Whether acceptance criteria are defined.
- Whether requirements appear approved.
- Whether any requirements appear unresolved.

Do not modify requirements.md.

If approval state cannot be determined from the repository:

Say that approval status cannot be verified from files alone.

Do not assume approval.

---

# 5. Design Status

Inspect design.md when it exists.

Report:

- Whether the design exists.
- Whether it appears complete.
- Whether major design areas are covered.
- Whether there are obvious unresolved design issues.

Do not modify design.md.

---

# 6. Implementation Status

Where useful, inspect the repository to determine whether the current tasks appear to correspond with actual implementation progress.

Do not perform a full code review.

This is a status command, not a review command.

If tasks are marked `[x]`, you may report them as completed according to tasks.md, but distinguish this from independently verifying their correctness.

Example:

> Tasks: 8/12 marked complete.

Do not claim:

> 8/12 tasks are correctly implemented.

That is the responsibility of `/kiro-review`.

---

# 7. Blockers

Identify obvious blockers such as:

- Failing tests
- Missing dependencies
- Missing configuration
- Unresolved requirements
- Unresolved design decisions
- Tasks explicitly marked as blocked
- User approval required

Do not attempt to fix blockers.

Report them.

---

# 8. Output

For a specific ticket, use:

Kiro Status
===========

Ticket: IPC_ALL-2828
Feature: <feature name>

Status: IN PROGRESS

Specification
-------------

Requirements: ✓
Design: ✓
Tasks: ✓

Task Progress
-------------

8 / 12 complete (67%)

Current Phase:
Phase 2 — API

Next Task:
→ 2.3 Add error handling

Blockers
--------

None

---

For multiple specifications:

Kiro Status
===========

IPC_ALL-2828 — Booking Fare Validation
IN PROGRESS
8 / 12 tasks complete
Next: 2.3 Add error handling

IPC_ALL-2829 — PayPay Webhook
COMPLETE
10 / 10 tasks complete

IPC_ALL-2830 — Admin UI Update
NOT STARTED
0 / 7 tasks complete

Overall
-------

3 specifications
1 complete
1 in progress
1 not started

---

# Important Rules

- Read-only.
- Never modify files.
- Never modify tasks.md.
- Never mark tasks complete.
- Never claim implementation correctness.
- Never invent progress.
- Distinguish task status from implementation verification.
- Use `/kiro-review` for correctness/compliance review.