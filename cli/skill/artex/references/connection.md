# Connection, Auth & CLI Conventions

Read this file for connection setup, authentication failures, I/O conventions, generic API calls, or transport issues.

## Local & Remote Servers

If a `myvps` profile already exists, run `artexctl --profile myvps health`. First-time setup:

```bash
artexctl profile set myvps --ssh myvps --url http://127.0.0.1:8787
artexctl --profile myvps auth login
artexctl profile use myvps
```

With `--ssh`, `--url` refers to the remote HTTP listener; SSH mode automatically creates and cleans up temporary local port forwarding, and HTTP requests bypass the caller's `HTTP_PROXY`. For direct connections, use an HTTPS URL.

If `artexctl` is not in `PATH`, try `~/.local/bin/artexctl`. You can also run `ssh myvps artexctl health` directly on the remote host using its own profile and credentials.

## Authentication

`auth status` checks whether the admin password is initialized; use `auth init` on fresh deployments and `auth login` on existing ones. Pass passwords via interactive prompt or `--password-stdin`, never as CLI arguments.

When you have server filesystem access and choose key-based login:

```bash
artexctl --profile myvps auth key-login --key-file /opt/artex/jwt.key
# Or directly on the remote host
ssh myvps artexctl auth key-login --key-file /opt/artex/jwt.key
```

`key-login` saves the renewal method (key path and TTL) by default for automatic renewal. Tokens default to a 1-day TTL; before each protected request, the CLI renews if expiring within 10% of TTL (up to 5 minutes), expired, or missing. If password rotation triggers a pre-execution `401` from the backend, it renews and retries once; concurrent calls share the renewal result. Profiles saved by older CLI versions need one `key-login` with the new version to record renewal metadata.

`key-login` signs tokens on the machine holding the key—the signing key never leaves the server. Never read or print signing keys or tokens from config. The CLI validates a protected endpoint before saving a new token and reports explicit connection or auth errors if renewal fails. `--no-auto-renew` saves only the current token; password login, logout, or changing a profile's URL clears auto-renewal. Explicit `ARTEX_TOKEN` or `Authorization` headers always take precedence.

Config defaults to `~/.config/artex/config.json` (override with `ARTEX_CLI_CONFIG`); select profiles with `--profile` / `ARTEX_PROFILE`. Connection precedence: CLI flags > `ARTEX_URL` / `ARTEX_SSH` > profile. Credentials use `ARTEX_TOKEN` or the profile token. Inspect redacted status with `profile list`; `auth logout` clears the saved token and auto-renewal metadata for the active profile.

## Flags & API Discovery

- Filters: `--query KEY=VALUE` (`-q`, repeatable); overrides shortcut filter flags.
- JSON payloads: `--data @request.json` or `--data -` (stdin); set top-level fields with `--set KEY=VALUE` (`-s`). Valid JSON values preserve numbers, arrays, and booleans; force numeric strings with `--set 'value="123"'`.
- Files: `--output PATH` for downloads/exports; `--form file=@PATH` (repeatable) for uploads; `--content-file PATH` reads a UTF-8 file into JSON `content`.
- Preview: `--dry-run` builds the request without connecting or writing. Never print request previews containing credentials to shared logs.
- Other APIs: `api list KEYWORD` → `api describe OPERATION` → `api call OPERATION --path id=123`. Field hints come from handlers, so verify complex nested objects against the schema; call new remote endpoints via `api request METHOD /api/path`.

## Output & Recovery

`stdout` defaults to JSON (`--format pretty` for indented output); reports output Markdown directly, and binary downloads use `--output PATH` or `--output -`. Regular errors emit JSON on `stderr`; argument parsing errors come from `argparse`.

SSE streams emit NDJSON preserving `event`/`id`/`data`. Bound reads with `--duration SECONDS` or `--max-events N`. After a disconnect, resume activity streams with `-q since=ID` or `-H Last-Event-ID=ID` using the last event ID. Except for one auto-renewal retry on pre-execution auth `401`, HTTP requests do not auto-retry and SSE does not auto-reconnect; after a write timeout, query state before retrying (reads are safe to retry).

`--timeout` is the socket timeout (default `60`s; use `600` for long chats). Exit codes: `0` success, `1` transport/I/O error, `2` input error, `3` auth failure, `4` HTTP API error, `5` task ended in `failed`, `6` wait timeout, `130` user interrupt. On `404`, check `health` for server version and endpoint availability—never turn an error into an empty success.
