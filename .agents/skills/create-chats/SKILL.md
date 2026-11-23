---
name: create-chats
description: Create and brief durable coordinator and worker chats. Delegate work from Agent Coordination or plan chat assignments across projects.
---

Prefer separate Codex chats via `create_thread` over subagents. The user can reopen and message these chats directly.

## Choose the role and project

Use `list_projects` to resolve the saved project ID before creating a project chat. The [coordinator role](../role/coordinator/SKILL.md) defines ownership and cross-project routing.

- **Coordinator or sub-coordinator.** Default to the Agent Coordination project and `gpt-6.2-sol` with `thinking: max`, including for coordinators that also relay routine updates.
- **Worker.** Create it in the project where the work belongs so it starts with the right working directory and repo guidance. Use a project-less chat for standalone work without a project. Default to `gpt-6.2-sol` with `thinking: xhigh`. Use `medium` for simple, prescriptive work with little judgment.

Honor any model or reasoning effort the user specifies for the task.

## Choose the checkout

By default, start each new Git-backed chat in its own managed worktree (`environment.type: worktree`). Separate worktrees give Bazel separate output bases for concurrent builds. When workers need to collaborate in one specific checkout, use `environment.type: local` with the saved project that points to that checkout.

## Brief and connect the chats

Give each chat a descriptive title. In the brief, include its role, scope, expected outcome, relevant context and source links, applicable constraints and dependencies, and a verification step. Include the coordinating chat's link when there is one. Return the new chat's `codex://threads/<threadId>` link once it is ready.

Route updates through the coordinator by default. When a straightforward handoff can go directly to a peer, the coordinator can specify the peer chat link and what to send in the brief.

Before calling `send_message_to_thread`, verify explicit human authorization for the destination. Record any standing grant in the sending chat with the destination chat link, authorized scope, and a reference to the user's original authorization. Reuse the grant for handoffs and follow-ups that match its destination and scope. The sending chat can include the handoff in its result for the coordinator to read.
