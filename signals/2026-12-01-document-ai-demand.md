# 2026-12-01 document-ai-demand

- Source date range: 2026-10-01 to 2026-12-01
- Family: `document-ai-demand`
Signal type: `paid-demand`
Source class: `pricing`
Evidence label: `M1 paid demand`
Labels: `M1 paid demand`, `M2 repeated pain`, `M3 competitor proof`, `M4 workaround evidence`
Notes: Docling OCR now has a visible paid coverage market, and late-2026 issue threads still show OCR regressions and provenance failures. That combination is enough to justify a manual review wedge.
- Topic family: `document-ai-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://doclingocr.com/pricing | 2026-12-01 crawl | paid-demand | pricing | M1 paid demand | The pricing page sells recurring coverage reports and makes the buyer's spend model explicit. |
| https://doclingocr.com/terms/ | 2026-12-01 crawl | competitor-proof | docs | M3 competitor proof | The terms page confirms the service is independently operated and built around document coverage review. |
| https://github.com/docling-project/docling/issues/5254 | 2026-11-09 | operational-risk | github | M2 repeated pain | Full-page OCR in 2.143.1 drops words and numbers compared with 2.143.0. |
| https://github.com/docling-project/docling/issues/5157 | 2026-11-03 | operational-risk | github | M2 repeated pain | OCR merge can keep duplicate text when the PDF text layer is flat. |
| https://github.com/docling-project/docling/issues/4489 | 2026-10-01 | optimization-gap | github | M2 repeated pain | OCR stage can become 8-12x slower on programmatic PDFs with unchanged output. |
| https://docling.org/ocr/ | 2026-12-01 crawl | workaround-economy | docs | M4 workaround evidence | The OCR guide exposes engine choice, coverage tradeoffs, and timing costs that teams still have to manage manually. |

## Sources
- `https://doclingocr.com/pricing`
  - Signal: `paid-demand`
  - Class: `pricing`
  - Label: `M1 paid demand`
  - Note: The pricing page sells recurring coverage reports and makes the buyer's spend model explicit.
- `https://doclingocr.com/terms/`
  - Signal: `competitor-proof`
  - Class: `docs`
  - Label: `M3 competitor proof`
  - Note: The terms page confirms the service is independently operated and built around document coverage review.
- `https://github.com/docling-project/docling/issues/5254`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: Full-page OCR in 2.143.1 drops words and numbers compared with 2.143.0.
- `https://github.com/docling-project/docling/issues/5157`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: OCR merge can keep duplicate text when the PDF text layer is flat.
- `https://github.com/docling-project/docling/issues/4489`
  - Signal: `optimization-gap`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: OCR stage can become 8-12x slower on programmatic PDFs with unchanged output.
- `https://docling.org/ocr/`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The OCR guide exposes engine choice, coverage tradeoffs, and timing costs that teams still have to manage manually.
