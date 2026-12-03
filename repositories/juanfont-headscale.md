# juanfont/headscale

- Repository: https://github.com/juanfont/headscale
- Review date: 2026-12-03
- Current commit reviewed: `76a4f1e6ddc475bbfa25f42118e561d5990f303c`
- Commit date: 2026-12-03T02:29:17+01:00
- Branch: `main`
- Previous commit reviewed: `cee9066e91156d51e47fad3ca6c6bbda743750f0`
- Material changes since previous review: adds a policy-file watch loop that reloads file-backed ACL policy on save, retries refused policy updates when the backing users change, and adds watcher/server shutdown tests.
- Decision: track

## Problem Fit

This repository informs `privacy-networking-vpn`, especially reconnect recovery, route approval, tagged-node reauthentication, and control-plane behavior when policy or node health changes. The reusable mechanism is the combination of policy compilation, node-store snapshots, auth-path ownership handling, session-aware connect/disconnect logic, and live policy-file watching that keeps peer recomputation bounded.

## Verified Flow

`hscontrol/util/watch.go` walks the whole path chain, keeps the nearest live ancestor watched, hashes the file contents, and coalesces bursty writes into a single reload signal -> `hscontrol/tasks.go` installs the policy watch only for file-backed policy, reloads policy on save, and retries refused updates when the backing users change -> `hscontrol/tasks.go` keeps expiry, HA probing, and extra-record updates on independent timers so the watch does not block them -> `hscontrol/util/watch_test.go` and `hscontrol/serve_test.go` cover rename-over, burst, symlink swap, and shutdown/bind-error behavior.

- E1 source verified: `hscontrol/util/watch.go:31-171` implements the quiet/latest timers, symlink-aware rewatching, and content-hash change detection.
- E1 source verified: `hscontrol/tasks.go:21-73` installs the policy-file watch and reload-on-save path.
- E1 source verified: `hscontrol/tasks.go:75-194` keeps expiry, HA probing, and extra-record updates on independent channels and timers.
- E2 test verified: `hscontrol/util/watch_test.go:1-220` covers write-in-place, rename-over, removal, reappearance, burst coalescing, and symlink swap behavior.
- E2 test verified: `hscontrol/serve_test.go:167-220` covers listener bind failures and confirms Serve returns instead of aborting the process.

## Architecture

Principal components:

- Policy-file watch bridge for file-backed ACL reloads.
- Scheduled task loop that keeps expiry, HA probing, and extra-record updates isolated from policy watching.
- State layer that still handles reconnect/session ownership and primary-route election.
- Watcher and server tests that pin file replacement, symlink swap, and shutdown behavior.

Most interesting mechanism: the watcher is not a simple inode poller. It tracks the full symlink chain, keeps the nearest live ancestor watched, hashes the file it actually reads, and only then calls reload. That keeps file-backed policy hot-reloadable even when the file is replaced through config-map or symlink indirection.

Baseline comparison: a simpler control plane would require a signal or would only watch the file inode directly. Headscale keeps file-backed policy hot-reloadable without losing the reconnect/session semantics already present in the state machine.

## Reuse Guidance

Reusable:

- Use a path-chain watcher when the policy file can live behind symlinks or replaced directories.
- Hash the watched content, not just the event stream, so byte-identical rewrites do not get ignored.
- Keep policy reload and reconnect/state management separate.
- Retry refused policy changes through an explicit signal rather than coupling that logic to the main reload path.

Do not copy:

- Do not copy the file-watcher semantics unless you actually need symlink and directory replacement handling.
- Do not assume policy reload alone proves reconnect correctness.
- Do not treat the watcher tests as a substitute for live multi-node churn.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The watcher is tested for rename, directory replacement, and symlink swap cases instead of only the happy path.
- Reload failures keep the last valid policy in force rather than leaving the server in an unknown state.
- The shutdown path waits for the watch and retry goroutines to end cleanly.

Experimental or incomplete for our needs:

- The live reconnect storm / multi-node churn validation is still open.
- The policy watch makes file-backed policy more ergonomic, but it does not prove policy correctness under concurrent overlay churn.
- The watcher is generic; the remaining adoption risk is still in the control-plane behavior, not the file monitor.

Hidden costs and failure modes:

- A file that is replaced too quickly can still flap between old and new bytes if the source keeps changing.
- The policy retry loop can hide churn if operators only watch success logs.
- Live policy reloads increase the importance of keeping the last-good policy readable and auditable.

Adoption experiment:

Run a tailnet with file-backed policy, inject reconnect storms plus policy-file rewrites and a refused policy update, and confirm the reload path stays on the last valid policy until the watch settles and the retry signal succeeds.

## Candidate Patterns

- `symlink-aware policy-file watch`
- `content-hash reload gate`
- `policy-retry side channel`

## Previous Reviews

The earlier review covered tagged-node reauth expiry guards and reconnect behavior. The current review adds policy-file watching and reload-on-save behavior; the reconnect and HA churn experiment remains in the backlog.
