# gnuradio/gnuradio

- Repository: https://github.com/gnuradio/gnuradio
- Review date: 2026-12-03
- Current commit reviewed: `ce7ce9da09eb654bab51f2c62fc1a1437d6e92dd`
- Commit date: 2026-11-26T14:16:03+01:00
- Branch: `main`
- Previous commit reviewed: `aee9fd3f79389c4282a98e8d62c8405c73fd91df`
- Material changes since previous review: fixes `io_signature` equality and formatter behavior, and adds tests that pin stream-bound comparison and invalid-range construction.
- Decision: track

## Problem Fit

This repository informs `satellites-space-systems`, especially RF processing, delayed-connectivity ground loops, and long-running flowgraph reconfiguration. The reusable mechanism is the top-block runtime plus the I/O signature contract that can flatten, validate, restart, and now compare stream layouts without rebuilding the application around it.

## Verified Flow

`io_signature::make` constructs the stream layout, the constructor validates min/max bounds and item sizes, `operator==` compares stream bounds plus item sizes, and the formatter renders min/max and size ranges -> `qa_io_signature.cc` exercises equality, invalid bounds, infinite streams, and repeated size fallback -> the top-block runtime remains the broader restart mechanism already reviewed earlier.

- E1 source verified: `gnuradio-runtime/lib/io_signature.cc:30-36,65-79,133-202` implements construction, bounds validation, stream-size accessors, equality, and the formatter hook.
- E1 source verified: `gnuradio-runtime/include/gnuradio/io_signature.h:39-199` exposes the I/O signature API and the formatter contract.
- E2 test verified: `gnuradio-runtime/lib/qa_io_signature.cc:15-53` exercises equality, invalid bounds, infinite streams, and repeated-size behavior.
- Previously established evidence retained from the prior review: `gnuradio-runtime/lib/top_block_impl.cc` and the `qa_gr_*` tests still cover lock/unlock restart behavior and remain the broader runtime baseline.

## Architecture

Principal components:

- I/O signature value object that describes stream bounds and item sizes.
- Formatter support that makes the signature printable in a structured way.
- Top-block orchestration layer over a flattened runtime graph.
- Regression tests that pin equality and constructor behavior.

Most interesting mechanism: the signature now has explicit value semantics for stream bounds. That matters because block contracts are often compared, logged, and propagated through the runtime; if the bounds are not part of equality, two signatures can look interchangeable when they are not.

Baseline comparison: a looser implementation would only compare item sizes and ignore stream counts. This version keeps stream bounds visible in both equality and human-readable formatting, which reduces silent contract drift when blocks are reconfigured.

## Reuse Guidance

Reusable:

- Compare stream contracts on both bounds and item sizes.
- Make the formatter show the same contract shape that equality uses.
- Keep small runtime invariants backed by direct unit tests.
- Preserve the broader lock/grow/restart behavior already reviewed earlier.

Do not copy:

- Do not treat the I/O signature equality as a substitute for the larger restart contract.
- Do not assume a pretty formatter adds correctness by itself.
- Do not copy the DSP runtime unless you need the same block-contract model.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The equality contract is explicit and directly tested.
- The formatter now reflects the same contract shape that equality uses.
- The broader top-block runtime still retains its restart and lock semantics from the prior review.

Experimental or incomplete for our needs:

- The current delta is a correctness and inspection fix, not a live workload validation.
- The runtime is large and general-purpose, so the reusable mechanism is easy to miss behind the breadth.
- Signal-processing workloads still need corpus and hardware-specific tuning.

Hidden costs and failure modes:

- Unlocking the wrong thread can deadlock reconfiguration.
- A bad restart can rebuild a valid graph that is still semantically wrong for the intended RF chain.
- Equality still ignores buffer-type comparison, so code that depends on buffer types must not assume signature equality is complete.

Adoption experiment:

Run a live flowgraph, compare old and new I/O signatures after reconfiguration, and confirm the scheduler resumes without deadlock while the signature formatter and equality checks continue to agree about the block contract.

## Candidate Patterns

- `validated io_signature equality`
- `stream-range formatter`
- `lock-gated flowgraph restart`

## Previous Reviews

The prior review covered flowgraph flattening, lock/unlock restart, and scheduler recreation. This update only tightens the block-contract side of the runtime; it does not replace the larger restart experiment.
