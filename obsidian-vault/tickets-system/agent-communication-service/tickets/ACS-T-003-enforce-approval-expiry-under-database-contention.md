---
entity: ticket
version: 1.4
status: Draft
type: Tech Debt
tags: [tickets-system, ticket]
projectKey: ACS
epic: ACS-E-001
created: 2026-12-10
---

Ticket ID: ACS-T-003
Title: Enforce approval expiry under database contention
Work Type: Tech Debt
Traceability Mode: Epic-Linked
Owner: Agent Communication Service delivery owner (assign at prioritization)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Source intake: [[telegram-approval-intake]]
Parent Epic Note: [[ACS-E-001-agent-communication-channels]]
Source ticket: [[ACS-T-002-private-telegram-approval-round-trip]]
Contribution to Epic Outcome: Keep approval deadlines reliable when database operations contend.

## User Story

As the operator, I want a request's deadline enforced at the actual decision point so a delayed decision cannot authorize a task after expiry.

## Constraints and ownership

- Delivery scope: harden and verify expiry when a database operation is delayed by contention. This does not defer ordinary expired-tap rejection, single-use approval, or commit-before-push.
- Limitation and risk: static review of the POC candidate found that the clock used by the terminal transition is fixed at transaction start. It may not represent the time after lock acquisition. Synthetic deadline checks passed; production ordering was not verified. No incorrect live approval was observed.
- Owner decision: file contention hardening for later. This follow-up is not a prerequisite for the first controlled POC demonstration. Before changing ACS-T-002 acceptance or allowing an affected capability, record the revised approved demo boundary and bound evidence; this note alone changes neither.
- Revisit after the controlled POC has been demonstrated, at Pilot planning at the latest. Prioritize before any use that grants approval for real actions or relies on a hard expiry guarantee under contention.

## Acceptance Criteria

```gherkin
Feature: Approval expiry at the decision point

  Scenario: A pending request within its deadline can be approved
    Given a pending request and a decision time before its deadline
    When an authorized approval is evaluated
    Then the existing single-use approval and delivery behavior is preserved

  Scenario: A delayed decision cannot authorize after the deadline
    Given a pending request whose deadline has been reached at the database decision point
    When a decision is evaluated
    Then no approval is recorded or delivered and the task remains incomplete
```

## Notes

- Discovery: ACS-T-002 S2 implementation review, round 05. The follow-up remains Draft and unscheduled; choose evidence and confirm delivery scope against the then-current service before promotion.
