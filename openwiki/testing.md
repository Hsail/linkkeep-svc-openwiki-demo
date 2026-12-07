---
type: testing-concept
title: Testing Strategy and Isolation Patterns
description: How the three test modules exercise the core, api, and sync domains, the temp-directory and singleton-override isolation patterns they rely on, and the invariants each test pins so changes stay safe.
tags: [testing, isolation, test-invariants, linkkeep]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T21:19:46.663Z
sources:
  - id: openwiki-source-01a7c89607c91e477e3d0204
    resource: repo://linkkeep/api/deps.py
  - id: openwiki-source-7f8d521aafaf274354bb67ba
    resource: repo://linkkeep/api/routes.py
  - id: openwiki-source-55669d908fc4066add253a2c
    resource: repo://linkkeep/cli/commands.py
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
  - id: openwiki-source-11519246eac934485315b3cb
    resource: repo://tests/test_api.py
  - id: openwiki-source-63fdccb791696f475b33ce12
    resource: repo://tests/test_core.py
  - id: openwiki-source-64e6e88ec5734d86bc525361
    resource: repo://tests/test_sync.py
generated: { by: "openwiki/0.9.0", at: "2026-12-07T21:19:46.663Z" }
---

# Testing Strategy and Isolation Patterns

linkkeep-svc is exercised by three test modules under `tests/` — `test_core.py`, `test_api.py`, and `test_sync.py` — one per domain. Each domain owns a small, focused suite that pins a specific set of invariants rather than striving for line coverage. Two isolation patterns keep tests from ever touching a real `~/.linkkeep` directory: the **temp-directory Store** used by core and sync, and the **API singleton-override** used by the FastAPI `TestClient`. There are currently no CLI subcommand-level tests; the handlers in `linkkeep/cli/commands.py` are reached only indirectly through the modules they call.

## Shared foundation: the Store

`linkkeep/core/store.py` defines `Store`, the JSON-file repository that all three domains read and write through. A `Store` resolves its file path from `LINKKEEP_HOME` (defaulting to `~/.linkkeep/bookmarks.json`) unless an explicit `path` is passed to its constructor. Every isolation pattern in the tests hinges on this constructor argument: by pointing a `Store` at a throwaway path inside a `tempfile.mkdtemp()` directory, tests guarantee the real `~/.linkkeep` is never created or written.

## Isolation patterns

### Core and sync: temp-directory Store

Both `test_core.py` and `test_sync.py` build isolated stores with a small helper that constructs a `Store` against a fresh tempdir:

```python
def _tmp_store() -> Store:
    d = tempfile.mkdtemp()
    return Store(path=Path(d) / "bookmarks.json")
```

Because `Store.__init__` only stores `self.path` (lazy file creation happens in `_ensure()` on first `load`/`save`), the temp directory does not even need to contain a `bookmarks.json` beforehand; the first access creates an empty `[]` file there. No environment variables, no monkeypatching of `Path.home()`, and no `LINKKEEP_HOME` override is required — the explicit `path` argument short-circuits `_home()` entirely.

### API: singleton-override with TestClient

The api domain introduces a dependency-injected singleton in `linkkeep/api/deps.py`:

```python
_store_singleton = None

def get_store() -> Store:
    global _store_singleton
    if _store_singleton is None:
        _store_singleton = Store()
    return _store_singleton

def reset_store_singleton() -> None:
    global _store_singleton
    _store_singleton = None
```

`get_store()` is the FastAPI dependency that `routes.py` uses (`Depends(get_store)`), so every request reuses one `Store` instance rather than re-parsing `LINKKEEP_HOME` each time. `reset_store_singleton()` is provided as the "clean" way to force the next `get_store()` to rebuild the singleton between tests.

`test_api.py` does **not** call `reset_store_singleton()`. Instead it overwrites the singleton field directly before constructing the `TestClient`:

```python
def _client_with_tmp_store() -> TestClient:
    d = tempfile.mkdtemp()
    deps._store_singleton = Store(path=Path(d) / "bookmarks.json")
    return TestClient(app_module.app)
```

Because `get_store()` returns the existing `_store_singleton` when it is not `None`, installing a tempdir-backed `Store` before the first request is sufficient: all subsequent requests in that test share the temp store. Each test calls `_client_with_tmp_store()` fresh, so tests do not leak bookmarks into one another. `reset_store_singleton()` remains available as the cleaner alternative for any future test that wants to rebuild the singleton from environment rather than inject one.

## Per-domain test layout

### test_core — model and persistence invariants

`tests/test_core.py` exercises `Bookmark` and `Store` plus the tag helpers in `linkkeep/core/tags.py`:

- **Bookmark round-trip** (`test_bookmark_round_trip`): `to_dict()` → `from_dict()` preserves `url` and `tags`.
- **Store add/load** (`test_store_add_and_load`): `store.add` assigns `id == 1` to the first bookmark and the bookmark reappears on `load()`.
- **Store next_id increments** (`test_store_next_id_increments`): after two `add`s, `next_id` of the loaded list is `3`.
- **Store remove** (`test_store_remove`): removing an existing id returns `True`; removing a missing id (`999`) returns `False`; the store ends empty.
- **normalize_tag** (`test_normalize_tag`): `"  Ref  "` → `"ref"` (strip then lower).
- **tag_counts** (`test_tag_counts`): mixed-case tags are normalized before counting, so `"Ref"` and `"ref"` collapse to a single `ref` count of 2.
- **tag_overlap** (`test_tag_overlap`): case-insensitive AND semantics — counts bookmarks carrying both tags after normalizing each tag name.

### test_api — FastAPI TestClient over HTTP

`tests/test_api.py` drives the REST surface through `fastapi.testclient.TestClient`, all backed by `_client_with_tmp_store()`:

- **health** (`test_health`): `GET /health` returns `200 {"status": "ok"}`.
- **create + list** (`test_create_and_list_bookmark`): `POST /bookmarks` returns `201` with `id == 1`; a follow-up `GET /bookmarks` lists exactly one bookmark.
- **delete 404** (`test_delete_bookmark_404`): `DELETE /bookmarks/999` against an empty store returns `404` (matches `routes.py` raising `HTTPException(404)` when `store.remove` returns `False`).
- **tag counts endpoint** (`test_tag_counts_endpoint`): `GET /bookmarks/tags` returns per-tag counts; after adding one bookmark tagged `["ref"]` and one tagged `["ref","demo"]`, the response yields `ref: 2` and `demo: 1`.

### test_sync — normalize, dedup, export, import

`tests/test_sync.py` covers `linkkeep/sync/dedup.py`, `exporter.py`, and `importer.py`:

- **normalize_url** (`test_normalize_url_strips_slash_and_lowercases`): `HTTPS://Example.com/` → `https://example.com` (strip, drop trailing slash, lowercase).
- **dedup_by_url existing-wins** (`test_dedup_by_url_skips_existing`): an incoming bookmark whose normalized URL already exists in `existing` is dropped; only the genuinely new URL survives. `dedup_by_url` also de-duplicates within the incoming batch itself via `seen_in_batch`.
- **export to JSON round-trip** (`test_export_to_json_round_trip`): `export_to_json` writes a JSON array whose first element's `url` matches the source bookmark.
- **export to Markdown** (`test_export_to_markdown_groups_by_tag`): `export_to_markdown` emits a `## <tag>` heading per tag and a `## (无标签)` section for untagged bookmarks.
- **import merge** (`test_import_from_json_dedup_and_merge`): against a store already holding `https://a.com`, importing a file with `{id:99, url:a.com}` (duplicate) and `{id:100, url:c.com}` (new) adds exactly one bookmark; the final store contains both `a.com` and `c.com`. The incoming `id` values are discarded and reassigned by the importer.

## Invariants pinned by the tests

These are the behaviors an agent must not regress when changing the corresponding code:

| Invariant | Pinned by | Source truth |
|---|---|---|
| `next_id` is `max(existing ids, default 0) + 1` — IDs never reuse historical gaps | `test_store_next_id_increments` | `Store.next_id` |
| `normalize_tag` strips whitespace then lowercases | `test_normalize_tag` | `tags.normalize_tag` |
| `tag_counts` normalizes each tag before counting | `test_tag_counts`, `test_tag_counts_endpoint` | `tags.tag_counts` |
| `tag_overlap` is case-insensitive AND (both normalized tags must be present) | `test_tag_overlap` | `tags.tag_overlap` |
| `normalize_url` strips, drops one trailing slash, lowercases scheme+host | `test_normalize_url_strips_slash_and_lowercases` | `dedup.normalize_url` |
| `dedup_by_url` is existing-wins: duplicates in `incoming` are discarded, not overwritten | `test_dedup_by_url_skips_existing` | `dedup.dedup_by_url` |
| `import_from_json` discards incoming IDs and reassigns them via `next_id` | `test_import_from_json_dedup_and_merge` | `importer.import_from_json` |
| Deleting a missing bookmark returns `False` (core) / `404` (api) | `test_store_remove`, `test_delete_bookmark_404` | `Store.remove`, `routes.delete_bookmark` |
| First added bookmark gets `id == 1` | `test_store_add_and_load`, `test_create_and_list_bookmark` | `Store.next_id` over empty list |

## Gaps an agent should know about

- **No CLI subcommand tests.** The handlers in `linkkeep/cli/commands.py` (`cmd_add`, `cmd_list`, `cmd_remove`, `cmd_count`, `cmd_export`, `cmd_import`, `cmd_top_tags`, `cmd_tag_overlap`) and the `argparse` wiring in `linkkeep/cli/main.py` are not directly tested. The invariants they rely on (Store operations, tag helpers, sync export/import) are covered transitively through the core and sync suites, but argument parsing, output formatting, and the `main()` `Store()` construction are unverified. An agent adding CLI tests should follow the **temp-Store pattern** rather than letting `main()` instantiate a default `Store()` that hits `~/.linkkeep` — for example, construct a `Store(path=...)` against a tempdir and call the handler functions directly with a hand-built `argparse.Namespace`, or inject the store before invoking `args.func`.
- **No `reset_store_singleton` coverage.** The cleaner api-isolation helper exists but is unused by the current suite, which prefers direct singleton override. Tests that want to verify environment-driven singleton rebuild would need to add coverage explicitly.
