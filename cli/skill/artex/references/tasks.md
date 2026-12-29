# Tasks & Execution

Read this file when creating/controlling tasks, monitoring progress, managing goals and constraints, intervening on workers, or handling categories, templates, and archives. For task chat see [Conversations & Interaction](conversations.md); for deliverables see [Findings, Evidence & Files](findings.md).

## Creation & Lifecycle

`tasks create` immediately triggers goal decomposition and scheduling. Before creating, put the user's targets, scope, prohibited actions, and budget into `request.json`; describe exact boundaries in `description`/`goal` and place structured interception rules in `intercept_rules` rather than adding critical limits after launch.

Optional fields include `timeout_seconds`, `llm_profile_ids`, `company_ids`, `source_task_ids`, `coverage_enabled`, and `seed_first_intent`. The LLM chain is an ordered array of IDs; check the API schema for exact types of company and source task IDs.

```bash
artexctl tasks create --data @request.json
artexctl tasks get 123
artexctl stats --task 123
artexctl tasks pause 123
artexctl tasks resume 123
artexctl tasks wait 123 --wait-timeout 600
artexctl tasks llm-resolution 123
artexctl tasks llm 123 --llm-profile-id 2 --llm-profile-id 3
```

`pause` stops planner/worker execution; a paused task's main agent can still receive chat instructions. `resume` applies to paused tasks. For terminal tasks that need new goals or finding follow-ups, use the dedicated endpoints rather than treating `resume` as a generic rerun.

Terminal task states are `done` and `failed`. `tasks wait` keeps waiting on `paused`/`queued`; exit code `5` means the task failed, and `6` means wait timeout.

## Execution & Worker Intervention

```bash
artexctl tasks activity --task 123 -q session=main --limit 100
artexctl tasks events --task 123 --duration 30 -q since=0
artexctl intents list --task 123
artexctl intents message 123 456 --message 'Authorized execution constraint'
artexctl intents pause 123 456
artexctl intents resume 123 456
artexctl intents rerun 123 456
artexctl tasks rerun-blocked 123
```

`activity` accepts `session` values `main`, `plan`, or `intent:ID`. To bridge history and live events without gaps, start SSE streaming from the `snapshot_cursor` returned by `activity`. Graphs and coverage return JSON: `exploration graph --task ID`, `tasks coverage ID`, `tasks coverage-graph ID`.

Worker `message` auto-generates `request_id`; pass `--request-id` explicitly when you need idempotency tracking. `rerun` re-executes work. `intents cancel` requires `--reason`, and soft/hard delete modes are specified via JSON—confirm the target and deletion scope with the user first.

## Scope, Goals, Constraints & Organization

```bash
artexctl tasks scope 123
artexctl tasks goals 123
artexctl tasks constraints 123
artexctl tasks add-scope 123 --kind root_domain --value example.test --reason 'Authorized scope'
artexctl tasks add-goals 123 --text 'User-specified new goal'
artexctl tasks add-constraints 123 --kind deny --text 'User-specified prohibited action'
artexctl categories list
artexctl templates list
artexctl tasks archive 123
artexctl archives list
```

Adding or modifying goals may re-awaken a task; constraint changes take effect in subsequent planning. Use item sub-IDs when editing or deleting scope items, goals, or constraints.

Batch control/archiving uses `tasks control-batch/archive-batch --set 'task_ids=["123","124"]'` (control also requires `--set action=pause` or `resume`). Restore archives with `archives restore ARCHIVE_ID` (distinct from `task ID`). Batch category updates and batch archive restore/delete are discoverable via `api list`.
