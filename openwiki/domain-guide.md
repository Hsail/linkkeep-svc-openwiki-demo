---
type: Reference
title: linkkeep-svc Domain Guide
description: Per-domain reference for the key types, functions, and business rules across core, api, cli, and sync.
tags: [reference, domains, business-rules]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T21:19:46.663Z
sources:
  - id: openwiki-source-01a7c89607c91e477e3d0204
    resource: repo://linkkeep/api/deps.py
  - id: openwiki-source-7f8d521aafaf274354bb67ba
    resource: repo://linkkeep/api/routes.py
  - id: openwiki-source-e1f6cc5eaf0cc5139e836e97
    resource: repo://linkkeep/api/schemas.py
  - id: openwiki-source-55669d908fc4066add253a2c
    resource: repo://linkkeep/cli/commands.py
  - id: openwiki-source-e466342d4d62ff6a08d8b1ce
    resource: repo://linkkeep/cli/main.py
  - id: openwiki-source-15f5c3c3f48f6c28d3523804
    resource: repo://linkkeep/core/models.py
  - id: openwiki-source-b953bc233bb1a125beed5f1a
    resource: repo://linkkeep/core/store.py
  - id: openwiki-source-c579e5324095b231df2eba7f
    resource: repo://linkkeep/core/tags.py
  - id: openwiki-source-25b341ad09159a35b9816d97
    resource: repo://linkkeep/sync/dedup.py
  - id: openwiki-source-3b230906dcdb5ec455229914
    resource: repo://linkkeep/sync/exporter.py
  - id: openwiki-source-b881e990318f9161a3f1e489
    resource: repo://linkkeep/sync/importer.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-11519246eac934485315b3cb
    resource: repo://tests/test_api.py
generated: { by: "openwiki/0.9.0", at: "2026-12-07T21:19:46.663Z" }
---

# Domain Guide

This page is a per-domain reference for the key types, functions, and business rules in linkkeep-svc. Use it to quickly find where a behavior lives and why. The four domains (`core`, `api`, `cli`, `sync`) all read and write the same data through a single `Store`, so cross-cutting invariants — ID allocation, tag normalization, and URL dedup — are called out explicitly below.

---

## Core Domain (`linkkeep/core/`)

The data foundation shared by all other domains. No dependencies on `api`, `cli`, or `sync`.

### `models.py` — Bookmark Dataclass

```python
@dataclass
class Bookmark:
    id: int
    url: str
    title: str = ""
    tags: List[str] = field(default_factory=list)
    created_at: str = field(default_factory=lambda: datetime.now(timezone.utc).isoformat())
```

- **`to_dict()`**: Serializes to a plain dict via `dataclasses.asdict()`.
- **`from_dict(data)`**: Reconstructs from a dict. Missing `title`/`tags`/`created_at` get safe defaults; `id` and `url` are required (will raise `KeyError` if absent).
- **`matches_tag(tag)`**: Returns `True` if `tag` is in `self.tags`. Note: this is a **case-sensitive** membership check with no internal normalization. The CLI and API pass the raw query string straight through to this method, so `?tag=Ref` will not match a bookmark storing `ref`.
- **`matches_any_tag(tags)`**: Returns `True` if any tag in the provided list is in `self.tags` (**OR** semantics). Case-sensitive, no normalization. Added for future multi-tag filtering; **not yet called by CLI or API**.
- **`matches_all_tags(tags)`**: Returns `True` only if every tag in the provided list is in `self.tags` (**AND** semantics, complementing `matches_any_tag`). Case-sensitive, no normalization. Added as a sentinel/idempotency helper for cross-run re-verification (km-9); **not yet called by CLI or API**.

### `store.py` — JSON File Persistence

| Method | Behavior |
|--------|----------|
| `Store(path=None)` | Resolves path from `LINKKEEP_HOME` env or `~/.linkkeep/bookmarks.json` |
| `_ensure()` | Creates parent dir + empty `[]` file if missing |
| `load()` | Reads JSON array, returns `List[Bookmark]` |
| `save(bookmarks)` | Writes `List[Bookmark]` as JSON (indent=2, ensure_ascii=False) |
| `next_id(bookmarks)` | `max(b.id) + 1`, or `1` if list is empty |
| `add(url, title, tags)` | Loads, creates `Bookmark` with next ID, appends, saves, returns it |
| `remove(bookmark_id)` | Loads, filters out by ID, saves. Returns `False` if ID not found |
| `count()` | `len(self.load())` — convenience wrapper |
| `clear()` | Saves an empty list `[]` to the JSON file, removing all bookmarks. Dangerous operation intended for test/reset scenarios. |

**Business rule — ID allocation**: IDs are assigned as `max(existing_ids) + 1`. If bookmarks are deleted and new ones added, IDs continue from the historical max — **deleted IDs are not reused**. `clear()` empties the store entirely (saves `[]`), which resets the ID counter back to `1` on the next `add()`.

**Business rule — tags stored as-is**: `Store.add()` does **not** normalize tags; it stores whatever list it receives directly in the JSON file. Normalization (see `tags.py`) is only applied by the statistics functions, not at write time. This means the persisted file may contain un-normalized tags (`"Ref"` vs `"ref"`) unless callers pre-normalize.

### `tags.py` — Tag Normalization & Statistics

| Function | Behavior |
|----------|----------|
| `normalize_tag(tag)` | `tag.strip().lower()` — eliminates case/whitespace variants |
| `normalize_tags(tags)` | Normalizes each, deduplicates, preserves first-seen order; empty results are dropped |
| `tag_counts(bookmarks)` | Returns `Counter` of normalized tags across all bookmarks' tag lists; untagged bookmarks contribute nothing |
| `top_tags(counts, n=5)` | Returns `counts.most_common(n)` — top N `(tag, count)` pairs |
| `rarest_tags(counts, n=5)` | Returns the N least-common `(tag, count)` pairs (reversed ascending). Helps find orphan or misspelled tags. **Not exposed via CLI or API.** |
| `tag_overlap(bookmarks, tag_a, tag_b)` | Counts bookmarks that have **both** `tag_a` and `tag_b` (AND semantics). Both the query tags and each bookmark's tags are normalized (case-insensitive) before comparison. Powers the CLI `tag-overlap` subcommand. |

**Business rule — tag normalization**: Tags are normalized to lowercase + stripped. `"Ref"`, `" ref "`, and `"REF"` all collapse to `"ref"`. `normalize_tag` is applied inside `tag_counts()` and `top_tags()` but is **not** applied by `Store.add()`, so statistics may fold together tags that are stored as distinct strings (see the Store business rule above).

---

## API Domain (`linkkeep/api/`)

FastAPI REST layer. Exposes core Store operations over HTTP.

### `app.py` — Application Assembly

- Creates `FastAPI(title="linkkeep-svc", version="0.2.0")`.
- Includes the router from `routes.py` (all routes prefixed `/bookmarks`).
- Adds a `/health` endpoint returning `{"status": "ok"}`.

### `deps.py` — Dependency Injection

- `get_store()` returns a module-level singleton `_store_singleton`.
- First call creates `Store()` (resolving `LINKKEEP_HOME` at that point); subsequent calls return the same instance.
- `reset_store_singleton()` sets `_store_singleton` back to `None`, forcing the next `get_store()` call to rebuild the `Store`. Intended for test isolation so that test cases don't share singleton state.
- Tests currently override `deps._store_singleton` directly with a temp-directory `Store`; `reset_store_singleton()` is available as a cleaner alternative.

### `schemas.py` — Pydantic Models

| Model | Purpose | Fields |
|-------|---------|--------|
| `BookmarkIn` | POST request body | `url: str`, `title: str = ""`, `tags: List[str] = []` |
| `BookmarkOut` | Response shape | `id`, `url`, `title`, `tags`, `created_at` |
| `TagCount` | Tag stats response | `tag: str`, `count: int` |
| `BookmarkListOut` | List wrapper (**unused**) | `total: int`, `items: List[BookmarkOut]` |

**Note**: `BookmarkListOut` is defined but not referenced by any route. `GET /bookmarks` returns `List[BookmarkOut]` directly.

### `routes.py` — REST Endpoints

All routes are prefixed with `/bookmarks`.

| Method | Path | Handler | Behavior |
|--------|------|---------|----------|
| GET | `/bookmarks` | `list_bookmarks` | Optional `?tag=` filter via `Bookmark.matches_tag()`; returns `List[BookmarkOut]` |
| POST | `/bookmarks` | `create_bookmark` | Calls `store.add()`, returns 201 with `BookmarkOut` |
| DELETE | `/bookmarks/{id}` | `delete_bookmark` | Returns 204 on success, 404 if ID not found |
| GET | `/bookmarks/tags` | `list_tag_counts` | Returns `List[TagCount]` sorted by count desc (`tag_counts(...).most_common()`) |

**Note**: The `?tag=` filter on `GET /bookmarks` uses `Bookmark.matches_tag()`, which is **case-sensitive** and performs no normalization. If a client passes `?tag=Ref` but bookmarks store `ref`, they won't match. The same case-sensitive filter is used by the CLI `list --tag` and `count --tag`.

---

## CLI Domain (`linkkeep/cli/`)

Argparse-based command-line interface. Entry point registered as `linkkeep = "linkkeep.cli.main:main"` in `pyproject.toml`.

### `main.py` — Parser & Entry Point

- `build_parser()` creates a subparser for each subcommand, each with `set_defaults(func=handler)`.
- `main(argv=None)` parses args, creates `Store()`, calls `args.func(store, args)`.
- **Registered subparsers**: `add`, `list`, `remove`, `count`, `export`, `import`, `tag-overlap` (seven total).

### `commands.py` — Subcommand Handlers

Eight handler functions are defined in `commands.py`:

| Handler | Wired subcommand | Behavior |
|---------|------------------|----------|
| `cmd_add` | `add <url> [--title] [--tag ...]` | Creates bookmark, prints `added #N: <url>` |
| `cmd_list` | `list [--tag]` | Prints `#id  url  [title]  (tag,tag)` per line, or `(no bookmarks)` |
| `cmd_remove` | `remove <id>` | Deletes by ID, prints `removed #N` or `no bookmark with id N` |
| `cmd_count` | `count [--tag]` | Prints integer count, optionally filtered by tag (case-sensitive) |
| `cmd_export` | `export --format <json\|markdown> --out <path>` | Delegates to `sync.exporter` |
| `cmd_import` | `import <file>` | Delegates to `sync.importer`, prints `imported N new bookmarks (duplicates skipped)` |
| `cmd_top_tags` | **not registered** | Would print `tag\tcount` for top N tags. The handler exists but `top-tags` is **not** registered as a subparser in `main.py`, so it is unreachable from the CLI. |
| `cmd_tag_overlap` | `tag-overlap <tag_a> <tag_b>` | Prints count of bookmarks having both tags (AND, case-insensitive) |

**Discrepancy — `top-tags` not wired**: `cmd_top_tags` is implemented in `commands.py` but `main.py` never calls `sub.add_parser("top-tags", ...)`. Running `linkkeep top-tags` therefore fails at the argparse layer (invalid choice); only `tag-overlap` of the two newer handlers is actually wired. Neither `top-tags` nor `tag-overlap` is documented in `README.md`, which lists only the original six subcommands (`add / list / remove / count / export / import`).

---

## Sync Domain (`linkkeep/sync/`)

Export, import, and deduplication for cross-device bookmark synchronization.

### `dedup.py` — URL-Based Deduplication

| Function | Behavior |
|----------|----------|
| `normalize_url(url)` | Strips whitespace, removes a single trailing `/`, then lowercases the **entire** URL string |
| `dedup_by_url(existing, incoming)` | Returns only incoming bookmarks whose normalized URL is not in existing. Existing wins — no overwrite. Also deduplicates within the incoming batch itself. |
| `dedup_stats(existing, incoming)` | Returns `{"incoming": N, "fresh": M, "dropped": N-M}` for pre-import preview. **Not called by CLI or API.** |

**Business rule — dedup strategy**: When the same (normalized) URL exists in both existing and incoming data, the **existing** bookmark is kept and the incoming one is **silently dropped** (no merge of fields like title or tags). This is an "existing wins" strategy, not a "last write wins" strategy.

**Note on `normalize_url`**: Because it applies `.lower()` to the entire URL string, scheme, host, path, and query are all folded to lowercase. `https://Example.com/Path` and `https://example.com/path` are treated as duplicates. This is a simplistic normalization — it does not handle URL-encoded characters, default ports, or `www.`-prefix differences, and it does not preserve the case-sensitivity that real URLs have in their path/query components.

### `exporter.py` — Export

| Function | Behavior |
|----------|----------|
| `count_by_tag(bookmarks)` | Returns `Dict[str, int]`; untagged bookmarks counted under `"_untagged"` |
| `export_to_json(bookmarks, out_path)` | Writes JSON array (same format as Store's internal file, so the importer can read it back). Creates parent dirs. |
| `export_to_markdown(bookmarks, out_path)` | Writes grouped Markdown: `## <tag>` sections sorted alphabetically, untagged under `## (无标签)` |

**Note**: `count_by_tag` (exporter) and `tag_counts` (core) both count tags per bookmark but differ: `count_by_tag` groups untagged bookmarks into `"_untagged"` and does **not** normalize tags, while `tag_counts` normalizes tags and ignores untagged bookmarks entirely.

### `importer.py` — Import & Merge

`import_from_json(store, in_path) -> int`:

1. Reads JSON array from `in_path`.
2. Validates every item has a `url` field (raises `ValueError` if missing).
3. Converts to `List[Bookmark]` via `Bookmark.from_dict()`.
4. Loads existing bookmarks from `store`.
5. Calls `dedup_by_url()` to find fresh (non-duplicate) bookmarks; returns `0` if none.
6. Reassigns IDs: `store.next_id(existing) + index` for each fresh bookmark.
7. Saves `existing + fresh` as the merged list.
8. Returns count of newly added bookmarks.

**Business rule — ID reassignment on import**: Incoming bookmarks' original IDs are discarded. Fresh bookmarks get new sequential IDs continuing from the existing max. This prevents ID collisions when merging data from another device.

---

## Backlog

Verified against current source — all items below remain open.

- **`top-tags` not wired**: `cmd_top_tags` exists in `commands.py` but `top-tags` is not registered as a subparser in `main.py`; the command is unreachable from the CLI.
- **`top-tags` / `tag-overlap` not in README**: `README.md` documents only the six original subcommands; neither of the newer tag-statistics commands is mentioned.
- **`BookmarkListOut` unused**: Defined in `schemas.py` but no route references it; `GET /bookmarks` returns `List[BookmarkOut]` directly.
- **`dedup_stats` unexposed**: Defined in `dedup.py` but not called by the CLI or API; the pre-import preview it provides is not surfaced to users.
- **`rarest_tags` unexposed**: Defined in `tags.py` but not called by the CLI or API.
- **`count_by_tag` vs `tag_counts` overlap**: Two tag-counting functions coexist with different normalization/untagged semantics (see exporter note above); consolidation has not happened.
- **Case-sensitive `?tag=` / `--tag` filter**: The API `GET /bookmarks?tag=` and CLI `list --tag` / `count --tag` all use `Bookmark.matches_tag()` with no normalization, so stored case variants won't match a differently-cased query.
- **`matches_any_tag` / `matches_all_tags` unused**: Both `Bookmark` methods exist with OR vs AND semantics but are not yet called by CLI or API.
- **Tags not normalized at write time**: `Store.add()` stores tags as-is, so un-normalized tags can persist; normalization only happens in the statistics path.
