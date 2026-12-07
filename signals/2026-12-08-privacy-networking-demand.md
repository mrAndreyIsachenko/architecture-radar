# 2026-12-08 privacy-networking-demand

- Source date range: 2026-08-14 to 2026-12-08
- Family: `privacy-networking-demand`
- Signal type: `paid-demand`
- Source class: `docs`
- Evidence label: `M1 paid demand`
- Labels: `M1 paid demand`, `M2 repeated pain`, `M4 workaround evidence`
- Notes: Tailscale still sells paid plans and the docs still explain manual split-tunnel, exit-node, and DNS edge cases. The pain is real, but external diagnostics spend remains unproven.
- Topic family: `privacy-networking-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://tailscale.com/pricing | 2026-12-08 crawl | paid-demand | pricing | M1 paid demand | The pricing page shows paid business plans, enterprise support, and a clear spend path for networking access. |
| https://tailscale.com/docs/reference/faq/other-vpns | 2026-12-08 crawl | workaround-economy | docs | M4 workaround evidence | The docs explain split-tunnel behavior and the limits of using Tailscale alongside other VPNs. |
| https://tailscale.com/docs/features/exit-nodes | 2025-12-15 | workaround-economy | docs | M4 workaround evidence | The exit-node docs document manual routing choices and local-network exceptions. |
| https://github.com/tailscale/tailscale/issues/20870 | 2026-08-14 | incumbent-friction | github | M2 repeated pain | Exit-node DNS can go dead while the tunnel stays up, which is the kind of boundary failure operators keep hitting. |

## Sources
- `https://tailscale.com/pricing`
  - Signal: `paid-demand`
  - Class: `pricing`
  - Label: `M1 paid demand`
  - Note: The pricing page shows paid business plans, enterprise support, and a clear spend path for networking access.
- `https://tailscale.com/docs/reference/faq/other-vpns`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The docs explain split-tunnel behavior and the limits of using Tailscale alongside other VPNs.
- `https://tailscale.com/docs/features/exit-nodes`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The exit-node docs document manual routing choices and local-network exceptions.
- `https://github.com/tailscale/tailscale/issues/20870`
  - Signal: `incumbent-friction`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: Exit-node DNS can go dead while the tunnel stays up, which is the kind of boundary failure operators keep hitting.
