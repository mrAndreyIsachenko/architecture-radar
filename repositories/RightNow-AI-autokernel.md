# RightNow-AI/autokernel

- Repository: https://github.com/RightNow-AI/autokernel
- Review date: 2026-12-18
- Current commit reviewed: `49302f8b0ec97afc6f087e082e67766f556471fd`
- Commit date: 2026-11-17T19:08:59-08:00
- Branch: `main`
- Previous commit reviewed: `78435821cc3d5756ba6ee1785c397f6d8fa8c90d`
- Material changes since previous review: the current head splits the benchmark surface into decode-step and prefill-TTFT modes, adds a grouped-query prefill attention kernel with paged KV support, and hardens comparison logic around identity, occupancy, and event-gap accounting.
- Decision: track

## Problem Fit

This repository informs `ai-llm-systems`, especially long-running optimization loops and benchmarking workflows that need to separate measurement, verification, and promotion. The reusable mechanism is not the RightNow branding; it is the persisted benchmark harness with explicit identity checks, windowed decode accounting, and oracle-backed validation around attention kernels.

## Verified Flow

`engine/prefill_ttft.py` sends one streaming completion at a time, measures TTFT, and checks prefix-cache evidence -> `engine/decode_step.py` streams concurrent completions, records SSE chunk timelines, computes a common event-gap window, and samples `/metrics` for occupancy evidence -> `kernels/gqa_prefill_attention.py` implements the grouped-query prefill kernel against contiguous or paged KV caches -> `reference.py` provides the float32 oracle for the same long-context attention shape -> `engine/test_decode_step.py` and `tests/test_gqa_prefill_attention*.py` pin the comparison contract, identity deltas, page-table coverage, and kernel correctness.

- E1 source verified: `engine/prefill_ttft.py::measure`, `stream_first_token`, and `judge_leg` measure TTFT, cache hits, and warm/cold validity on a live server.
- E1 source verified: `engine/decode_step.py::measure`, `analyze`, and `occupancy_evidence` compute the exact-B common window, sampled occupancy bounds, and event-gap evidence.
- E1 source verified: `kernels/gqa_prefill_attention.py::gqa_prefill_attention_kernel` implements the block-wise online softmax, paged KV lookup, and bottom-right causal masking for long prefill chunks.
- E1 source verified: `reference.py::gqa_prefill_attention_ref` defines the float32 oracle for contiguous and paged grouped-query attention.
- E2 test verified: `engine/test_decode_step.py::ComparisonTests` rejects identity mismatches, legacy schema misuse, and unverified occupancy / event-gap claims.
- E2 test verified: `tests/test_gqa_prefill_attention.py::OracleTests`, `PagedTests`, and `ConfigTests` cover the oracle, page-table coverage, FLOP accounting, and calibrated peak selection.
- E2 test verified: `tests/test_gqa_prefill_attention_kernel.py::StarterKernelTests` checks the Triton kernel against the oracle across chunk sizes, head layouts, and paged KV shapes.

## Architecture

Principal components:

- `bench.py`: hardware detection and top-level benchmark orchestration.
- `engine/prefill_ttft.py`: single-request TTFT and prefix-cache harness.
- `engine/decode_step.py`: batched decode-step harness with event-gap accounting and sampled occupancy evidence.
- `kernels/gqa_prefill_attention.py`: Triton implementation of the grouped-query prefill attention kernel.
- `reference.py`: float32 oracle used by the tests and the benchmark comparisons.
- `engine/test_decode_step.py` and `tests/test_gqa_prefill_attention*.py`: offline regression gates for identity, occupancy, oracle, and page-table behavior.

Most interesting mechanism: the decode benchmark does not trust a single latency number. It constrains the run by identity, samples occupancy within the measured window, and distinguishes windowed decode throughput from full-stream rates so the comparison logic can refuse inexact or mismatched measurements instead of silently normalizing them away.

Baseline comparison: a conventional benchmark would report one aggregate throughput number or a single TTFT value. This repository exposes the windowed accounting, sampled occupancy, and oracle-backed long-context attention path separately so the benchmark can reject unqualified results.

## Reuse Guidance

Reusable:

- Keep benchmark identity and workload-shape checks separate from the timing loop.
- Use a bounded sample window for occupancy rather than claiming scheduler-level proof from one poll.
- Preserve both oracle and measured paths for long-context kernel validation.
- Treat warm/cold cache behavior as a first-class measurement dimension.

Do not copy:

- Do not copy the workspace-specific result schema without an adapter.
- Do not treat sampled occupancy as a substitute for true scheduler traces.
- Do not assume these formulas generalize without hardware-specific calibration.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The benchmark scripts encode explicit identity validation and refusal modes.
- The oracle and kernel tests cover contiguous and paged KV layouts.
- The benchmark separates windowed accounting from full-stream accounting.

Experimental or incomplete for our needs:

- The benchmark still depends on CUDA, Triton, and a live serving endpoint for the new measurements.
- The identity-based comparison rules are strict and will refuse mixed result files.
- No end-to-end production harness outside GPU benchmarking is present.

Hidden costs and failure modes:

- A stale or mismatched identity file can invalidate an otherwise correct timing run.
- Sampled occupancy can fail coverage even when the benchmark appears to complete.
- The paged KV path increases kernel and calibration complexity.

Adoption experiment:

Run `engine/decode_step.py` and `engine/prefill_ttft.py` against a live vLLM endpoint on the target GPU, then confirm the common-window decode rate, sampled occupancy coverage, and warm-cache speedup remain stable across repeated runs.

## Candidate Patterns

- `oracle-bounded GQA prefill window`
- `sampled occupancy evidence`
- `prefix-cache TTFT gate`

## Previous Review

The earlier review covered the persisted optimization loop at `78435821cc3d5756ba6ee1785c397f6d8fa8c90d` in the [2026-10-01 report](../reports/2026-10-01.md). That evidence remains valid for the orchestration shape, but the current head adds a materially different benchmark surface and kernel path.
