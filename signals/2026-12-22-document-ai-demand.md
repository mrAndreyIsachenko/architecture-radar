# 2026-12-22 document-ai-demand

- Source date range: 2026-05-18 to 2026-12-22
- Family: `document-ai-demand`
- Signal type: `operational-risk`
- Source class: `github`
- Evidence labels: `M2 repeated pain`, `M4 workaround evidence`
- Labels: `M2 repeated pain`, `M4 workaround evidence`
- Notes: Docling still shows repeated OCR, layout, and provenance pain, including slow paths and extraction failures. The workflow is real, but public willingness to pay for an external review remains weak.

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://github.com/docling-project/docling/issues/3473 | 2026-05-18 | operational-risk | github | M2 repeated pain | Text inside table regions can vanish from output despite OCR producing the text. |
| https://github.com/docling-project/docling/issues/4489 | 2026-10-02 | optimization-gap | github | M2 repeated pain | PDF-aware OCR selection can become much slower with unchanged output. |
| https://github.com/docling-project/docling/issues/3839 | 2026-07-21 | operational-risk | github | M2 repeated pain | OCR-recognized text can be dropped from rotated-image output. |
| https://github.com/docling-project/docling/issues/4083 | 2026-08-27 | operational-risk | github | M2 repeated pain | Table rows and cells can misalign on CJK PDFs with mixed text layers. |
| https://github.com/docling-project/docling/discussions | 2026-12-22 crawl | operational-risk | forum | M4 workaround evidence | Discussion board keeps surfacing recurring OCR, provenance, and pipeline questions. |
