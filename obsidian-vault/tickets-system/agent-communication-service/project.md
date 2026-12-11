---
name: Agent Communication Service
projectKey: ACS
ticketTypes:
  E:
    name: Epic
    level: epic
  T:
    name: Task
    level: ticket
  PI:
    name: Process Improvement
    level: ticket
nextTicketNumber: 10
---

## Application Lifecycle

- Stage: private POC.
- Core outcome: one operator decides a harmless test-agent approval in Telegram and observes the agent act on the decision without polling.
- Boundaries: local service and test agent, one private Telegram bot and one authorized operator, synthetic data and effects only, no public listener or production integration.
- Approved workspace: this checkout holds both the Obsidian planning records and the standalone service. Keep service-specific behavior out of the reusable template.
- First increment: [[telegram-approval-intake]]; `/status` is outside this increment.

## Ticket allocation

- The project owner designated the planning assistant as the allocator for this checkpoint. The original `agent-communication-service` checkout is the allocation authority; the isolated checkpoint worktree does not allocate IDs independently.
