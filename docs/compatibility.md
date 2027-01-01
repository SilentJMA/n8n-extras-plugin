# Compatibility and impact

> **The plugin is designed to sit alongside n8n releases without affecting them.** It adds code in new
> files, owns its own database tables, can be switched off feature by feature or as a whole, and makes
> no outbound network calls. This page says exactly what it touches, so you can judge the impact
> yourself.

## What is added and what is edited

| | Count | Notes |
| --- | --- | --- |
| New files | 61 | Backend module, frontend module (including the visual Data Mapper), one migration, the seam registries, tests. Nothing in n8n is overwritten. |
| Existing n8n files edited | 30 | Small, generic seams plus tests. See [architecture](architecture.md#the-seams). |
| Lines of registration added by script | 7 files | Module names, alias, manifest. Written by `scripts/register-module.mjs`, by anchor. |
| n8n database tables altered | **0** | The plugin creates three of its own tables. |
| Outbound network calls | **0** | Everything is n8n's own REST API on the same instance. |

## Database

The plugin adds one migration that creates `extras_workflow_pause`, `extras_execution_actor` and
`extras_setting`. It does not add a column to, or change, any n8n table.

- Deleting a workflow or an execution removes its plugin rows (cascading foreign keys).
- To remove the plugin completely, drop the three tables. Nothing else in the database refers to them.

## Switching it off

| Level | How | Effect |
| --- | --- | --- |
| One feature | Settings > Integrations > Plugins | The feature's UI and endpoint behaviour stop. Other features keep working. |
| The whole module | Set `N8N_DISABLED_MODULES=extras` | The backend module does not load and the UI contributes nothing. The tables stay, unused. |

With the module disabled, the seams have no provider registered, so n8n behaves as it does without the
plugin, apart from the two list behaviours below.

## What changes even when the module is off

Two small behaviours of the workflow list were changed in n8n's own view, because the Published tab needs
them:

1. **The list follows a status change in the URL.** Moving between `/workflows` and
   `/workflows?status=true` while the page is open now re-filters the list. Before, only a full page load
   did.
2. **A status filter searches across folders.** On a project page, filtering by status (for example
   "Published") now looks inside folders, the same way filtering by tag already does. Before, it listed
   only the top level.

Both are covered by tests in `WorkflowsView.test.ts`.

## Verified against n8n releases

The table below is updated automatically (see [updating](updating.md)). "Applies cleanly" means the
patch and the module registration were applied to a clean checkout of that release without conflicts.
It is a dry run, not a full build and test of that release.

The seams patch is version-specific: it targets the pinned release (see `UPSTREAM`) and applies cleanly
only to that release and to others that share the same code in the patched spots. "Needs attention"
therefore marks a release that needs its own patch refresh, not a release the plugin cannot support —
re-pin `UPSTREAM` to it and regenerate the patch (see [updating](updating.md)) to add support.

<!-- compat:start -->
| n8n release | Result | Checked |
| --- | --- | --- |
| `n8n@3.8.6` | Needs attention | 2027-01-01 |
| `n8n@3.8.5` | Needs attention | 2026-12-31 |
| `n8n@3.8.3` | Needs attention | 2026-12-30 |
| `n8n@3.8.2` | Needs attention | 2026-12-24 |
| `n8n@3.8.1` | Needs attention | 2026-12-23 |
| `n8n@3.8.0` | Needs attention | 2026-12-22 |
| `n8n@3.7.9` | Needs attention | 2026-12-31 |
| `n8n@3.7.7` | Needs attention | 2026-12-30 |
| `n8n@3.7.6` | Needs attention | 2026-12-24 |
| `n8n@3.7.5` | Needs attention | 2026-12-23 |
| `n8n@3.7.4` | Needs attention | 2026-12-18 |
| `n8n@3.7.2` | Needs attention | 2026-12-17 |
| `n8n@3.7.1` | Needs attention | 2026-12-16 |
| `n8n@3.7.0` | Needs attention | 2026-12-16 |
| `n8n@3.6.8` | Needs attention | 2026-12-18 |
| `n8n@3.6.6` | Needs attention | 2026-12-17 |
| `n8n@3.6.5` | Needs attention | 2026-12-16 |
| `n8n@3.6.4` | Needs attention | 2026-12-14 |
| `n8n@3.6.1` | Needs attention | 2026-12-10 |
| `n8n@3.6.0` | Needs attention | 2026-12-08 |
| `n8n@3.5.8` | Needs attention | 2026-12-14 |
| `n8n@3.5.6` | Needs attention | 2026-12-10 |
| `n8n@3.5.5` | Needs attention | 2026-12-09 |
| `n8n@3.5.4` | Needs attention | 2026-12-07 |
| `n8n@3.5.3` | Needs attention | 2026-12-05 |
| `n8n@3.5.2` | Needs attention | 2026-12-04 |
| `n8n@3.5.1` | Needs attention | 2026-12-03 |
| `n8n@3.5.0` | Needs attention | 2026-12-01 |
| `n8n@3.4.5` | Needs attention | 2026-12-07 |
| `n8n@3.4.4` | Needs attention | 2026-12-05 |
| `n8n@3.4.3` | Needs attention | 2026-12-04 |
| `n8n@3.4.2` | Needs attention | 2026-12-03 |
| `n8n@3.4.1` | Needs attention | 2026-11-26 |
| `n8n@3.4.0` | Needs attention | 2026-11-24 |
| `n8n@3.3.0` | Needs attention | 2026-11-17 |
| `n8n@3.2.2` | Applies cleanly | 2026-11-15 |
| `n8n@3.2.0` | Needs attention | 2026-11-15 |
| `n8n@2.50.24` | Needs attention | 2027-01-01 |
| `n8n@2.50.21` | Needs attention | 2026-12-29 |
| `n8n@2.50.18` | Needs attention | 2026-12-22 |
| `n8n@2.50.17` | Needs attention | 2026-12-21 |
| `n8n@2.50.12` | Needs attention | 2026-12-16 |
| `n8n@2.50.5` | Needs attention | 2026-11-30 |
| `n8n@2.50.3` | Needs attention | 2026-11-27 |
| `n8n@2.50.1` | Needs attention | 2026-11-25 |
| `n8n@2.49.9` | Needs attention | 2026-11-30 |
| `n8n@2.49.8` | Needs attention | 2026-11-27 |
| `n8n@2.49.7` | Needs attention | 2026-11-26 |
| `n8n@2.49.6` | Needs attention | 2026-11-25 |
| `n8n@2.49.5` | Needs attention | 2026-11-23 |
| `n8n@2.49.3` | Needs attention | 2026-11-20 |
| `n8n@2.49.2` | Needs attention | 2026-11-19 |
| `n8n@2.49.1` | Needs attention | 2026-11-18 |
| `n8n@2.48.8` | Applies cleanly | 2026-11-23 |
| `n8n@2.48.7` | Applies cleanly | 2026-11-20 |
| `n8n@2.48.6` | Applies cleanly | 2026-11-19 |
| `n8n@2.48.5` | Applies cleanly | 2026-11-18 |
| `n8n@2.48.4` | Applies cleanly | 2026-11-15 |
| `n8n@2.48.2` | Needs attention | 2026-11-15 |
| `n8n@2.48.1` | Needs attention | 2026-11-15 |
| `n8n@2.47.7` | Needs attention | 2026-11-15 |
| `n8n@2.47.5` | Needs attention | 2026-11-15 |
| `n8n@2.47.4` | Needs attention | 2026-11-15 |
| `n8n@2.47.3` | Needs attention | 2026-11-15 |
| `n8n@2.47.2` | Needs attention | 2026-11-15 |
| `n8n@2.47.0` | Needs attention | 2026-11-15 |
| `n8n@2.46.7` | Older than the supported range | 2026-11-09 |
| `n8n@2.46.6` | Older than the supported range | 2026-11-08 |
| `n8n@1.123.97` | Older than the supported range | 2026-11-16 |
| `n8n@1.123.93` | Older than the supported range | 2026-11-10 |
<!-- compat:end -->

The overlay is pinned to `n8n@2.48.4` (`6825faa`, see `UPSTREAM`), applies cleanly to it, and builds from
a clean checkout. `2.48.4` is n8n's `next`/`beta` channel (stable is `2.47.7`). The full test pass
(typecheck, unit and integration tests, and a browser pass) was taken on the earlier base `n8n@2.47.0`
plus 39 commits (`3895cb31`). Releases older than the version in
[`compat/MIN_VERSION`](../compat/MIN_VERSION) are not supported.

## What to expect on a new n8n release

```mermaid
flowchart TD
    N["New n8n release"] --> A["Apply the seams patch"]
    A -->|"applies"| R["Apply module registration by anchor"]
    A -->|"conflict"| C["Fix the named hunk<br/>(small, generic seam)"]
    R -->|"all anchors found"| T["Build and run the tests"]
    R -->|"anchor missing"| C2["Update the anchor in<br/>scripts/register-module.mjs"]
    T -->|"pass"| OK["Done"]
    T -->|"fail"| F["Investigate: the seams or n8n changed behaviour"]
    C --> A
    C2 --> R
```

If your n8n version is newer than the ones listed and you need it today, run
`scripts/check-upstream.sh <tag>` for a dry run before you upgrade.

## Known limits

- **Folders.** Expandable folders need n8n's folders feature, which depends on your n8n license.
- **Publishing.** n8n only lets you publish a workflow that has a real trigger, so "published" workflows
  always have one.
- **Execute from the list** starts a trigger that can fire without an outside call (Manual Trigger first,
  then for example Schedule). A workflow whose only trigger is a webhook returns a clear error.
- **Languages.** Plugin text is English only; n8n does not read module translations yet.
- **Existing executions** from before the plugin was installed show no "run by" user.
- **Database.** Tested on SQLite. The migration uses n8n's schema builder, but was not run on PostgreSQL.
