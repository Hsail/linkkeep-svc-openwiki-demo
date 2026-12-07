---
type: "Reference"
title: "Sync Import/Export Workflow"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T21:19:46.663Z
sources:
  - id: openwiki-source-55669d908fc4066add253a2c
    resource: repo://linkkeep/cli/commands.py
  - id: openwiki-source-e466342d4d62ff6a08d8b1ce
    resource: repo://linkkeep/cli/main.py
  - id: openwiki-source-b953bc233bb1a125beed5f1a
    resource: repo://linkkeep/core/store.py
  - id: openwiki-source-25b341ad09159a35b9816d97
    resource: repo://linkkeep/sync/dedup.py
  - id: openwiki-source-3b230906dcdb5ec455229914
    resource: repo://linkkeep/sync/exporter.py
  - id: openwiki-source-b881e990318f9161a3f1e489
    resource: repo://linkkeep/sync/importer.py
  - id: openwiki-source-64e6e88ec5734d86bc525361
    resource: repo://tests/test_sync.py
generated: { by: "openwiki/0.9.0", at: "2026-12-07T21:19:46.663Z" }
---


# Sync Import/Export Workflow

The `sync` domain moves bookmark sets across devices: `export` serializes the current Store to a file, and `import` merges an external JSON bookmark set back into the Store after URL-based deduplication. The CLI (`cli` domain) only parses subcommands and delegates all real work to the sync exporter/importer and the shared `Store` (`core` domain). This page traces that cross-domain control and data flow and pins the invariants that keep merges idempotent and collision-free.

## Export branch

`cli.main` builds an `argparse` subparser for `export` with a `--format` choice of `json` (default) or `markdown` and a required `--out` path, binding it to `cmd_export`. `cmd_export` loads the current bookmarks via `Store.load()` and branches on `args.format`:

- `markdown` → `export_to_markdown(bookmarks, args.out)`
- otherwise → `export_to_json(bookmarks, args.out)`

It then prints `exported N bookmarks -> path`. The export never mutates the Store; it is a pure read + serialize.

`export_to_json` writes a JSON array whose shape matches the Store's on-disk format: each entry is `Bookmark.to_dict()` (`{id, url, title, tags, created_at}`), serialized with `ensure_ascii=False, indent=2`. Because the format is identical to what `Store.save` writes, an export file is directly consumable by the importer — this round-trip symmetry is what makes JSON the sync interchange format. It is pinned by `test_export_to_json_round_trip`.

`export_to_markdown` groups bookmarks by tag for human browsing. Bookmarks with tags are bucketed under each of their tags (a bookmark with multiple tags appears under every one of them); bookmarks with no tags are collected separately and emitted under a literal `## (无标签)` heading. Tag headings are iterated in `sorted(by_tag)` order, i.e. alphabetically, with the `(无标签)` section appended last only when untagged bookmarks exist. Each entry is a Markdown link `[{title or url}]({url})`. This grouping, ordering, and the `(无标签)` heading are pinned by `test_export_to_markdown_groups_by_tag`.

## Import branch

`cli.main` binds the `import` subparser (a single positional `file` argument) to `cmd_import`, which calls `import_from_json(store, args.file)` and prints `imported N new bookmarks (duplicates skipped)`. The import path is the non-trivial cross-domain flow:

```mermaid
sequenceDiagram
    participant CLI as cli.main
    participant Cmd as cmd_import
    participant Imp as importer.import_from_json
    participant Store as Store
    participant Dedup as dedup_by_url

    CLI->>Cmd: args.file
    Cmd->>Imp: store, in_path
    Imp->>Imp: read and validate JSON
    Imp->>Store: load()
    Store-->>Imp: existing bookmarks
    Imp->>Dedup: dedup_by_url(existing, incoming)
    Dedup-->>Imp: fresh bookmarks
    Imp->>Imp: reassign IDs from store.next_id(existing)
    Imp->>Store: save(existing + fresh)
    Store-->>Imp: ok
    Imp-->>Cmd: count of fresh
    Cmd-->>CLI: print imported count
```

The diagram above shows the import path: `cli.main` dispatches to `cmd_import`, which delegates to `importer.import_from_json`; the importer reads and validates the JSON, loads the existing Store, deduplicates incoming bookmarks against existing ones, reassigns IDs, persists the merged set, and returns the count of newly added bookmarks.

### Validation invariant

`import_from_json` reads `in_path` as a JSON array and, before constructing any `Bookmark`, iterates the raw items and raises `ValueError` for any item lacking a `url` field. Validation precedes dedup and precedes `Bookmark.from_dict`, so a malformed import file fails fast with no Store mutation. Only after every item has a `url` are the items converted to `Bookmark` objects.

### Dedup invariants

Dedup is performed by `dedup_by_url(existing, incoming)` in `sync/dedup.py`, operating on normalized URLs via `normalize_url`:

- `normalize_url(url)` = `url.strip()`, then strip a single trailing `/` if present, then `.lower()` the whole result. Lowercasing is whole-string, so scheme, host, **and** path/query case are all folded (the path/query case matters only insofar as it is folded along with the rest — two URLs differing only by path casing are treated as equal).
- **Existing-wins, no field merge:** an incoming bookmark whose normalized URL already appears in `existing` is silently dropped; the existing entry is never overwritten and no fields are merged. This keeps imports idempotent.
- **Within-batch dedup:** a `seen_in_batch` set tracks normalized URLs already accepted from the incoming batch, so duplicate URLs *within the same import file* collapse to a single fresh entry (the first occurrence wins).
- Duplicates are dropped silently; the only feedback to the caller is the returned count of fresh bookmarks.

These invariants are pinned by `test_dedup_by_url_skips_existing` (incoming duplicate of existing is dropped, only the new URL survives) and `test_normalize_url_strips_slash_and_lowercases` (`HTTPS://Example.com/` → `https://example.com`).

### ID reassignment invariant

Incoming `Bookmark` IDs are **discarded**. After dedup, `import_from_json` computes `next_id = store.next_id(existing)` — the Store's `next_id` returns `max(existing ids, default=0) + 1` — and reassigns each fresh bookmark's `id` to `next_id + i` (sequential, 0-indexed) before saving. This guarantees no collision with existing IDs and no collision among fresh entries, which is what makes merging from another device safe even when that device assigned overlapping IDs. The merged set is persisted as `existing + fresh` via `Store.save`.

### Merge result and tests

`test_import_from_json_dedup_and_merge` pins the end-to-end behavior: an existing `https://a.com` bookmark, an incoming file containing a duplicate `https://a.com` (with a foreign `id=99`) plus a new `https://c.com`, yields `added == 1` and a final Store whose URL set is exactly `{"https://a.com", "https://c.com"}` — the duplicate's foreign ID is discarded and the new entry is merged in. The `dedup_stats` helper (not on the import path) previews an import by returning `{incoming, fresh, dropped}` counts without mutating anything.
