# Deferred Image Materialization

- Canonical name: Deferred Image Materialization
- Aliases: lazy high-res page promotion, lowres-first page promotion, page-image promotion after structural parse, page crop promotion
- Avoided duplicate names: eager rasterization, always-highres OCR, full-page first pass, blanket page rendering
- Last updated: 2026-12-12

## Problem

Document pipelines waste memory and latency when they render every page or crop at high resolution before they know which pages or regions actually need it. That is especially expensive for mixed born-digital and scanned PDFs, large batch runs, and conversion jobs that may fail partway through.

## Mechanism

Materialize a cheap structural representation first. Decide which pages or elements actually need detailed pixels. Render high-res page images or element crops only for that subset, preferably in a single batched pass. Preserve lazy loaders or provenance so later processors can still retrieve the expensive image on demand. Keep failure handling separate so skipped pages still keep stable numbering.

## Invariants

- Structural parsing happens before expensive image rendering.
- Only pages or elements with a downstream consumer are promoted.
- Page numbering and provenance survive failed or skipped pages.
- High-res rendering is repeatable and bounded by explicit options.
- Fallback processors should not re-run if a block already has trustworthy HTML.

## Implementation Variants

- Marker: `DocumentBuilder.build_document` creates lowres pages and per-page lazy loaders, then `render_highres` promotes only pages that `page_needs_highres`; `TableProcessor` crops and OCRs only unresolved tables or forms.
- Docling: `StandardPdfPipeline._assemble_document` delays page and element image generation until after structural assembly, then crops only `PictureItem` and `TableItem` regions using `prov` metadata; failed pages are backfilled to keep numbering stable.
- HURIDOCS PDF document layout analysis: saves the PDF once, builds a structural `PdfImages` representation, predicts segments, and only promotes to 200 dpi when tables or formulas need secondary conversion; picture segments trigger page-image rendering in the markup converter.
- LiteParse: keeps structural parsing authoritative, then renders screenshots or emits classified blocks only when the caller asks for them; page numbering, geometry, and OCR merge stay stable whether the promoted artifacts are enabled or not.
- Xberg: scores page geometry without decoding pixels, records gate reasons in metadata, and reuses the layout pass for OCR only when the page set and rotations are safe for reuse.
- Fusion-OCR: keeps deterministic geometry canonical, promotes only OCR-bound pages into the expensive path, and resumes from per-stage snapshots keyed by a recipe fingerprint so promoted images do not erase the stable page overlay.

- Bumblebee: streams pages through render, layout, crop, OCR, and format in page chunks, trusts embedded text only when page coverage is high enough, and rerenders low-confidence regions once at 2x DPI without breaking resumability.
- OCR PDF rebuilder: keeps a resumable job workspace, reuses the parser when source and runtime identity still match, repairs only the pages that fail quality checks, and promotes image or searchable variants only when the page actually needs them.

## Known Repositories

- `datalab-to/marker` reviewed at `e1a6226adfaab4cd573cfa96e12d60905ee38036`.
- `docling-project/docling` reviewed at `8050c42be2b179504445cb8f3c75655e27cbb662`.
- `huridocs/pdf-document-layout-analysis` reviewed at `cb47514458a29cadbc1e3a667050c1a6de1d25a5`.
- `run-llama/liteparse` reviewed at `59b63ede9b3d7cde037b3e81e8b8d905691783c8`.
- `xberg-io/xberg` reviewed at `3025e8cbb22bd653443428a4ac352489a7f9b831`.
- `hoyla/fusion-ocr` reviewed at `ebe76ec91a2c1c774ecd1ed36a1f1127c7b30f39`.

- `Sri-Krishna-V/bumblebee` reviewed at `c108cd33664b57ee64fa80b47a89e1c943749a80`.
- `TIAIMM/ocr-pdf-rebuilder` reviewed at `f26221a045bcf44df0ade47fc4896e179b8ac290`.

## Comparison Of Implementations

Marker is more explicit about the promotion boundary. It starts with lowres page objects, attaches a page-local highres loader, and decides promotion from layout or OCR state plus block type. Docling is broader: it assembles pages first, then emits page images or cropped element images only when the output format or downstream processor asks for them. Docling's failure retention is stronger; Marker’s per-page lazy loader is sharper.

HURIDOCS sits closer to a document-conversion service than a library pipeline. It keeps the structural pass cheap, promotes only when tables, formulas, or pictures need richer pixels, and deletes the temporary PDF unless the caller explicitly asks to keep it. That makes it a practical late-promotion variant, but the markup conversion path is more service-specific than Marker or Docling.

LiteParse sits between library and service. It keeps a shared structural decomposition, exposes the same block shape across Rust and the foreign bindings, and treats screenshots as an opt-in projection rather than the parse's primary output. Its promotion boundary is less about page-image caching than about preserving layout and page order across multiple output modes.

Xberg pushes the same deferred-promotion shape earlier in the pipeline. It keeps the gate pixel-free, uses the decision to decide whether layout and OCR can share work, and makes the reason for each page's promotion or skip auditable in metadata. The trade-off is that the gate thresholds still need corpus-specific tuning.

Fusion-OCR applies the same boundary to mixed born-digital and OCR-heavy PDFs. It keeps the canonical geometry separate from the reading model, promotes only pages that need expensive reads, and preserves stage snapshots so a rerun can resume without collapsing the stable overlay into the VLM path.

Bumblebee applies the same pattern as a streaming batch runtime rather than a pure layout pre-screen. It keeps OCR and layout in flight per page chunk, uses the embedded text layer only when the page-level coverage policy says the text is trustworthy, and applies bounded adaptive retry to low-confidence regions. The trade-off is that the confidence threshold and 10% retry budget need corpus-specific tuning, and the GPU path still needs real latency validation.

`TIAIMM/ocr-pdf-rebuilder` is the strongest resumable-OCR variant in this update. It keeps a resumable workspace, binds completion to source and runtime identity, repairs only bad pages, and publishes outputs transactionally after the repair phase. The remaining gap is live corpus validation under real OCR latency and memory pressure.

## Failure Modes

- Misclassifying a page as lowres-only can hide math, tables, or diagrams.
- Over-promotion can erase the memory savings the pattern is supposed to create.
- Lazy loaders that reopen renderers repeatedly can increase latency and resource churn.
- Promotion based on heuristics can drift when model thresholds change.
- If failed pages are not retained, page numbering breaks downstream.
- Rendering picture segments only when they exist can still miss image-heavy tables if upstream segmentation under-classifies them.
- OCR/layout reuse can become unsafe if gate metadata or page rotations drift from the rendered page set.
- A retry budget that is too generous can hide bad OCR while still consuming the memory savings the pattern was meant to preserve.

## Trade-Offs

- Deferred rendering lowers peak memory and avoids unnecessary work, but adds control-flow branches.
- High fidelity now costs less if only a few pages need it; it costs more if most pages need promotion.
- Keeping lazy loaders improves correctness but complicates lifecycle management.

## Applicability To Interests

- Directly relevant to `document-ai-ocr` batch processing, layout-aware extraction, page/region provenance, and memory control.
- Useful for document parsing runtimes that need to stay resumable under mixed scanned and born-digital inputs.
- Especially relevant when the pipeline has separate fast and slow modes and a second-stage OCR or conversion pass only needs richer pixels for a subset of segments.

## Adoption Conditions

- Add tests that prove the cheap path remains stable when the expensive path is disabled.
- Add tests that prove promoted pages keep stable provenance and page numbering.
- Set explicit memory and promotion thresholds.
- Verify that fallback OCR or crop extraction does not re-render already accepted content.
- Verify that temporary input files are cleaned up on the default path and that a keep-file flag is the only way to retain them.
- Verify that layout reuse is disabled when page rotations or gate metadata make the OCR path incompatible.
- Validate the streaming pipeline on a real mixed-quality corpus with actual OCR latency and memory pressure.

## Evidence References

- E1 source verified: `docling/pipeline/standard_pdf_pipeline.py` `StandardPdfPipeline._assemble_document` renders page images and cropped element images only after structural assembly, using provenance-backed page lookups.
- E1 source verified: `docling/pipeline/standard_pdf_pipeline.py` `StandardPdfPipeline._add_failed_pages_to_document` preserves missing page numbers after partial failures.
- E2 test verified: `tests/test_failed_pages.py::test_failed_pages_added_to_document_1page` and `::test_failed_pages_added_to_document_2pages` verify page-number retention under partial failure.
- E2 test verified: `tests/test_threaded_pipeline.py::test_threaded_pipeline_stage_shutdown_timeout` verifies stage shutdown and abandonment behavior when a blocking stage hangs.
- E1 source verified: `marker/builders/document.py` `DocumentBuilder.build_document` creates lowres pages, attaches a per-page highres loader, and `render_highres` promotes only pages that need it.
- E1 source verified: `marker/processors/table.py` `TableProcessor.run_ocr_fallback` renders highres crops only for unresolved tables and forms.
- E2 test verified: `tests/builders/test_document_builder.py::test_document_builder_inline_eq` verifies the pdftext-first path and embedded text layer.
- E2 test verified: `tests/builders/test_ocr_builder.py::test_clean_html` and `tests/processors/test_table_processor.py::test_table_processor` verify HTML cleanup, repeat-loop suppression, and table HTML promotion.
- E1 source verified: HURIDOCS `src/adapters/infrastructure/pdf_analysis_service_adapter.py:24-49` saves the PDF once, builds a structural image representation, predicts layout, promotes to 200 dpi only for tables and formulas, and deletes the temp file by default.
- E1 source verified: HURIDOCS `src/adapters/infrastructure/markup_conversion/pdf_to_markup_service_adapter.py:356-405` renders page images only when picture segments exist and then processes segments in page order.
- E1 source verified: HURIDOCS `src/adapters/storage/file_system_repository.py:9-55` writes PDFs and markdown/XML to explicit file locations and deletes temp PDFs through the repository boundary.
- E2 test verified: HURIDOCS `src/tests/test_end_to_end.py:55-152` verifies regular and fast PDF extraction plus XML save/load.
- E2 test verified: HURIDOCS `src/tests/test_end_to_end.py:188-253` verifies TOC extraction in both slow and fast modes.
- E2 test verified: HURIDOCS `src/tests/test_end_to_end.py:255-497` verifies text extraction, HTML extraction, segment-box handling, and malformed segment rejection.
- E1 source verified: LiteParse `crates/liteparse/src/config.rs:3-166` defines screenshot, OCR, block, provenance, crop, and error-tolerance knobs for the structural-first parser.
- E1 source verified: LiteParse `crates/liteparse/src/parser.rs:21-280` and `:953-1010` define the parse result, shared layout application, and screenshot-only promotion path.
- E1 source verified: LiteParse `crates/liteparse/src/layout.rs:1-176` exposes a flat, serializable block decomposition across Rust and the foreign bindings.
- E2 test verified: LiteParse `crates/liteparse/tests/integration_test.rs:12-79` and `:349-389` verify screenshot rendering, text-file rejection, block geometry, and markdown stability.
- E1 source verified: Xberg `crates/xberg/src/pdf/layout_gate.rs:1-17,185-209,432-438` performs the pixel-free page gate and exports the per-page decision record.
- E1 source verified: Xberg `crates/xberg/src/extractors/pdf/mod.rs:706-742,763-860` reuses or bypasses the layout path for OCR and writes gate decisions into metadata.
- E2 test verified: Xberg `crates/xberg/src/pdf/layout_gate.rs:475-670` covers the skip/promote boundary across prose, sparse pages, columns, tables, rules, graphics, and forms.
- E1 source verified: Fusion-OCR `src/fusion_ocr/pipeline.py`, `stages/triage.py`, `stages/ocr_det.py`, `stages/vlm_read.py`, and `stages/fusion.py` keep deterministic geometry canonical while deferring expensive OCR/VLM reads to OCR-bound pages.
- E2 test verified: Fusion-OCR `tests/test_pipeline.py`, `tests/test_eval_harness.py`, and `tests/test_routing.py` cover resumable pipeline execution, born-digital evaluation, and engine routing.

- E1 source verified: Bumblebee `src/bumblebee/pipeline.py:115-140,170-217,305-377` streams page chunks through render, layout, text-layer, crop, OCR, and bounded adaptive retry.
- E1 source verified: Bumblebee `src/bumblebee/textlayer.py:41-105` trusts embedded text only when page coverage crosses the threshold.
- E1 source verified: Bumblebee `src/bumblebee/runs.py:53-80` writes `stats.json` last as the completion marker and refilters completed documents from the target storage.
- E2 test verified: Bumblebee `tests/test_pipeline.py:103-260` covers the end-to-end stream, image cleanup, chunking, failures, and adaptive retry.
- E1 source verified: TIAIMM `src/ocr_pdf_rebuilder/pipeline_orchestrator.py:48-221` prepares resumable workspaces, retries bad pages, repairs forward leaks, and writes completion state.
- E1 source verified: TIAIMM `src/ocr_pdf_rebuilder/batch_runner.py:14-202` serializes batch execution, writes incremental summaries, and preserves interrupted state for reuse.
- E2 test verified: TIAIMM `tests/test_checkpoint_integrity.py:25-34,58-156,158-258` and `tests/test_batch_and_process_stability.py:26-230` cover checkpoint tamper rejection, identity binding, lock contention, interruption, and cleanup.
