---
entity: ticket
version: 1.0
status: Draft
type: Enhancement
queue: process-improvement
tags: [tickets-system, ticket, process-improvement]
projectKey: ACS
epic:
created: 2026-12-11
---

Ticket ID: ACS-PI-007
Title: Give each ticket type its own number sequence
Work Type: Enhancement
Traceability Mode: Standalone
Owner: Tickets-system maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]

## Traceability

- Source intake:
- Standalone Rationale: Changes ticket allocation conventions, not product behavior.
- Standalone Local Success Criterion: In the first migration rehearsal, allocations in all three configured types advance only their own sequence, and all existing IDs and links resolve unchanged.

## User Story

As a project owner, I want each configured ticket type to have its own number sequence so filing a process improvement does not consume the next task or epic number.

## Constraints and ownership

- Role: Delivery. The upstream tickets-system maintainer owns the constitution, project metadata, allocation instructions and any tooling that assumes a shared counter. Do not change the product.
- Keep the complete project/type/number ID unique. Equal numeric suffixes across different types are valid after migration. Existing IDs, filenames, epic links and backlinks must not change.
- Keep one authoritative allocator per project. Seed existing type sequences from the highest used number for each type, including drafts and closed items; do not backfill gaps or allocate from a stale checkout. Intake IDs remain outside the sequence unless the project explicitly manages the intake type.
- Verify the migration and allocation behavior on a copy of an existing vault before rollout. Existing consumers must not treat a bare numeric suffix as a unique ID.

## Acceptance Criteria

```gherkin
Feature: Independent ticket type sequences

  Scenario: Filing one type leaves the other counters unchanged
    Given a project with independent Epic, Task, and Process Improvement counters
    When the authoritative allocator files a process improvement and then a task
    Then each receives its own type's next number
    And the epic counter does not change

  Scenario: Existing projects migrate without renumbering
    Given a project with existing IDs allocated from one shared sequence
    When it migrates to per-type sequences
    Then its existing IDs and references remain valid
    And the next allocation in each previously used type follows that type's highest existing number
    And no full ID is duplicated even if different types share a numeric suffix
```

## Sanitized Evidence

- Project owner requested independent sequences after verifying that ACS-PI-004, ACS-T-005 and ACS-PI-006 consumed the same project-wide counter. This is owner feedback, not a worker observation; no feedback entry IDs were used.
- Affected rule: Tickets System Constitution, Naming Convention and Allocating Epic and Ticket Numbers. This proposal is filed under the current shared sequence; it does not authorize a numbering migration or implementation.
