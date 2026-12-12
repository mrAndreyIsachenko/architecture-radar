# TIAIMM/ocr-pdf-rebuilder

- Repository: https://github.com/TIAIMM/ocr-pdf-rebuilder
- Review date: 2026-12-12
- Current commit reviewed: `f26221a045bcf44df0ade47fc4896e179b8ac290`
- Commit date: 2026-11-17T00:09:40+08:00
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: first review
- Decision: selected

## Problem Fit

This repository informs `document-ai-ocr`, especially resumable PDF reconstruction, page-local repair, and batch publication that survives interruptions. The reusable mechanism is the checkpointed OCR workspace that can resume from the same source identity instead of rerunning the whole corpus.

## Verified Flow

`process_pdf` first checks whether the current output version already matches the source and runtime identity -> `prepare_resumable_job_workspace` builds or reuses the job workspace and writes a resumable checkpoint -> the MinerU parser runs inside the workspace and returns page results -> the pipeline retries bad pages, repairs forward page-content leaks, suppresses blank pages, and degrades unusable pages to image outputs when needed -> `_build_mineru_outputs` writes the publication artifacts -> the batch runner serializes the corpus, writes incremental summaries, and preserves interrupted state for reuse.

- E1 source verified: `src/ocr_pdf_rebuilder/pipeline_orchestrator.py` defines the resumable job workspace, checkpoint identity, parser handoff, page repair, and output publication flow.
- E1 source verified: `src/ocr_pdf_rebuilder/batch_runner.py` serializes batch execution under a task lock and keeps incremental summaries reusable after interruption.
- E1 source verified: `src/ocr_pdf_rebuilder/page_recovery.py` implements page-local retry and forward leak repair so a bad page does not force a full rerun.
- E1 source verified: `src/ocr_pdf_rebuilder/task_lock.py` enforces a single active batch owner for the runtime workspace.
- E2 test verified: `tests/test_checkpoint_integrity.py` covers checkpoint tamper rejection, identity binding, and completion-state round trips.
- E2 test verified: `tests/test_batch_and_process_stability.py` covers batch interruption, lock contention, and process-group cleanup.

## Architecture

Principal components:

- Per-document resumable workspace with state and version markers.
- Source and runtime identity hashes to detect stale completion.
- Page repair routines for bad OCR output and forward content leaks.
- Batch runner with cross-process locking and incremental summary checkpoints.
- Completion-state publication that keeps the searchable and image variants coherent.

Most interesting mechanism: the pipeline treats OCR work as a resumable transaction over a per-document workspace. The system can skip completed outputs, reuse parser results when identity still matches, and repair only the pages that actually need attention.

Baseline comparison: a conventional OCR batch job usually reruns every page or trusts a single end-state file. This implementation keeps a job checkpoint, per-page repair decisions, and a batch summary that survives interruption without losing the corpus position.

## Reuse Guidance

Reusable:

- Treat OCR output publication as a checkpointed transaction, not just file writing.
- Persist implementation identity and runtime identity so stale completion is rejected.
- Repair only the pages that fail the quality gate instead of rerunning the whole corpus.
- Keep batch summaries and task locks explicit so recovery is deterministic.

Do not copy:

- Do not assume every OCR pipeline needs this much checkpoint machinery.
- Do not let a good batch summary hide the fact that the page-level output still needs validation.
- Do not skip runtime identity checks if the publication step can be reused.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The checkpoint format is explicit and tamper-aware.
- The batch runner keeps summary state reusable across interruptions.
- The retry and repair path is page-local rather than corpus-wide.
- The tests cover lock contention, interruption, and checkpoint integrity.

Experimental or incomplete for our needs:

- The review did not validate a live mixed-quality corpus under actual OCR latency and memory pressure.
- The runtime path still depends on the correctness of the source identity and the parser identity helpers.

Hidden costs and failure modes:

- Page repair heuristics can mask systematic OCR failures if the corpus changes.
- Identity mismatches can force reruns even when the visible output looks unchanged.
- Locking and checkpoint reuse add control-flow complexity to what would otherwise be a simple OCR loop.

Adoption experiment:

Run the pipeline against a mixed corpus with scanned, born-digital, and malformed pages, then confirm the job resumes from the checkpointed workspace and repairs only the pages that actually fail quality checks.

## Candidate Patterns

- `resumable OCR workspace`
- `page-local repair fallback pipeline`
- `task-locked batch publication`
