# nasa/nos3

- Repository: https://github.com/nasa/nos3
- Review date: 2026-12-09
- Current commit reviewed: `1dadc685effc26730603c36c7864afce3c546406`
- Commit date: 2026-10-30T13:06:21-04:00
- Branch: `main`
- Previous commit reviewed: none
- Material changes since previous review: initial review of the current head; no prior architecture card was on file.
- Decision: track

## Problem Fit

This repository informs `satellites-space-systems`, especially delayed-connectivity launch orchestration, command/telemetry loops, ground-station automation, and restart recovery. The reusable mechanism is the mission-configured launch and respawn stack, not the simulator branding.

## Verified Flow

Mission XML -> `scripts/cfg/configure.py` selects FSW/GSW build and launch scripts -> scenario and spacecraft XML enable mission-specific components -> `scripts/fsw/fsw_cfs_launch.sh` / `scripts/fsw/fsw_fprime_launch.sh` create networks, terminals, and simulator containers -> `scripts/fsw/fsw_respawn.sh` restarts FSW when it dies -> `scripts/gsw/system_test.rb` issues a command and checks telemetry counters.

- E1 source verified: `scripts/cfg/configure.py` maps mission and spacecraft XML to FSW/GSW launch scripts and scenario-specific configuration.
- E1 source verified: `scripts/fsw/fsw_cfs_launch.sh` composes Docker networks, spacecraft terminals, simulator containers, and command/telemetry plumbing.
- E1 source verified: `scripts/fsw/fsw_respawn.sh` restarts the flight software if the process dies.
- E1 source verified: `cfg/nos3_defs/cpu1_msgids.h` shows the message-ID deconfliction mechanism used by the mission configuration.
- E2 test verified: `scripts/gsw/system_test.rb` performs a command-and-telemetry smoke test over the GSW path.

## Architecture

Principal components:

- Mission XML and spacecraft XML as launch-time configuration inputs.
- Scripted FSW and GSW selection matrix.
- Docker-network composition for spacecraft, ground station, and simulator roles.
- FSW respawn guard for process recovery.
- GSW smoke test that verifies command and telemetry counters.

Most interesting mechanism: the repository turns mission configuration into a launch matrix and uses that matrix to select the FSW and GSW topology, enable spacecraft components, and recover the FSW loop if it exits. This is a practical operational model rather than a nominal demo script.

Baseline comparison: a simpler simulator project would hard-code a single launch sequence or manual terminal setup. NOS3 instead composes the mission from configuration and keeps the flight software loop alive with an explicit respawn guard.

## Reuse Guidance

Reusable:

- Treat mission XML as the source of truth for launch composition.
- Use a respawn wrapper around long-running flight software.
- Keep ground-station and simulator wiring in a single scripted launch path.
- Maintain a command-and-telemetry smoke test that exercises the GSW side.

Do not copy:

- Do not tie mission execution to one interactive terminal layout.
- Do not rely on shell scripts without a corresponding command/telemetry smoke test.
- Do not assume the launch matrix stays valid without environment-specific validation.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- Mission configuration drives launch selection instead of ad hoc manual setup.
- Respawn logic exists for FSW recovery.
- The GSW smoke test checks command and telemetry behavior.

Experimental or incomplete for our needs:

- The review still needs an integrated launch and system-test run on the current mission stack.
- The orchestration remains shell-heavy and environment-sensitive.

Hidden costs and failure modes:

- The launch scripts depend on local Docker, terminal, and network behavior.
- The single-spacecraft assumption limits how much fleet-level behavior is exercised by default.
- Environment drift can break the scripted launch path even when source looks coherent.

Adoption experiment:

Run the current mission configuration, bring up the launch stack, execute the system test, kill the FSW mid-run, and verify the respawn loop plus telemetry counters recover coherently.

## Candidate Patterns

- `mission-configured launch matrix`
- `fsw respawn watchdog loop`
- `scenario-templated ground-station bootstrap`

## Previous Reviews

No previous review was on file for this repository.
