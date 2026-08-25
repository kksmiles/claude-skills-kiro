---
name: kiro-task-execute
description: Execute Kiro specification tasks incrementally, verify each task, and update tasks.md immediately as a live implementation tracker.
disable-model-invocation: true
---

# Kiro Task Execute

Execute implementation tasks from an approved Kiro specification.

This command is responsible for implementation.

The specification is the source of truth:

requirements.md
design.md
tasks.md

---

# 1. Ticket ID

A ticket ID is required.

Expected format:

IPC_ALL-2828

If no ticket ID is provided:

STOP.

Ask for it.

Never invent a ticket ID.

---

# 2. Locate Specification

Find:

specs/<TICKET-ID>-*/

Read:

1. requirements.md
2. design.md
3. tasks.md

All three should exist.

If one is missing:

STOP.

Tell the user which file is missing.

Recommend the appropriate command.

---

# 3. Approval

Before implementation, requirements, design, and tasks must have been explicitly approved.

If approval cannot be established:

STOP.

Ask the user to explicitly approve implementation.

Do not interpret silence as approval.

---

# 4. Determine Execution Mode

By default:

Execute the next incomplete task only.

The next task is the first `[ ]` task whose dependencies are satisfied.

Example:

- [x] 1.1 Update model
- [x] 1.2 Update service
- [ ] 1.3 Add validation
- [ ] 1.4 Add tests

The next task is:

1.3 Add validation

If the user explicitly asks to:

- "execute all tasks"
- "continue all"
- "finish the implementation"
- "implement everything"

then execute the remaining tasks in dependency order.

---

# 5. Before Each Task

Read:

- The task
- Relevant requirements
- Relevant design section
- Related implementation

Inspect the actual code before changing it.

Determine:

- What needs to change.
- Which files are affected.
- How the existing implementation works.
- How the change should fit the existing architecture.

---

# 6. Implement

Implement only the current task.

Do not perform unrelated refactoring.

Follow design.md.

If the implementation reveals that the design is incorrect:

STOP.

Explain:

- What was discovered.
- Why the design is insufficient.
- Proposed change.

Do not silently change the design.

---

# 7. Verify

After implementing the task:

Run appropriate checks.

Depending on the project, this may include:

- Unit tests
- Integration tests
- Feature tests
- Type checks
- Lint
- Static analysis
- Build
- Relevant manual verification

Use the smallest appropriate verification for the task.

---

# 8. Update tasks.md Immediately

Only after successful implementation and verification:

Change:

- [ ] 1.3 Add validation

to:

- [x] 1.3 Add validation

If useful, add a short implementation note:

- [x] 1.3 Add validation.
  - Implemented in `BookingService.php`.
  - Regression tests added.

The update to tasks.md MUST happen immediately after task verification.

Do not wait until the entire feature is complete.

---

# 9. Continue

If the user requested only one task:

STOP after completing the task.

Report:

- Completed task
- Files changed
- Tests/checks
- Next incomplete task

If the user requested all remaining tasks:

Continue with the next incomplete task.

Repeat:

Read
→ Implement
→ Verify
→ Update tasks.md
→ Continue

---

# 10. Failed Task

If implementation or verification fails:

Do NOT mark the task `[x]`.

Keep it:

- [ ] Task

Add a note if useful:

- [ ] 1.3 Add validation.
  - BLOCKED: Integration test fails because ...

Explain:

- What failed.
- What was attempted.
- What is needed next.

STOP unless the user explicitly asks to continue troubleshooting.

---

# 11. Blocked Task

If a task cannot be completed because of:

- Missing information
- Missing credentials
- Missing environment
- Unclear requirement
- Design problem
- Dependency problem

Do not mark it complete.

Report the blocker.

If the blocker changes the agreed scope or design:

STOP and request approval.

---

# 12. Specification Drift

If implementation reveals a missing requirement:

STOP.

Explain the discovery.

Do not silently modify requirements.md.

If the scope change is approved:

1. Update requirements.md.
2. Update design.md.
3. Update tasks.md.
4. Resume implementation.

---

# 13. Completion

When all tasks are complete:

Run the relevant final verification.

Check:

- All requirements
- All acceptance criteria
- Relevant tests
- Build/lint/type checks
- Design consistency

Do not consider the feature complete merely because tasks.md contains `[x]`.

---

# 14. Output

After each task:

## Task Completed

`1.3 Add fare validation`

## Changes

- `BookingService.php`
- `BookingServiceTest.php`

## Verification

- Unit tests: PASS
- Feature tests: PASS

## Tasks

8 / 12 complete

## Next Task

`1.4 Add API error response`

---

# Important Rules

- Implementation requires explicit user approval.
- Execute tasks in dependency order.
- Default to one task at a time.
- Only execute all tasks when explicitly requested.
- Read requirements.md and design.md before implementation.
- Update tasks.md immediately after verification.
- Never mark failed tasks complete.
- Never silently change requirements or design.
- Do not perform unrelated refactoring.
- Do not claim completion without verification.