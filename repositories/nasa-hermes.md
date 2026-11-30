# nasa/hermes

- Repository: https://github.com/nasa/hermes
- Review date: 2026-11-30
- Current commit reviewed: `7145a1adbf1eb10a5b48bdd7e242a9156c896e4c`
- Commit date: 2026-09-29T12:53:51-07:00
- Branch: default branch at review time
- Previous commit reviewed: none
- Material changes since previous review: initial review; no prior repository review recorded.
- Decision: track

## Problem Fit

This repository informs `satellites-space-systems`, especially delayed-connectivity command and telemetry loops, operator-visible connection state, and backend fanout for mission data. The reusable mechanism is the metadata-gated control plane, not the NASA-specific runtime packaging.

## Verified Flow

Incoming RPC request -> `apiServer.Command`, `Sequence`, `Uplink`, `Request`, `EmitTelemetry`, or the subscription endpoints validate the `id` metadata and capability bits -> `profileRegistry` routes the request through the active provider/profile state and publishes connection/profile updates -> `statefulProfile` applies start, stop, connect, disconnect, and started transitions -> bus and profile tests verify fanout and lifecycle behavior.

- E1 source verified: `pkg/rpc/api.go` gates command, sequence, uplink, telemetry, event, and subscription paths on metadata and capability bits.
- E1 source verified: `pkg/host/profile_registry.go` tracks providers, profiles, connection state, and update propagation.
- E1 source verified: `pkg/host/profile_stateful.go` implements start, stop, connect, disconnect, started, and configuration flow.
- E2 test verified: `pkg/host/profile_test.go` covers profile lifecycle and state transitions.
- E2 test verified: `pkg/host/bus_test.go` covers subscription and bus fanout behavior.
- E2 test verified: `pkg/host/stateful_test.go` covers the stateful lifecycle wrapper.

## Architecture

Principal components:

- `pkg/rpc` for the externally visible command and telemetry surface.
- `pkg/host` for profile registry, stateful connection management, and bus interaction.
- tests that assert lifecycle and subscription behavior.

Most interesting mechanism: the system refuses to treat command and telemetry operations as anonymous RPCs. It ties them to explicit profile identity, connection state, and capability checks, which gives the runtime a recoverable control plane for mission-style workflows.

Baseline comparison: a simpler control plane would route commands directly to a backend and assume a single always-on session. Hermes keeps state visible and restartable instead.

## Reuse Guidance

Reusable:

- Gate command and telemetry paths on explicit identity and capability metadata.
- Keep profile lifecycle state separate from request transport.
- Propagate connection and profile changes through a registry instead of hidden globals.
- Treat subscription and bus fanout as first-class behavior.

Do not copy:

- Do not copy the whole backend integration unless you need the same mission control model.
- Do not assume metadata gating alone is sufficient without live operational validation.
- Do not couple business logic to a single telemetry backend.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Clear separation between RPC handling, profile state, and bus fanout.
- Tests for lifecycle and subscription behavior.
- Explicit capability and metadata checks on the external surface.

Experimental or incomplete for our needs:

- The review did not run a live flight-software target or telemetry backend.
- The command and telemetry paths are source-backed, but operational churn still needs proof.

Hidden costs and failure modes:

- Connection state can drift if the external backend and registry disagree.
- Metadata-gated control depends on the caller consistently supplying the right profile identity.
- The operational shape is mission-specific and can hide backend coupling.

Adoption experiment:

Run Hermes against a live target, start and stop profiles under command churn, and confirm connection updates, telemetry fanout, and command routing remain consistent.

## Candidate Patterns

- `metadata-gated command/telemetry control plane`
- `stateful profile registry`
- `bus-backed telemetry fanout`
