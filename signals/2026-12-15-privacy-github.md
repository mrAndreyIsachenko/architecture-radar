# 2026-12-15 Privacy Networking GitHub Signal

- Date: 2026-12-15
- Family: `privacy-networking-demand`
- Signal type: `operational-risk`
- Source class: `github`
Labels: `M2 repeated pain`
Notes: Issue #21351 reports Android incorrectly flagging DNS as unavailable when the DNS server is reachable through a Tailscale subnet route. Issue #21593 shows a dual-SIM plus Wi-Fi setup where enabling Tailscale DNS breaks DNS immediately.

## Source URLs
- https://github.com/tailscale/tailscale/issues/21351
- https://github.com/tailscale/tailscale/issues/21593

## Notes
- Issue #21351 reports Android incorrectly flagging DNS as unavailable when the DNS server is reachable through a Tailscale subnet route.
- Issue #21593 shows a dual-SIM plus Wi-Fi setup where enabling Tailscale DNS breaks DNS immediately.
- These are strong operational-risk signals, but they still stop short of proving third-party spend.
- Evidence labels used here: `M2 repeated pain`.

## Labels
- `M2 repeated pain`

| Source | URL | Date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|---|
| Tailscale issue 21351 | https://github.com/tailscale/tailscale/issues/21351 | 2026-10-08 publish | operational-risk | github | M2 repeated pain | Android incorrectly reports DNS unavailable when the DNS server is reachable through a subnet route. |
| Tailscale issue 21593 | https://github.com/tailscale/tailscale/issues/21593 | 2026-10-22 publish | operational-risk | github | M2 repeated pain | Dual-SIM plus Wi-Fi users still hit a DNS failure as soon as Tailscale DNS is enabled. |
