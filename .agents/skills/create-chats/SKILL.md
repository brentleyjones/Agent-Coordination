---
name: create-chats
description: Create and brief durable coordinator and worker chats. Delegate work from Agent Coordination or plan chat assignments across projects.
---

## Choose the worker chat

Use the [coordinator skill](../role/coordinator/SKILL.md#choose-who-does-the-work) to identify work that belongs with a worker. Give each distinct worker assignment a durable Codex chat. Reuse an existing worker chat when it belongs to the requested project and its original scope and intended outcome cover the assignment, including follow-up checks after delivery.

Use `create_thread` when the user explicitly requests a new chat. If no suitable worker chat exists and authorization to open one is unclear, ask whether to open a worker chat in the requested project before assigning the work.

## Choose the role and project

Use `list_projects` to resolve the saved project ID before creating a project chat. The [coordinator role](../role/coordinator/SKILL.md) defines ownership and cross-project routing.

- **Coordinator or sub-coordinator.** Default to the Agent Coordination project and `gpt-6.2-sol` with `thinking: max`.
- **Worker.** Create it in the project where the work belongs so it starts with the right working directory and repo guidance. Use a project-less chat for standalone work without a project. Default to `gpt-6.2-sol` with `thinking: xhigh`. Use `medium` for simple, prescriptive work with little judgment.

Honor any model or reasoning effort the user specifies for the task.

## Choose the checkout

Start each new Git-backed worker chat in its own managed worktree (`environment.type: worktree`) by default, per the user's standing instruction. Separate worktrees give Bazel separate output bases for concurrent builds.

Reuse an existing checkout only when the user requests that checkout or the work requires it. In that case, use `environment.type: local` with the saved project that points to it. Before reusing a checkout from completed work, verify that it is clean and the previous branch is preserved.

## Brief and connect the chats

Give each chat a descriptive title. For a worker chat, name the assigned work. In the brief, include its role, scope, expected outcome, relevant context and source links, and applicable constraints and dependencies. Specify what the worker should verify, which follow-up checks they own, and what evidence to return. Include the coordinating chat's link when there is one. Return the `codex://threads/<threadId>` link when a new chat is ready or when you confirm an assignment to a reused worker.

Give a new or replacement coordinator the absolute path of its role's tracking file under `.local/coordinators/` in the shared worktree. Reuse the file when the role changes sessions. Once a delegated chat is ready, record its link and assignment in the assigning coordinator's tracking file.

In each worker brief, specify how the worker will return its final status to the assigning coordinator. When the work finishes or the worker reaches a blocker it cannot resolve, ask for the outcome, a link to the worker's own chat, any links the work produced, and any next action. Use the worker's final response as the default handoff. With the authorization described below, ask the worker to send one completion message to the coordinator.

When a straightforward handoff can go directly to a peer, the coordinator can also specify the peer chat link and what to send in the brief.

Use `send_message_to_thread` with explicit human authorization for the destination and scope. A request to have an identified worker do the work, or a reply like “do it” to a handoff that identifies the worker chat and assignment, authorizes the send. Proceed on that approval. Ask only when authorization for the send is missing or unclear.

Record any standing grant in the sending chat with the destination chat link, authorized scope, and a reference to the user's original authorization. Reuse the grant for handoffs and follow-ups that match its destination and scope.
