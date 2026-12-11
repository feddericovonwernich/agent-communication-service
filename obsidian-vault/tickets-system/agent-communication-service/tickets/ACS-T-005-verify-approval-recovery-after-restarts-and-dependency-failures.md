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

Ticket ID: ACS-T-005
Title: Verify approval recovery after restarts and dependency failures
Work Type: Tech Debt
Traceability Mode: Epic-Linked
Owner: Agent Communication Service delivery owner (assign at prioritization)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Source intake: [[telegram-approval-intake]]
Parent Epic Note: [[ACS-E-001-agent-communication-channels]]
Source ticket: [[ACS-T-002-private-telegram-approval-round-trip]]
Contribution to Epic Outcome: Preserve approval state and prevent duplicate completion across disruptions.

## User Story

As the operator, I want an interrupted approval workflow to recover without losing decisions or completing a task twice, so I can trust its outcome after a disruption.

## Constraints and ownership

- Role: Delivery. Owns restart and dependency-failure verification and any product fixes it reveals. Does not duplicate ordinary reconnect or database-contention expiry ownership.
- Evidence: The controlled ordinary reconnect scenario passed with the running service and agent. Service and agent restart, lost acknowledgment across restart, and recovery after transport or database failure were not verified.
- Limitation and risk: During the private synthetic trial, stop if a process or dependency fails. Do not restart or submit a replacement approval until the outstanding request, decision and task outcome have been reconciled. Recovery may otherwise lose work or lead to a repeated or uncertain effect.
- Revisit after the private live POC, at Pilot planning at the latest. Prioritize before unattended use, real actions, or any operating boundary that relies on automatic recovery. Not a prerequisite for the bounded private demo.
- Verify with isolated stores and controlled failures against the then-current service. Use actual durable state, delivered decisions and correlated acknowledgments, not startup or status alone.

## Acceptance Criteria

```gherkin
Feature: Approval workflow recovery

  Scenario: Restart preserves pending sends and unacknowledged decisions
    Given an interrupted workflow with pending work or an unacknowledged decision
    When the service or agent restarts using its existing durable state
    Then pending work resumes without duplicate task completion
    And a matching acknowledgment stops redelivery of the decision

  Scenario: Dependency failures do not lose or duplicate approval work
    Given a pending request or an unacknowledged decision
    When the agent transport, Telegram HTTP transport, or service database fails and then recovers
    Then the service does not skip an uncommitted update or invent a decision
    And the expected durable work resumes without duplicate task completion
```
