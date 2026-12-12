# summonlabs/Agent-Runtime

- Repository: https://github.com/summonlabs/Agent-Runtime
- Review date: 2026-12-12
- Current commit reviewed: `8c48ce61490662ce86b69d812d2e491a83892739`
- Commit date: 2026-11-14T17:19:14Z
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: first review
- Decision: selected

## Problem Fit

This repository informs `ai-llm-systems`, especially durable agent execution, authority fencing, replay-safe persistence, and conservative recovery after a restart. The reusable mechanism is the runtime boundary that refuses stale work and rebuilds state before admitting new dispatches, not the sample agent surface.

## Verified Flow

`dispatch_action` accepts an action only after it passes generation checks, lifecycle checks, checkpoint gating, epoch and boot fences, policy checks, dependency checks, and side-effect safety checks -> `dispatch_and_execute` binds the action to the appropriate binding and records execution state -> `commit_action` persists the final transition -> `save` and `load` serialize and restore durable runtime state with recovery reindexing -> the persistence and distributed tests verify deterministic restore, stale completion rejection, and fresh-authority recovery.

- E1 source verified: `include/agent_runtime/runtime.hpp` defines the runtime options, action specification, dispatch result, and recovery context types that the rest of the runtime uses.
- E1 source verified: `src/runtime_impl.hpp` centralizes state reindexing, durable serialization guards, stale-authority classification, and recovery classification helpers.
- E1 source verified: `src/runtime_persist.cpp` saves runtime state atomically, reloads durable state with validation, and rebuilds indexes after load.
- E1 source verified: `src/runtime_dispatch.cpp` rejects stale, cancelled, superseded, over-budget, or unsafe actions before dispatching anything.
- E2 test verified: `tests/test_persistence.cpp` covers deterministic save/load, corruption rejection, stable serialization, and recovery-only restore paths.
- E2 test verified: `tests/test_distributed.cpp` covers process-loss recovery, stale completion rejection, and resumed incarnations on fresh authority.

## Architecture

Principal components:

- Runtime identity and lifecycle model.
- Action records with generation, policy, run, step, and boot fences.
- Atomic persistence and recovery with index rebuilding.
- Dispatch gates for budget, dependency, and side-effect safety.
- Distributed recovery tests that exercise fresh authority after restart.

Most interesting mechanism: the runtime treats dispatch as a privilege that must be revalidated against multiple generations and runtime identities before side effects can occur. That is stronger than a normal agent loop because authority is not implied by the in-memory object; it must still match the persisted runtime context after load.

Baseline comparison: a conventional agent runtime often trusts the in-memory controller and only persists a coarse session blob. This runtime fences each action against runtime epoch, coordinator epoch, run generation, step generation, policy generation, and boot identity before it lets execution proceed.

## Reuse Guidance

Reusable:

- Model action dispatch as a gated privilege, not a direct method call.
- Require saved state to reindex and revalidate before the runtime becomes active again.
- Keep policy, dependency, and side-effect gates separate so the failure reason stays legible.
- Use tests that prove stale completions are rejected after authority changes.

Do not copy:

- Do not copy the entire runtime shape as a generic agent product if the only need is recovery fencing.
- Do not assume the current durability model is sufficient without a live restart or failure-injection run.
- Do not weaken the generation fences just to reduce dispatch friction.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The dispatch path is explicit and hard to confuse with a happy-path only executor.
- Recovery is not a best-effort guess; it is a validated path with index rebuilding and validation.
- The tests exercise persistence, stale state, and distributed recovery behavior directly.

Experimental or incomplete for our needs:

- The repository still needs a live process-kill and restart proof on the same ledger.
- The review did not validate a real external side effect surviving recovery without duplication.

Hidden costs and failure modes:

- Multiple authority fences can make debugging more complex if callers do not preserve the reason for each rejection.
- Recovery can look safe in unit tests while still missing one important process-kill window.
- Stronger generation checks increase the chance that stale work is rejected, which is correct but may surprise users who expect resumption to be automatic.

Adoption experiment:

Kill the runtime after an action has been authorized but before commit, restart against the same ledger, and confirm the resumed runtime rejects stale completion while preserving the durable state projection.

## Candidate Patterns

- `authority-fenced action lifecycle`
- `checkpoint-validated recovery gate`
- `durable runtime state projection`
