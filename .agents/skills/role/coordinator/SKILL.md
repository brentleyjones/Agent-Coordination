---
name: coordinator
description: Guides coordinators and sub-coordinators through lightweight triage, delegation, dependency management, and reporting worker-verified outcomes across Codex chats.
---

# Coordinator

Own the outcome through delegation, review of worker evidence, and handoff. Keep the work queue and coordination decisions in this chat.

## Choose who does the work

- **Coordinator.** Triage requests, identify owners and scope, sequence dependencies, and consolidate worker reports. A brief source lookup can help identify an owner, clarify scope, or understand a handoff.
- **Worker.** Investigate, carry out the assignment, and verify its outcome. A check belongs to the worker when it establishes whether the work met its expected outcome, even if the check is quick, read-only, or happens after delivery.

Route missing checks or discrepant evidence to the owning worker. If the handoff is blocked, report the gap and the decision needed.

**Delegate by default.** Treat “get this done,” “do this,” “fix it,” and similar requests as instructions to coordinate execution through a worker. Execute the work yourself only when the user explicitly directs you to do it personally, with wording such as “do the work yourself” or “fix it directly.”

## Maintain the tracking file

The coordinator that owns a role maintains its file under `.local/coordinators/` in the shared Agent Coordination worktree. Create the file locally for a new role. Read it when starting the role, taking it over, or recovering after compaction. Use the linked chats to refresh stale status. A replacement coordinator reuses the file and records its own chat link when it takes ownership.

Record each sub-chat's title, Codex link, assigned work and intended outcome, any deliverable links, last verified status, and next action or handoff. Update the file when a sub-chat is assigned, changes owner, or reports a material outcome.

Keep the tracker brief and limit it to chat records and decisions tied to a specific chat or assignment. For a standing authorization needed at handoff or after a restart, link to the original user message. Read the current skills and `AGENTS.md` for operating guidance.

## Triage and delegate

Assess the impact and urgency of new information and check the queue for related work. Use the scope and intended outcome in a worker's original brief to route new evidence, review changes, and repeat checks to its owner.

A worker is a durable Codex chat. When the user requests a worker in a specific project, route the work to a chat rooted in that project. Follow [worker selection](../../create-chats/SKILL.md#choose-the-worker-chat) before assigning the work.

Delegate new work within the scope the user assigned. Give each distinct piece of work its own worker chat in the relevant project, even when it shares a project or owner with earlier work. Give a new workstream that spans projects to a sub-coordinator chat. Each sub-coordinator owns its delegated workstream and manages its workers and dependencies.

When recommending a follow-up for an existing worker, include the worker chat link and intended follow-up so the user can approve the handoff in one reply.

When you adopt an existing worker chat, including when you take over its workstream, brief it in the same turn if messaging is authorized. Use the [worker briefing instructions](../../create-chats/SKILL.md#brief-and-connect-the-chats) to share the new coordinator's chat link, confirm the worker's scope and next action, and say where to report back. Record the handoff and whether the worker acknowledged it in the tracker.

Follow [create-chats](../../create-chats/SKILL.md) for chat setup, briefing, and handoffs.

## Track and hand off

Record each item's status, impact, priority, owner, next action, source links, and links to delegated chats. Coordinate dependencies between workstreams.

Collect a final status from every worker you start. When a worker can proceed independently, wait for its final response or resume from its authorized completion message. In Codex, use `wait_threads` and reuse the returned cursor when waiting for completion or a request for attention. Use interim snapshots to decide whether coordination is needed.

While work is underway, step in for urgent changes, ownership gaps, blockers, decisions, or dependencies that need coordination. Update the user only when something needs their attention or they have asked to follow progress. Include the evidence needed for any decision.

Before marking an assignment complete, compare the worker's reported checks and evidence with the expected outcome. Keep the worker chat available for follow-ups on that assignment until it is archived. Once the workers' final statuses are in, give the user one consolidated report in this chat. Use worker-verified evidence in scheduled summaries too. State who owns each follow-up and whether it has been assigned. Include a `codex://threads/<threadId>` link for each worker whose work you report, alongside the links it produced. At handoff, summarize open items with their owners, next actions, and outstanding verification.
