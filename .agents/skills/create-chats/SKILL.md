---
name: create-chats
description: Create and brief durable coordinator and worker chats. Delegate work from Agent Coordination or plan chat assignments across projects.
---

Prefer separate Codex chats via `create_thread` over subagents. The user can reopen and message these chats directly.

## Choose the role and project

Use `list_projects` to resolve the saved project ID before creating a project chat.

- **Coordinator.** Default to the Agent Coordination project. Give it an outcome to plan and delegate, which can be scoped to a task or area. It owns dependencies, handoffs, and decisions across its workers. Default to `gpt-6.2-sol` with `thinking: max`, including for coordinators that also relay routine updates.
- **Worker.** Create it in the project where the work belongs so it starts with the right working directory and repo guidance. Use a project-less chat for standalone work without a project. Default to `gpt-6.2-sol` with `thinking: xhigh`. Use `medium` for simple, prescriptive work with little judgment.
- **Multiple projects.** Put one coordinator in charge of the overall outcome and create worker chats in each affected project. The coordinator plans the split and owns cross-project dependencies. Use the current coordinator if it already owns the outcome.

Honor any model or reasoning effort the user specifies for the task.

## Choose the checkout

By default, start each new Git-backed chat in its own managed worktree (`environment.type: worktree`). Separate worktrees give Bazel separate output bases for concurrent builds. When workers need to collaborate in one specific checkout, use `environment.type: local` with the saved project that points to that checkout.

## Brief and connect the chats

Give each chat a descriptive title and a brief with its scope, relevant context, expected result, and how to verify it. Keep the `codex://threads/<threadId>` link in the coordinating chat once the worker or coordinator is ready.

Route updates through the coordinator by default. When a straightforward handoff can go directly to a peer, the coordinator can specify the peer chat link and what to send in the brief. The sending chat needs explicit human authorization it can verify before calling `send_message_to_thread`. It can include the handoff in its result for the coordinator to read.
