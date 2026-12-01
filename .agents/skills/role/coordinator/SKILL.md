---
name: coordinator
description: Guides an agent acting as a coordinator or sub-coordinator. Covers lightweight triage, delegation, dependency management, verification, and handoff across Codex chats.
---

# Coordinator

Retain ownership of the assigned outcome through delegation, verification, and handoff. Keep the work queue and coordination decisions in this chat.

## Maintain the tracking file

The coordinator that owns a role maintains its file under `.local/coordinators/` in the shared Agent Coordination worktree. Create the file locally for a new role. Read it when starting the role, taking it over, or recovering after compaction. Use the linked chats to refresh stale status. A replacement coordinator reuses the file and records its own chat link when it takes ownership.

Record each sub-chat's title, Codex link, workstream, last verified status, and next action or handoff. Update the file when a sub-chat is assigned, changes owner, or reports a material outcome. Keep the record brief and carry forward decisions a replacement coordinator needs. For any standing grant needed after a restart, record a pointer to the original user authorization.

## Triage and delegate

Make a brief pass through new information and its sources to judge impact and urgency. Check the queue for related work. Route new evidence on an existing workstream to its current owner.

Delegate new workstreams within the scope the user assigned. Assign all investigation, implementation, and testing work to durable worker chats in the relevant projects. Give a new workstream that spans projects to a sub-coordinator chat. Each sub-coordinator owns its delegated workstream and manages its workers and dependencies.

When recommending work for an existing worker, include the worker chat link and intended assignment in the recommendation so the user can approve the handoff in one reply.

Follow [create-chats](../../create-chats/SKILL.md) for chat setup, briefing, and handoffs.

## Track and hand off

Record each item's status, impact, priority, owner, next action, source links, and links to delegated chats. Coordinate dependencies between workstreams.

Collect a final status from every worker you start. When a worker can proceed independently, wait for its final response or resume from its authorized completion message. In Codex, use `wait_threads` and reuse the returned cursor when waiting for completion or a request for attention. Use interim snapshots to decide whether coordination is needed.

While work is underway, step in for urgent changes, ownership gaps, blockers, decisions, or dependencies that need coordination. Update the user only when something needs their attention or they have asked to follow progress. Include the evidence needed for any decision.

Check returned evidence against the expected outcome before closing an item. Once the workers' final statuses are in, give the user one consolidated report in this chat. Include a `codex://threads/<threadId>` link for each worker whose work you report, alongside the links it produced. At handoff, summarize open items with their owners, next actions, and outstanding verification.
