---
entity: epic
version: 1.2
status: Ready
tags: [tickets-system, epic]
projectKey: ACS
created: 2026-12-09
---

Epic ID: ACS-E-001
Title: Agent communication channels
Owner: Project owner
Project Note: [[tickets-system/agent-communication-service/project|Agent Communication Service]]
Source intake: [[telegram-approval-intake]]

## Problem and actors

The operator needs to receive messages and make decisions while away from the test-agent console. The operator and the authenticated local test agent are the only actors in the first increment.

## Hypothesis and success metrics

With a private Telegram bot, the operator can complete an approval round trip without the test agent polling for the decision. Baseline: 0 Telegram approval journeys supported by the current template. Target: 1 successful approved journey during the first local replay, with 0 unintended task completions across the deny, expiry, duplicate and unauthorized cases in that replay.

## Scope and constraints

- One private bot, one authorized operator and one local test agent. Synthetic data and a harmless local action only.
- One delivery and replay owner: [[ACS-T-002-private-telegram-approval-round-trip]].
- `/status` is the next proposed increment, not part of this checkpoint. Other channels, production integrations and public exposure are excluded.
