# Evidence-Carrying Execution Envelopes

- Canonical name: Evidence-Carrying Execution Envelopes
- Aliases: evidence envelope, provenance envelope, lineage event envelope, checkpoint envelope, episode evidence envelope
- Avoided duplicate names: execution graph events, trace wrappers, provenance records, lineage packets
- Last updated: 2026-12-12

## Problem

The projects in `interests.md` need agent, workflow, data, and research activity represented as execution graphs with stable provenance. A plain log line, transcript, graph edge, or database row is not enough because derived conclusions must remain auditable back to source evidence, parent steps, schemas, producers, and replay/recovery state.

## Mechanism

Wrap each execution step, lineage event, or source episode in a structured envelope that carries:

- Stable identity for the event, run, step, episode, or checkpoint.
- Producer/runtime identity.
- Schema or model version.
- Parent/root causality.
- Input and output references.
- Extension facets or typed metadata.
- Persistence/recovery state when the envelope participates in a long-running workflow.
- Links from derived facts back to source records.

The envelope is then projected into a graph, trace, checkpoint store, or knowledge layer. Consumers should preserve the envelope rather than collapsing it into an unverifiable narrative summary.

## Invariants

- Every derived claim must retain a link to at least one source envelope.
- Parent-child causality must be explicit, not inferred only from timestamps or names.
- Producer and schema/version identity must travel with the evidence.
- Runtime recovery metadata and semantic interpretation metadata should be separable fields.
- LLM-derived facts must be distinguishable from source-verified facts.
- The envelope must be usable outside a single proprietary runtime.
- Sidecar and mesh-gateway state should also stay envelope-shaped when the runtime is split across local-socket auth, remote discovery, and resumable tool invocation.

## Implementation Variants

- Checkpoint envelope: LangGraph stores checkpoint ID, thread ID, namespace, parent checkpoint ID, channel versions, metadata, and pending writes.
- Lineage event envelope: OpenLineage stores event time, producer, schema URL, run/job/dataset identity, input/output datasets, parent run facets, and typed facets.
- Episode evidence envelope: Graphiti stores source episodes with source type, source description, valid time, raw content policy, entity edges, and derived relationship fact links.
- Run checkpoint envelope: ClearIdeas Agent Runtime stores manifest hash, contract version, runtime version, cursor, state, step results, transcript, artifacts, optional continuation, and budget in each checkpoint, while the run store fences attempts and checkpoint sequence numbers.
- Durable agent session envelope: Microsoft Agent Framework durable agents persist conversation state in durable entities, and the extension composes nested workflows into child orchestrations with session-scoped execution state.
- Sidecar-backed agent envelope: Google AX persists conversation events in a controller-owned event log, preserves the recorded harness identity across resumes, and gates local or remote harness execution on explicit readiness checks.
- File-first session envelope: Duragent persists an append-only `events.jsonl` plus atomic `state.json`, serializes session mutations through a dedicated actor, and keeps malformed replay lines from breaking recovery.
- Governed graph checkpoint envelope: AgentFlow4J stores checkpoints, run logs, approval gates, budgets, and state-policy decisions together so a paused graph can resume from the exact next node rather than replaying from scratch.
- Filesystem-native run ledger: PageLedger persists page-level provenance, quality, rerun, and verification evidence as plain files so rerun planning and audit checks can be replayed without a database.
- Structured command evidence envelope: `mavsdk_drone_show` persists command identity, lifecycle phase, per-target evidence, and append-only events in a durable SQLite journal, while `ReadOnlyEvidenceBundle` packages sanitized read-only answer evidence with source refs and confidence for operator follow-up.
- Durable agent runtime envelope: `rmax-ai/durable-agent-runtime-lab` keeps the workflow ledger append-only with hash chaining, separates the state projection from the event log, and routes proposal generation, verification, execution, and commit through distinct runtime modules.
- Authority-fenced runtime envelope: `summonlabs/Agent-Runtime` keeps action dispatch fenced by runtime epoch, coordinator epoch, run generation, step generation, policy generation, and boot identity, while save/load rebuilds recovery state before new dispatches are admitted.
- Sidecar-backed mesh agent envelope: `google/sam` keeps mesh discovery, tool invocation, socket/token auth, and readiness gating inside a sidecar boundary so the local runtime can be resumed and audited independently of the mesh transport.

- Replay-safe harness envelope: `deepseek-ai/deepseek-harness` ties CLI dispatch, exact-version plugin approvals, and JSONL session persistence together so interrupted semantic checkpoints can resume through the same durable boundary.

- Mission safety envelope: `PeterJBurke/droneserver` wraps every tool call in a server-side guard pipeline, carries audit flags into append-only JSONL records, and checkpoints mission state so reconnects do not lose the command context.
- Internal observation envelope: `sgoudelis/ground-station` keeps internal observations, SDR ownership, VFO selection, and cleanup state in a dedicated session tracker so automated observation runs stay isolated from human sessions.

- Agent-ledger envelope: `yaogdu/AgentLedger` keeps a step-scoped runtime ledger, policy and sandbox gates, replay-safe evidence bundles, and inspector exports together so agent work stays auditable after crash or restart.

## Known Repositories

- `langchain-ai/langgraph` reviewed at `b2926a0ff9589c28c7e01fe7cdbb337b86d5a4b4`.
- `OpenLineage/OpenLineage` reviewed at `13f1b0ac406bc276b3fa23445062c2f119b4fe91`.
- `getzep/graphiti` reviewed at `7cf0cab4b43f55d768b64584ffa9829bbeec1e9d`.
- `clearideas/agent-runtime` reviewed at `c8a4856863405c817315bbd8ff89a07fea6b24a5`.
- `microsoft/agent-framework-durable-extension` reviewed at `ad941eff53617840c0a046498be36d0b3871329b`.
- `google/ax` reviewed at `b77731302075b3630b200af5e2cf63ac93b5f315`.
- `giosakti/duragent` reviewed at `c39a858fa75de93b9d76bdf62b681b378b7882d9`.
- `datallmhub/agentflow4j` reviewed at `f11300c039a385889e10ed7c1bf1f8aa0d3c12d0`.
- `peterbussch/pageledger` reviewed at `fd1c1da0fbdc366222170f24fb22890f8a19f8a0`.
- `alireza787b/mavsdk_drone_show` reviewed at `39ce5601e9d47eafdd3a6ccffd3c1caba3f08cad`.
- `rmax-ai/durable-agent-runtime-lab` reviewed at `e6beca0f0f0bf7095fee4f1d271e9076c68fb0c3`.
- `google/sam` reviewed at `12dea1138cc40df0d440830d8c93de4408f95986`.

- `deepseek-ai/deepseek-harness` reviewed at `5badb15009ae1756c3afe0ae0cef1faafc290ccc`.

- `PeterJBurke/droneserver` reviewed at `06b7d1a6a967553f1f8c025bb6b1fc79d346fd53`.
- `sgoudelis/ground-station` reviewed at `430d4aa774a58df46ed3290782dbcde8ea2f1e3f`.

- `yaogdu/AgentLedger` reviewed at `dd966e3b3d9eb54032c51701d30efcfbaa2379b0`.

## Comparison Of Implementations

LangGraph is strongest for runtime recovery. Its checkpoint envelope captures execution state, parent checkpoint links, channel versions, and pending writes, but not first-class evidence hashes or source references.

OpenLineage is strongest for cross-system provenance. Its envelope requires producer and schema URL, separates base event identity from facets, and models parent/root run causality, but it does not by itself guarantee replay or factual correctness.

Graphiti is strongest for temporal memory around relationship facts. Its episode/fact model preserves source episodes and invalidates contradictory edges over time, but entity node attributes are mutable summaries in the reviewed source and extraction/contradiction resolution are LLM-mediated, so it needs explicit confidence, validation, and attribute-history layers before adoption.

ClearIdeas Agent Runtime is strongest for manifest-first workflow replay. Its checkpoint envelope keeps the execution cursor, attempt fencing, and durable budget/transcript state together, so resume can validate against the exact manifest hash instead of replaying from an ambiguous log stream.

Microsoft Agent Framework durable extension is strongest for session-scoped orchestration durability. It couples durable agent entities to workflow composition and child orchestrations, which makes human-in-the-loop and nested workflow recovery explicit, but it is narrower than a generic provenance graph and still depends on the host's durable backend.

Google AX is strongest for sidecar-backed conversational execution. Its controller keeps resumption anchored to recorded conversation events and harness identity, while the sidecar wrapper adds explicit readiness and PID management. That makes it useful as a recoverable agent harness pattern, but it still depends on a file-backed event log and an external runtime substrate.

Duragent is strongest for file-first session persistence. The dedicated session actor serializes mutations, while the file store keeps append-only history and atomic snapshots together. That makes replay and crash recovery easy to reason about, but it also means correctness still depends on filesystem durability and the replay discipline around malformed lines.

`rmax-ai/durable-agent-runtime-lab` is strongest for a benchmark-friendly durable agent runtime. The workflow engine, boundary service, and fault injector separate proposal generation from durable commit, which makes it useful as a reference for deterministic failure injection, but it still needs live restart validation before adoption.

`summonlabs/Agent-Runtime` is strongest for authority-fenced runtime recovery. Its save/load path rebuilds indexes and restores durable state before dispatch can resume, and its dispatch path rejects stale action, run, step, policy, or boot authority before any side effect occurs. The remaining gap is a live crash/restart proof on the same ledger.

`google/sam` is strongest for a sidecar-backed mesh agent runtime. The sidecar gates local API access, the MCP layer separates discovery from tool invocation, and the integration mesh test shows the runtime as something the local process can resume and audit independently of the mesh transport. It is promising, but the fleet-scale recovery path still needs live validation.

DeepSeek Harness is strongest for replay-safe harnessing. The CLI dispatcher, exact-version plugin approvals, and JSONL session persistence keep the recovery boundary explicit, and the semantic-checkpoint fixture shows the resumed output stays anchored to the interrupted session. The remaining gap is a live process-kill and restart run on the same semantic checkpoint path.

`PeterJBurke/droneserver` is strongest for server-enforced mission safety. The guard pipeline keeps authentication, confirmation, bounds, geofence, and precondition checks in one execution envelope, while the mission runner checkpoints after every event so client disconnects do not erase the mission ledger. The open gap is real operational validation outside SITL and docs.

`sgoudelis/ground-station` is strongest for internal observation isolation. It treats automated observations as first-class runtime sessions with their own SDR and VFO ownership, which keeps operator sessions separate from autonomous observation jobs. The remaining gap is live hardware validation for the session tracker and cleanup paths.

AgentFlow4J is strongest for governed checkpoint resumes. Its graph runtime treats approval gates, budgets, state writes, and checkpoint persistence as policy-aware state transitions, so a paused run can resume from the exact next node. The trade-off is stronger Spring/backend coupling and more policy interaction to validate.

PageLedger is strongest for filesystem-native rerun evidence. Its manifests, route maps, quality queues, and rerun manifests remain plain files, so the run directory itself becomes the ledger. That is a good fit for replayable document-extraction workflows, but it also means the verification contract is only as strong as the caller's discipline around the run directory.

`mavsdk_drone_show` is strongest for command-lifecycle evidence. The journal separates command state, per-target evidence, and callback capability state, so restart recovery can rebuild the live tracker without collapsing everything into a mutable status blob. The read-only evidence bundle then gives operator-facing answers a compact provenance container that can be audited and routed without re-parsing markdown.

`yaogdu/AgentLedger` is strongest when the runtime boundary itself must govern tool dispatch, replay, and evidence export. It is broader than the checkpoint-only variants because the bundle is a first-class runtime artifact, not an after-the-fact export, but it still needs a live process-kill / restart proof on the same ledger before the crash boundary can be treated as production-safe.

## Failure Modes

- Valid envelopes can contain false claims if producers emit bad data.
- Parent links can become incomplete when side effects occur outside the instrumented runtime.
- Schema/facet drift can make consumers silently drop evidence fields.
- LLM extraction can collapse facts, interpretations, and hypotheses unless claims are typed.
- Relationship-level temporal validity can be mistaken for full graph temporality when node attributes are still mutable.
- Async checkpoint persistence can leave crash windows unless durability mode is explicit.
- User-visible streamed state can diverge from persisted checkpoint state unless cancellation and disconnect paths flush or record partial state.
- Sensitive source content can leak if raw evidence retention is not governed.
- Manifest drift can invalidate a resumed checkpoint if the runtime does not hash and compare the manifest before resuming.
- File-based replay can hide upstream corruption if malformed lines are silently skipped without alerting operators.
- Session-scoped durable entities can still lose observability if the durable backend is unavailable or if the orchestration host cannot rehydrate the exact continuation state.
- Sidecar-backed runtimes can wedge on PID-file mismatches, readiness probes, or host-level process restarts.
- Filesystem-native ledgers can be tampered with if callers skip the verification pass or treat the run directory as immutable without enforcement.
- Benchmark-oriented durable runtimes can appear production-ready in unit tests while still lacking process-kill and restart evidence on the same code path.
- Sidecar-gated agent runtimes can leak or duplicate credentials if header stripping and local-socket boundaries are not tested across reconnects.

- Replay-safe harnesses can still hide recovery defects if fixture-based resume coverage is not matched by a live process-kill and restart test.

- Mission-safety envelopes can still be simulation-heavy when real-aircraft or field hardware validation is missing.
- Session isolation envelopes can still leak ownership if the runtime tracker is not exercised against live SDR or observation hardware.

- Evidence-exported runtimes can still lose trust if the replay path is only simulated and not validated against a real side effect.

## Trade-Offs

- More metadata improves auditability but increases schema governance and storage costs.
- Cross-runtime envelopes are more reusable than runtime-native checkpoints but usually need a separate projector for replay.
- Typed facets preserve extension boundaries but require version negotiation.
- Keeping raw evidence enables review and re-extraction but creates privacy and retention obligations.

## Applicability To Interests

- Evidence-backed semantic execution graph: directly applicable as the base representation for steps, tool calls, retries, derived artifacts, parent-child causality, replay, and audit explanations.
- Agent runtime and long-running workflows: applicable for resumable checkpoints, human review gates, and recovery records.
- AI knowledge layer and metadata systems: applicable for lineage between raw evidence, transformations, metrics, conclusions, and recommendations.
- Event intelligence and OSINT monitoring: applicable for episode-backed event correlation and uncertainty-preserving fact updates.
- Codebase intelligence: applicable for commit/diff/session provenance if extended with code-specific facets.
- Durable workflow orchestration: applicable for session cursors, child orchestrations, and replay-safe review gates in agent runtimes.

## Adoption Conditions

- Define an internal base envelope with required producer, schema version, event/step ID, parent ID, source refs, evidence hashes, and claim type.
- Add typed facets for agent tool calls, human approvals, retries, model calls, data lineage, source documents, code changes, and confidence.
- Require deterministic projection from envelopes into the knowledge graph.
- Require tests showing replay, partial recomputation, parent-child causality, and evidence citation.
- Add policy for sensitive raw evidence retention and redaction.
- For checkpointed runtimes, require manifest hashing and attempt fencing before resume, plus tests for suspend, cancel, and failed-checkpoint paths.
- For durable agent entities, require recovery tests that cover nested workflows, external event waits, and backend rehydration.
- For file-first session stores, require crash/restart tests that verify malformed replay lines are handled intentionally and not silently ignored in a way that hides corruption.
- For workflow runtimes with fault injection, require a process-kill or restart test that confirms the ledger and projection replay without duplicate side effects.
- For sidecar-backed mesh runtimes, require a multi-node fleet test that confirms discovery, auth, and tool invocation survive churn without credential leakage.

- For replay-safe harnesses, require a live process-kill and restart test that proves the resumed semantic checkpoint matches the interrupted session without duplicate side effects.

- For server-enforced mission safety, require an operational or field validation run that exercises the full guard pipeline outside simulation.
- For internal observation trackers, require hardware-backed session start/stop tests that prove tracker cleanup and SDR ownership reset after reconnects.

- For evidence-led agent runtimes, require a crash / restart run that preserves the exported bundle hash and prevents duplicate external side effects.

## Evidence References

- E1 source verified: LangGraph `libs/checkpoint/langgraph/checkpoint/memory/__init__.py` stores checkpoint blobs, metadata, parent checkpoint ID, and pending writes.
- E2 test verified: LangGraph `libs/langgraph/tests/test_retry.py::test_graph_error_handler_error_context_survives_checkpoint_resume` verifies error context survives checkpoint resume.
- E3 maintainer stated: OpenLineage `spec/OpenLineage.json` requires `eventTime`, `producer`, and `schemaURL` on base events and `_producer`, `_schemaURL` on base facets.
- E3 maintainer stated: OpenLineage `spec/facets/ParentRunFacet.json` models parent/root run and job identity.
- E1 source verified: Graphiti `graphiti_core/graphiti.py` creates episodic nodes and saves episode UUID links to derived entity edges.
- E1 source verified: Graphiti `graphiti_core/utils/maintenance/edge_operations.py` invalidates contradictory edges by setting `invalid_at` and `expired_at`.
- E1 source verified: Graphiti `graphiti_core/nodes.py` gives `EntityNode` mutable attributes without edge-style `valid_at`/`invalid_at` fields.
- E3 issue stated: LangGraph issues #5672/#7714 and Graphiti issues #1166/#1684 identify adoption risks around streamed-state persistence, checkpoint serialization cost, node-attribute temporality, and `group_id` routing.
- E1 source verified: ClearIdeas Agent Runtime `packages/core/src/agent-runtime.ts:726-783` validates resume state against the stored manifest and checkpoint hash before continuing a run.
- E1 source verified: ClearIdeas Agent Runtime `packages/core/src/agent-runtime.ts:1002-1058` persists suspended, cancelled, and failed runs as distinct lifecycle states.
- E1 source verified: ClearIdeas Agent Runtime `packages/core/src/agent-runtime.ts:1391-1438` writes checkpoint envelopes with manifest hash, contract/runtime versions, cursor, state, artifacts, continuation, and budget.
- E2 test verified: ClearIdeas Agent Runtime `packages/core/src/agent-runtime.test.ts:312-345` verifies that a failed checkpoint stops later steps.
- E2 test verified: ClearIdeas Agent Runtime `packages/core/src/agent-runtime.test.ts:919-1005` verifies manifest mismatch rejection and nested continuation resume.
- E1 source verified: Microsoft Agent Framework durable extension `python/samples/11_subworkflow/worker.py:126-189` composes a nested workflow and auto-registers durable child orchestrations.
- E1 source verified: Microsoft Agent Framework durable extension `dotnet/samples/DurableAgents/ConsoleApps/05_AgentOrchestration_HITL/Program.cs:47-117` uses a durable agent session, waits for external approval, and reruns on rejection.
- E2 test verified: Microsoft Agent Framework durable extension `dotnet/tests/Microsoft.Agents.AI.DurableTask.UnitTests/State/DurableAgentStateMessageTests.cs:11-46` round-trips durable agent state messages through JSON serialization.
- E1 source verified: Google AX `internal/controller/controller.go:Exec` ties conversation resumption to logged events and recorded harness identity, while `internal/controller/eventlog/sql.go:Append` and `Events` persist ordered step events.
- E1 source verified: Google AX `cmd/ax/harness.go:runAntigravityHarness`, `runAntigravityInteractionsHarness`, and `serveReadyz` couple sidecar startup, readiness gating, and signal forwarding to the harness lifecycle.
- E1 source verified: Google AX `internal/pythonsidecar/sidecar.go:Start` writes a PID file, attaches to existing working processes, and waits for readiness before returning.
- E2 test verified: Google AX `cmd/ax/doctor_test.go`, `internal/controller/controller_test.go`, and `internal/harness/substrate/substrate_test.go` verify doctor registration, controller resume behavior, and substrate health/stream wiring.
- E1 source verified: Duragent `crates/duragent/src/session/actor.rs:41-223` owns session mutation, writes `SessionStart` before commands, and records recovered versus fresh startup paths.
- E1 source verified: Duragent `crates/duragent/src/store/file/session.rs:25-192` stores append-only JSONL events plus atomic snapshots, serializes writes through a keyed lock, and skips malformed replay lines during recovery.
- E2 test verified: Duragent `crates/duragent/tests/session_persistence_test.rs` covers event ordering, snapshot restoration, and crash-recovery replay behavior.
- E1 source verified: AgentFlow4J `agentflow4j-graph/src/main/java/io/github/datallmhub/agentflow4j/graph/AgentGraph.java:24-259` persists checkpoints at entry, approval, interrupt, and next-node boundaries.
- E1 source verified: AgentFlow4J `agentflow4j-checkpoint/src/main/java/io/github/datallmhub/agentflow4j/checkpoint/JdbcCheckpointStore.java:18-94` upserts checkpoints transactionally with validated table names.
- E2 test verified: AgentFlow4J `agentflow4j-checkpoint/src/test/java/io/github/datallmhub/agentflow4j/checkpoint/CheckpointResumeE2ETests.java` verifies JDBC and Redis resume paths.
- E1 source verified: PageLedger `pageledger/runner.py:run` and `rerun` preserve page-level lineage, parent run identity, and source checksums across reruns.
- E1 source verified: PageLedger `pageledger/artifacts.py:build_manifest`, `build_audit`, and `build_rerun_manifest` keep run evidence in plain files, including page ids, rerun depth, and previous grades.
- E1 source verified: PageLedger `pageledger/verify.py:verify_run` enforces artifact presence, hash coherence, and symlink-safe paths before the rerun manifest is trusted.
- E2 test verified: PageLedger `tests/pageledger/test_quality.py`, `tests/pageledger/test_verify.py`, and `tests/pageledger/test_rerun.py` cover quality queues, run verification, and rerun lineage semantics.
- E1 source verified: `mavsdk_drone_show/gcs-server/command_journal.py:1-206` persists the immutable command lifecycle, per-target state, and append-only event stream in SQLite WAL.
- E1 source verified: `mavsdk_drone_show/gcs-server/command_submission_pipeline.py:46-97` and `:199-220` separate SITL endpoint validation from readiness evidence.
- E1 source verified: `mavsdk_drone_show/gcs-server/agent_runtime/evidence.py:23-198` builds compact read-only evidence bundles and items with hashes, source refs, and confidence.
- E2 test verified: `mavsdk_drone_show/tests/test_command_journal.py:83-185` and `:188-220` verify restart-queryability, replay idempotency, and mid-fanout recovery.
- E1 source verified: `rmax-ai/durable-agent-runtime-lab/src/durable_agent_runtime/experiments/durable.py:29-205` wires workflow creation, planning, scheduling, proposal generation, verification, execution, and commit through one durable runtime.
- E1 source verified: `rmax-ai/durable-agent-runtime-lab/src/durable_agent_runtime/orchestration/engine.py:1-220` records workflow and task transitions through the append-only event store and state projection.
- E1 source verified: `rmax-ai/durable-agent-runtime-lab/src/durable_agent_runtime/persistence/event_store.py:1-182` appends hash-chained JSONL events with fsync.
- E1 source verified: `rmax-ai/durable-agent-runtime-lab/src/durable_agent_runtime/boundary/service.py:1-120` rejects malformed, duplicate, over-budget, or unsafe proposals before execution.
- E2 test verified: `rmax-ai/durable-agent-runtime-lab/tests/unit/test_fault_injection.py` and `tests/integration/test_e2e_runtime.py` verify deterministic fault injection and the end-to-end runtime path.
- E1 source verified: `summonlabs/Agent-Runtime/include/agent_runtime/runtime.hpp`, `src/runtime_impl.hpp`, `src/runtime_persist.cpp`, and `src/runtime_dispatch.cpp` define the authority-fenced runtime boundary, durable save/load path, and dispatch gates.
- E2 test verified: `summonlabs/Agent-Runtime/tests/test_persistence.cpp` and `tests/test_distributed.cpp` verify deterministic persistence, stale completion rejection, and recovery on fresh authority.
- E1 source verified: `google/sam/internal/node/sidecar.go::StartSidecarServer` and `withAuth` mount socket/token/mTLS-gated local APIs, egress, and MCP routes.
- E1 source verified: `google/sam/internal/node/mcp.go` and `internal/node/mcp_handlers.go` implement service discovery and remote tool invocation across the mesh.
- E2 test verified: `google/sam/internal/node/sidecar_test.go` and `tests/integration/sdk_mesh_test.go::TestNativeSDKsMesh` verify readiness gating, auth enforcement, discovery, and tool calls across a real mesh.

- E1 source verified: DeepSeek Harness `apps/cli/src/bin.ts:26-78` dispatches CLI modes and `apps/cli/src/plugin.ts:16-107` applies exact-version approval gates.
- E1 source verified: DeepSeek Harness `packages/session/session-persistence-jsonl/src/index.ts:239-280` registers the JSONL backend and `packages/session/session-persistence-jsonl/src/storage.ts:79-315` enforces the single-writer chain and monotonic reads.
- E2 test verified: DeepSeek Harness `apps/cli/tests/profiles/headless/tests/semantic-checkpoint.expected.e2e.ts:39-140` and `packages/session/session-persistence-jsonl/tests/lease.two-process.e2e.ts:33-69` verify resumed semantic output and lock takeover.

- E1 source verified: `PeterJBurke/droneserver/src/droneserver/safety/config.py`, `src/droneserver/safety/audit.py`, `src/droneserver/safety/middleware.py`, and `src/droneserver/missions/runner.py` implement the guard pipeline, audit logging, and restartable mission envelope.
- E3 maintainer stated: `PeterJBurke/droneserver/docs/adversarial_results.md` records 29/29 SITL adversarial cases covering confirmation tokens, geofence rejection, rate limiting, and state-precondition behavior.
- E1 source verified: `sgoudelis/ground-station/backend/session/service.py`, `backend/session/tracker.py`, and `backend/common/appconfig.py` coordinate internal observation sessions, SDR ownership, and runtime configuration.
- E2 test verified: `sgoudelis/ground-station/backend/tests/test_session_internal_observations.py`, `backend/tests/test_tracker_runner_slots.py`, and `backend/tests/test_sdrtakeover.py` verify isolation, slot accounting, and cleanup behavior.

- E1 source verified: `yaogdu/AgentLedger/src/agentledger/runtime.py:120-187` claims the step lease, appends `agent_started`, and commits the pending state patch while classifying retryable failures.
- E1 source verified: `yaogdu/AgentLedger/src/agentledger/replay.py:25-62` replays stored events and artifacts without invoking providers or tools again.
- E1 source verified: `yaogdu/AgentLedger/src/agentledger/evidence.py:29-155` exports the run, steps, tool ledger, approvals, artifacts, and checksum-stable evidence bundle.
- E2 test verified: `yaogdu/AgentLedger/tests/test_runtime.py:262-305` and `:414-447` cover crash retry, replay non-execution, high-risk tool denial, evidence export, and inspector round-tripping.
