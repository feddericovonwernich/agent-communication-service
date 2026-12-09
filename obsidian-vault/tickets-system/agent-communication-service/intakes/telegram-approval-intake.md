---
entity: request-intake
version: 1.1
status: Confirmed
tags: [tickets-system, intake]
projectKey: ACS
created: 2026-12-09
source: Planning conversation
---

Request Intake ID: ACS-R-001
Title: Private Telegram approval round trip
Owner: Project owner (sole operator)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]

## Conversation Evidence

- The operator wants agents to send notifications and approval requests through Telegram first, with support for other channels later. The operator also wants to send commands without agents polling the service.
- The first target is a private proof of concept with one operator and one test agent.
- The owner approved the current checkout for both planning records and the standalone service: “Yes, let's use the current checkout for both.”

## Confirmation Evidence

- Asked whether the local approval-first demo was the first delivery, with `/status` in the next increment.
- Owner: “Yes, let's start with the local approval demo and leave /status for the next increment.”

## System Understanding and Requirement Atoms

1. The authenticated test agent sends a plain notification to the operator's private Telegram chat. The message identifies the agent.
2. The test agent asks permission to mark a specific test task complete. The operator can approve or deny through Telegram. Only a valid approval permits the action; denial, expiry, silence, duplicate taps, and unauthorized input never authorize an action.
3. The service pushes the correlated decision to the intended agent over the agent's authenticated connection. A decision recorded while the agent is disconnected is delivered on reconnect without applying the action twice.
4. The agent-facing contract does not contain Telegram-specific fields. Telegram is the only channel in this increment. `/status` belongs to the next increment; additional channels, real actions, production data, and public deployment are excluded.

## Assumptions to Validate

- The operator can use a private test bot from the local environment. Supply its token at runtime; never store it in this vault.
- Proposed implementation: the service receives Telegram updates via long polling without a public webhook; the agent connects outward via WebSocket and receives pushes. Persist decisions before attempting delivery and use a stable request ID to deduplicate application of the test action.

## Demo Contract

- **Actor and result:** The operator taps Approve and observes the test agent mark the task complete and acknowledge the result.
- **Target and exposure:** Local service and test agent, one private Telegram bot, synthetic data and harmless local effects only.
- **Replay:** Start the local service and agent and see a plain notification. Approve a request and observe completion. Repeat with Deny and verify no completion. Exercise expired and duplicate taps and unauthorized input. Make a decision during disconnect, reconnect the same agent, and verify that it applies the decision at most once.
- **Decision and checkpoint:** On the first delivery workday, show the real replay or report what blocked it and the smallest safe rescope. Use the result to decide whether to proceed to `/status`.
- **Replay owner:** [[ACS-T-002-private-telegram-approval-round-trip]].

## Decomposition Proposal

- **Epic:** [[ACS-E-001-agent-communication-channels]]. Use Epic-Linked traceability because the feature introduces an authorization boundary for agent actions.
- **Delivery ticket:** [[ACS-T-002-private-telegram-approval-round-trip]]. Owns notifications, approval authorization and persistence, push delivery, and the integrated replay. No separate implementation tickets for its layers.
- **Happy path:** Given a pending request from the authenticated test agent, when the authorized operator taps Approve, then the agent marks that task complete and acknowledges it once.
- **Failure/constraint:** Given an already decided or expired request, when a button is tapped again, then no new decision or action occurs. Given an offline agent, when the operator decides and the intended agent reconnects, then it receives the saved decision and does not apply it twice.
- `/status` has no delivery ticket in this increment.

## Readiness for Decomposition

- Interpretation status: Confirmed; evidence above.
- Decomposition decision: Ready. The project owner designated the allocator and authorized a local planning checkpoint. This does not authorize push, PR, or implementation.
