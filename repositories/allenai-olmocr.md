# allenai/olmocr

- Repository: https://github.com/allenai/olmocr
- Review date: 2026-11-30
- Current commit reviewed: `f7cfe4c22098b154c76b6ec950d1c0a464eecf8d`
- Commit date: 2026-03-25T17:52:36Z
- Branch: default branch at review time
- Previous commit reviewed: none
- Material changes since previous review: initial review; no prior repository review recorded.
- Decision: track

## Problem Fit

This repository informs `document-ai-ocr` through a resumable OCR/document pipeline that handles rotation recovery, page-level retry, and workspace-scoped batch execution. The reusable mechanism is the retry-and-queue discipline around page extraction, not the benchmark branding.

## Verified Flow

PDF input -> `process_pdf` and `process_single_pdf` break work into pages -> `process_page` calls `build_page_query`, sends the request, parses the page response, and retries with rotation feedback or parallel retries when needed -> `build_dolma_document` assembles the output document and page metadata -> `worker` drains the queue, writes JSONL and markdown outputs, and marks the work group done -> benchmark and test code exercise retry, parsing, and queue behavior.

- E1 source verified: `olmocr/pipeline.py` builds page requests, applies rotation-aware retries, parses responses, and materializes document output.
- E1 source verified: `olmocr/work_queue.py` implements work-group hashes, worker locks, done flags, and completed-hash tracking.
- E1 source verified: `olmocr/metrics.py` provides the output metrics and counters used by the pipeline.
- E2 test verified: `tests/test_pipeline.py` covers pipeline behavior and retry logic.
- E2 test verified: `tests/test_table_parsing.py` covers structured extraction behavior.
- E2 test verified: `tests/test_s3_work_queue.py` covers queue behavior and S3-backed work handling.

## Architecture

Principal components:

- `olmocr/pipeline.py` for per-page extraction, retry policy, and document assembly.
- `olmocr/work_queue.py` for resumable batch execution and worker coordination.
- `scripts/eval/runeval.py` and `scripts/run_benchmark.sh` for reproducible evaluation and benchmark runs.
- tests that cover page processing, parsing, and queue semantics.

Most interesting mechanism: the pipeline treats page-level OCR as a recoverable workflow. It can retry rotated pages, fall back when retries are exhausted, and keep batch state in the queue instead of dropping the document outright.

Baseline comparison: a simpler OCR runner would fire one request per page and fail the whole batch on the first bad page. OLMOCR keeps the batch moving and records the result shape explicitly.

## Reuse Guidance

Reusable:

- Retry OCR at the page level with rotation feedback.
- Keep batch work resumable with done flags and worker locks.
- Sanitize output paths so generated markdown stays inside the workspace.
- Preserve page-level metadata in the final document.

Do not copy:

- Do not copy the benchmark harness assumptions if you only need the retry loop.
- Do not assume the current review proves live GPU throughput or production queue behavior.
- Do not depend on a single server mode if the deployment target varies.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Clear page-level retry and fallback behavior.
- Queue state is explicit and persisted through work-group tracking.
- Benchmark and test coverage exist for the pipeline and queue path.

Experimental or incomplete for our needs:

- The review did not run a live batch against a production-like inference server.
- Latency, queue pressure, and server failure handling still need operational proof.

Hidden costs and failure modes:

- Rotation retries can add latency when many pages need correction.
- Queue and lock handling require disciplined cleanup.
- The pipeline depends on the inference server staying available long enough to finish the batch.

Adoption experiment:

Run a mixed-quality PDF batch against a live server, force rotation retries and slow responses, and confirm the queue, fallback, and workspace outputs remain consistent.

## Candidate Patterns

- `rotation-feedback retry loop`
- `workspace-scoped work queue`
- `page-level fallback document pipeline`
