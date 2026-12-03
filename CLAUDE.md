# Code Style

See [style.md](STYLE.md) — Go-FP + data-oriented design guidelines.

<!-- codegraph:start -->
# Code Intelligence (codegraph)

This project is indexed by [codegraph](https://github.com/colbymchenry/codegraph) (pinned in `taskfiles/codegraph.yml` as `CODEGRAPH_VERSION`). The index lives in `.codegraph/`, is local only, and is never committed. The MCP server is configured in `.mcp.json`.

> Index stale or missing? Run `task codegraph:sync` (incremental) or `task codegraph:rebuild` (full). First time on a machine: `task codegraph:init`. Upgrade: `task codegraph:upgrade`.

## Always Do

- **MUST run impact analysis before editing a symbol.** `task codegraph:impact -- <symbol>` (depth 4 by default, `DEPTH=n` to change) or the `codegraph_impact` MCP tool. Report callers and blast radius to the user. Never substitute grep for graph analysis.
- **MUST run change analysis before committing.** `task codegraph:check` syncs the index, lists changed files, and shows affected test files. It lists files and tests only. Symbol-level impact of a diff is manual: run `codegraph:impact` on each changed symbol.
- **MUST warn the user** if impact analysis shows a wide blast radius (many callers across packages) before proceeding.
- **An empty result is not proof a symbol is unused.** Dynamic dispatch and method values may not resolve. Confirm with a text search before deleting or changing it.
- To explore unfamiliar code, use `codegraph_explore` (MCP) or `codegraph explore "<concept>"`. For one symbol with callers and callees, use `codegraph node <symbol>`.

## Never Do

- NEVER edit a function, class, or method before impact analysis.
- NEVER rename symbols with find-and-replace. Run `codegraph callers <symbol>` to find every use first, then rename each one.
- NEVER commit before `task codegraph:check`.

## Tasks

| Task | Use for |
|------|---------|
| `task codegraph:install` | Install the pinned CLI globally |
| `task codegraph:init` | Create and build the local index |
| `task codegraph:sync` | Update the index after changes |
| `task codegraph:rebuild` | Full rebuild |
| `task codegraph:status` | Index stats and freshness |
| `task codegraph:impact -- <sym>` | Blast radius of a symbol |
| `task codegraph:check` | Pre-commit change analysis |
| `task codegraph:upgrade` | Upgrade codegraph, then rebuild |
<!-- codegraph:end -->
