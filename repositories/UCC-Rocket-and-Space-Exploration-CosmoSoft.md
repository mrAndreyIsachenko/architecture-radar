# UCC-Rocket-and-Space-Exploration/CosmoSoft

- Repository: https://github.com/UCC-Rocket-and-Space-Exploration/CosmoSoft
- Review date: 2026-12-12
- Current commit reviewed: `c4277847c2be509bee2f799ae7da3e76b7b6f991`
- Commit date: 2026-11-02T18:12:29Z
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: first review
- Decision: selected

## Problem Fit

This repository informs `satellites-space-systems`, especially delayed or interrupted telemetry ingest, replay-oriented operator review, and durable export of flight logs. The reusable mechanism is the session-scoped telemetry envelope that keeps live ingest and replay state bounded and observable.

## Verified Flow

`TelemetrySession::start` opens comms, creates a bounded queue, wires a framer and parser worker, and marks the session active -> `State::finish` drains parser work, computes dropped-bytes statistics, emits diagnostics, and clears the active flag -> `TelemetrySession::stop` shuts down the reader, closes comms, and stops the parser -> `FlightReplayController` tracks preview/session alignment and converts elapsed time into playback position -> `FlightLogManager::exportSessionToCsv` writes CSV through `QSaveFile` so failed exports do not corrupt the existing destination -> the replay and export tests verify the timeline, bounded updates, and transactional replacement behavior.

- E1 source verified: `src/services/telemetry/TelemetrySession.cpp` implements session startup, bounded buffering, diagnostics, completion handling, and shutdown.
- E1 source verified: `src/gui/FlightReplayController.cpp` implements timeline-anchored replay, pause/resume/seek behavior, and preview/session validation.
- E1 source verified: `src/services/persistence/FlightLogManager.cpp` implements transactional CSV export via `QSaveFile` with direct-write fallback disabled.
- E2 test verified: `tests/RecordedTelemetryTests.cpp` covers telemetry session start/stop behavior, batch delivery, and dropped-frame reporting.
- E2 test verified: `tests/FlightReplayControllerTests.cpp` covers bounded UI updates, corrected preview timelines, pause/resume/seek, and mismatched-preview rejection.
- E2 test verified: `tests/FlightLogManagerAtomicExportTests.cpp` covers transactional CSV replacement and protection against destination corruption.

## Architecture

Principal components:

- Bounded telemetry queue and parser worker.
- Diagnostics aggregation for rejected or dropped telemetry.
- Replay controller with injected clock and preview validation.
- Transactional CSV export for persisted flight logs.
- Unit tests that pin replay timing and export behavior.

Most interesting mechanism: the telemetry session is not just a live feed. It is a bounded ingest envelope with explicit start/stop semantics, diagnostics capture, and replay tooling that keeps operator review aligned with the session preview.

Baseline comparison: a conventional ground-station app would often stream telemetry directly into UI state and dump logs with ad hoc file writes. This implementation separates ingest, replay, and export so each part can fail or restart without silently corrupting the others.

## Reuse Guidance

Reusable:

- Keep telemetry ingest session-scoped with a bounded queue and explicit stop path.
- Use a replay controller that anchors playback to a preview timeline rather than raw wall clock only.
- Export persisted telemetry through an atomic file-commit path.
- Track diagnostics separately from data so dropped frames stay visible to operators.

Do not copy:

- Do not copy the GUI layer as a generic telemetry runtime.
- Do not assume replay timing is correct without an injected clock and regression tests.
- Do not treat the CSV export path as safe if it is not committed atomically.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The session lifecycle is explicit and bounded.
- Replay timing is tested under pause/resume/seek and regressing clock conditions.
- The export path is transactional and has tests for partial failure.

Experimental or incomplete for our needs:

- The review did not validate the telemetry path against live hardware or a noisy real link.
- The replay and export mechanisms still need operational proof under reconnect churn.

Hidden costs and failure modes:

- The bounded queue can drop frames under load, which is correct but must be visible to operators.
- Replay correctness depends on the preview cache staying aligned with the session data.
- Export atomicity still depends on the underlying filesystem and commit semantics.

Adoption experiment:

Run the telemetry session against a live or emulated link with reconnect churn, then confirm the queue stays bounded, diagnostics report dropped frames, and replay/export continue to behave deterministically.

## Candidate Patterns

- `bounded telemetry session envelope`
- `timeline-anchored replay controller`
- `transactional export commit`
