# deepseek-ai/deepseek-harness

- Repository: https://github.com/deepseek-ai/deepseek-harness
- Review date: 2026-12-15
- Current commit reviewed: `5cbf6b8d614020bb10f4c1343b0f26c61a40767f`
- Commit date: 2026-12-14T15:48:01+08:00
- Branch: `master`
- Previous commit reviewed: `d743267388641bc76f17c45ce8b4c231aed1d32c`
- Material changes since previous review: the current head is a merge that adds computer-use consent docs, UI updates, and source changes in the CUA access path and agent-loop ownership model. The earlier review focused on checkpoint-before-dispatch and sandbox-mode replay at the previous head; this review updates the reusable mechanism to include durable application-consent projection, app-activity reconciliation, and factory-owned agent teardown.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially application consent, native helper lifecycle control, live app-status projection, and durable agent-loop teardown. The reusable mechanism is not the computer-use UI; it is the split between persisted application-grant state, runtime app-activity projection, and ownership-aware agent publication and disposal.

## Verified Flow

Application and session input -> `ApplicationAccess.select()` resolves native identity, matches or persists allow/deny decisions, and reuses or invalidates handles when the saved grant changes -> `CuaAccess` exposes durable consent, system-input configuration, PTC persistence, and native permission status as remote controls -> `ctx.on('cua/operation-submit')` records app usage, `ctx.on('session/event')` triggers reconciliation, and `recordAppAccess` / `pruneSessionAppOperations` / `projectSessionApps` compute first-seen ordering plus running/done/inactive status with a 60-second active window -> `AgentLoop` owns create/resume/createFromData publication, tracks pending wrappers, and aborts live initialization and teardown deterministically -> tests verify revoke/re-ask flows, in-flight revoke behavior, cancellation-aware dispose, selected-handle reuse, status projection, and live assistant attempt settlement.

- E1 source verified: `packages/computer-use/cua/src/application-access.ts:51-214` owns application consent, persistent grants, revocation, retry, and handle selection.
- E1 source verified: `packages/computer-use/cua/src/access.ts:64-257` exposes consent, system-input, PTC, app-status, and native permission controls as the remote service surface.
- E1 source verified: `packages/computer-use/cua/src/session-apps.ts:38-139` records app activity, prunes stale operator records, projects status, and computes expiry.
- E1 source verified: `packages/core/agent-loop/src/index.ts:49-618` owns factory teardown, abortable creation, publication, and wrapper tracking for live agents.
- E2 test verified: `packages/computer-use/cua/tests/access.spec.ts:85-253` covers retry, revocation, cancellation, selected-handle reuse, and live permission checks.
- E2 test verified: `packages/computer-use/cua/tests/session-apps.spec.ts:21-107` covers app deduplication, pruning, projection, and wire-field equality.
- E2 test verified: `packages/core/agent-loop/tests/loop.spec.ts:97-250` covers legacy config handling, dense assistant settlement, abandoned live attempts, retry behavior, and pre-start failure handling.

## Architecture

Principal components:

- `ApplicationAccess` for durable allow/deny decisions and session-scoped handle selection.
- `CuaAccess` as the remote control surface for consent, native permission, PTC persistence, and app projections.
- Session-app tracking helpers that preserve operator causality and status aging.
- `AgentLoop` factory ownership that joins publication, teardown, and pending work.

Most interesting mechanism: consent and app activity are projected from durable state, not inferred from the transient native helper call. The runtime can revoke a reusable identity, keep active operations alive, re-ask later, and still present live app status from reconciled session records. Separately, the agent loop owns publication and teardown so callers do not become accidental lifecycle managers.

Baseline comparison: a simpler computer-use runtime would ask once, forward the answer, and let the caller own cleanup. DeepSeek Harness instead keeps app consent durable, reconciles app activity from real operations, and makes the loop factory responsible for joining creation, publication, and shutdown.

## Reuse Guidance

Reusable:

- Keep consent state separate from transport state and from native helper discovery.
- Use app-activity projection to expose operator-facing status instead of exposing raw helper events.
- Make lifecycle ownership explicit in the agent loop so shutdown can join in-flight publication and cleanup.
- Preserve live operations across revocation when the policy only invalidates future access.

Do not copy:

- Do not copy the docs/UI surface as the reusable mechanism.
- Do not assume the current tests prove the live native helper path.
- Do not collapse consent, app tracking, and teardown into one monolithic service.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Consent, revocation, and retry are persisted instead of being treated as ephemeral prompts.
- App activity is projected from explicit operator/session records and pruned deterministically.
- The agent loop tracks pending wrappers and joins teardown rather than dropping in-flight work.
- Tests cover the key state transitions and error cases around revoke, dispose, and assistant settlement.

Experimental or incomplete for our needs:

- The reviewed evidence still needs a live native helper run that exercises the current access path under real OS behavior.
- The app-activity projection uses timers and session reconciliation that still need operational proof with real handles and real session churn.

Hidden costs and failure modes:

- Timer-based status aging can hide stale state if reconciliation does not run on schedule.
- Consent changes are only safe if all native operations route through the same access layer.
- Factory-owned teardown is safer than caller-owned cleanup, but it adds coordination overhead for create/resume/publish paths.

Adoption experiment:

Run the current helper against a live app, select the app, revoke it while an operation is active, dispose the loop during cancellation, and confirm that the projected status, live operation, and teardown ordering remain consistent.

## Candidate Patterns

- `durable application-consent projection`
- `factory-owned agent teardown`
- `session-scoped app-activity aging`

## Previous Reviews

The [2026-10-13 report](../reports/2026-10-13.md) examined checkpoint-before-dispatch and sandbox-mode replay at the previous head. The earlier [2026-10-10 report](../reports/2026-10-10.md) examined SDK transport, notification routing, and bundled-runtime cleanup. The open runtime and restart experiments remain in the backlog; this review adds the current-head consent and teardown surface but does not mark the live helper path completed.
