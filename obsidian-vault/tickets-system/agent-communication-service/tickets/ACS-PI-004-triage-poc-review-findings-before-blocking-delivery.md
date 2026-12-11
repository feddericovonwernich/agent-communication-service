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

Ticket ID: ACS-PI-004
Title: Triage POC review findings before blocking delivery
Work Type: Enhancement
Traceability Mode: Standalone
Owner: Factory workflow maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Ticket Note Links:
- [[ACS-T-002-private-telegram-approval-round-trip]]
- [[ACS-T-003-enforce-approval-expiry-under-database-contention]]

## Traceability

- Source intake:
- Standalone Rationale: One bounded change to factory review routing, separate from Telegram product behavior.
- Standalone Local Success Criterion: During the first workflow rehearsal after adoption, replay this case and a required-safeguard case. Move from 0 of 2 to 2 of 2 scenarios with a recorded disposition before new blocking evidence is assigned. Baseline is for the rehearsal, not a factory-wide rate.

## User Story

As the POC owner, I want the factory to classify new review findings against the confirmed demo before adding blocking work, so optional hardening does not stall the demo and required safeguards remain enforced.

## Constraints and ownership

- Role: Delivery. Factory workflow maintainer owns the review-routing rule and its rehearsal. No product changes or changes to ACS-T-002's approved scope; expiry hardening stays in ACS-T-003.
- Apply the existing lifecycle policy at intake, staged-plan review, and when a finding would become a new prerequisite. No new review seat or separate gate. Require the exact affected acceptance criterion or demo step, the concrete harm or false conclusion within the approved exposure, and the earliest milestone the finding must block.
- Classify as required now, auto-defer, or needs a scope decision. Auto-file safe, uncommitted hardening through the existing allocator; record its risk, owner and revisit trigger. If the finding touches an explicit commitment but may not be needed for the demo, escalate the smallest scope decision once and continue independent authorized work. Never silently narrow acceptance, waive safeguards, or enable unverified capabilities.
- Verification: Rehearse both scenarios below against the updated instructions. No live service or Telegram effect is needed to verify process routing.

## Acceptance Criteria

```gherkin
Feature: Lifecycle triage of POC review findings

  Scenario: Safe hardening is deferred before it blocks the demo
    Given a finding is outside explicit acceptance and deferring it is safe within the approved POC boundary
    When the reviewer raises it
    Then the orchestrator records the lifecycle decision and files or links a follow-up
    And does not make that follow-up or its tests a prerequisite of the current demo

  Scenario: A finding touches a confirmed guarantee
    Given a contention edge case is arguably covered by a broad confirmed expiry requirement
    When a reviewer proposes making its regression a new blocking test
    Then the orchestrator records the acceptance link, concrete harm and earliest required milestone
    And either retains a necessary safeguard or escalates one bounded scope decision before assigning new blocking work
    And continues independent authorized work without marking the disputed requirement satisfied
```

## Sanitized Evidence

- Source: ACS-T-002 delivery records, S2 implementation round 05, test rounds 29–33, and test-plan round 34. No separate worker feedback entry IDs were used; the observations come from retained review and handoff records.
- Observation: The controlled approval path had passed. The confirmed ticket required that expiry never authorize completion but did not distinguish an already-expired tap from a decision delayed by database contention. The fresh S2 reviewer flagged the contention case. The orchestrator added a mandatory failing regression without first recording a lifecycle classification or asking whether the confirmed scope should distinguish those cases.
- Impact: The S2 code gate could not advance without the new exact-baseline test evidence, and the staged plan made subsequent reconnect work depend on S2. Attempts hit dependency setup and evidence-validation failures. A clean build later passed, but did not verify expiry behavior. The alternative verification proposal did not pass review; the fix and live demo remained unverified. The owner later directed filing the isolated hardening follow-up as ACS-T-003.
- Affected instructions: Application Lifecycle Policy, “Decide before expanding design”; Shared SDLC Workflow, “Sequence proof and verification” and “Review and fix routing.” Deferral and early-gate criteria already exist; the missing decision was applying them before turning a newly found edge case into a blocking dependency.
