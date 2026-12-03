# TencentCloud/TencentDB-Agent-Memory

- Repository: https://github.com/TencentCloud/TencentDB-Agent-Memory
- Review date: 2026-12-03
- Current commit reviewed: `db13b442f425cbb0f1ff23531cc3ee28f1d08520`
- Commit date: 2026-11-19T15:12:02+08:00
- Branch: `feat/server_team`
- Previous commit reviewed: `274e549069ad780e411d70e6fff51f6a977d81d3`
- Material changes since previous review: release v2.0.4 adds an opaque request-preparation bridge, session-trace upload/indexing, scene extraction, memory-prompt templating, and expanded QA hooks. The release is the architectural delta worth pinning; the later branch head is only maintenance churn.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially agent memory, context engineering, request rewriting, provenance-aware session tracing, and scene-oriented memory extraction. The reusable mechanism is the proxy plus staged pipeline, not the product-facing memory branding.

## Verified Flow

`MemoryProxy/src/request-prepare-adapter.ts` parses `costGuard.options.requestPrepare`, dynamically imports the optional private extension, falls back to a no-op when the extension is missing or too old, and forwards only opaque config plus transport context -> `MemoryProxy/src/session-trace/index.ts` classifies requests, derives a session identity, builds the trace payload, tees error bodies, and enqueues upload/index writes -> `MemoryCore/src/core/scene/scene-extractor.ts` drives LLM-backed scene extraction inside a sandboxed workspace, with checkpoints, backups, storage indirection, and late-arrival bookkeeping -> `MemoryProxy/scripts/qa/p1-api-test.sh` and `MemoryProxy/scripts/qa/p1-dump-verify.py` validate the rewritten body, header preselection, mem-command behavior, and outbound payload shape.

- E1 source verified: `MemoryProxy/src/request-prepare-adapter.ts:1-220` implements the optional request-preparation bridge, the no-op fallback path, and the opaque stage configuration contract.
- E1 source verified: `MemoryProxy/src/session-trace/index.ts:1-240` implements trace seeding, session identity projection, error-body teeing, and upload/index fan-out.
- E1 source verified: `MemoryCore/src/core/scene/scene-extractor.ts:1-240` implements the sandboxed extraction runtime, prompt construction, checkpoint-backed backup flow, and late-arrival bookkeeping.
- E2 test verified: `MemoryProxy/scripts/qa/p1-api-test.sh:61-240` exercises model gating, header preselection, session-init, and mem-command flows.
- E2 test verified: `MemoryProxy/scripts/qa/p1-dump-verify.py:1-220` captures outbound requests to prove that the rewritten body, not just an intermediate log, contains the injected context.

## Architecture

Principal components:

- Optional request-preparation bridge with private-extension fallback semantics.
- Session-trace recorder that turns upstream calls into durable upload and index records.
- Scene-extraction runtime that rewrites memory blocks under a sandboxed workspace.
- Proxy QA scripts that exercise routing, preselection, memory commands, and outbound payload shape.

Most interesting mechanism: the host intentionally treats request preparation as an opaque, optional bridge. It passes through the stage config, ignores the private algorithm, and degrades to a no-op when the extension is absent or fails. That keeps the published proxy correct even when the private extension is unavailable, while the session-trace path still records the upstream body and indexes it for later retrieval.

Baseline comparison: a generic proxy would either hardcode the rewrite policy or fail the request when the extension is missing. This proxy keeps routing and request-preparation separate, records the upstream body as a first-class artifact, and sandboxes the extractor so memory materialization cannot roam outside the scene workspace.

## Reuse Guidance

Reusable:

- Use an opaque, optional request-preparation bridge when the host must not own the algorithm.
- Treat the upstream request body as a durable trace artifact, not just a transient log line.
- Sandboxed LLM extraction is safer when the filesystem boundary is the policy boundary.
- Keep QA scripts aimed at the outbound body, not the intermediate in-memory representation.

Do not copy:

- Do not copy the private extension boundary if you do not need the host/algorithm split.
- Do not assume the scene extractor is a general pattern for all memory workflows.
- Do not use the request-preparation bridge as a correctness dependency; it is deliberately optional.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The request-preparation bridge is optional and fail-soft by design.
- Session tracing records the call body and the storage index together, so the trace is not just an ephemeral log.
- The scene extractor keeps the LLM sandboxed to scene blocks and wraps its write path in checkpoint/backup discipline.
- QA coverage validates both the rewritten body and the emitted upstream payload.

Experimental or incomplete for our needs:

- The current review still does not run the proxy against a live upstream and persistent backend.
- The private request-preparation extension is opaque by design, so host-side source inspection cannot prove its internal heuristics.
- The scene extractor is intentionally LLM-driven and remains more brittle than a deterministic pipeline.

Hidden costs and failure modes:

- An absent or failing private extension should not break the proxy, but it does make behavior harder to reason about from the host alone.
- Session-trace uploads and scene extraction add latency and more moving parts to the memory path.
- The proxy still depends on the correctness of caller-supplied identity headers for the richer flows.

Adoption experiment:

Run the proxy against a live upstream plus a persistent backend, then validate that request-preparation, session-trace recording, and scene extraction all work end-to-end without losing the outbound payload shape or the session index.

## Candidate Patterns

- `opaque request-preparation bridge`
- `session-trace upload index`
- `sandboxed scene extractor`

## Previous Review

The earlier review covered marker-gated request rewriting and session-init orchestration. Earlier evidence remains pinned to `8b86874a2daea49e3ff0fb53d699203146c5c77d` in the [report for 2026-10-04](../reports/2026-10-04.md) and the [previous card](https://github.com/mrAndreyIsachenko/architecture-radar/blob/591083a2bcc57b16fc2596c8fd2d78759c4c4f7a/repositories/TencentCloud-TencentDB-Agent-Memory.md). Its open validation experiment remains in the backlog; this source review does not mark it completed.
