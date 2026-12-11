# docling-project/docling

- Repository: https://github.com/docling-project/docling
- Review date: 2026-12-12
- Current commit reviewed: `0f18deff0c952840a599b8718a646b95865d2171`
- Commit date: 2026-12-11T19:55:10Z
- Branch: `main`
- Previous commit reviewed: `890dd42d017497c955a56a1d2cfc3f0af5bc2aa9`
- Material changes since previous review: The current head adds BOM-aware LaTeX decoding and direct tests for BOM-bearing sources, while the threaded PDF pipeline remains unchanged.
- Decision: track

## Problem Fit

This repository informs `document-ai-ocr`, especially malformed source handling, encoding detection, batch PDF conversion, page-number retention under failure, confidence propagation, and mixed backend/runtime control. The reusable mechanism in this head is the BOM-aware LaTeX decode helper that feeds the existing parser path with correctly decoded source text.

## Verified Flow

`DocumentConverter` selects `LatexDocumentBackend` -> the backend constructor calls `decode_latex_content()` -> `_encodings()` checks the first bytes for a BOM and chooses the matching codec before the generic fallback chain -> the parser consumes the decoded LaTeX text -> `DocumentConverter.convert()` returns a document whose text items contain the correctly decoded content -> `tests/test_latex/test_encoding.py` covers stream and path inputs across BOM-bearing and fallback cases.

- E1 source verified: `docling/backend/latex/backend.py:22,103` wires `decode_latex_content()` into the LaTeX backend.
- E1 source verified: `docling/backend/latex/utils/encoding.py:13-67` implements BOM-aware codec ordering plus the utf-8/cp1252/latin-1 fallback chain.
- E2 test verified: `tests/test_latex/test_encoding.py:1-83` covers UTF-8, UTF-16, and UTF-32 BOMs, plus the Latin-1 fallback and missing-file path.
- E2 test verified: `tests/test_latex/test_encoding.py:38-71` confirms the decoded document text is preserved for BOM-bearing sources on both stream and path inputs.

## Architecture

Principal components:

- `DocumentConverter` dispatches by input format and backend type.
- `LatexDocumentBackend` owns the decode path for LaTeX sources.
- `decode_latex_content()` performs BOM detection and encoding fallback.
- Tests pin stream and path behavior for both BOM-bearing and undecodable inputs.

Most interesting mechanism: the decode helper checks the BOM before the generic fallback chain, which prevents a valid UTF-16 or UTF-32 source from being misread as cp1252 or Latin-1. The same helper still preserves the older fallback behavior when no BOM is present.

Baseline comparison: a conventional LaTeX import helper would try a single default codec and accept whatever text it produced. Docling now uses the BOM to select a more accurate codec first, then falls back only if the source does not advertise its encoding.

## Reuse Guidance

Reusable:

- Check BOM before generic codec fallback.
- Keep file and stream decoding behavior aligned.
- Preserve the older fallback chain so malformed legacy sources still decode.

Do not copy:

- Do not treat BOM-aware decoding as sufficient provenance by itself.
- Do not assume the fallback chain will save every malformed source.
- Do not generalize this narrow fix into a claim about the whole PDF pipeline.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The BOM path is covered by explicit tests for stream and path inputs.
- The helper retains the existing fallback chain when the source has no BOM.
- The backend wires the helper directly into the LaTeX parsing path.

Experimental or incomplete for our needs:

- The change is narrow and does not alter the broader PDF pipeline.
- Mixed-quality corpus validation is still needed for the threaded runtime.
- The repo still depends on backend/model combinations outside this one helper.

Hidden costs and failure modes:

- BOM detection only helps when the source is correctly marked.
- Latin-1 fallback can still accept garbage bytes if the source is malformed.
- The helper is specific to LaTeX input and does not solve other backend encoding issues.

Adoption experiment:

Feed the backend a BOM-bearing UTF-16 or UTF-32 LaTeX source and confirm the decoded text matches the source, then repeat with a legacy byte stream that still needs the Latin-1 fallback.

## Candidate Patterns

- `BOM-aware LaTeX decode fallback`
- `source-encoding detection before generic fallback`

## Previous Reviews

The [2026-09-19 report](../reports/2026-09-19.md) examined the threaded PDF pipeline, page-retention behavior, and confidence aggregation at `890dd42d017497c955a56a1d2cfc3f0af5bc2aa9`. The [previous card](https://github.com/mrAndreyIsachenko/architecture-radar/blob/d1fe321f3a0a08355465a6407c86a683ed560/repositories/docling-project-docling.md) preserves the earlier review at `8050c42be2b179504445cb8f3c75655e27cbb662`. This review adds BOM-aware LaTeX decoding without changing the broader pipeline decision.
