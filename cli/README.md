# ARTEX CLI + Agent Skill

`artexctl` is a standalone client for the ARTEX Go backend. It runs on Python 3.10+ with zero `pip` dependencies and reuses the web UI's business logic, authentication, approvals, and audit trails over the HTTP API. The backend itself is still started and managed by the main `artex` service.

## Installation & Connection

```bash
# Run directly from source
python3 bin/artexctl --help

# Local install: ~/.local/bin/artexctl + ~/.agents/skills/artex
python3 cli/install.py

# Remote install: /opt/artex-cli/artexctl + /usr/local/bin/artexctl + remote skill
python3 cli/install.py --ssh myvps

# Connect from local machine to a remote backend over SSH
artexctl profile set myvps --ssh myvps --url http://127.0.0.1:8787
artexctl --profile myvps auth login
artexctl profile use myvps
artexctl tasks list
```

Ensure `~/.local/bin` is in your `PATH`, or invoke the binary by its full path. A standalone zipapp can be built to `dist/artexctl` via `python3 cli/build.py` and copied to any host with Python 3.10+. The installer only touches the standalone client directory, symlink, and skill directory—it aborts if it encounters a non-managed file at the same path and never overwrites the backend.

On the remote host itself, you can also run `ssh myvps artexctl tasks list`; local and remote configs remain independent. HTTP, SSE, and file transfers all work over the SSH tunnel without exposing extra public ports. In `--ssh` mode, `--url` refers to the remote HTTP listener; for direct connections, use an HTTPS URL.

Use `auth init` only on fresh deployments to set the initial password; use `auth login` on existing deployments. Pass non-interactive passwords via stdin rather than command-line arguments: `artexctl auth login --password-stdin`. Operators with server filesystem access can also authenticate with the backend signing key:

```bash
artexctl --profile myvps auth key-login --key-file /opt/artex/jwt.key
# Or directly on the remote host
ssh myvps artexctl auth key-login --key-file /opt/artex/jwt.key
```

`key-login` is an administrator login method: it signs an HS256 token on the machine where the key resides and returns only the time-limited token—the signing key never leaves the server. Tokens default to a 1-day TTL (`--ttl` accepts `60`–`604800` seconds). The CLI verifies a protected endpoint before saving the token and renewal metadata (key path and TTL) with `0600` permissions, without storing passwords or signing keys.

`key-login` enables automatic renewal by default: subsequent CLI requests renew the token before expiration (within 10% of TTL, up to 5 minutes early) or recover if the token is missing or expired. If a password change rotates the backend key and triggers an auth `401` before business execution, the CLI renews and retries once; concurrent calls share the renewal result. Renewal uses the active profile's original login method on the local or SSH host. SSH or key-read errors fail immediately. Pass `--no-auto-renew` to save only the current token; password login, logout, or changing a profile's connection URL clears auto-renewal settings. Explicit `ARTEX_TOKEN` or `Authorization` headers always take precedence.

Config file path: `$ARTEX_CLI_CONFIG` (defaults to `$XDG_CONFIG_HOME/artex/config.json`, usually `~/.config/artex/config.json`). Connection precedence: CLI flags > `ARTEX_URL` / `ARTEX_SSH` > profile. Credentials use `ARTEX_TOKEN` or the profile token; changing a profile's URL drops old credentials. Select profiles with `ARTEX_PROFILE` or `--profile`, and set the default with `profile use`. `profile list` redacts tokens; `auth logout` clears the saved token for that profile.

## Common Operations

```bash
artexctl health
artexctl stats
artexctl tasks create --data @authorized-task.json  # Immediately triggers scheduling
artexctl tasks get 123
artexctl tasks pause 123
artexctl tasks resume 123
artexctl tasks chat --task 123 --message 'Authorized task instruction' --timeout 600
artexctl intents message 123 456 --message 'Authorized execution constraint'
artexctl tasks events --task 123 --duration 30 -q since=0
artexctl tasks wait 123 --wait-timeout 600
artexctl findings list --task 123 --severity high
artexctl findings retest 789 --notes 'Patched version and retest conditions'
artexctl findings export --task 123 --export-format md-zip -o evidence.zip
artexctl tasks report --task 123 -o report.md
artexctl approvals pending
artexctl approvals get 42
artexctl approvals deny 42
artexctl workspace upload -q path=tasks/123 -F file=@notes.txt
artexctl workspace download -q path=tasks/123/report.md -o report.md
```

Example authorized task JSON (targets and boundaries supplied by the operator):

```json
{
  "name": "Authorized Project",
  "description": "Authorized targets, asset scope, and prohibited actions",
  "goal": "Specific testing objective and stop conditions",
  "timeout_seconds": 600,
  "llm_profile_ids": [2],
  "seed_first_intent": false,
  "intercept_rules": []
}
```

Commands such as `tasks create`, `findings deepen/retest`, and sending agent messages execute live agent work; the CLI test suite uses local fixtures and never launches scans against real targets.

See [CAPABILITIES.md](CAPABILITIES.md) for the full capability mapping and [SKILL.md](skill/artex/SKILL.md) for the agent workflow guide.

## API, Input & Output Reference

```bash
artexctl api list findings
artexctl api describe get-finding
artexctl api call get-finding --path id=789
artexctl api request GET /api/tasks
artexctl tasks create --description 'Test description' --goal 'Test goal' --dry-run
artexctl tasks control-batch --set 'task_ids=["123","124"]' --set action=pause
artexctl skills write demo references/notes.md --content-file notes.md
```

By default, `stdout` emits a single JSON value; use `--format pretty` for indented JSON or `--format raw` for raw output. Reports default to Markdown; binary downloads use `--output PATH` (written atomically via a temporary file) or `--output -`. Errors are written as JSON to `stderr`, keeping normal responses clean.

Use `-q KEY=VALUE` for query parameters (repeatable; overrides shortcut filter flags). Pass complex JSON payloads with `-d @file.json` or `-d -`, and set top-level fields with `-s KEY=VALUE` (valid JSON values parse as numbers, arrays, booleans, or `null`; everything else stays a string). To force a numeric string, use `--set 'value="123"'` or a JSON file. `--content-file` reads a UTF-8 file into the JSON `content` field. `-F file=@PATH` supports repeatable file uploads staged on disk to avoid buffering large files in memory; `--body-file` sends raw request bodies.

SSE streams are automatically converted to NDJSON (preserving `event`, `id`, and `data`), supporting `--max-events` and `--duration`, and cleaning up SSH tunnels on `Ctrl-C` or completion. Disconnected streams do not auto-reconnect; resume activity streams using `-q since=ID` or `-H Last-Event-ID=ID` with the last received event ID. `--timeout` sets the socket timeout (default `60` seconds; increase for long chats), while `tasks wait --wait-timeout` sets the total polling deadline.

Only explicit pre-execution auth rejections trigger automatic token renewal and a single retry; timeouts, transport failures, and other HTTP errors are never retried automatically. If a write operation times out, query the state before retrying to avoid duplicate tasks or messages. Conversation `send` calls return asynchronously—poll `messages` for `running` and `cursor`. `tasks wait` monitors task status only and keeps waiting while `paused` or `queued`.

Exit codes: `0` success; `1` transport/local I/O error; `2` argument or input error; `3` authentication failure; `4` HTTP API error; `5` task ended in `failed`; `6` wait timeout; `130` user interrupt. Argument parsing errors are printed to `stderr` by `argparse`.

## Verification & Maintenance

```bash
python3 -m unittest discover -s cli/tests -v
python3 cli/generate_catalog.py --check
python3 cli/build.py
dist/artexctl --version
```

The API catalog is generated from backend route registrations, including two dynamic route groups (side questions and finding traffic evidence). After adding backend endpoints, run `python3 cli/generate_catalog.py` and review the diff; new dynamic registration patterns require updating the generator. Tests verify that common commands map to registered endpoints and cover the HTTP client, authentication, binary/multipart transfers, SSE streaming, and failure exit codes.

Field hints in `api describe` are extracted from local handler code as a quick lookup aid, not a full request schema; consult the backend source for named request types, shared query parsers, and nested objects. If a remote server exposes newer endpoints, call them immediately with `api request` until the catalog is regenerated.
