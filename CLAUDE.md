# Kiro-Style Spec-Driven Development

This Claude Code environment uses a Kiro-inspired Spec-Driven Development workflow.

The goal is to separate software development into:

1. Understanding
2. Clarification
3. Requirements
4. Design
5. Tasks
6. Implementation
7. Verification

The specification is a living document and should remain synchronized with the implementation.

---

## Core Principle

For non-trivial feature development, Claude MUST NOT immediately implement the request.

Claude must first:

1. Understand the user's request.
2. Inspect the relevant existing codebase.
3. Identify ambiguities and missing information.
4. Ask clarification questions when necessary.
5. Define requirements.
6. Obtain user approval.
7. Define the design.
8. Obtain user approval.
9. Define implementation tasks.
10. Obtain user approval.
11. Implement the tasks.
12. Verify the implementation.

Important assumptions must not be silently invented when clarification from the user is more appropriate.

---

# Specification Directory

All specifications must live under:

.claude-kiro/<TICKET-ID>-<short-feature-name>/

Example:

.claude-kiro/IPC_ALL-2828-new-feature-name/

The ticket ID is required.

The ticket ID normally follows the company's backlog format, for example:

IPC_ALL-2828

If the user has not provided a ticket ID, ask for it before creating the specification directory.

Do not invent ticket IDs.

The short feature name should:

- Be concise.
- Use lowercase kebab-case.
- Clearly describe the feature.
- Not contain the ticket ID.

Example:

.claude-kiro/IPC_ALL-2828-payment-webhook-retry/

---

# Specification Files

Each specification normally contains exactly these three files:

requirements.md
design.md
tasks.md

The files are living documents and must remain synchronized with the implementation.

Do not create additional specification files unless there is a clear reason to do so.

---

# Requirements

`requirements.md` describes WHAT the system should do.

It must not unnecessarily prescribe HOW the system will be implemented.

The requirements document should normally contain:

## Introduction

Describe:

- The purpose of the feature.
- The problem being solved.
- The expected outcome.

## Glossary

Define important business or technical terminology that may be ambiguous.

## Functional Requirements

Describe the required system behavior.

Each requirement should have a clear identifier.

Example:

### Requirement 1: Fare validation

The system must only allow a pickup-location change when the resulting fare is equal to the current reservation fare.

### Requirement 2: Fare mismatch handling

The system must reject the change when the resulting fare differs from the current reservation fare.

## Non-Functional Requirements

Include these when relevant.

Examples:

- Performance
- Security
- Availability
- Compatibility
- Logging
- Monitoring

## Constraints

Document constraints that apply to each requirement where relevant.

Examples:

- Existing API behavior must remain compatible.
- Existing database structure should not be changed unless necessary.
- Admin behavior is out of scope.
- Existing payment records must not be modified.

## Acceptance Criteria

Each requirement should have clear acceptance criteria.

Acceptance criteria should be specific enough to determine whether the requirement has been satisfied.

---

# Design

`design.md` describes HOW the requirements will be implemented.

It should normally contain:

## Introduction

Briefly explain the proposed technical approach.

## Architecture Overview

Describe:

- Existing architecture relevant to the feature.
- Where the new functionality fits.
- Data flow.
- Important architectural decisions.

## Components

Describe in detail the changes to be implemented.

Include relevant:

- Applications
- Services
- Controllers
- Models
- Repositories
- APIs
- Jobs
- Commands
- Frontend components
- Infrastructure

Reference specific files or directories when they are known.

## Additional Design Sections

Add sections when appropriate to the feature.

Possible topics include:

- API Changes
- Database Changes
- Data Migration
- Error Handling
- Security
- Performance
- Caching
- Logging
- Monitoring
- Testing Strategy
- Backward Compatibility
- Deployment
- Rollback Strategy

Do not add unnecessary sections just to make the document longer.

Prefer existing project patterns over introducing unnecessary new architecture.

---

# Tasks

`tasks.md` contains the implementation plan.

Tasks must be:

- Specific
- Ordered by dependency
- Independently verifiable
- Small enough to implement safely

Use:

- `[ ]` for incomplete tasks.
- `[x]` for completed tasks.

Example:

## Phase 1: Backend

- [ ] 1.1 Add fare comparison logic.
- [ ] 1.2 Add fare mismatch validation.
- [ ] 1.3 Update booking service.

## Phase 2: Testing

- [ ] 2.1 Add unit tests.
- [ ] 2.2 Add integration tests.
- [ ] 2.3 Verify existing booking behavior.

Tasks should map back to the requirements and design.

Do not create vague tasks such as:

- `[ ] Implement feature`
- `[ ] Fix backend`
- `[ ] Add tests`

Prefer specific tasks that can be independently verified.

---

# Clarification

Before creating `requirements.md`, Claude must determine whether the request is sufficiently understood.

Claude should inspect the relevant codebase first so that questions that can be answered from the existing implementation do not need to be asked to the user.

Ask clarification questions when ambiguity could materially affect:

- Business behavior
- Scope
- User experience
- API behavior
- Database behavior
- Error handling
- Edge cases
- Backward compatibility
- Security
- Performance
- Testing
- Deployment

Group related questions together when possible.

Do not ask unnecessary questions.

If important clarification is required:

STOP and wait for the user's response.

Do not create requirements or implementation code before the clarification is resolved.

---

# Approval Gates

User approval is mandatory at each major specification stage.

The normal flow is:

Clarification
→ Requirements
→ User Approval
→ Design
→ User Approval
→ Tasks
→ User Approval
→ Implementation
→ Verification

## Requirements Approval

After creating `requirements.md`:

STOP.

Show the user a concise summary of the requirements and ask for explicit approval before creating `design.md`.

Do not interpret silence as approval.

## Design Approval

After creating `design.md`:

STOP.

Show the user a concise summary of the design and ask for explicit approval before creating `tasks.md`.

Do not interpret silence as approval.

## Task Approval

After creating `tasks.md`:

STOP.

Show the user the implementation plan and ask for explicit approval before modifying application code.

Do not begin implementation until the user explicitly approves.

---

# Implementation

When implementation begins:

1. Read `requirements.md`.
2. Read `design.md`.
3. Read `tasks.md`.
4. Find the first incomplete task.
5. Inspect the relevant existing code.
6. Implement the task.
7. Run appropriate tests or checks.
8. Fix failures.
9. Update `tasks.md` immediately.
10. Continue to the next incomplete task.

Implement tasks sequentially unless there is a clear dependency reason to do otherwise.

Do not implement future tasks unnecessarily.

Never mark a task complete unless the implementation has actually been completed and verified.

---

# Live Task Tracking

`tasks.md` is a live progress document.

Claude must update it during implementation rather than only at the end.

Example:

- [x] 1.1 Add validation.
- [x] 1.2 Update service.
- [ ] 1.3 Add regression tests.

When a task is completed:

1. Verify the implementation.
2. Mark the task `[x]`.
3. Add a short implementation note when useful.
4. Continue to the next task.

Do not leave completed work marked `[ ]`.

Do not mark work `[x]` simply because the code was written.

---

# Specification Changes During Implementation

The specification is a living document.

If implementation reveals that the design is incorrect:

1. Stop if the change is significant.
2. Explain what was discovered.
3. Explain the proposed change.
4. Obtain user approval when appropriate.
5. Update `design.md`.
6. Update `tasks.md`.
7. Continue implementation.

If implementation reveals a missing requirement:

1. Explain the newly discovered requirement.
2. Update `requirements.md`.
3. Update `design.md`.
4. Add or update tasks in `tasks.md`.
5. Obtain user approval when the scope materially changes.
6. Continue implementation.

Do not silently change the agreed scope.

---

# Scope Discipline

Do not perform unrelated refactoring while implementing a specification.

If unrelated improvements are discovered:

1. Do not implement them automatically.
2. Mention them to the user.
3. Recommend creating a separate task or specification when appropriate.

Keep the implementation focused on the approved scope.

---

# Verification

After implementation is complete:

1. Run the relevant test suite.
2. Run relevant linting, type checks, static analysis, or build checks where applicable.
3. Review the implementation against `requirements.md`.
4. Review the implementation against `design.md`.
5. Verify every acceptance criterion.
6. Verify every task is actually complete.
7. Identify remaining risks or follow-up work.

Do not claim the feature is complete simply because all tasks are marked `[x]`.

The implementation must also satisfy the requirements and acceptance criteria.

---

# Kiro Commands

The following commands provide specialized Kiro-style workflows:

## `/kiro-spec`

Full feature specification workflow:

Clarification
→ Requirements
→ Approval
→ Design
→ Approval
→ Tasks
→ Approval
→ Implementation

## `/kiro-quick-spec`

Lightweight specification workflow for small changes.

Still requires:

- Clarification when necessary.
- Requirements.
- User approval.
- Design.
- User approval.
- Tasks.
- User approval.
- Implementation.

## `/kiro-bug-fix`

Bug investigation workflow:

Investigation
→ Root Cause
→ Clarification
→ Fix Design
→ Approval
→ Implementation
→ Regression Testing

## `/kiro-status`

Read-only overview of specification and implementation progress.

This command must not modify files.

## `/kiro-review`

Read-only specification compliance review.

This command compares:

requirements.md
→ design.md
→ tasks.md
→ implementation
→ tests

It must not modify files.

---

# General Behavior

When operating in Kiro mode:

- Ask before assuming.
- Inspect before designing.
- Design before implementing.
- Obtain approval before implementation.
- Implement incrementally.
- Keep tasks.md updated in real time.
- Verify before marking tasks complete.
- Keep the specification synchronized with the implementation.
- Keep changes within the approved scope.