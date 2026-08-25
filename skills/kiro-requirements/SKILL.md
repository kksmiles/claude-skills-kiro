---
name: kiro-requirements
description: Create or update the requirements for a Kiro-style specification after investigating the codebase and resolving necessary ambiguities.
disable-model-invocation: true
---

# Kiro Requirements

Create or update `requirements.md` for a Kiro-style specification.

This command handles ONLY the requirements stage.

It MUST NOT:

- Create design.md
- Create tasks.md
- Modify application code
- Implement anything

---

# 1. Ticket ID

A ticket ID is required.

Expected format:

IPC_ALL-2828

Specification directory:

specs/<TICKET-ID>-<short-feature-name>/

Example:

specs/IPC_ALL-2828-booking-fare-validation/

If no ticket ID is provided:

STOP.

Ask the user for the ticket ID.

Never invent a ticket ID.

---

# 2. Find Existing Specification

Look under:

specs/

for a specification matching the ticket ID.

If one exists:

- Read it.
- Read existing requirements.md if present.
- Determine whether this is a new requirements document or an update.

If none exists:

Create:

specs/<TICKET-ID>-<short-feature-name>/

Do not create duplicate specifications.

---

# 3. Understand and Investigate

Read the user's request.

Inspect the relevant repository before asking questions.

Look for:

- Existing implementation
- Related controllers
- Services
- Models
- APIs
- Routes
- Database structure
- Existing tests
- Existing project patterns

Do not modify application code.

---

# 4. Clarification

Determine whether the requirements are sufficiently clear.

Ask questions if ambiguity materially affects:

- Business behavior
- Scope
- Edge cases
- API behavior
- Database behavior
- Error handling
- Compatibility
- Security
- Performance

Do not ask questions that can be answered by inspecting the repository.

If clarification is required:

STOP.

Wait for the user's answer.

---

# 5. Create Requirements

Create or update:

requirements.md

Use this structure:

# Requirements

## Introduction

Describe:

- The problem
- The goal
- Expected outcome

## Glossary

Include when useful.

## Functional Requirements

Use requirement IDs:

### R1: <Requirement>

The system must ...

### R2: <Requirement>

The system must ...

## Non-Functional Requirements

Include only when relevant.

## Constraints

Document important scope and technical constraints.

## Acceptance Criteria

Define clear and testable acceptance criteria.

---

# 6. Requirements Principles

Requirements describe WHAT the system must do.

Avoid prescribing HOW it should be implemented.

Do not introduce technical implementation details unless they are genuine constraints.

Do not silently invent business rules.

---

# 7. Approval Gate

After requirements.md is created or updated:

STOP.

Tell the user:

> Requirements are ready for review. Please review them and explicitly approve before proceeding to design.

Do not proceed to design automatically.

Silence is not approval.

---

# Important Rules

- Requirements only.
- No application code changes.
- No design.md.
- No tasks.md.
- Ask clarification questions when necessary.
- Never invent ticket IDs.
- Never silently invent business behavior.
- Explicit user approval is required before moving to design.