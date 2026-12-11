---
entity: ticket
version: 1.4
status: Ready
type: Feature
tags: [tickets-system, ticket]
projectKey: ACS
epic: ACS-E-001
created: 2026-12-09
---

Ticket ID: ACS-T-002
Title: Private Telegram approval round trip
Work Type: Feature
Traceability Mode: Epic-Linked
Owner: Assigned at delivery
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Source intake: [[telegram-approval-intake]]
Parent Epic Note: [[ACS-E-001-agent-communication-channels]]
Contribution to Epic Outcome: Prove the first operator-to-agent decision over Telegram, with no agent polling.

## User Story

As the sole operator, I want to receive a test agent's notification and approve or deny its specific request in Telegram, so I can direct the agent without its console.

## Constraints and ownership

- **Delivery and replay owner:** this ticket owns the complete journey and linked Demo contract. No sibling implementation prerequisite; the baseline is a reusable template, not an existing Telegram service. Keep service-specific implementation outside `template/`.
- **Exposure:** local service and test agent, one private Telegram bot, synthetic data, one harmless task-completion action. No public webhook, real actions, `/status`, or additional channels.
- **Authorization:** authenticate the agent and the configured Telegram sender and private chat; bind approval to the requesting agent and exact task. An approval is single-use; denial, silence and taps on already-expired requests do not authorize completion.
- **Push:** use an agent-initiated connection with no agent polling. Persist terminal decisions before delivery; correlate redelivery and agent acknowledgment by stable request identity. Keep Telegram details out of the agent-facing contract.
- **Evidence:** review the remaining safeguards on the exact candidate, including ordinary reconnect, before any live use. Then observe the separate replay through the owner's dedicated private bot and verified private chat. Supply credentials locally at runtime; never store them in Git or evidence.
- **Deferred:** Exact expiry when the deadline passes while a decision waits on a database lock belongs to ACS-T-003 and is not a demo dependency. This private POC runs one local service and one test agent with isolated state and synthetic effects only. No real actions or reliance on a hard deadline under contention.
- **Deferred:** Service/agent restart and recovery from transport or dependency failure belong to [[ACS-T-005-verify-approval-recovery-after-restarts-and-dependency-failures]]. For the live trial, run one synthetic task at a time. If a process or dependency fails, stop and reconcile the outstanding request, decision, and task outcome before retrying. Ordinary agent disconnect and reconnect with the same running processes and healthy dependencies remain required.

## Acceptance Criteria

```gherkin
Feature: Private Telegram approval round trip

  Scenario: Notification and approval
    Given the authenticated test agent is connected and the operator has opened the private bot chat
    When the agent sends a notification and requests approval to complete a specific test task
    Then the chat shows the notification and the requested action with the agent identity
    When the authorized operator taps Approve
    Then the service pushes the decision without agent polling
    And the agent completes the specified test task once and acknowledges the result

  Scenario: Denial does not complete a task
    Given the test agent has requested approval for a new task
    When the authorized operator taps Deny
    Then the agent receives the denial and leaves the task incomplete

  Scenario: Invalid input cannot authorize completion
    Given a pending request, a request that expired before callback processing, and an already decided request
    When unauthorized input targets the pending request and the operator taps the already-expired or already-decided request
    Then no new authorization is recorded and no new task completion occurs

  Scenario: Reconnect after a decision
    Given the intended agent disconnects after creating an approval request
    When the authorized operator approves and the agent reconnects
    Then the saved decision is pushed to that agent
    And repeated delivery of that decision does not complete the task twice
```
