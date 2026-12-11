---
entity: ticket
version: 1.0
status: Draft
type: Enhancement
queue: process-improvement
tags: [tickets-system, ticket, process-improvement]
projectKey: ACS
epic:
created: 2026-12-10
---

Ticket ID: ACS-PI-006
Title: Avoid test-first deadlocks at new executable boundaries
Work Type: Enhancement
Traceability Mode: Standalone
Owner: Factory workflow maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Ticket Note Links:
- [[ACS-T-002-private-telegram-approval-round-trip]]

## Traceability

- Source intake: [[new-executable-boundary-verification-intake]]
- Standalone Rationale: A bounded change to factory evidence sequencing, not the POC runtime or lifecycle deferral policy.
- Standalone Local Success Criterion: In the first workflow rehearsal, route 2 of 2 cases correctly: a genuinely new executable and an existing runnable boundary with an observable regression. In the observed launcher case, no accepted route was recorded before the work stopped.

## User Story

As a delivery owner, I want the factory to distinguish an absent execution boundary from a failed behavior so new entrypoints can be independently verified without false baseline evidence or changes to unrelated callers.

## Constraints and ownership

- Role: Delivery and offline rehearsal owner. Target: upstream `feddericovonwernich/software-development-skills`. The factory workflow maintainer owns the evidence-sequencing rule. No product edits or Telegram-specific conditions. ACS-PI-004 separately owns lifecycle triage.
- Before assigning new work, establish whether a supported predecessor invocation or legitimate broader boundary can reach the intended assertion after successful setup. If it can, require observed behavioral RED. If it cannot because the boundary is genuinely new, both independent reviewers must approve the exact eligibility rationale, executable setup and test contract before product edits; label predecessor evidence Not Applicable, never RED.
- Require passing evidence at the actual built boundary, verification of affected existing behavior, and independent implementation review. Preserve all setup, containment, safeguard and external-replay gates. Run the offline two-case rehearsal from the intake; also verify a setup failure cannot qualify.

## Acceptance Criteria

```gherkin
Feature: Evidence sequencing for new executable boundaries

  Scenario: A genuinely new execution boundary has no testable predecessor
    Given neither the predecessor nor a legitimate broader existing boundary can reach the intended assertion
    When both independent reviewers accept the eligibility rationale, setup and exact test contract
    Then the workflow records predecessor evidence as Not Applicable, not RED
    And requires passing verification of the real candidate and unaffected existing behavior before dependent work
    And does not change unrelated callers to manufacture a baseline

  Scenario: The existing boundary can expose the regression
    Given the existing executable can reach the intended behavioral assertion after successful setup
    When its fix is planned
    Then the factory requires the observed failing assertion and independent review before changing the behavior

  Scenario: A failed setup cannot qualify as an absent boundary
    Given the intended assertion is unreachable because setup failed
    When the evidence is classified
    Then the operator reports a setup blocker, not RED or Not Applicable
```

## Sanitized Evidence

- Source: ACS-T-002 architecture and test-plan handoffs, rounds 80–85. No separate feedback entry IDs were used.
- Observation: Isolated dependency readiness was demonstrated, and the existing service passed its approval tests. The new private-trial launcher did not yet exist. Preflight expected the actual launcher, while the staged test-first gate required a failing assertion before writing it. Both reviewers rejected counting absent setup or unrelated passing tests as behavioral evidence.
- Impact: The proposed launcher-first sequence stalled. Reusing ordinary startup would change existing service-only callers and was rejected. No launcher implementation or live replay occurred during those rounds.
- Affected instructions: Shared SDLC Workflow, "Execution boundary check" and "Staged test-first gates". Preserve the distinction between setup and behavior; require a concrete verification route for a new boundary before repeating authoring or review.
