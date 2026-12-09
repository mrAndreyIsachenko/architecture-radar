# summonlabs/Agent-Runtime

- Repository: https://github.com/summonlabs/Agent-Runtime
- Review date: 2026-12-09
- Current commit reviewed: `8c48ce61490662ce86b69d812d2e491a83892739`
- Commit date: 2026-11-14T17:19:14Z
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: initial review of the current head; no prior architecture card was on file.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially durable agent workflows, checkpointed execution, recovery after interruption, and commit-safe side-effect handling. The reusable mechanism is the authority-gated action lifecycle, not the agent-runtime branding.

## Verified Flow

Action declaration -> `admit_action` -> `authorize_action` -> `dispatch_action` / `dispatch_and_execute` -> completion validation -> `commit_action` -> durable `save` / `load` -> `recover` / `resume` with fresh authority and stale-binding rejection.

- E1 source verified: `src/runtime_dispatch.cpp` enforces stale-action, policy, budget, dependency, checkpoint, and side-effect gates before dispatch and commit.
- E1 source verified: `src/runtime_persist.cpp` performs atomic save/load with candidate-state validation and explicit recovery preparation for restored state.
- E1 source verified: `src/runtime.cpp` keeps generation fencing, terminal states, and lifecycle transitions explicit.
- E2 test verified: `tests/test_regression.cpp` covers non-repeatable side effects, checkpoint recovery, and restart-safe ambiguity handling.
- E2 test verified: `tests/test_persistence.cpp` covers deterministic save/load, corruption rejection, and recovery-path persistence semantics.
- E2 test verified: `tests/test_distributed.cpp` covers distributed dispatch, stale authority rejection, and commit gating under distributed assumptions.

## Architecture

Principal components:

- Authority-fenced runtime and action state machine.
- Generation-bound persistence and recovery.
- Explicit side-effect classes with ambiguity tracking.
- Local and distributed dispatch paths.
- Regression and persistence tests that pin restart behavior.

Most interesting mechanism: the runtime treats commit as a validation step against current authority, not as a blind acknowledgement of prior completion. A completed attempt still cannot become current unless the runtime, policy, binding, and checkpoint state all still agree.

Baseline comparison: a simpler runtime would store prompts and tool outputs and trust replay to reconstruct safe progress. This runtime instead fences action, attempt, and checkpoint authority separately and preserves ambiguity when a side effect may already have occurred.

## Reuse Guidance

Reusable:

- Fence dispatch and commit with explicit current-authority checks.
- Keep side-effect ambiguity distinct from failure.
- Use generation-bound save/load and recovery state.
- Reject stale bindings before progress becomes authoritative.

Do not copy:

- Do not assume a saved ledger alone makes restart safe.
- Do not collapse ambiguity into failure when a side effect may already have happened.
- Do not remove the generation fences that make commit rejection meaningful.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Save/load is candidate-state validated and atomic.
- Commit validation rechecks current authority instead of trusting earlier dispatch.
- Regression tests pin ambiguity handling, recovery, and deterministic persistence.

Experimental or incomplete for our needs:

- The review still needs a live process-kill and restart cycle on the same ledger.
- The restart path is source-backed, but not yet operationally proven under the current runtime host.

Hidden costs and failure modes:

- Strong fencing increases state-machine complexity.
- Recovery can surface ambiguous actions that require manual or external reconciliation.
- Persisted state is only safe if current authority is restored and rebound correctly.

Adoption experiment:

Kill the runtime after a request prefix or top-level tool call has been flushed, restart the same ledger, and confirm that the same request prefix and side-effect state reappear without duplicate execution.

## Candidate Patterns

- `authoritative action commit gate`
- `durable side-effect ambiguity tracking`
- `generation-fenced runtime recovery`

## Previous Reviews

No previous review was on file for this repository.
