---
name: artex
description: Operate the ARTEX autonomous vulnerability-discovery agent platform via the artexctl CLI, supporting SSH remote tasks, sessions, assets, findings & retests, approvals, evidence, and platform configuration. Use when the user mentions ARTEX, asks about its tasks/findings, or requests actions on the platform; always follow the user's authorized targets and scope.
---

# ARTEX

Operate ARTEX tasks, sessions, assets, findings, approvals, and platform settings via `artexctl`. This skill guides external agents calling the platform; internal skills used by ARTEX's own scanning agents are managed separately via `artexctl skills`.

## Entry Point & Progressive Loading

First verify connectivity with `artexctl profile list`, then check service status with `artexctl health`. Reuse an existing profile; if connection, auth, or common flags are unclear, read the connection guide.

Load only the reference file needed for the current request (and adjacent ones for cross-cutting workflows)—do not preload everything upfront.

| Task | Reference |
| --- | --- |
| Connect to remote servers, log in, handle auth/transport errors, inspect CLI flags or other APIs | [Connection & CLI Conventions](references/connection.md) |
| Create/control tasks, monitor execution & coverage, manage scope/goals/constraints, intervene on workers, archive | [Tasks & Execution](references/tasks.md) |
| Chat with main task agent, standalone conversations, attachments, side questions | [Conversations & Interaction](references/conversations.md) |
| Inspect/triage findings, retest/deepen, traffic evidence, export reports, workspace files | [Findings, Evidence & Files](references/findings.md) |
| Query/import assets, link companies & tasks, FOFA / ScopeSentry sync | [Assets & Sync](references/assets.md) |
| Handle pending approvals, view decision history, manage global/task rules and approval judges | [Approvals & Rules](references/approvals.md) |
| Configure LLMs / agents / tools / MCP / internal skills, view logs, notifications, or updates | [Platform Administration](references/administration.md) |

## Shared Conventions

- Always respect the user's authorized targets, scope, and operational limits. Creating tasks, sending agent instructions, retesting, and deepening trigger live agent execution; read-only queries and connectivity checks do not start scans.
- Always pass explicit `task ID`, `conversation ID`, and `finding_id`; pass `--task ID` on task queries and chats so global active-task state does not shift your target.
- Check `<resource> <action> --help`, `api list KEYWORD`, and `api describe OPERATION` for exact parameters; verify complex schemas in documentation or backend source as needed.
- If an HTTP write request times out, query the current state before retrying to avoid creating duplicate tasks or messages.
