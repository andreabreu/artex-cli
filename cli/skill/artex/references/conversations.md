# Conversations & Interaction

Read this file when messaging a task's main agent, managing standalone agent conversations, uploading attachments, or using side questions. For worker intervention, see [Tasks & Execution](tasks.md).

## Task Main Agent

```bash
artexctl tasks sessions --task 123
artexctl tasks chat --task 123 --message 'Authorized task instruction' --timeout 600
artexctl tasks stop-chat 123
artexctl tasks new-session --task 123
```

Always pass an explicit `task ID`. Main task chat is independent of planner/worker pause state—do not treat messaging a paused task as a pure read-only action. `new-session` starts a new main session segment while keeping existing task assets, goals, and graphs; pass `seg` in the chat JSON to target a historical segment.

## Standalone Agent Conversations

Fetch actual agent keys from `agents list` before creating a conversation—never assume an agent named `chat` exists.

```bash
artexctl conversations list
artexctl conversations create --agent-key AGENT_KEY --title 'Authorized project discussion'
artexctl conversations send 456 --message 'Authorized instruction' --timeout 600
artexctl conversations messages 456 --limit 100
artexctl conversations messages 456 -q since=CURSOR
artexctl conversations stop 456
```

`conversation ID` is independent of `task ID`. `send` submits asynchronously; poll `messages` for `items`, `running`, and `cursor` until the turn finishes or a blocker needs handling. An initial `messages` call without `since` returns the latest page; paginate backward with `-q before=ID` and follow updates with `since`.

Update titles/profile bindings with `conversations update/profile`, and discover batch delete or single-message details via `api list conversation`.

## Attachments

```bash
artexctl api call chat-upload -q scope=task -q id=123 --form file=@notes.txt
# For standalone conversations, use scope=session and id=<conversation ID>
```

The upload returns an `attachments` array; include it alongside `message` in the subsequent chat JSON (`tasks chat --task ID --data @message.json` or `conversations send ID --data @message.json`). Use the returned paths—never fabricate server absolute paths.

## Side Questions

Find the endpoints for task main sessions, workers, or conversations via `api list side-questions`, then inspect them with `api describe OPERATION`. POST requests require `question` and `client_request_id` (UUID recommended); keep the same ID and question when retrying a request. An existing main agent context snapshot is required, otherwise the server returns `409`.

Use GET for history, `current`, and `snapshot`; after POST, stream `side-events` by the returned request ID or stop with `cancel-side-request`. DELETE clears the parent session's side-question history. Never mix up parent session IDs and side request IDs, and never treat clearing history as a read operation.
