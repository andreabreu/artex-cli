# Approvals & Rules

Read this file when handling pending approvals, reviewing decision/execution history, maintaining global or task rules, or configuring approval judges.

## Single Approvals

```bash
artexctl approvals pending
artexctl approvals get 42
artexctl approvals allow 42
artexctl approvals deny 42
artexctl approvals history --page 1 --size 20
artexctl approvals detail 42
artexctl approvals execution 42
```

Before deciding, inspect the actual action, target, context, and expected effect, then choose `allow` or `deny` according to user authorization; never bulk-approve unknown operations. Use `pending` IDs and `history` IDs as returned by their respective endpoints.

If an approval was already handled, the server may return `409`—re-read the current state instead of forcing a retry. Read the decision and execution outcome separately: `allow` only permits execution; check `execution` or task activity for the actual result.

## Rules & Judges

```bash
artexctl rules list
artexctl asset-rules list
artexctl tasks intercept-rules 123
artexctl api list intercept
```

`rules` are global operation interception rules, `asset-rules` are global asset allow/deny rules, and `tasks intercept-rules` apply to a single task. Confirm the scope the user wants to modify before calling `create/update/delete` or `toggle`. Use JSON for complex matching conditions, and never replace one-off approvals with broad global rules.

Discover tool approval scopes, judge LLM settings, and usage via `api list intercept`, then confirm method, path, and fields with `api describe`. Modifying rules or judges affects future approvals; verify changes by reading back the config and existing records rather than running extra target tests.
