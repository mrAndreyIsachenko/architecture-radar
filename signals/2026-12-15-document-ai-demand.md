# 2026-12-15 Document AI Demand Signals

- Date: 2026-12-15
- Family: `document-ai-demand`
- Signal type: `operational-risk`
- Source class: `github`
Labels: `M2 repeated pain`, `M4 workaround evidence`
Notes: The discussions board still shows recurring OCR, provenance, and deployment questions. The thread cluster shows repeated pain and optimization pressure, but it still lacks direct spend evidence for a standalone review service.

## Source URLs
- https://github.com/docling-project/docling/discussions
- https://github.com/docling-project/docling/discussions/4238
- https://github.com/docling-project/docling/issues/4083
- https://github.com/docling-project/docling/issues/4489

## Notes
- The discussions board still shows recurring OCR, provenance, and deployment questions.
- Discussion #4238 benchmarks an adaptive OCR fast path because the default pipeline is too slow on born-digital PDFs.
- Issue #4083 reports misaligned rows and cells on CJK PDFs after the layout-driven OCR pipeline refactor.
- Issue #4489 reports that PDF-aware OCR selection now triggers OCR on almost every layout cluster, making the stage much slower without changing output much.
- The thread cluster shows repeated pain and optimization pressure, but it still lacks direct spend evidence for a standalone review service.
- Evidence labels used here: `M2 repeated pain`, `M4 workaround evidence`.

## Labels
- `M2 repeated pain`
- `M4 workaround evidence`

| Source | URL | Date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|---|
| Docling discussions board | https://github.com/docling-project/docling/discussions | 2026-12-15 crawl | operational-risk | github | M2 repeated pain | The board still shows recurring OCR, provenance, and deployment questions. |
| Docling discussion 4238 | https://github.com/docling-project/docling/discussions/4238 | 2026-09-13 publish | optimization-gap | github | M2 repeated pain | Users are benchmarking an adaptive OCR fast path because the default pipeline is too slow on born-digital PDFs. |
| Docling issue 4083 | https://github.com/docling-project/docling/issues/4083 | 2026-08-27 publish | operational-risk | github | M2 repeated pain | CJK PDFs still produce misaligned rows and cells after the layout-driven OCR refactor. |
| Docling issue 4489 | https://github.com/docling-project/docling/issues/4489 | 2026-10-01 publish | optimization-gap | github | M2 repeated pain | PDF-aware OCR selection is making the OCR stage much slower without materially changing output. |
