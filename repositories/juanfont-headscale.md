# juanfont/headscale

- Repository: https://github.com/juanfont/headscale
- Review date: 2026-12-12
- Current commit reviewed: `fbb8d7ff1553bed7be2bb285fad42ac910f6b83c`
- Commit date: 2026-12-10T12:33:32Z
- Branch: `main`
- Previous commit reviewed: `cee9066e91156d51e47fad3ca6c6bbda743750f0`
- Material changes since previous review: The current head answers rejected registrations with the refusal reason, and OIDC tag refusals now return a user-visible 400 with the same reason. The reconnect/policy model remains intact.
- Decision: track

## Problem Fit

This repository informs `privacy-networking-vpn`, especially reconnect recovery, route approval, tagged-node reauthentication, and control-plane behavior when policy or node health changes. The reusable mechanism in this head is verdict propagation to the waiting client: the control plane now surfaces a definitive refusal instead of restarting the login flow.

## Verified Flow

`handleRegister()` waits on the parked follow-up registration -> when the verdict is `state.ErrAuthRequestRejected`, it returns a `RegisterResponse` with `Error` set instead of minting a new `AuthURL` -> the waiting client receives the refusal and stops waiting -> `AuthProviderOIDC.handleRegistration()` passes through `state.ErrRequestedTagsInvalidOrNotPermitted` as a user-facing 400 instead of a generic 500 -> `auth_test.go`, `oidc_test.go`, and `servertest/apiv0_authrequests_test.go` exercise the direct follow-up path, the OIDC refusal path, and the real client path.

- E1 source verified: `hscontrol/auth.go:360-426` implements the parked follow-up wait, the rejection-reason return path, and the new-register fallback.
- E1 source verified: `hscontrol/oidc.go:1139-1168` maps refused requested tags to a user-facing 400 with the refusal reason.
- E2 test verified: `hscontrol/auth_test.go:786-825` covers the rejected-follow-up response contract.
- E2 test verified: `hscontrol/oidc_test.go:2035-2068` covers refused requested tags and the reason-bearing HTTP error.
- E2 test verified: `hscontrol/servertest/apiv0_authrequests_test.go:168-190` covers the real client/server rejection path.

## Architecture

Principal components:

- Follow-up registration parking and verdict delivery.
- OIDC registration and SSH-check handling.
- Policy and auth-path state machinery that decides whether a node should be accepted, rejected, or restarted.
- Generated-client and real-client tests that verify the refusal reason stays visible to the user.

Most interesting mechanism: the control plane now preserves the refusal reason all the way to the waiting client. A rejected follow-up does not restart the login flow, and the OIDC refusal path returns a 400 whose message is the actual cause of rejection.

Baseline comparison: a simpler control plane would either re-park the follow-up or return a generic server failure. Headscale now makes the refusal explicit and terminates the flow when the decision is already final.

## Reuse Guidance

Reusable:

- Return a decisive refusal reason to the waiting client instead of minting a new auth URL.
- Preserve the user-visible cause when the control plane rejects an OIDC registration.
- Keep the underlying policy and node-store machinery unchanged when only the auth verdict presentation changes.

Do not copy:

- Do not depend on a follow-up loop that silently restarts after a rejection.
- Do not turn a known refusal into a generic 500 page.
- Do not assume this change covers reconnect churn; it only changes refusal delivery.

## Quality, Limits, And Adoption Conditions

Production-quality signals:

- The rejected-follow-up path is explicitly tested.
- The OIDC refusal path is explicitly tested.
- The real client/server path now learns the refusal reason instead of timing out on a stale auth URL.

Experimental or incomplete for our needs:

- The current change is narrower than the previous reconnect review; it improves refusal semantics, not reconnect recovery.
- Live reconnect storms, mixed-role HA recovery, and tagged-node restart churn still need operational proof.
- The control plane remains broad enough that policy and state updates can couple in subtle ways.

Hidden costs and failure modes:

- A stale follow-up loop can still waste time if the client ignores the refusal reason.
- Tag refusal handling must stay consistent between the OIDC and non-OIDC paths.
- The change only improves the user-visible rejection contract; it does not repair reconnect semantics by itself.

Adoption experiment:

Run a registration rejection through both the follow-up and OIDC paths and confirm the client learns the refusal reason immediately instead of parking on a stale auth URL or seeing a generic server error.

## Candidate Patterns

- `rejection-reason follow-up response`
- `OIDC refusal reason passthrough`

## Previous Reviews

The [2026-10-13 report](../reports/2026-10-13.md) examined tagged-node reauth expiry guards, reused-user preauth-key recovery, API-key prefix/expiry/user-assignment handling, and refreshed reconnect/health tests at `cee9066e91156d51e47fad3ca6c6bbda743750f0`. The [previous card](https://github.com/mrAndreyIsachenko/architecture-radar/blob/d1fe321f3a0a08355465a6407c86a683ed560/repositories/juanfont-headscale.md) preserves the older review at `c90ba0f0d6f82fe79fc2da82d95561f0e2780628`. This review adds refusal-reason propagation and leaves the reconnect validation gap open.
