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

Ticket ID: ACS-PI-009
Title: Record the producing factory version on artifacts
Work Type: Enhancement
Traceability Mode: Standalone
Owner: Factory workflow maintainer (assign when prioritized)
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]

## Traceability

- Source intake:
- Standalone Rationale: Adds artifact provenance to the factory without changing product behavior or review decisions.
- Standalone Local Success Criterion: In the first rehearsal, artifacts from two different pinned factory builds each identify their own producer, including when evidence is retained across a resume.

## User Story

As a reviewer, I want factory-created artifacts to identify the factory build that produced them so I can tell which instructions and tooling applied when they were created.

## Constraints and ownership

- Role: Delivery. The upstream factory maintainer owns provenance capture and propagation across planning and delivery artifacts, including intake, ticket, dispatch, verdict, outcome and evidence records.
- Capture the producing factory release and immutable source/build identity from the actual installed runtime, not from the project under delivery or the current/latest release. Keep it distinct from artifact schema version, workflow protocol version and application revision.
- Use metadata appropriate to the artifact's format. For raw or byte-sensitive evidence, attach a durable manifest entry bound to its digest instead of rewriting the content. Never include secrets or machine-local paths in provenance.
- Preserve metadata when copying or resuming; record later artifacts with their actual producer. If provenance is unavailable, report it as unknown, never guess or retroactively stamp originals. Metadata is not a review or approval.

## Acceptance Criteria

```gherkin
Feature: Factory version provenance on artifacts

  Scenario: Factory creates an artifact under a pinned build
    Given the factory is running an identified release and immutable build
    When it creates a planning or delivery artifact or retains raw evidence
    Then the artifact or its digest-bound metadata identifies the producing factory build
    And the factory identity is distinct from the workflow protocol and application revisions

  Scenario: A later run reads an artifact produced by a different build
    Given an original artifact and a later factory build
    When the later factory resumes work or copies the original into an evidence packet
    Then the original producer identity and bytes are preserved
    And newly generated artifacts identify the later build rather than inheriting the original producer
```

## Sanitized Evidence

- The project owner requested factory-version metadata on generated artifacts. The factory telemetry contract currently identifies `workflow_version` (for example `sdlc-v1`) for dispatches; that protocol marker does not identify the exact factory build that created an artifact.
- Affected surfaces: installed factory identity, artifact templates and generation, and retained evidence handoffs. No historical artifacts are changed by filing this proposal.
