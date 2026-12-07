# 2026-12-08 document-ai-demand

- Source date range: 2026-10-01 to 2026-12-08
- Family: `document-ai-demand`
- Signal type: `operational-risk`
- Source class: `github`
- Evidence label: `M2 repeated pain`
- Labels: `M2 repeated pain`, `M4 workaround evidence`
- Notes: Docling still shows OCR, layout, and provenance pain in public issues and docs. The pain is recurring, but public evidence still stops short of a proven paid external review workflow.
- Topic family: `document-ai-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://github.com/docling-project/docling/issues | 2026-12-07 crawl | operational-risk | github | M2 repeated pain | The issue feed still surfaces OCR, layout, and provenance bugs on current releases. |
| https://github.com/docling-project/docling/issues/4489 | 2026-10-01 | operational-risk | github | M2 repeated pain | PDF-aware OCR selection regressed into an 8-12x slower pipeline on programmatic PDFs. |
| https://github.com/docling-project/docling/issues/5157 | 2026-11-03 | operational-risk | github | M2 repeated pain | OCR merge still duplicates text beside flat text-layer cells on scanned pages. |
| https://github.com/docling-project/docling/blob/main/docs/concepts/OCR.md | 2026-12-07 crawl | workaround-economy | docs | M4 workaround evidence | The OCR docs spell out backend choices and configuration knobs that users must tune manually. |

## Sources
- `https://github.com/docling-project/docling/issues`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: The issue feed still surfaces OCR, layout, and provenance bugs on current releases.
- `https://github.com/docling-project/docling/issues/4489`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: PDF-aware OCR selection regressed into an 8-12x slower pipeline on programmatic PDFs.
- `https://github.com/docling-project/docling/issues/5157`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: OCR merge still duplicates text beside flat text-layer cells on scanned pages.
- `https://github.com/docling-project/docling/blob/main/docs/concepts/OCR.md`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The OCR docs spell out backend choices and configuration knobs that users must tune manually.
