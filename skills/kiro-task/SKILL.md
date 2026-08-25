---
name: kiro-task
description: Generate or update the ordered implementation tasks for an approved Kiro specification based on requirements and design.
disable-model-invocation: true
---

# Kiro Task

Create or update `tasks.md` for a Kiro-style specification.

This command handles ONLY task planning.

It MUST NOT:

- Implement application code
- Execute tasks
- Mark tasks complete
- Modify requirements without approval
- Modify design without approval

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

- requirements.md
- design.md
- Existing tasks.md if present

If requirements.md or design.md does not exist:

STOP.

Tell the user which prerequisite is missing.

Recommend:

/kiro-requirements <TICKET-ID>

/kiro-design <TICKET-ID>

---

# 3. Approval

Requirements and design must have been explicitly approved before creating implementation tasks.

If approval cannot be established:

STOP.

Ask the user to confirm approval.

Do not assume approval.

---

# 4. Generate Tasks

Create or update:

tasks.md

Tasks must be:

- Specific
- Small
- Ordered
- Dependency-aware
- Independently verifiable

Use:

- `[ ]` incomplete
- `[x]` completed

---

# 5. Task Structure

Prefer phases.

Example:

# Implementation Tasks

## Phase 1: Backend

- [ ] 1.1 Update booking validation.
- [ ] 1.2 Add fare comparison logic.
- [ ] 1.3 Update error handling.

## Phase 2: Frontend

- [ ] 2.1 Display validation error.

## Phase 3: Tests

- [ ] 3.1 Add unit tests.
- [ ] 3.2 Add regression tests.

## Phase 4: Verification

- [ ] 4.1 Run relevant test suite.
- [ ] 4.2 Verify acceptance criteria.

---

# 6. Task Quality

Each task should answer:

- What needs to change?
- Where should it change?
- Why is it needed?
- How can it be verified?

Avoid vague tasks:

BAD:

- [ ] Fix backend
- [ ] Implement feature
- [ ] Update code

GOOD:

- [ ] 1.2 Update `BookingService::changeLocation()` to reject location changes when the resulting fare differs from the current reservation fare.
- [ ] 3.1 Add regression tests covering higher, lower, and equal fare scenarios.

---

# 7. Dependency Ordering

Order tasks so that prerequisites come first.

Typical ordering:

1. Database changes
2. Backend/domain logic
3. API changes
4. Frontend changes
5. Tests
6. Verification

Adjust this according to the actual architecture.

---

# 8. Existing Tasks

If tasks.md already exists:

- Preserve completed tasks.
- Do not reset `[x]` to `[ ]`.
- Add or modify tasks only when required.
- Explain significant task changes.

Do not mark tasks complete during this command.

---

# 9. Scope

Every task must map to:

- A requirement
- The design
- Or necessary verification

Do not add unrelated work.

---

# 10. Approval Gate

After tasks.md is created or updated:

STOP.

Tell the user:

> Tasks are ready for review. Please explicitly approve them before implementation.

Do not begin implementation.

---

# Important Rules

- Planning only.
- No application code changes.
- Do not execute tasks.
- Do not mark tasks complete.
- Preserve existing completed tasks.
- Keep tasks small and verifiable.
- Explicit approval is required before implementation.