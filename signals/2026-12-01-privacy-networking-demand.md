# 2026-12-01 privacy-networking-demand

- Source date range: 2026-08-14 to 2026-12-01
- Family: `privacy-networking-demand`
Signal type: `incumbent-friction`
Source class: `github`
Evidence label: `M2 repeated pain`
Labels: `M2 repeated pain`, `M4 workaround evidence`
Notes: Tailscale still has recurring split-tunnel, DNS, and exit-node complaints, but the evidence still reads as operational friction rather than a paid external diagnostic wedge.
- Topic family: `privacy-networking-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://github.com/tailscale/tailscale/issues | 2026-12-01 crawl | incumbent-friction | github | M2 repeated pain | The live issue feed still shows DNS, exit-node, and routing complaints across recent 2026 reports. |
| https://github.com/tailscale/tailscale/issues/20870 | 2026-08-14 | incumbent-friction | github | M2 repeated pain | With an exit node selected, clients can stay DNS-dead until Tailscale is toggled even though the tunnel remains up. |
| https://github.com/tailscale/tailscale/issues/19216 | 2026-03-09 | incumbent-friction | github | M2 repeated pain | MagicDNS forwarding can silently break after exit-node changes on another machine. |
| https://tailscale.com/docs/reference/dns-in-tailscale | 2026-12-01 crawl | workaround-economy | docs | M4 workaround evidence | The DNS docs still explain the many knobs admins must use to make routing and search domains work correctly. |
| https://tailscale.com/docs/reference/troubleshooting/resolve-domain-names-failure | 2026-12-01 crawl | workaround-economy | docs | M4 workaround evidence | The troubleshooting docs show that DNS resolution failure remains a first-class support path, not a solved background problem. |

## Sources
- `https://github.com/tailscale/tailscale/issues`
  - Signal: `incumbent-friction`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: The live issue feed still shows DNS, exit-node, and routing complaints across recent 2026 reports.
- `https://github.com/tailscale/tailscale/issues/20870`
  - Signal: `incumbent-friction`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: With an exit node selected, clients can stay DNS-dead until Tailscale is toggled even though the tunnel remains up.
- `https://github.com/tailscale/tailscale/issues/19216`
  - Signal: `incumbent-friction`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: MagicDNS forwarding can silently break after exit-node changes on another machine.
- `https://tailscale.com/docs/reference/dns-in-tailscale`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The DNS docs still explain the many knobs admins must use to make routing and search domains work correctly.
- `https://tailscale.com/docs/reference/troubleshooting/resolve-domain-names-failure`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The troubleshooting docs show that DNS resolution failure remains a first-class support path, not a solved background problem.
