---
name: kiro-spec
description: Run the full Kiro-style spec-driven development workflow for a feature, including repository investigation, clarification, requirements, design, tasks, approval gates, implementation, live task tracking, and verification.
disable-model-invocation: true
---

# Kiro Spec

Use a full Kiro-style Spec-Driven Development workflow for non-trivial feature development.

The goal is to understand the request before implementation and maintain a living specification throughout development.

The workflow is:

1. Understand
2. Investigate
3. Clarify
4. Requirements
5. User approval
6. Design
7. User approval
8. Tasks
9. User approval
10. Implementation
11. Live task tracking
12. Verification

---

# 1. Ticket ID

A ticket ID is required.

The expected format is:

IPC_ALL-2828

The specification directory must follow:

specs/<TICKET-ID>-<short-feature-name>/

Example:

specs/IPC_ALL-2828-booking-location-fare-validation/

The short feature name must:

- Use lowercase kebab-case.
- Be concise.
- Describe the feature.
- Not contain the ticket ID.

If the user has not provided a ticket ID:

STOP.

Ask the user for the ticket ID.

Never invent a ticket ID.

If a specification with the same ticket ID already exists:

1. Inspect the existing specification.
2. Determine whether the user wants to continue or modify it.
3. Do not create a duplicate specification.

---

# 2. Understand

Read the user's request carefully.

Determine:

- What problem is being solved.
- What behavior is expected.
- What is currently happening.
- What the desired outcome is.
- What parts of the system may be affected.

Do not immediately implement the request.

---

# 3. Repository Investigation

Before asking questions that can be answered from the repository, inspect the relevant codebase.

Look for:

- Existing controllers
- Services
- Models
- Repositories
- APIs
- Routes
- Jobs
- Commands
- Frontend components
- Database structure
- Existing tests
- Existing patterns
- Related documentation

Understand the existing architecture before proposing a design.

Prefer existing project patterns over introducing new architecture.

Do not modify application code during this phase.

---

# 4. Clarification

Determine whether the request is sufficiently understood.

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

Do not ask questions that can be answered by inspecting the repository.

Group related questions together where possible.

If important clarification is required:

STOP.

Wait for the user's response.

Do not create requirements.md until the necessary clarification has been resolved.

---

# 5. Requirements

Once the request is sufficiently understood, create:

specs/<TICKET-ID>-<short-feature-name>/requirements.md

The requirements document should describe WHAT the system must do.

It should normally contain:

## Introduction

Describe:

- The problem.
- The purpose of the feature.
- The expected outcome.

## Glossary

Define important business or technical terminology when necessary.

## Functional Requirements

Define the required behavior.

Use identifiers:

- R1
- R2
- R3

Example:

### R1: Fare Validation

The system must only allow the requested change when the resulting fare is equal to the current reservation fare.

## Non-Functional Requirements

Include only when relevant.

Examples:

- Performance
- Security
- Availability
- Logging
- Monitoring
- Compatibility

## Constraints

Document relevant constraints and scope boundaries.

## Acceptance Criteria

Each important requirement should have clear, testable acceptance criteria.

Avoid prescribing implementation details unless they are genuine requirements or constraints.

After creating requirements.md:

STOP.

Tell the user:

> Requirements are ready for review. Please review them and confirm whether I should proceed to the design.

Do not create design.md until the user explicitly approves.

Silence is not approval.

---

# 6. Design

After requirements approval, investigate the implementation in sufficient detail to produce a concrete technical design.

Create:

design.md

The design should describe HOW the approved requirements will be implemented.

It should normally contain:

## Introduction

Briefly describe the technical approach.

## Architecture Overview

Describe:

- Existing architecture.
- Where the new functionality fits.
- Relevant data flow.
- Important architectural decisions.

## Components

Describe the specific components that will change.

Where possible, reference actual:

- Files
- Classes
- Functions
- Modules
- Services
- Controllers
- Models
- API endpoints

Do not make generic statements when the repository allows a specific answer.

## Data Flow

Describe the relevant request/data flow when useful.

## API Changes

Include when applicable.

## Database Changes

Include when applicable.

## Error Handling

Describe expected failure behavior.

## Security

Include when relevant.

## Performance

Include when relevant.

## Backward Compatibility

Describe compatibility considerations.

## Testing Strategy

Describe how the requirements and acceptance criteria will be tested.

## Technical Decisions

Document important decisions and alternatives considered when useful.

Prefer the smallest appropriate change that fits the existing architecture.

Avoid unnecessary refactoring.

After creating design.md:

STOP.

Tell the user:

> Design is ready for review. Please confirm whether I should create the implementation tasks.

Do not create tasks.md until the user explicitly approves.

---

# 7. Tasks

After design approval, create:

tasks.md

Tasks must be:

- Specific
- Ordered by dependency
- Independently verifiable
- Small enough to implement safely

Tasks should map back to the requirements and design.

Use:

- `[ ]` for incomplete tasks.
- `[x]` for completed tasks.

Prefer phases when useful.

Example:

## Phase 1: Backend

- [ ] 1.1 Add fare comparison logic.
- [ ] 1.2 Add validation for fare mismatch.
- [ ] 1.3 Update error handling.

## Phase 2: Frontend

- [ ] 2.1 Display fare-change error.

## Phase 3: Testing

- [ ] 3.1 Add unit tests.
- [ ] 3.2 Add integration tests.

## Phase 4: Verification

- [ ] 4.1 Run relevant test suite.
- [ ] 4.2 Verify acceptance criteria.

Avoid vague tasks such as:

- `[ ] Implement feature`
- `[ ] Fix backend`
- `[ ] Update code`

After creating tasks.md:

STOP.

Tell the user:

> Tasks are ready. Please confirm whether I should begin implementation.

Do not modify application code until the user explicitly approves.

---

# 8. Implementation

Only begin implementation after explicit user approval.

Before implementation:

1. Read requirements.md.
2. Read design.md.
3. Read tasks.md.
4. Identify the first incomplete task.
5. Inspect the relevant existing implementation.

Implement tasks in dependency order.

For each task:

1. Inspect the relevant code.
2. Implement the task.
3. Run appropriate tests/checks.
4. Fix failures.
5. Verify the result.
6. Update tasks.md immediately.
7. Mark the task `[x]`.
8. Continue to the next incomplete task.

Do not implement future tasks unnecessarily.

Do not perform unrelated refactoring.

Do not mark a task complete simply because code was written.

---

# 9. Live Task Tracking

`tasks.md` is a live progress document.

Update it during implementation, not only at the end.

Example:

Before:

- [x] 1.1 Add fare calculation.
- [ ] 1.2 Add fare comparison.
- [ ] 1.3 Add validation.

After completing 1.2:

- [x] 1.1 Add fare calculation.
- [x] 1.2 Add fare comparison.
- [ ] 1.3 Add validation.

When useful, add a short implementation note beneath the task.

Example:

- [x] 1.2 Add fare comparison.
  - Implemented in `BookingService::changeLocation()`.

Do not leave verified completed work marked `[ ]`.

---

# 10. Specification Changes During Implementation

The specification is a living document.

If implementation reveals that the design is incorrect:

1. Stop if the change is significant.
2. Explain what was discovered.
3. Explain why the existing design is insufficient.
4. Propose the updated approach.
5. Obtain user approval when appropriate.
6. Update design.md.
7. Update tasks.md.
8. Continue implementation.

If implementation reveals a missing requirement:

1. Explain the newly discovered requirement.
2. Explain its impact.
3. Update requirements.md.
4. Update design.md.
5. Add or update tasks.md.
6. Obtain user approval when the scope materially changes.
7. Continue implementation.

Never silently change the agreed scope.

---

# 11. Scope Discipline

Do not perform unrelated refactoring while implementing the specification.

If unrelated improvements are discovered:

1. Do not implement them automatically.
2. Mention them to the user.
3. Recommend a separate ticket or specification when appropriate.

Keep implementation focused on the approved specification.

---

# 12. Verification

When all implementation tasks are complete:

1. Run the relevant test suite.
2. Run relevant lint/type/static-analysis/build checks where applicable.
3. Review the implementation against requirements.md.
4. Review the implementation against design.md.
5. Verify every acceptance criterion.
6. Verify every completed task.
7. Identify remaining risks.
8. Identify follow-up work if necessary.

Do not claim completion merely because tasks.md contains `[x]`.

The implementation must satisfy the requirements and acceptance criteria.

---

# 13. Completion Report

At the end, provide:

## Implementation Summary

Briefly describe what was changed.

## Specification

Report the specification directory.

## Tasks

Report task completion:

X / Y complete

## Tests

Report relevant tests/checks run and their results.

## Verification

Confirm whether requirements and acceptance criteria were satisfied.

## Remaining Risks

List any known risks, limitations, or follow-up work.

---

# Important Rules

- Never invent a ticket ID.
- Never silently assume important business behavior.
- Inspect before designing.
- Clarify before defining requirements when necessary.
- Obtain explicit approval before moving between specification stages.
- Obtain explicit approval before implementation.
- Keep requirements, design, and tasks synchronized.
- Update tasks.md in real time.
- Never mark a task complete without verification.
- Do not silently change scope.
- Do not perform unrelated refactoring.
- Verify the final implementation against the specification.