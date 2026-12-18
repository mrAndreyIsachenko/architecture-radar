# TencentCloud/TencentDB-Agent-Memory

- Repository: https://github.com/TencentCloud/TencentDB-Agent-Memory
- Review date: 2026-12-18
- Current commit reviewed: `8dd01fedd2741b75503a1c0b8acd3beb69e97a50`
- Commit date: 2026-12-11T17:18:31+08:00
- Branch: `feat/server_team`
- Previous commit reviewed: `274e549069ad780e411d70e6fff51f6a977d81d3`
- Material changes since previous review: the current head adds a team-memory master switch, user-session-default resolution, a session-trace upload boundary, and a v3 session record route, so the proxy now has a more explicit control plane across request admission, user defaults, and persistence.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially context engineering, proxy orchestration, session-scoped memory writes, and provenance-preserving request rewriting. The reusable mechanism is not the product branding; it is the staged proxy that resolves defaults, gates memory features, records per-call traces, and persists v3 session records with explicit identity headers.

## Verified Flow

`MemoryProxy/src/server.ts` routes agent-prefixed traffic and installs the session and metadata endpoints -> the protocol runners in `MemoryProxy/src/pipeline/runners/{anthropic,openai-chat,codex,workbuddy}.ts` extract the incoming body, call `createSessionCallSeed`, and consult `stageTeamMemorySwitch` before continuing -> `resolveUserSessionDefault` in `MemoryProxy/src/session/user-default.ts` resolves an account-level team/agent/task triple and either stages a default-binding notice or falls back to the interactive form flow -> `buildSessionCallContext` and `submitSessionCall` in `MemoryProxy/src/session-trace/index.ts` package the accepted turn, upload it asynchronously, and index the stored object -> `MemoryCore/src/gateway/v3-session-router.ts` validates `/v3/session/add` identity headers and record bodies -> `MemoryCore/src/core/session/session-record.ts` validates the session record and writes it through the storage adapter -> `MemoryCore/src/metadata/service/user-session-default-service.ts` performs the ownership, team membership, agent visibility, and task checks before persisting user defaults.

- E1 source verified: `MemoryProxy/src/tdai/team-memory-switch.ts::fetchTeamMemoryEnabled` reads the `team_memory.enabled` global config row from Core and fail-opens on any fetch or parse failure.
- E1 source verified: `MemoryProxy/src/session/user-default.ts::resolveUserSessionDefault` checks the current team list, agent visibility, and task membership before accepting a user-level default.
- E1 source verified: `MemoryProxy/src/session/user-default.ts::buildDefaultBindingNoticeIfApplicable` constructs the user-visible binding notice that the runners prepend to the stream or response payload.
- E1 source verified: `MemoryProxy/src/session-trace/index.ts::createSessionCallSeed`, `buildSessionCallContext`, and `submitSessionCall` turn each accepted request into a recorded online session call.
- E1 source verified: `MemoryCore/src/gateway/v3-session-router.ts::handleV3SessionRoute` validates identity headers, body shape, and write deadlines for `/v3/session/add`.
- E1 source verified: `MemoryCore/src/core/session/session-record.ts::validateSessionAddBody` and `writeSessionRecord` enforce the record envelope and persist the validated call or turn.
- E1 source verified: `MemoryCore/src/metadata/service/user-session-default-service.ts::set`, `get`, and `delete` enforce ownership and membership before writing the account default.
- E2 test verified: `MemoryCore/src/core/skill/skill-core.replace.test.ts` exercises the repo's persistence/versioning discipline on a real store, which is the closest executable regression suite I found near the new control plane; the new user-default/session-trace path itself still lacks a dedicated unit test.

## Architecture

Principal components:

- `MemoryProxy/src/server.ts`: route factory and top-level gates.
- `MemoryProxy/src/tdai/team-memory-switch.ts`: fail-open team-memory feature switch.
- `MemoryProxy/src/session/user-default.ts`: account-default resolution and user-facing notices.
- `MemoryProxy/src/session-trace/index.ts`: per-call trace assembly and upload queue.
- `MemoryCore/src/gateway/v3-session-router.ts`: v3 session upload route and write timeout.
- `MemoryCore/src/core/session/session-record.ts`: session record validator and object-key layout.
- `MemoryCore/src/metadata/service/user-session-default-service.ts`: ownership and membership enforcement for default bindings.

Most interesting mechanism: the proxy now combines a per-instance feature switch with a user-level default-binding resolver. That lets the request path decide whether team memory is active, whether a user default is still valid, and whether the accepted turn should be recorded into the v3 session envelope, all while keeping the fallback paths explicit and fail-open.

Baseline comparison: a simpler proxy would forward requests, maybe inject memory, and hope the downstream service can recover. This implementation makes the admission gate, session default resolution, trace upload, and session persistence separate stages with explicit identity and validation boundaries.

## Reuse Guidance

Reusable:

- Keep feature toggles in a dedicated fetcher with a safe default.
- Resolve account defaults lazily against current membership and visibility state.
- Record accepted turns through a separate session-trace boundary instead of mixing trace upload with request forwarding.
- Validate v3 persistence envelopes at the route boundary before touching storage.

Do not copy:

- Do not copy the large protocol matrix unless your proxy really spans those clients.
- Do not assume the default-binding notice can be delegated to the model; the repo's own comments show why it must be injected by the proxy.
- Do not treat process-local fallback storage as an acceptable deployment target.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The current head has explicit route boundaries for session persistence and metadata updates.
- Feature gating, default resolution, and persistence are split into separate modules.
- The session record validator and metadata service both reject malformed or unauthorized writes before persistence.

Experimental or incomplete for our needs:

- The new `user-session-default` and `session-trace` path still lacks a dedicated unit test suite.
- The review did not run a live proxy against a real upstream and persistent backend.
- The feature switch is fail-open, which is operationally convenient but weakens hard-fail guarantees.

Hidden costs and failure modes:

- A missing or stale default binding can silently fall back to the interactive form path.
- The session-trace uploader introduces an asynchronous persistence path that can fail independently from the upstream request.
- Fail-open gating can hide a misconfigured Core until traffic is exercised.

Adoption experiment:

Run the proxy against a real upstream and persistent backend, then verify that the team-memory switch, user-default resolution, default-binding notice, and `/v3/session/add` persistence all survive a restart without losing the current session binding.

## Candidate Patterns

- `team-memory master switch`
- `user-default resolution gate`
- `session-trace upload boundary`
- `v3 session record envelope`

## Previous Review

The earlier review covered the marker-gated rewrite pipeline at `274e549069ad780e411d70e6fff51f6a977d81d3` in the [2026-10-10 report](../reports/2026-10-10.md). The current head keeps that control-plane shape, but adds a more explicit default-binding and session-record boundary across proxy and core.
