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

Ticket ID: ACS-PI-008
Title: Assign stable numbers to request intakes
Work Type: Enhancement
Traceability Mode: Standalone
Owner: Tickets-system maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Ticket Note Links:
- [[ACS-PI-007-give-each-ticket-type-its-own-number-sequence]]

## Traceability

- Source intake:
- Standalone Rationale: Governs request-intake identity; ACS-PI-007 separately governs ticket-type counters.
- Standalone Local Success Criterion: In the first migration rehearsal, two newly filed intakes receive distinct sequential IDs and existing intake links still resolve, with no ticket numbers consumed.

## User Story

As a project owner, I want each filed request intake to have a stable numbered ID so I can refer to it unambiguously from tickets and planning reviews.

## Constraints and ownership

- Role: Delivery. The upstream tickets-system maintainer owns the constitution, intake template and allocation instructions. No product changes.
- Use a project-specific `R` sequence for filed intakes, including drafts, without consuming Epic, Task or PI numbers. One authoritative allocator per project; no second writer in another checkout.
- Preserve existing intake IDs and links. Seed the new sequence from existing issued `R` numbers, and define a safe way to assign IDs to previously unnumbered intakes without reusing IDs or breaking references. Number assignment does not confirm scope or promote a draft.
- Coordinate naming and migration with ACS-PI-007 without merging the two proposals. Verify on an isolated copy of a vault that contains both numbered and unnumbered intakes.

## Acceptance Criteria

```gherkin
Feature: Numbered request intakes

  Scenario: The allocator files two request intakes
    Given a project with an authoritative request-intake counter
    When the allocator files two draft intakes
    Then both have distinct sequential project R IDs
    And the ticket counters and the intakes' Draft status remain unchanged

  Scenario: A project already has numbered and unnumbered intakes
    Given existing issued R IDs and linked intakes without IDs
    When the project adopts managed intake numbering
    Then issued IDs and existing links remain valid
    And newly assigned IDs do not reuse an issued number
```

## Sanitized Evidence

- The project owner requested numbered intakes. The vault currently contains an issued ACS-R-001 and an intake marked Unallocated, while request intake IDs are unmanaged in the project counter.
- Affected rules: Requirements Constitution, intake project creation gate; Tickets Constitution, numbering and allocation; Request Intake template. This proposal does not allocate any intake ID or change the current shared ticket sequence.
