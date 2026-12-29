# artex-cli

Standalone management CLI (`artexctl`) and Agent Skill for the **ARTEX** autonomous penetration testing platform.

`artexctl` connects directly to the ARTEX Go backend over HTTP/HTTPS or an automatic SSH tunnel—giving operators, CI/CD pipelines, and AI coding agents full terminal control over tasks, sessions, findings, traffic evidence, approvals, assets, and platform configuration without needing the web UI.

---

## Key Features

- **Zero Dependencies**: Built exclusively with the Python 3.10+ standard library (no `pip install` required). Builds into a single portable `zipapp` binary (`dist/artexctl`).
- **Built-in SSH Tunneling**: Pass `--ssh <host>` to automatically open and tear down a local port-forward to a remote ARTEX listener—no need to expose backend ports publicly, and immune to local `HTTP_PROXY` interference.
- **Full 266-Endpoint API Catalog**: Covers the entire backend surface (`api list`, `api describe`, `api call`), plus `api request` for calling newer or custom routes on the fly.
- **Secure Credentials & Auto-Renewal**:
  - Stores tokens with `0600` file permissions.
  - Supports `auth key-login` (signs HS256 tokens directly on the server holding `jwt.key` so the signing key never leaves the host) with automatic token renewal and single-retry recovery on key rotation.
- **Streaming & Large File Transfers**: Converts SSE event streams to clean NDJSON (`--max-events`, `--duration`, and `Last-Event-ID` / `since` resumption) and stages multipart uploads on disk.
- **Agent-Ready**: Includes an on-demand **Agent Skill** (`cli/skill/artex`) for Claude Code, Codex, ZCode, and compatible AI assistants, plus structured JSON `stdout` and `stderr`.

---

## Quick Start

```bash
git clone https://github.com/EnglandLobster/artex-cli.git
cd artex-cli

# 1. Run directly from source
python3 bin/artexctl --help

# 2. Or install locally (~/.local/bin/artexctl + ~/.agents/skills/artex)
python3 cli/install.py

# 3. Or install onto a remote server over SSH (/opt/artex-cli + /usr/local/bin/artexctl)
python3 cli/install.py --ssh myvps
```

> **Note:** Make sure `~/.local/bin` is in your `PATH` when installing locally. This repository only installs the standalone client and Agent Skill—it does not deploy or modify the ARTEX backend itself (see [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)).

### Connect & Authenticate

```bash
# Configure a profile over SSH (or pass --url https://your-artex-host directly)
artexctl profile set myvps --ssh myvps --url http://127.0.0.1:8787
artexctl --profile myvps auth login
artexctl profile use myvps

# Verify connectivity
artexctl health
artexctl tasks list
```

For automated/admin workflows on a host where you have filesystem access to `jwt.key`:

```bash
artexctl --profile myvps auth key-login --key-file /opt/artex/jwt.key
```

---

## Common Workflows

### Tasks & Execution
```bash
artexctl tasks create --data @authorized-task.json
artexctl tasks get 123
artexctl tasks events --task 123 --duration 30 -q since=0
artexctl tasks wait 123 --wait-timeout 600
artexctl tasks pause 123
artexctl tasks resume 123
artexctl tasks report --task 123 -o report.md
```

### Findings, Retests & Evidence
```bash
artexctl findings list --task 123 --severity high
artexctl findings get 789
artexctl findings retest 789 --notes 'Patched build v1.2.3; verify within authorized scope'
artexctl findings export --task 123 --export-format md-zip -o evidence.zip
```

### Approvals & Workspace
```bash
artexctl approvals pending
artexctl approvals get 42
artexctl approvals allow 42   # or: artexctl approvals deny 42

artexctl workspace list -q path=tasks/123
artexctl workspace upload -q path=tasks/123 -F file=@notes.txt
artexctl workspace download -q path=tasks/123/report.md -o report.md
```

### Generic API Discovery
```bash
artexctl api list findings
artexctl api describe get-finding
artexctl api call get-finding --path id=789
artexctl api request GET /api/tasks
```

---

## Agent Skill

Running `python3 cli/install.py` automatically installs [`cli/skill/artex`](cli/skill/artex/SKILL.md) into `~/.agents/skills/artex` (or the corresponding remote directory with `--ssh`).

The skill uses progressive loading: [`SKILL.md`](cli/skill/artex/SKILL.md) routes the agent to focused reference guides—covering connection/auth, tasks, conversations, findings/evidence, assets/sync, approvals/rules, and platform administration—only when needed.

---

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Transport or local I/O error |
| `2` | Invalid arguments or input |
| `3` | Authentication failure |
| `4` | HTTP API error |
| `5` | Task reached terminal `failed` state |
| `6` | Wait timeout (`tasks wait`) |
| `130` | Interrupted by user (`Ctrl-C`) |

---

## Documentation

- [`cli/README.md`](cli/README.md) — Detailed installation, authentication, I/O flags, streaming, and maintenance guide
- [`cli/CAPABILITIES.md`](cli/CAPABILITIES.md) — Full UI-to-CLI capability mapping
- [`cli/acceptance.json`](cli/acceptance.json) — Acceptance test records against a live backend
- [`CHANGELOG.md`](CHANGELOG.md) — Release history

---

## Development & Testing

```bash
# Run the unit test suite (uses local HTTP fixtures; does not hit a live backend)
python3 -m unittest discover -s cli/tests -v

# Build the standalone zipapp binary
python3 cli/build.py
dist/artexctl --version
```

### Regenerating the API Catalog

`cli/generate_catalog.py` regenerates `cli/artex_cli/catalog.json` from the ARTEX backend Go source tree:

```bash
python3 cli/generate_catalog.py --root ../ARTEX          # Regenerate catalog
python3 cli/generate_catalog.py --root ../ARTEX --check  # Verify catalog is up to date
```

---

## Authorized Use Notice

This tool is intended strictly for authorized security assessments and administration of your own ARTEX deployments. Operations such as creating tasks, retesting findings, deepening investigations, or sending agent instructions execute live tasks—always ensure targets and scope are explicitly authorized.

## License

[AGPL-3.0](LICENSE), matching the upstream ARTEX project.
