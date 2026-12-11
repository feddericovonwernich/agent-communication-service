---
entity: ticket
version: 1.0
status: Ready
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

## Definition of Ready

- [x] Linked intake records explicit human confirmation of the product-agnostic rule and the offline demo contract. Exact intake and proposal verified on planning `main` at `cedea212ae9734c4179a66fe4a07e1681ff3a5de`.
- [x] User story names the actor, behavior and outcome; constraints preserve independent review, real executable verification and safety gates.
- [x] Acceptance includes a genuinely new boundary, an observable regression, and a setup failure that must not qualify.
- [x] Standalone traceability, local success criterion and blank `epic:` are consistent. Retained sanitized evidence names the observed workflow issue.
- [x] ACS-PI-006 owns the workflow rule and offline rehearsal. ACS-PI-004 owns lifecycle triage; ACS-PI-007 and ACS-PI-008 own numbering; ACS-PI-009 owns artifact provenance; ACS-T-002 owns product delivery. No sibling implementation prerequisite.
- [x] Upstream `feddericovonwernich/software-development-skills` at `2bf06716991bfce39e057ae4cc7d08b33968624c` has the existing RED and setup-evidence rules in `skills/software-development/sdlc-orchestrator/workflow.md` and `templates/test-matrix.md`; update the existing owner, not a parallel workflow.

Readiness is not authorization to publish this update or to implement before factory preflight.
