# Findings, Evidence & Files

Read this file when inspecting/triaging findings, retesting, deepening, reviewing traffic evidence, exporting reports, or managing workspace files.

## Inspection, Triage & Retests

```bash
artexctl findings list --task 123 --status confirmed --severity high
artexctl findings get 789
artexctl findings lineage 789
artexctl findings update 789 --status fixed
artexctl findings retest 789 --notes 'Patched version, test conditions, and scope'
artexctl findings retests 789
```

Updates, retests, deepening, and targeted exports use the standalone `finding_id`—do not confuse it with an exploration graph node ID. `retest` launches an isolated agent and `deepen` spawns a follow-up task; both must stay within the user's authorized targets and scope.

Read the retest verdict and execution status separately: verdicts (`reproduced`, `fixed`, `inconclusive`) are distinct from execution states (`running`, `failed`). When a retest completes as `fixed`, upstream updates the finding status while preserving original evidence. Retest history is not yet bundled into upstream reports/archives—read and save it separately if needed for delivery.

## Traffic Evidence & Exports

```bash
artexctl findings traffic 789
artexctl traffic get -q id=TRAFFIC_ID
artexctl findings export --task 123 --export-format md-zip --output evidence.zip
artexctl findings export -q scope=selected -q ids=789,790 --export-format json -o findings.json
artexctl tasks report --task 123 --output report.md
```

`findings export` defaults to filtered export; `scope=all` exports everything, and `scope=selected` pairs with comma-separated finding IDs. Formats include `md-single`, `md-zip`, `csv`, and `json` (`md-zip` includes evidence bundles). `tasks report` outputs the task Markdown report.

Bind traffic with `findings bind-traffic ID --data @binding.json`; inspect binding details, bodies, edits, ordering, and unlinking via `api list traffic`. Traffic exchange IDs, `binding_id`, and `finding_id` are distinct.

## Workspace Files

```bash
artexctl workspace list -q path=tasks/123
artexctl workspace read -q path=tasks/123/notes.txt
artexctl workspace write --set path=tasks/123/notes.txt --content-file notes.txt
artexctl workspace upload -q path=tasks/123 --form file=@notes.txt
artexctl workspace download -q path=tasks/123/report.md --output report.md
```

Confirm actual paths from `workspace list` instead of assuming every task lives in the example path. `upload` requires an existing target directory (create one with `workspace mkdir --set path=REL`). All `path` values are resolved inside the server workspace; use `download` for binary and large files.

For internal platform skill files, see [Platform Administration](administration.md). Clearing all traffic and deleting directories permanently remove data—act only on user-specified targets and verify downloaded files according to their intended use.
