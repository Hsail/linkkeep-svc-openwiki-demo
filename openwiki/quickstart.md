---
type: Project
title: linkkeep-svc Quickstart
description: Multi-domain bookmark management service in Python. Entry point for OpenWiki documentation covering install, the four domains, CLI/REST usage, storage config, and a task-routing map.
tags: [linkkeep, bookmark-management, python, fastapi, cli]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T21:19:46.663Z
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-f5715acba0b3952b2de14481
    resource: repo://linkkeep/__init__.py
  - id: openwiki-source-38784abca709308d4f822ad5
    resource: repo://linkkeep/api/app.py
  - id: openwiki-source-7f8d521aafaf274354bb67ba
    resource: repo://linkkeep/api/routes.py
  - id: openwiki-source-55669d908fc4066add253a2c
    resource: repo://linkkeep/cli/commands.py
  - id: openwiki-source-e466342d4d62ff6a08d8b1ce
    resource: repo://linkkeep/cli/main.py
  - id: openwiki-source-b953bc233bb1a125beed5f1a
    resource: repo://linkkeep/core/store.py
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-07T21:19:46.663Z" }
---

# linkkeep-svc — OpenWiki Quickstart

linkkeep-svc is a multi-domain **bookmark management service** written in Python (3.9+). It organizes a simple bookmark workflow into four cleanly separated domains — core data models, a FastAPI REST API, a command-line interface, and a sync layer for import/export with deduplication.

The project was built as an OpenWiki Stage 2 documentation case study: a small but realistic service that exercises cross-domain dependencies, a shared data model, and distinct interfaces over the same storage layer.

## Four Domains at a Glance

| Domain | Location | Role |
|--------|----------|------|
| **core** | `linkkeep/core/` | Data foundation: `Bookmark` model, `Store` (JSON persistence), tag normalization & statistics |
| **api** | `linkkeep/api/` | REST interface via FastAPI: CRUD + tag overview endpoints |
| **cli** | `linkkeep/cli/` | Command-line entry: `add / list / remove / count / export / import / tag-overlap` |
| **sync** | `linkkeep/sync/` | Export (JSON/Markdown), import with URL-based dedup, dedup statistics |

All three interface domains (api, cli, sync) depend on **core** for the shared `Bookmark` dataclass and `Store` persistence layer. The CLI additionally depends on **sync** for its `export` and `import` subcommands.

→ See [Architecture](architecture.md) for the dependency graph and design rationale.
→ See [Domain Guide](domain-guide.md) for per-domain API reference and business rules.

## Install

```bash
pip install -e ".[dev]"
```

Dependencies: `fastapi`, `pydantic` (runtime); `pytest`, `httpx` (dev). The `linkkeep` console script is registered as `linkkeep.cli.main:main`.

## Usage

### CLI

```bash
linkkeep add https://example.com --title "示例站点" --tag ref --tag demo
linkkeep list
linkkeep list --tag ref
linkkeep count --tag ref
linkkeep tag-overlap ref demo
linkkeep export --format markdown --out backup.md
linkkeep import other-device-export.json
```

**Registered subcommands** (seven, built by `build_parser()` in `linkkeep/cli/main.py`): `add`, `list`, `remove <id>`, `count`, `export`, `import`, and `tag-overlap <tag_a> <tag_b>` (counts bookmarks having both tags, case-insensitive).

A handler `cmd_top_tags` exists in `linkkeep/cli/commands.py` but **`top-tags` is not registered as a subparser** in `main.py`, so `linkkeep top-tags` is unreachable from the CLI. `README.md` lists only the original six subcommands (`add / list / remove / count / export / import`) and is therefore stale — it omits `tag-overlap` and the unwired `top-tags`.

### REST API

```bash
uvicorn linkkeep.api.app:app --reload
```

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check (`{"status": "ok"}`) |
| GET | `/bookmarks?tag=<tag>` | List bookmarks, optional tag filter |
| POST | `/bookmarks` | Create a bookmark (body: `{url, title, tags}`) |
| DELETE | `/bookmarks/{id}` | Delete by ID (404 if not found) |
| GET | `/bookmarks/tags` | Tag counts (bookmark count per tag) |

All `/bookmarks` routes are defined in `linkkeep/api/routes.py`; the `/health` endpoint lives in `linkkeep/api/app.py`. Note that the `?tag=` filter (and the CLI `--tag` filter) use `Bookmark.matches_tag()` directly, which is **case-sensitive** — a `?tag=Ref` query will not match a bookmark storing `ref`.

## Data Storage

Bookmarks are persisted as a JSON array at `~/.linkkeep/bookmarks.json` by default. Override the storage directory with the `LINKKEEP_HOME` environment variable:

```bash
LINKKEEP_HOME=/data/linkkeep linkkeep list
```

`_home()` in `linkkeep/core/store.py` resolves the directory: it reads `LINKKEEP_HOME`, falling back to `Path.home() / ".linkkeep"`. The `Store` class handles load/save, auto-incrementing IDs (`max(existing_ids) + 1`), and lazy creation of the parent directory and an empty `[]` file. **Every operation is a full load → modify → save cycle** — there is no in-memory cache, so concurrent writers (e.g., CLI and API server at once) could overwrite each other's changes. The API layer reuses a singleton `Store` instance per process via `linkkeep/api/deps.py`.

## Testing

```bash
pytest tests/ -v
```

Three test modules, one per interface domain:

- `tests/test_core.py` — Bookmark round-trip, Store add/load/remove/next_id, tag normalization & counts
- `tests/test_api.py` — FastAPI TestClient: health, create+list, 404 on delete, tag counts endpoint
- `tests/test_sync.py` — URL normalization, dedup logic, JSON/Markdown export, import merge with dedup

All tests use temp directories for isolation; no shared state.

→ See [Testing Strategy and Isolation Patterns](testing.md) for the temp-directory Store isolation and API singleton-override patterns, and the invariants each test pins.

## CI / OpenWiki Automation

`.github/workflows/openwiki-update.yml` runs a **weekly scheduled** OpenWiki documentation refresh — `cron: "0 8 * * 1"` (Monday 08:00 UTC), also triggerable via `workflow_dispatch`. It installs OpenWiki via npm (`npm install --global openwiki`), runs `openwiki code --update --print`, and opens a pull request (`branch: openwiki/update`) with regenerated docs.

Because modifying files under `.github/workflows/` requires workflow OAuth scope that the default `GITHUB_TOKEN` lacks, checkout and the pull-request step both use `secrets.GH_PAT_WITH_WORKFLOW_SCOPE`. The workflow file itself is deliberately excluded from the PR's `add-paths` so the runner's self-rewrite of the workflow file is not committed back.

Inference is configured for OpenRouter with the GLM model `z-ai/glm-5.2`, authenticated via `secrets.OPENROUTER_API_KEY` (`OPENWIKI_PROVIDER=openrouter`). The upstream LangSmith tracing variables (`LANGSMITH_API_KEY`, `LANGCHAIN_PROJECT`, `LANGCHAIN_TRACING_V2`) are not set in this repo, so tracing is disabled without affecting the run.

## Where to Look (Task-Routing Map)

Use this map to jump to the right page by task type instead of reading everything.

| If you are… | Go to | Why |
|-------------|-------|-----|
| Changing the **data model** (`Bookmark` fields, serialization) or **persistence** (`Store`, JSON file layout, `LINKKEEP_HOME`, ID allocation, full load→save cycle, singleton lifecycle) | [Architecture](architecture.md) | Owns the layered design, dependency rules, shared `Bookmark` model, and `Store` persistence abstraction. |
| Looking up a **type, function, or business rule** (tag normalization, `matches_tag` case-sensitivity, dedup strategy, `next_id` semantics, schema fields, CLI handlers) | [Domain Guide](domain-guide.md) | Per-domain reference of key types, functions, and invariants across core/api/cli/sync. |
| Understanding **import/export or dedup behavior** (CLI `export`/`import` delegation to sync, `normalize_url`, existing-wins dedup, ID reassignment on import, Markdown export grouping) | [Sync Import/Export Workflow](workflows/sync-import-export.md) | Cross-domain control and data flow for the import/export path. |
| **Adding or changing tests** (temp-directory Store isolation, API singleton override, which invariants each test module pins) | [Testing Strategy and Isolation Patterns](testing.md) | How the three test modules exercise each domain and the isolation patterns. |

## Key Design Decisions

- **One shared data model**: `Bookmark` is a plain `@dataclass` (not a Pydantic model). The API layer wraps it in Pydantic `BookmarkIn`/`BookmarkOut` schemas for validation/serialization, keeping core free of web-framework dependencies.
- **JSON file as database**: No external database. `Store` reads/writes the entire bookmark list as a JSON array on every operation. Simple, portable, fine for the project's scope.
- **Tag normalization in statistics only**: Tags are lowercased and stripped in `core/tags.py` statistics functions (`tag_counts`, `top_tags`), but `Store.add()` stores tags as-is, so the persisted file may hold un-normalized variants.
- **URL-based dedup**: Import merges by normalized URL (trailing slash removed, whole URL lowercased). Existing bookmarks take priority; incoming duplicates are silently dropped (no field merging).

## Backlog

- **`top-tags` not wired**: `cmd_top_tags` is implemented in `cli/commands.py` but `top-tags` is not registered as a subparser in `cli/main.py`, so it is unreachable from the CLI.
- **`top-tags` / `tag-overlap` not in README**: `README.md` documents only the six original subcommands; neither of the newer tag-statistics commands is mentioned (README is stale).
- **`BookmarkListOut` schema unused**: `api/schemas.py` defines `BookmarkListOut` (wrapper with `total` + `items`) but `routes.py` returns a plain `List[BookmarkOut]`.
- **`dedup_stats` not exposed via CLI or API**: `sync/dedup.py` provides `dedup_stats()` for pre-import preview, but no CLI/API surface calls it yet.
- **`count_by_tag` in exporter vs `tag_counts` in core**: Two overlapping tag-counting functions exist (`sync/exporter.count_by_tag` and `core/tags.tag_counts`). The exporter's version groups untagged bookmarks under `_untagged` and does not normalize tags; the core version normalizes and ignores untagged bookmarks.
- **`rarest_tags` not exposed via CLI or API**: `core/tags.rarest_tags()` returns the least-common tags to help find orphan/misspelled tags, but no CLI subcommand or API endpoint calls it yet.
- **Case-sensitive `?tag=` / `--tag` filter**: The API `GET /bookmarks?tag=` and CLI `list --tag` / `count --tag` use `Bookmark.matches_tag()` with no normalization, so stored case variants won't match a differently-cased query.
