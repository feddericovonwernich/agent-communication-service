---
entity: request-intake
version: 1.1
status: Confirmed
tags: [tickets-system, intake]
projectKey: ACS
created: 2026-12-11
source: Planning conversation
---

Request Intake ID: Unallocated
Title: Verification path for a genuinely new executable boundary
Owner: Factory workflow maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Related Notes: [[ACS-PI-006-avoid-test-first-deadlocks-at-new-executable-boundaries]], [[ACS-T-002-private-telegram-approval-round-trip]]

## Conversation Evidence

- The owner wants to pursue ACS-PI-006 in the upstream skills repository.
- The private launcher incident motivates the change but is a rehearsal example, not a special case in the shared instructions.

## Confirmation Evidence

The owner requested product-agnostic instructions. After reviewing the distinction between an absent boundary, an observable regression, and failed setup, the owner confirmed: “Yes, I confirm that scope. Let's implement it in the skills repository.”

## System Understanding and Requirement Atoms

1. In the Full staged workflow, the ticket orchestrator may propose predecessor evidence **Not Applicable**, never RED, only for a genuinely new executable boundary where neither the predecessor nor a legitimate broader existing boundary can reach the intended assertion after successful setup. Both independent seats must accept the exact eligibility rationale, executable setup and test contract before product edits.
2. Before dependent work or enablement, the orchestrator obtains passing evidence on the real, exact candidate and independently verifies affected existing entrypoints. Existing independent implementation reviews, setup, isolation, safeguard and external-replay gates remain required.
3. If an existing boundary can reach the intended assertion, observed behavioral RED remains required. Missing tools, rejected config, unavailable dependencies, or incomplete setup do not make a case eligible. Out of scope: changing ACS-T-002 product code, retroactively approving its evidence, or introducing a blanket test-first waiver.
4. The upstream change belongs in `feddericovonwernich/software-development-skills`; the shared rule applies regardless of product or boundary kind. Examples may illustrate the rule but cannot define its eligibility.

## Demo Contract

- Actor and result: The workflow maintainer can correctly route two documented cases through the revised instructions: an absent new launcher boundary and an existing runnable regression.
- Verification target and exposure: Offline rehearsal against the exact upstream workflow revision; no service startup, bot credentials, or external effects.
- Replay: Apply each decision path; check that the first permits only review-bound candidate verification, the second still requires observed RED, and failed setup never qualifies.
- Decision and checkpoint: At upstream review, decide whether the narrow rule is runnable and preserves existing gates. Reassess ACS-T-002 only after the new workflow is versioned and installed.
- Replay owner: [[ACS-PI-006-avoid-test-first-deadlocks-at-new-executable-boundaries]], subject to readiness.

## Readiness for Decomposition

- Interpretation status: Confirmed; owner evidence above.
- Decomposition decision: One existing PI delivery ticket. Planning and implementation repositories are separate. The versioned, merged planning checkpoint and normal delivery preflight are required before implementation; commit, push and PR permissions are separate.
