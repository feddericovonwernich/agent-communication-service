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
- Scope amendment: The owner directed that expiry under database contention be handled later, then said, “Now update the scope of ACS-T-002 and resume the orchestrator.” The amendment applies only to that contention case; it does not expand exposure or authorize live replay.
- Private trial amendment: The owner confirmed, “Yes, let's narrow the scope, defer restart and failure recovery, and try it with my Telegram bot.” Live replay is authorized only on the exact candidate after the remaining safeguards pass review and the owner's dedicated private bot and chat are verified.

## System Understanding and Requirement Atoms

1. The authenticated test agent sends a plain notification to the operator's private Telegram chat. The message identifies the agent.
2. The test agent asks permission to mark a specific synthetic task complete. Denial, silence, duplicate taps, unauthorized input, and a tap on a request already expired before callback processing do not authorize completion. A request whose deadline passes while its decision waits for a database lock is deferred to ACS-T-003.
3. The service pushes the correlated decision to the intended agent over the agent's authenticated connection. A decision recorded while the agent is disconnected is delivered on reconnect without applying the action twice.
4. The agent-facing contract does not contain Telegram-specific fields. Telegram is the only channel in this increment. `/status` belongs to the next increment; additional channels, real actions, production data, and public deployment are excluded.

## Assumptions to Validate

- The operator can use a private test bot from the local environment. Supply its token at runtime; never store it in this vault.
- Proposed implementation: the service receives Telegram updates via long polling without a public webhook; the agent connects outward via WebSocket and receives pushes. Persist decisions before attempting delivery and use a stable request ID to deduplicate application of the test action.

## Demo Contract

- **Actor and result:** The operator taps Approve and observes the test agent mark the task complete and acknowledge the result.
- **Target and exposure:** Local service and test agent, one private Telegram bot, synthetic data and harmless local effects only.
- **Operating limit:** Run only one local service and one test agent with isolated state. Do not use this POC for real actions or wherever expiry must remain exact under database contention. That guarantee is a prerequisite for any such expansion, not for this private synthetic demo.
- **Failure boundary:** Run one synthetic task at a time. Keep ordinary agent disconnect and reconnect in scope, with the service and agent processes and dependencies still running. Defer process restart and recovery from transport or dependency failures to [[ACS-T-005-verify-approval-recovery-after-restarts-and-dependency-failures]]. If a process or dependency fails, stop the trial and reconcile the outstanding request, recorded decision, and task outcome before retrying; do not rely on automatic recovery.
- **Replay:** Start the local service and agent and see a plain notification. Approve a request and observe completion. Repeat with Deny and verify no completion. Exercise a tap on an already-expired request, a duplicate tap, and unauthorized input. Make a decision during disconnect, reconnect the same agent, and verify it applies the decision at most once.
- **Decision and checkpoint:** On the first delivery workday, show the real replay or report what blocked it and the smallest safe rescope. Use the result to decide whether to proceed to `/status`.
- **Replay owner:** [[ACS-T-002-private-telegram-approval-round-trip]].

## Decomposition Proposal

- **Epic:** [[ACS-E-001-agent-communication-channels]]. Use Epic-Linked traceability because the feature introduces an authorization boundary for agent actions.
- **Delivery ticket:** [[ACS-T-002-private-telegram-approval-round-trip]]. Owns notifications, approval authorization and persistence, push delivery, and the integrated replay. No separate implementation tickets for its layers.
- **Happy path:** Given a pending request from the authenticated test agent, when the authorized operator taps Approve, then the agent marks that task complete and acknowledges it once.
- **Failure/constraint:** A tap after a request is already expired or decided creates no new authorization. An offline agent receives the saved decision on reconnect without applying it twice. Expiry during a database-lock wait is owned separately by ACS-T-003.
- `/status` has no delivery ticket in this increment.

## Readiness for Decomposition

- Interpretation status: Confirmed; evidence above.
- Decomposition decision: Ready. The project owner designated the allocator and authorized a local planning checkpoint. This does not authorize push, PR, or implementation.
