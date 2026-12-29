# artex-cli

> Standalone management CLI (`artexctl`) and Agent Skill for the **ARTEX** autonomous penetration testing platform.

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![Dependencies: Zero](https://img.shields.io/badge/dependencies-zero-brightgreen)
![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-orange)

`artexctl` gives operators, CI/CD pipelines, and AI coding agents full terminal control over an **ARTEX** instance ([BaaRai/ARTEX](https://github.com/BaaRai/ARTEX))—without needing the web UI or exposing backend ports publicly.

---

## Architecture

```mermaid
flowchart LR
    U["Operator / CI / AI Agent"] -->|"artexctl + Agent Skill"| CLI["artexctl (Python 3.10+ stdlib)"]
    CLI -->|"Direct HTTPS"| API["ARTEX Go Backend (:8787)"]
    CLI -->|"Auto SSH Tunnel (--ssh)"| SSH["SSH Host"] -->|"127.0.0.1:8787"| API
    API --> DB[("PostgreSQL")]
    API --> W["Planner & Worker Agents"]
```

- **Zero external dependencies**: Runs on the Python 3.10+ standard library and builds into a single portable zipapp (`dist/artexctl`).
- **Built-in SSH tunneling**: `--ssh <host>` opens and cleans up a temporary local port-forward automatically, bypassing `HTTP_PROXY` interference.
- **266-endpoint API catalog**: Covers the full backend surface (`api list`, `api describe`, `api call`), plus `api request` for calling newer routes directly.
- **Secure credentials & auto-renewal**: Stores tokens with `0600` permissions. `auth key-login` signs HS256 tokens directly on the server holding `jwt.key` (the key never leaves the host) with automatic renewal.
- **Streaming & file transfers**: Converts SSE streams into clean NDJSON (`--max-events`, `--duration`, `since` / `Last-Event-ID`) and stages multipart uploads on disk.

---

## Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/andreabreu/artex-cli.git
cd artex-cli

# Option A: Run directly from source
python3 bin/artexctl --help

# Option B: Install locally (~/.local/bin/artexctl + ~/.agents/skills/artex)
python3 cli/install.py

# Option C: Install onto a remote server over SSH (/opt/artex-cli + /usr/local/bin/artexctl)
python3 cli/install.py --ssh myvps
```

> Make sure `~/.local/bin` is in your `PATH` when installing locally. This repository only installs the client and Agent Skill—the backend itself is deployed via [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX).

### 2. Connect & Authenticate

```bash
# Configure a profile over SSH (or pass --url https://your-artex-host directly)
artexctl profile set myvps --ssh myvps --url http://127.0.0.1:8787
artexctl --profile myvps auth login
artexctl profile use myvps

# Verify connectivity
artexctl health
artexctl tasks list
```

For headless/admin automation on a host with filesystem access to `jwt.key`:

```bash
artexctl --profile myvps auth key-login --key-file /opt/artex/jwt.key
```

---

## Common Workflows

```bash
# Tasks & live execution
artexctl tasks create --data @authorized-task.json
artexctl tasks events --task 123 --duration 30 -q since=0
artexctl tasks wait 123 --wait-timeout 600
artexctl tasks report --task 123 -o report.md

# Findings, retests & evidence bundles
artexctl findings list --task 123 --severity high
artexctl findings retest 789 --notes 'Patched build v1.2.3; verify within authorized scope'
artexctl findings export --task 123 --export-format md-zip -o evidence.zip

# Approvals & workspace files
artexctl approvals pending
artexctl approvals allow 42   # or: artexctl approvals deny 42
artexctl workspace upload -q path=tasks/123 -F file=@notes.txt
artexctl workspace download -q path=tasks/123/report.md -o report.md

# Generic API discovery
artexctl api list findings
artexctl api describe get-finding
artexctl api call get-finding --path id=789
artexctl api request GET /api/tasks
```

---

## Agent Skill

`python3 cli/install.py` installs [`cli/skill/artex`](cli/skill/artex/SKILL.md) into `~/.agents/skills/artex` (or the remote skill directory with `--ssh`).

```mermaid
flowchart TD
    Entry["SKILL.md (Entry & Routing)"] --> Conn["connection.md (Auth, SSH, Flags)"]
    Entry --> Tasks["tasks.md (Lifecycle & Workers)"]
    Entry --> Conv["conversations.md (Chat & Side Questions)"]
    Entry --> Find["findings.md (Triage, Retests, Evidence)"]
    Entry --> Assets["assets.md (Assets, FOFA, ScopeSentry)"]
    Entry --> Appr["approvals.md (Approvals & Rules)"]
    Entry --> Admin["administration.md (LLMs, Tools, MCP, Logs)"]
```

Reference guides are loaded on demand so AI agents only pull in context relevant to the active task.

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

## Development & Testing

```bash
# Run unit tests (uses local HTTP fixtures; does not hit a live backend)
python3 -m unittest discover -s cli/tests -v

# Build standalone portable zipapp
python3 cli/build.py
dist/artexctl --version

# Regenerate API catalog from the ARTEX Go backend source
python3 cli/generate_catalog.py --root ../artex
python3 cli/generate_catalog.py --root ../artex --check
```

---

## Documentation

- [`cli/README.md`](cli/README.md) — Detailed installation, authentication, I/O flags, streaming, and maintenance guide
- [`cli/CAPABILITIES.md`](cli/CAPABILITIES.md) — Full UI-to-CLI capability mapping
- [`cli/acceptance.json`](cli/acceptance.json) — Acceptance test records against a live backend
- [`CHANGELOG.md`](CHANGELOG.md) — Release history

---

## Authorized Use Notice

This tool is intended strictly for authorized security assessments and administration of your own ARTEX deployments. Operations such as creating tasks, retesting findings, deepening investigations, or sending agent instructions execute live tasks—always ensure targets and scope are explicitly authorized.

## License

[AGPL-3.0](LICENSE), matching the upstream ARTEX project.
