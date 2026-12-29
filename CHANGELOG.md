# Changelog

## 0.1.1 - 2026-10-30

- Fixed `findings list` filtering bug: automatically sets `limit` when filtering with `--task`, `--severity`, `--status`, or `-q` without explicit pagination, ensuring the backend's filtered pagination branch is triggered; previously such requests silently fell back to an unfiltered full summary list.
- Standalone repository support: `generate_catalog.py` now displays a clear message when the backend source tree is missing, and `install.py` and tests skip catalog validation in standalone checkouts; added `--root` to `generate_catalog.py` to support regenerating the API catalog across repositories.

## 0.1.0 - 2026-10-20

- Initial public release: `artexctl` CLI, Agent Skill, test suite, and installer.
