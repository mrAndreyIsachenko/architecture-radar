# TencentCloud/TencentDB-Agent-Memory

- Repository: https://github.com/TencentCloud/TencentDB-Agent-Memory
- Review date: 2026-12-12
- Current commit reviewed: `8dd01fedd2741b75503a1c0b8acd3beb69e97a50`
- Commit date: 2026-12-11T17:18:31+08:00
- Branch: `feat/server_team`
- Previous commit reviewed: `274e549069ad780e411d70e6fff51f6a977d81d3`
- Material changes since previous review: The earlier review covered marker-gated request rewriting and session-init orchestration; this review adds the wiki-source import selection path, stable external-id filename mapping, and result reporting for partial failures and invalid selections.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially context engineering, evidence ingestion, tool injection, provenance-aware request rewriting, and session-scoped memory writes. The reusable mechanism in this head is the staged pipeline that validates external wiki selection, fetches content, writes durable raw files, and preserves stable filenames across rename churn.

## Verified Flow

`MemoryKnowledge/src/server.ts` mounts the wiki-source routes -> `MemoryKnowledge/src/wiki-source/routes.ts` validates actor headers, JSON input, wiki/provider IDs, and credential presence -> `runImport()` in `MemoryKnowledge/src/wiki-source/import-runner.ts` resolves the provider, lists pages, validates selected page IDs, and falls back from batched `fetchPages()` to per-page `fetchPage()` -> `buildFilename()` uses the list-stage title plus `externalId` and a per-run uniqueness set to avoid collisions -> `MemoryKnowledge/src/store/wiki-service.ts` persists and reloads the provider-scoped `import-map.json` so rename churn reuses a stable filename -> `MemoryPanel/web/src/pages/WikiPage/components/wiki-import-result-dialog.tsx` renders imported, failed, and warning counts for the operator.

- E1 source verified: `MemoryKnowledge/src/server.ts:1-160` mounts the wiki-source routes in the main application.
- E1 source verified: `MemoryKnowledge/src/wiki-source/routes.ts:1-160` validates request identity and dispatches the list/import endpoints.
- E1 source verified: `MemoryKnowledge/src/wiki-source/import-runner.ts:1-260` implements page selection validation, batch fetch, fallback fetch, filename generation, and import-map persistence.
- E1 source verified: `MemoryKnowledge/src/store/wiki-service.ts:814-900` persists and reloads `import-map.json` as a provider-scoped filename map.
- E1 source verified: `MemoryPanel/web/src/pages/WikiPage/components/wiki-import-result-dialog.tsx:1-40` renders the import result summary.
- E2 test verified: `MemoryKnowledge/src/wiki-source/import-selection.test.ts:1-130` covers missing selections, directory-only selections, empty selections, and single-page selection with stable filenames.

## Architecture

Principal components:

- Hono route factory for list and import endpoints.
- Import executor that handles batch fetch, fallback fetch, selection validation, and write batching.
- Persistent filename map keyed by provider and external page ID.
- Result dialog that surfaces imported, failed, and warning counts to the operator.
- Storage-backed wiki service that owns raw file persistence and import-map durability.

Most interesting mechanism: the pipeline decouples selection validation from content fetch/write and then persists a provider-scoped filename map so external rename churn does not create a new file or overwrite a different page's slot. The current run also makes partial failure explicit in the UI instead of burying it in logs.

Baseline comparison: a simple import flow would derive filenames from the current title on each run and treat rename churn as a fresh file. This code preserves a stable identity across runs and exposes missing selections and partial failures explicitly.

## Reuse Guidance

Reusable:

- Use explicit selection validation before fetch/write.
- Preserve stable file identity with a provider-scoped external-ID map.
- Keep batch fetches fast, but degrade to per-page fetches when the bulk path fails.
- Surface partial failure state to the operator instead of treating it as a silent success.

Do not copy:

- Do not treat the title as a stable identifier across runs.
- Do not skip a persistent import map if rename churn matters.
- Do not hide failed selections behind a successful aggregate count.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The selection semantics are covered by a dedicated test suite.
- The import pipeline degrades from batch fetch to per-page fetch instead of failing the whole run immediately.
- The persistent filename map is provider-scoped and writable through the storage layer that already owns raw-file durability.
- The UI reports the result of the import instead of leaving the operator to infer it from logs.

Experimental or incomplete for our needs:

- The live upstream/backend import path still needs operational validation.
- The import-map durability is only source-backed so far; rename churn still needs a real deployment proof.
- The repo still carries the older proxy-memory surface, so the architecture is broader than the selected mechanism.

Hidden costs and failure modes:

- A stale or missing import map can regress rename stability to the old title-based behavior.
- Batch fetch fallback can hide provider instability unless warnings are reviewed.
- The selection API still depends on correct identity headers and a valid provider binding.

Adoption experiment:

Run the import path against a real provider and persistent backend, rename one external page between runs, and confirm the same external ID still resolves to the same on-disk filename while failed selections are reported back to the operator.

## Candidate Patterns

- `stable external-id filename map`
- `selection-validating wiki import pipeline`
- `partial-failure import result reporting`

## Previous Reviews

The [2026-10-10 report](../reports/2026-10-10.md) examined marker-gated request rewriting, session-init orchestration, and outbound-body verification at `274e549069ad780e411d70e6fff51f6a977d81d3`. The [previous card](https://github.com/mrAndreyIsachenko/architecture-radar/blob/591083a2bcc57b16fc2596c8fd2d78759c4c4f7a/repositories/TencentCloud-TencentDB-Agent-Memory.md) preserves the older layered session-recovery review at `8b86874a2daea49e3ff0fb53d699203146c5c77d`. This review adds the wiki-source import path and does not mark the operational validation gap as completed.
