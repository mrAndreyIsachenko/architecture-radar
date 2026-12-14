# TencentCloud/TencentDB-Agent-Memory

- Repository: https://github.com/TencentCloud/TencentDB-Agent-Memory
- Review date: 2026-12-15
- Current commit reviewed: `8dd01fedd2741b75503a1c0b8acd3beb69e97a50`
- Commit date: 2026-12-11T17:18:31+08:00
- Branch: `feat/server_team`
- Previous commit reviewed: `274e549069ad780e411d70e6fff51f6a977d81d3`
- Material changes since previous review: the current head adds wiki import selection validation, stable filename mapping, and import-and-ingest result handling on top of the earlier proxy pipeline. The earlier review focused on marker-gated request rewriting, session-init orchestration, and outbound-body verification; this review updates the reusable mechanism to cover external wiki import, partial-failure reporting, and ingest gating.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially context engineering, source-backed import pipelines, and provenance-aware handoff between remote content and downstream ingest. The reusable mechanism is the import pipeline plus durable filename mapping, not the product-facing wiki UI or memory branding.

## Verified Flow

Source identity and body input -> `MemoryKnowledge/src/wiki-source/routes.ts` resolves the wiki credential, chooses the provider context, lists pages, and hands import requests to `runImport()` -> `runImport()` in `MemoryKnowledge/src/wiki-source/import-runner.ts` resolves the root, filters directory nodes, validates requested page IDs, batches `fetchPages` or falls back to `fetchOneByOne`, and persists a stable external-id-to-filename map when available -> title fallback plus `buildFilename()` keep readable names while preventing collisions across batches and later reruns -> `MemoryPanel/src/panel/http/routes/knowledge/wiki-routes.ts` validates size limits, routes `import-and-ingest`, calls `wikiSourceImport`, and only queues ingest when the import actually wrote files -> tests verify missing-page reporting, empty vs full selection, directory-only listings, partial import failure, and the no-ingest path when nothing was written.

- E1 source verified: `MemoryKnowledge/src/wiki-source/import-runner.ts:97-245` implements page selection validation, batch fetch fallback, stable filename reuse, and import-name-map persistence.
- E1 source verified: `MemoryKnowledge/src/wiki-source/routes.ts:1-120` resolves credentials and dispatches list/import requests through the registry context.
- E1 source verified: `MemoryPanel/src/panel/http/routes/knowledge/wiki-routes.ts:382-484` gates upload sizes, runs import-and-ingest, and conditionally queues ingest only after a successful write.
- E2 test verified: `MemoryKnowledge/src/wiki-source/import-selection.test.ts:91-119` covers missing pages, directory reclassification, empty selection, and directory-only listings.
- E2 test verified: `MemoryPanel/tests/knowledge/wiki-import-and-ingest.test.ts:57-75` covers partial failures, skip-on-empty-import, and preserved import reporting when ingest fails.

## Architecture

Principal components:

- Wiki source registry and credential lookup.
- Import runner with page selection validation and fetch/write fallback.
- Stable filename map keyed by external page identity.
- Panel route that couples imported content to ingest only when files were actually written.

Most interesting mechanism: the pipeline makes external page identity durable across reruns. A page can be imported by title for readability, but the filename map preserves the same disk target when the title changes. That keeps later imports from silently creating duplicate files or overwriting unrelated content, while the panel route still reports partial failures instead of collapsing the whole run.

Baseline comparison: a naive import flow would fetch pages, write them with whatever title happened to appear, and always trigger ingest. TencentDB Agent Memory instead validates requested IDs, reuses historical filenames, falls back to per-page fetch on batch failure, and gates ingest on actual write success.

## Reuse Guidance

Reusable:

- Keep external identity separate from human-readable filenames.
- Persist filename mappings when source titles are unstable across reruns.
- Report partial import failures explicitly instead of failing the whole batch.
- Gate downstream ingest on write success so empty imports do not queue pointless work.

Do not copy:

- Do not copy the wiki-panel contract as a generic API shape.
- Do not assume title-based filenames are safe without an identity map.
- Do not conflate a partial import with a successful ingest.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The import runner rejects missing and directory-only selections before fetch.
- Batch fetch has an explicit per-page fallback path.
- The panel route preserves partial results and only queues ingest after files are written.
- Tests cover the important selection and result-reporting paths.

Experimental or incomplete for our needs:

- The reviewed evidence still needs a live import against a real upstream wiki and persistent backend.
- The optional name-map persistence path has no live proof here that the map survives real storage and repeated title churn.

Hidden costs and failure modes:

- Title-based filenames can still drift if the identity map is missing or stale.
- Batch fetch fallback can hide remote instability if warnings are ignored.
- Import-and-ingest is only safe if the panel and source registry agree on the same team and wiki identity.

Adoption experiment:

Run a live wiki import with real selection churn, missing-page requests, and a title rename between runs, then confirm the missing pages are reported, directories stay skipped, filenames remain stable, and ingest only fires when files were actually written.

## Candidate Patterns

- `stable external-id filename map`
- `selection-validated import handoff`
- `partial import with preserved ingest gate`

## Previous Reviews

The [2026-10-10 report](../reports/2026-10-10.md) examined marker-gated request rewriting, session-init orchestration, and outbound-body verification at the previous head. The earlier [2026-10-04 report](../reports/2026-10-04.md) examined the layered session recovery chain. The open operational experiments remain in the backlog; this review adds the current wiki-import surface but does not mark live import or ingest validation complete.
