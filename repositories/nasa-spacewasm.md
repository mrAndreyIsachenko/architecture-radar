# nasa/spacewasm

- Repository: https://github.com/nasa/spacewasm
- Review date: 2026-11-30
- Current commit reviewed: `9324a33b0d9457210e6cc52d83f58793a25c958d`
- Commit date: 2026-11-25T16:34:33-08:00
- Branch: default branch at review time
- Previous commit reviewed: none
- Material changes since previous review: initial review; no prior repository review recorded.
- Decision: track

## Problem Fit

This repository informs `satellites-space-systems` through a deterministic WebAssembly runtime that can be used for constrained or delayed-connectivity execution. The reusable mechanism is the streaming validation and interpreter contract, not the application-specific benchmark harness.

## Verified Flow

Input stream -> `WasmStream` chunks feed the module reader -> `Module::new` and `Module::read` validate magic bytes, version, section ordering, duplicate names, memory/table import rules, and start-function constraints -> `Engine::invoke` and `Engine::resume` drive the interpreter state machine -> `Memory` allocates, bounds-checks, and grows deterministically -> integration tests reject malformed modules and cover the core interpreter flow.

- E1 source verified: `src/stream.rs` provides chunked input and stream discipline.
- E1 source verified: `src/module.rs` validates module structure and import/section constraints before execution.
- E1 source verified: `src/interpreter.rs` implements invoke, resume, trap handling, and interpreter state transitions.
- E1 source verified: `src/memory.rs` implements deterministic page-backed allocation, bounds checking, growth, and cleanup.
- E2 test verified: `tests/validation_rejections_integration.rs` covers module rejection cases.
- E2 test verified: `tests/core_integration.rs` covers the main interpreter and memory paths.

## Architecture

Principal components:

- `src/stream.rs` for chunked input handling.
- `src/module.rs` for structural validation and module loading.
- `src/interpreter.rs` for execution, pausing, resuming, and trap cleanup.
- `src/memory.rs` for deterministic page-backed memory management.

Most interesting mechanism: the interpreter is not just a bytecode runner. It validates the module incrementally, then keeps execution resumable with explicit memory behavior and trap cleanup so the host can reason about state transitions.

Baseline comparison: a simpler runtime would deserialize the full module and execute it without the same streaming validation and state discipline. SpaceWasm rejects malformed input earlier and keeps execution transitions explicit.

## Reuse Guidance

Reusable:

- Validate streamed input before executing it.
- Keep pause/resume semantics explicit in the interpreter API.
- Use deterministic page-backed memory with clear growth and bounds behavior.
- Make structural rejection cases testable before runtime behavior is exercised.

Do not copy:

- Do not copy the entire runtime unless you need the same WebAssembly embedding model.
- Do not assume the current review proves target-hardware performance or resource ceilings.
- Do not relax validation ordering without corresponding tests.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Strong structural validation before execution.
- Broad integration coverage for invalid-module rejection and core runtime behavior.
- Memory behavior is explicit and testable.

Experimental or incomplete for our needs:

- The review did not validate the runtime on a real embedder or target build.
- Host integration and resource ceilings still need live proof.

Hidden costs and failure modes:

- Streaming validation can fail late if the host only discovers invalid input after partial transfer.
- Deterministic memory growth still depends on host allocator behavior and target limits.
- Resume semantics need the host to preserve state correctly across interruptions.

Adoption experiment:

Run a streamed module through the interpreter on a target or simulator, then force pause/resume and memory growth at the limit to confirm the execution contract holds.

## Candidate Patterns

- `streaming validated wasm decode`
- `deterministic page-backed wasm memory`
- `pause/resume interpreter contract`
