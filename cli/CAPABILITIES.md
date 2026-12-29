# UI → CLI Capability Mapping

The CLI connects to the same backend endpoints used by the web UI. The current source catalog includes 345 APIs, all listed via `artexctl api list`; common workflows also have dedicated resource commands below. `api call` invokes endpoints by operation name, and `api request METHOD /api/path` can call remote extensions directly.

| UI Capability | Common Commands | Other Endpoints & Semantics |
| --- | --- | --- |
| Dashboard, health, stats | `health`, `stats --task ID`, `tokens usage/daily/conversations` | Per-model and per-conversation token breakdowns are available in the API catalog |
| Task list & lifecycle | `tasks list/create/get/update/delete/pause/resume/wait` | `create` schedules immediately; batch control and archives have dedicated commands; delete options follow API JSON |
| Categories, templates, archives | `categories`, `templates`, `archives` | Batch category updates and batch archive restore/delete are available via the API catalog |
| Scope, goals & constraints | `tasks scope/add-scope/remove-scope`, `goals/add-goals/update-goals/remove-goals`, `constraints/add-constraints/update-constraints/remove-constraints` | Adding/modifying goals may re-awaken a task |
| Task assets & LLM chain | `tasks asset-refs/add-assets/remove-assets/llm/llm-resolution` | Parent task, linked companies, and timeout can be set in the creation JSON |
| Execution & exploration graph | `intents list/pause/resume/cancel/rerun/message`, `tasks activity/events/sessions`, `exploration graph/nodes/frontier` | Returns graph structures and events (no browser rendering); `worker message` auto-generates `request_id` |
| Human-in-the-loop task chat | `tasks chat --task ID`, `tasks stop-chat/new-session` | Upload attachments via `api call chat-upload`, then pass the returned `attachments` in the message JSON |
| Standalone agent sessions | `conversations list/create/send/messages/stop/update/profile/delete` | `send` is async; `messages` returns `running`/cursor; message details and batch delete are in the API catalog |
| Side questions | `api list side-questions` | Full coverage for task, worker, and conversation list/create/clear, events, and cancel |
| Findings, triage, retest, deepen | `findings list/get/update/delete/stats/groups/asset-tree/lineage/retest/retests/deepen` | Uses `finding_id`; `retest` runs an isolated agent, `deepen` spawns a follow-up task |
| Reports & evidence export | `tasks report`, `findings export --export-format md-single/md-zip/csv/json` | Supports filtered, all, or selected IDs; `md-zip` includes traffic evidence; retest history must be read separately |
| Traffic binding & ordering | `findings traffic/bind-traffic`, plus `api list traffic` | Details, body, edit, unlink, and ordering are all callable |
| Assets & companies | `assets list/create/delete/counts`, `companies list/create/get/delete/scope/reattribute` | Complex asset graph queries use `-q dsl=...`; `assets delete` is a collection endpoint |
| Traffic capture & tool logs | `traffic list/hosts/get/blob/delete/delete-all`, `commands list/stats`, `llm-records list/get` | `delete-all` and LLM record deletion permanently delete data |
| Workspace | `workspace list/read/write/mkdir/delete/upload/download` | Repeat `-F file=@PATH` for uploads; downloads raw binary; paths are resolved inside the server workspace |
| Agent config & prompts | `agents list/create/get/update/delete/config/prompt/reset-prompt/wrapup/prompts/variables/visibility` | Timeout wrapup, previews, visibility writes, and triggers can be discovered via the API catalog |
| Built-in & custom tools | `tools list/update/reset`, `custom-tools create/update/delete/test` | `test` actually executes the tool (not just a connectivity check) |
| MCP | `mcp list/create/delete/tools/refresh` | Connection type, URL/command, headers, etc. are passed via JSON in `create/save` |
| Internal ARTEX skills | `skills list/create/delete/files/read/write/meta/upload/usage/missing` | Supports ZIP upload, subdirectories, file deletion, and visibility; distinct from this client's agent skill |
| LLM config & failover | `llm get/set/test/models/profiles/save-profile/delete-profile/activate/pool/reset-pool/retry-policy/set-retry-policy` | API keys are passed via file/stdin JSON; `test/models` queries the configured provider |
| Approvals & rules | `approvals pending/get/allow/deny/history/detail/execution`, `rules`, `asset-rules` | Task rules, global judge, tool approval settings, and usage can be managed via the API catalog |
| FOFA / ScopeSentry | `sync fofa-config/fofa-set/fofa-quota/fofa-preview/fofa-import/status/datasource/projects/tasks/run` | Reuses existing data sources; `preview/import` may consume third-party quota |
| Settings, notifications & updates | `settings get/set`, `notify list/create/update/delete/test/deliveries/retry`, `update check/apply/rollback/stream` | `notify test` sends real messages; `apply/rollback` restarts the backend; full JSON matches the UI |
| Backend logs & audit | `logs list/history/follow`, `audit --task ID` | SSE NDJSON; supports bounded reads via `--duration` / `--max-events` |
| Auth & remote connection | `auth status/init/login/change-password/key-login/logout`, `profile list/set/use/delete` | JWT, HTTPS, temporary SSH forwarding, `0600` credential file; `key-login` auto-renews by default with one retry on auth rejection |

The CLI does not replicate UI graph layouts, color themes, sidebar preferences, or browser download dialogs. The underlying data, read/write operations, and exports remain available as commands. Unimplemented backend features (such as empty `gc` stubs) preserve their existing backend behavior.

The API catalog reflects this repository's target source tree, not necessarily an identical remote version. On remote `404` responses, check `health` for the server version and endpoint availability; never treat an unknown endpoint error as an empty success.
