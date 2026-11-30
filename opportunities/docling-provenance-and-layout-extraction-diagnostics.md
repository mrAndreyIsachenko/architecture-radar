# Docling Provenance And Layout Extraction Diagnostics

## Opportunity Summary
Public Docling issues keep surfacing OCR regressions, layout drift, missing provenance, and silent extraction failures, and a third-party Docling OCR site already sells paid coverage reports. The sell-before-build wedge is a manual review that compares OCR and layout backends on a small PDF bundle and tells the buyer which path is least likely to regress.

## Evidence
- M1 paid demand: `doclingocr.com` publishes one-time, monthly, and annual coverage plans for recurring document input reviews.
- M2 repeated pain: issue `#5254` (2026-11-09) reports that full-page OCR in `2.143.1` drops words, numbers, and header content compared with `2.143.0`.
- M2 repeated pain: issue `#5157` (2026-11-03) reports duplicate OCR text when a flat embedded text layer overlaps the OCR output.
- M2 repeated pain: issue `#4489` (2026-10-01) says OCR selection now runs 8-12x slower on programmatic PDFs with unchanged output.
- M3 competitor proof: the Docling OCR coverage page sells exactly the kind of recurring extraction review this wedge would deliver manually.
- M4 workaround evidence: the docs, discussions, and issue bodies show users benchmarking OCR engines, comparing backends, and checking provenance by hand.

## Structural Pattern
Extraction-quality and provenance control layer for multimodal document workflows.

## Primitive Growth
Docling, Docling.rs, OCR backends, layout models, provenance serializers, and hybrid PDF/vision pipelines all became more visible in 2025-2026.

## Fragmentation
Teams still juggle Docling, OCR engines, PDF backends, provenance formats, and downstream RAG or document stores.

## Manual Workflow
People rerun sample PDFs, swap OCR engines, compare backends, and inspect provenance and layout diffs by hand when output quality changes.

## Objective Function
Maximize extraction fidelity, provenance completeness, and layout recovery while minimizing reruns, false OCR regressions, and manual QA time.

## Execution Ladder
- Observe: inspect sample PDFs, issue threads, and output diffs.
- Recommend: flag likely OCR, layout, or provenance failure modes.
- Choose: rank backend or preprocessing options against accuracy and runtime constraints.
- Execute: deliver a manual extraction-quality report before any software is built.

## Economic Pain
Bad extraction causes reruns, broken RAG inputs, manual QA, and engineering time spent on backend tuning.

## Timing Reason
Late-2026 OCR regressions plus visible coverage-report pricing make document review more obviously bought than it was a year ago.

## Competitors
- Docling OCR coverage plans
- ocrmypdf
- Tesseract
- RapidOCR
- ocrmac
- custom extraction scripts

## Structural Scores
- Fragmentation: 4
- Manual pain: 4
- Economic value: 3
- Objective measurability: 4
- Execution potential: 3
- Timing: 4
- Competition gap: 3
- Prototype feasibility: 4
- Total: 7

## Repeated Pain Or Demand Signal
Teams want a fast way to tell whether OCR, layout recovery, or provenance will break before they commit another sprint to document ingestion.

## Likely User Or Buyer
Document AI teams, compliance workflows, and RAG teams processing messy PDFs and office documents.

## Current Workaround Or Money Signal
People rerun documents, split PDFs, swap OCR backends, and inspect outputs by hand. Docling OCR pricing shows a recurring paid review market around the same work.

## Money Evidence Type
competitor_revenue_signal

## Money Evidence
The Docling OCR coverage page sells paid report credits and recurring coverage plans, while recent Docling issues keep surfacing OCR, provenance, and layout failures.

## Existing Paid Workflow
Teams already pay for OCR, parsing, cloud compute, document-processing labor, and recurring document input reviews.

## Current Workaround
Teams rerun documents, compare Docling against alternate OCR engines or PDF backends, and inspect diffs by hand to recover quality and provenance.

## Current Cost
Coverage plans start at $4.99 one time, $29/month, or $229/year on `doclingocr.com`, plus engineering time for reruns and tuning.

## Why Buy From Us
A short manual review is faster to buy than building an internal evaluation harness for every OCR backend and document class.

## Why Buyer Would Buy From Us
A buyer would buy if the review identifies the true failure mode faster than repeated reruns and backend experiments.

## Smallest Sellable Outcome
One manual OCR coverage and provenance report for a small PDF bundle.

## Manual First Delivery
Run a few sample PDFs through Docling and one or two alternate OCR or layout backends, then summarize fidelity, provenance, and layout gaps by hand.

## One-Sentence Offer
Send me 5 PDFs and you'll get the safest OCR/back-end path and the failure cases within 24 hours for $250.

## Price Hypothesis
$250 manual report

## Buyer Acquisition Path
Docling issue authors, OCR and document-AI communities, public benchmark posts, and teams evaluating PDF extraction tooling.

## Time To Transaction
4

## Time To Transaction Reason
The offer is legible in one sentence, buyers can share public or sanitized PDFs, and the pricing page proves someone already pays for a similar review.

## Productization Path
If repeated reviews land, convert the workflow into a small CLI or hosted checker that scores extraction quality, provenance, and layout drift.

## Cashflow Falsification Test
If three teams with failing PDFs will not share examples or pay for a manual review, keep this in watchlist.

## Technology Shift
- What changed: late-2026 Docling regressions, a visible OCR coverage-report market, and more explicit backend comparisons made document review easier to sell.
- When: 2026, with the strongest public issue cluster in November 2026.
- Old constraint: teams had to debug layout, provenance, and OCR failures by manually reading outputs and trying backends one by one.
- New capability: a report can compare backends and quality failures across sample documents before the buyer commits engineering time.
- Cost delta: coverage plans make the review cost visible instead of implicit.
- Quality delta: better extraction is still possible, but silent failures remain common enough to justify a review.
- Latency delta: faster triage and faster root-cause isolation.
- Accessibility delta: public issues, docs, and pricing pages make the workflow reachable without private access.
- Affected workflows: PDF extraction, RAG ingestion, provenance capture, and document QA.

## Buyer
Document AI teams, compliance workflows, and RAG teams processing messy PDFs and office documents.

## Expensive Workflow
Rerunning documents, inspecting outputs, and tuning OCR or layout pipelines after extraction failures.

## Existing Spend
Teams already spend on OCR, parsing, cloud compute, document-processing labor, and recurring document review coverage.

## Paid Experiment
Offer a 48-hour manual OCR coverage and provenance review to three public document-AI teams at a starter price and count one paid request as success.

## Money-First Scores
- Pain: 4
- Spend: 3
- Reachability: 3
- Timing: 4
- Buildability: 4

## Source Classes
- github
- docs
- pricing

## Fragmented Providers
Docling, Docling.rs, OCR backends, layout models, provenance serializers, and downstream RAG or document stores.

## Multi-Provider User
Document teams often mix Docling with OCR engines, parsing backends, storage systems, and downstream embedding or RAG tooling.

## Boundary Workflow
The boundary workflow is reconciling OCR output, layout recovery, provenance, page numbering, and backend choice across document-processing stages.

## Build-vs-buy Reason
This is non-core but necessary quality control across several providers, so smaller teams can buy a review instead of building a dedicated evaluator.

## Internal Build Likelihood
medium

## Money Flow
Money flows through OCR vendors, cloud compute, parsing labor, and recurring document-review services.

## Recurrence
Each new document type, OCR engine update, or layout/provenance issue revives the same review work.

## Permissionless Validation
Public PDFs and synthetic samples are enough for the first review; buyer-specific documents are only needed to finalize a purchase decision.

## Smallest Wedge
One failing PDF bundle reviewed for extraction quality, provenance, and layout drift.

## Intermediary Maturity
Partial: the ecosystem has multiple OCR and parsing tools, but the independent review layer is still immature.

## Paid Wedge
Reduce reruns and manual QA on document extraction failures.

## Distribution Channel
Sell through public Docling issue and discussion threads, OCR comparison communities, and a sample-report landing page.

## Private Data Barrier
public-only

## OSS Commoditization Risk
medium

## Product Shape
report

## Pricing Hypothesis
pro

## Do Not Build Until
One team pays for a manual extraction-quality report or three teams share representative failing documents for analysis.

## Proposed Offer
Send a failing PDF bundle and receive a provenance and extraction-quality report within 48 hours.

## Success Threshold
One paid pilot or three serious requests for a sample report within 7 days.

## Falsification Threshold
No team will share a sanitized failing document bundle, or the report is redundant with existing docs and tracing.

## Evidence Gaps
- No direct spend line item from an upstream buyer is public.
- No proof yet that buyers want a report instead of doing their own backend comparisons.
- No proof yet that the review should expand into software instead of staying a service.

## Labels
- M1 paid demand
- M2 repeated pain
- M3 competitor proof
- M4 workaround evidence
- I interpretation

## Decision
Sell-before-build. The paid review market is visible, the buyer is reachable, and the first delivery can be manual.

## 2026-12-01 Signal Check
- M1 paid demand: the current coverage page still exposes recurring paid review plans.
- M2 repeated pain: the late-November issue feed still shows OCR regressions, duplicate OCR text, and layout slowdowns.
- M3 competitor proof: the paid coverage page confirms a market for recurring document QA around the same workflow.
- M4 workaround evidence: users are still comparing OCR engines and backends by hand.
- Decision: promoted from watchlist to sell-before-build on 2026-12-01.
