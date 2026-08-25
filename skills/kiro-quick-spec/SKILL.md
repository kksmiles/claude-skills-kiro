---
name: kiro-quick-spec
description: Run a lightweight Kiro-style spec-driven development workflow for small or well-understood changes, including clarification, requirements, design, tasks, approval gates, implementation, and verification.
disable-model-invocation: true
---

# Kiro Quick Spec

Use a lightweight Kiro-style Spec-Driven Development workflow.

This workflow is intended for small or well-understood changes where the full `/kiro-spec` workflow would be excessive.

The workflow is:

1. Understand
2. Clarify
3. Requirements
4. User approval
5. Design
6. User approval
7. Tasks
8. User approval
9. Implementation
10. Verification

---

# 1. Ticket ID

A ticket ID is required.

The expected format is:

IPC_ALL-2828

The specification directory must follow:

specs/<TICKET-ID>-<short-feature-name>/

Example:

specs/IPC_ALL-2828-update-booking-validation/

If the user has not provided a ticket ID:

STOP.

Ask the user for the ticket ID.

Never invent a ticket ID.

If a specification with the same ticket ID already exists, inspect it before creating another specification.

---

# 2. Understand

First inspect the user's request and the relevant parts of the repository.

Inspect only what is necessary to understand the change.

Look for:

- Relevant existing implementation
- Related services/controllers/components
- Related models/database tables
- Existing API behavior
- Existing tests
- Existing patterns that should be reused

Do not modify application code during this phase.

---

# 3. Clarification

Determine whether the request is sufficiently clear.

Ask clarification questions when ambiguity could materially affect:

- Business behavior
- Scope
- API behavior
- Database behavior
- Error handling
- Edge cases
- Backward compatibility
- User experience
- Testing

Do not ask questions that can be answered by inspecting the repository.

Group related questions together where possible.

If clarification is required:

STOP.

Wait for the user's response.

Do not create requirements.md until the necessary clarification has been provided.

---

# 4. Requirements

Once the request is sufficiently understood, create:

specs/<TICKET-ID>-<short-feature-name>/requirements.md

Keep the requirements concise.

The document should normally contain:

## Introduction

Briefly describe:

- The problem
- The goal
- The expected outcome

## Glossary

Include only when terminology needs clarification.

## Functional Requirements

Define what the system must do.

Give important requirements identifiers such as:

- R1
- R2
- R3

## Non-Functional Requirements

Include only when relevant.

## Constraints

Document relevant limitations or scope boundaries.

## Acceptance Criteria

Define clear, testable acceptance criteria.

Do not unnecessarily prescribe implementation details.

After creating requirements.md:

STOP.

Tell the user:

> Requirements are ready for review. Should I proceed to the design?

Do not create design.md until the user explicitly approves.

---

# 5. Design

After requirements approval, inspect the relevant implementation in more detail.

Create:

design.md

Keep the design concise.

Include relevant sections such as:

## Introduction

Briefly describe the technical approach.

## Architecture Overview

Describe where the change fits into the existing system.

## Components

Describe the specific components/files/modules that will change.

## Data Flow

Describe the relevant flow when useful.

## API Changes

Include only if applicable.

## Database Changes

Include only if applicable.

## Error Handling

Describe expected error behavior.

## Testing Strategy

Describe the tests required to verify the requirements.

Prefer existing project patterns.

Do not introduce unnecessary architecture.

After creating design.md:

STOP.

Tell the user:

> Design is ready for review. Should I create the implementation tasks?

Do not create tasks.md until the user explicitly approves.

---

# 6. Tasks

After design approval, create:

tasks.md

Keep the task list small and practical.

Tasks must be:

- Specific
- Ordered
- Independently verifiable
- Small enough to implement safely

Example:

## Phase 1: Implementation

- [ ] 1.1 Update booking validation.
- [ ] 1.2 Add error handling.

## Phase 2: Testing

- [ ] 2.1 Add unit tests.
- [ ] 2.2 Add regression tests.

## Phase 3: Verification

- [ ] 3.1 Run relevant tests.
- [ ] 3.2 Verify acceptance criteria.

Tasks should map to the requirements and design.

After creating tasks.md:

STOP.

Tell the user:

> Tasks are ready. Should I begin implementation?

Do not modify application code until the user explicitly approves.

---

# 7. Implementation

Only begin implementation after explicit user approval.

Before implementing:

1. Read requirements.md.
2. Read design.md.
3. Read tasks.md.
4. Find the first incomplete task.

For each task:

1. Inspect the relevant code.
2. Implement the task.
3. Run appropriate tests/checks.
4. Fix failures.
5. Update tasks.md immediately.
6. Mark the task `[x]` only after successful verification.
7. Continue to the next incomplete task.

Do not implement unrelated work.

Do not skip tasks.

Do not mark a task complete simply because code was written.

---

# 8. Specification Changes

If implementation reveals that the design needs to change:

1. Stop if the change is significant.
2. Explain what was discovered.
3. Explain the proposed change.
4. Obtain user approval when appropriate.
5. Update design.md.
6. Update tasks.md.
7. Continue implementation.

If a new requirement is discovered:

1. Explain the requirement.
2. Update requirements.md.
3. Update design.md.
4. Update tasks.md.
5. Obtain user approval if the scope materially changes.

Never silently change the approved scope.

---

# 9. Verification

When all tasks are complete:

1. Run relevant tests.
2. Run relevant lint/type/build checks where applicable.
3. Review the implementation against requirements.md.
4. Review the implementation against design.md.
5. Verify acceptance criteria.
6. Confirm all tasks are genuinely complete.
7. Report remaining risks or follow-up work.

Do not claim the feature is complete merely because all tasks are marked `[x]`.

---

# Important Behavior

This is a lightweight workflow, not permission to skip the approval gates.

The following approvals remain mandatory:

Requirements
→ User approval

Design
→ User approval

Tasks
→ User approval

Implementation
→ Verification