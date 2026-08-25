---
name: kiro-design
description: Create or update the technical design for an approved Kiro specification based on requirements and the existing codebase.
disable-model-invocation: true
---

# Kiro Design

Create or update `design.md` for a Kiro-style specification.

This command handles ONLY the design stage.

It MUST NOT:

- Implement application code
- Create tasks.md
- Modify requirements without explanation and approval
- Execute implementation tasks

---

# 1. Ticket ID

A ticket ID is required.

Expected format:

IPC_ALL-2828

Specification directory:

specs/<TICKET-ID>-<short-feature-name>/

If no ticket ID is provided:

STOP.

Ask for it.

Never invent a ticket ID.

---

# 2. Locate Specification

Find:

specs/<TICKET-ID>-*/

If multiple matching specifications exist:

STOP and ask the user which one to use.

Read:

- requirements.md
- Existing design.md if present

---

# 3. Requirements Approval

Before creating a design, determine whether requirements have been approved.

If approval cannot be established from the conversation:

Ask:

> Requirements exist, but I cannot verify that they have been approved. Should I proceed with the design?

Do not assume approval.

---

# 4. Repository Investigation

Read the relevant implementation in detail.

Inspect:

- Controllers
- Services
- Models
- Repositories
- Routes
- APIs
- Frontend components
- Database schema
- Jobs
- Commands
- Existing tests
- Configuration
- Existing architectural patterns

Determine the smallest appropriate change that satisfies the requirements.

Prefer existing patterns.

Avoid unnecessary architecture.

---

# 5. Design

Create or update:

design.md

Use relevant sections:

# Design

## Introduction

Describe the technical approach.

## Architecture Overview

Explain where the change fits into the existing architecture.

## Components

Describe the actual files, classes, modules, services, or components that will change.

Use concrete paths and names where possible.

## Data Flow

Describe the relevant data/request flow.

## API Changes

Include if applicable.

## Database Changes

Include if applicable.

## Error Handling

Describe failure behavior.

## Security

Include when relevant.

## Performance

Include when relevant.

## Backward Compatibility

Include when relevant.

## Testing Strategy

Explain how requirements and acceptance criteria will be verified.

## Technical Decisions

Document important technical decisions when useful.

---

# 6. Design Principles

The design must satisfy requirements.md.

Do not introduce implementation that is not justified by the requirements.

Prefer:

- Existing architecture
- Existing conventions
- Small changes
- Reusable existing components

Avoid:

- Unnecessary refactoring
- New frameworks
- New abstractions without justification
- Scope expansion

---

# 7. Requirement Conflicts

If the investigation reveals that a requirement is technically incorrect, incomplete, or ambiguous:

STOP.

Explain:

- What was discovered.
- Which requirement is affected.
- Why it matters.
- Proposed resolution.

Do not silently change requirements.md.

---

# 8. Approval Gate

After design.md is created:

STOP.

Tell the user:

> Design is ready for review. Please explicitly approve it before I create the implementation tasks.

Do not create tasks.md automatically.

---

# Important Rules

- Design only.
- Do not implement code.
- Do not create tasks.md.
- Do not silently change requirements.
- Explicit approval is required before task generation.