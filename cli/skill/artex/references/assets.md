# Assets & Sync

Read this file when querying/importing assets, managing company asset scopes, linking task assets, or syncing from FOFA or ScopeSentry. For task-level scope, goals, and constraints, see [Tasks & Execution](tasks.md).

## Assets & Companies

```bash
artexctl assets counts
artexctl assets list --limit 50 -q offset=0
artexctl assets list -q task_id=123 --limit 50
artexctl companies list
artexctl companies get 42
artexctl tasks asset-refs 123
artexctl tasks add-assets 123 --set 'asset_ids=[101,102]' --set source_summary='User-selected existing assets'
```

Asset endpoints filter by `task_id`, not the generic `--task` parameter. Paginate using the returned `total` and `offset`; for complex queries use `-q dsl=EXPRESSION` per the platform's supported DSL syntax.

Create/import assets with `assets create --data @assets.json`, and manage companies/scopes with `companies create/scope --data @request.json`. `companies reattribute` updates asset ownership across company scopes.

Asset deletion is a collection endpoint: `assets delete --set 'ids=[101,102]'`. Unlinking assets from a task uses `tasks remove-assets TASK_ID ASSET_ID`—choose the operation matching the user's intent.

## FOFA

```bash
artexctl sync fofa-config
artexctl sync fofa-quota
artexctl sync fofa-preview --data @fofa-query.json
artexctl sync fofa-import --data @fofa-import.json
```

Reuse existing settings, or update with `sync fofa-set --data @config.json`. `preview` and `import` query third-party APIs and may consume quota. Verify fields like `query`, `size`, `create_company`, and `company_name` via `api describe fofa-import` before importing, and keep queries within the user-requested scope.

## ScopeSentry

```bash
artexctl sync status
artexctl sync projects
artexctl sync tasks
artexctl sync run --data @sync-request.json
```

Select `targets` from the returned project/task lists and specify fields such as `asset_types` and `dimension`. Configure connections via `sync datasource --data @datasource.json`, passing API keys via local file or stdin—never print them to shared logs. Verify synced assets and company ownership from ARTEX's response.
