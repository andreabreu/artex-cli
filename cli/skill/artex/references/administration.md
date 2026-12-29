# Platform Administration

Read this file when managing LLMs, agents, tools, MCP, internal platform skills, system settings, logs, notifications, or updates. For connection/auth issues see [Connection & CLI Conventions](connection.md); for operational rules see [Approvals & Rules](approvals.md).

## LLMs & Agents

```bash
artexctl llm profiles
artexctl llm save-profile --data @llm-profile.json
artexctl llm activate --set id=2
artexctl llm pool
artexctl llm retry-policy
artexctl agents list
artexctl agents get AGENT_KEY
```

Task-level model chains use `tasks llm TASK_ID`, distinct from global `activate`. Leaving the API key blank when updating a profile preserves the existing key; pass credentials via JSON file or stdin. `llm test/models` actually queries the configured provider; `pool reset` clears circuit-breaker state and should be used for specific failures.

Agent `config/prompt/wrapup`, prompt versions, and variables have dedicated subcommands; read the current config before writing target fields. Discover trigger and visibility operations via `api list trigger` / `api list visibility`.

## Tools, MCP & Internal Skills

```bash
artexctl tools list
artexctl mcp list
artexctl mcp tools 2
artexctl skills list
artexctl skills files example
artexctl skills read example references/notes.md
artexctl skills write example references/notes.md --content-file notes.md
artexctl skills upload --form file=@example.zip
artexctl skills usage example
artexctl skills missing
```

`tools update/reset` and `custom-tools create/update/delete/test` manage platform tools; `test` executes the tool for real. Save MCP configs via `mcp create --data @mcp.json`, supplying connection type, URL/command, and headers per the schema; refresh with `mcp refresh ID`.

`artexctl skills` manages internal skills used by backend scanning agents—it does not update this local or remote client skill. Uploaded ZIPs must contain a `SKILL.md` with `name`/`description` frontmatter; overwriting an existing skill requires `-q overwrite=true`. Skill `meta` updates `description`, `license`, `compatibility`, and `mcps`; subdirectories and visibility endpoints are in the API catalog.

## Settings, Notifications & Updates

```bash
artexctl settings get
artexctl settings set --data @settings-patch.json
artexctl notify list
artexctl notify deliveries
artexctl update check
```

`settings` accepts partial-update JSON. Manage notification channels with `notify create/update/delete`; `test/retry` sends real messages—run only when authorized by the user. `update apply/rollback` replaces the binary and restarts the backend, so account for any running tasks first. Do not run these actions during read-only status checks.

## Observability

```bash
artexctl stats
artexctl tokens usage
artexctl logs history
artexctl logs follow --duration 15
artexctl commands list --task 123 --size 50
artexctl commands stats --task 123
artexctl llm-records list --task 123 --size 50
artexctl audit --task 123
```

Per-model token breakdowns, full LLM records, and traffic blobs are queryable via the API catalog. Logs and full records may contain task data—scope queries to what is needed. Graphs, coverage maps, and dashboards return JSON data; the CLI does not replicate browser layouts, themes, or sidebar preferences.
