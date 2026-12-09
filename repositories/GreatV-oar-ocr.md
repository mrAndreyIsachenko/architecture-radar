# GreatV/oar-ocr

- Repository: https://github.com/GreatV/oar-ocr
- Review date: 2026-12-09
- Current commit reviewed: `32d6157c8182015fe8ad218547fe49a4435adf4e`
- Commit date: 2026-12-09T23:11:58+08:00
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: initial review of the current head; no prior architecture card was on file.
- Decision: track

## Problem Fit

This repository informs `document-ai-ocr`, especially layout-aware extraction, page/region provenance, backend selection, and structured document exports. The reusable mechanism is the layout-first document pipeline, not the OCR package branding.

## Verified Flow

`OAROCRBuilder::build` -> resolve model sources and session config -> instantiate rectification/orientation/layout/recognition adapters -> construct `OAROCR` -> `predict` / `predict_with_rows` preprocess images and run detection/recognition -> `DocParser` in `oar-ocr-vl` combines layout sources with backend profiles -> page/document exports materialize Markdown, JSON, and DocLang outputs.

- E1 source verified: `src/oarocr/ocr.rs` wires model resolution, session config, adapter construction, and runtime batch sizing into the OCR pipeline.
- E1 source verified: `src/oarocr/structure.rs` and `oar-ocr-vl/src/pipeline/doc_parser.rs` combine layout detection, crop selection, recognition, and markdown rendering.
- E1 source verified: `oar-ocr-vl/src/document/page.rs` preserves page blocks, raw output, and DocLang / JSON export paths.
- E2 test verified: `tests/ort_global_thread_pool.rs` checks ORT environment commit behavior and session reuse.
- E2 test verified: core and VL test modules cover layout filtering, markdown rendering, and model/config validation.

## Architecture

Principal components:

- Builder-driven OCR runtime with model-source resolution.
- Layout-first document parser and region crop pipeline.
- ONNX Runtime session configuration and thread-pool control.
- Page/document export layer with Markdown and DocLang output.
- Native PP-DocLayout/Candle-backed document parsing paths.

Most interesting mechanism: the pipeline treats layout as a first-class routing primitive, then maps page regions into a structured output model rather than collapsing everything into raw text. The same page can export Markdown, JSON, or DocLang from the same normalized block model.

Baseline comparison: a narrower OCR wrapper would emit text and perhaps a bounding-box list. This code instead resolves backend choice, layout geometry, export formats, and document-level structure from one reusable pipeline.

## Reuse Guidance

Reusable:

- Keep layout and reading order as explicit inputs to downstream rendering.
- Make backend selection and model resolution part of the public builder contract.
- Preserve page-level raw output alongside normalized exports.
- Validate session and thread-pool setup independently from model inference.

Do not copy:

- Do not assume model registries eliminate runtime validation needs.
- Do not flatten page provenance away when exporting structured results.
- Do not tie the pipeline to one backend family if the contract is meant to be reusable.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The builder has explicit config and session wiring.
- Document outputs preserve blocks, raw output, and structured exports.
- Tests pin thread-pool behavior and core config validation.

Experimental or incomplete for our needs:

- The review still needs a mixed real-document runtime run under OCR and layout pressure.
- Backend choice and model download paths add environment sensitivity that should be exercised outside unit tests.

Hidden costs and failure modes:

- Large model registries and downloads increase operational complexity.
- Layout-first pipelines can hide failure modes if page-level output is not compared against the source document.
- Runtime tuning for CPU/GPU/Metal paths can drift across environments.

Adoption experiment:

Run a mixed corpus with tables, formulas, charts, and malformed pages, then compare page ordering, Markdown, DocLang, and page-JSON outputs against the expected page-level structure.

## Candidate Patterns

- `layout-first document parser`
- `doclang/markdown dual export`
- `model-registry-backed OCR runtime`

## Previous Reviews

No previous review was on file for this repository.
