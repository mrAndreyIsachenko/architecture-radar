# 2026-12-22 privacy-networking-demand

- Source date range: 2026-10-13 to 2026-12-22
- Family: `privacy-networking-demand`
- Signal type: `paid-demand`
- Source class: `pricing`
- Evidence labels: `M1 paid demand`, `M2 repeated pain`, `M4 workaround evidence`
- Labels: `M1 paid demand`, `M2 repeated pain`, `M4 workaround evidence`
- Notes: Tailscale clearly sells the networking stack, and current docs still describe the manual routing, DNS, and exit-node behaviors users must reason about. The pain is real, but external diagnostics spend is still unproven.

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://tailscale.com/pricing?plan=business | 2026-12-22 crawl | paid-demand | pricing | M1 paid demand | Public plans and enterprise packaging show direct spend on the base networking stack. |
| https://tailscale.com/docs/reference/dns-in-tailscale?q=split+dns | 2026-12-15 crawl | workaround-economy | docs | M4 workaround evidence | Docs explain how split DNS and exit-node DNS behavior must be configured manually. |
| https://tailscale.com/docs/reference/faq/other-vpns | 2026-12-22 crawl | incumbent-friction | docs | M2 repeated pain | Tailscale alongside another VPN still needs workaround logic and special cases. |
| https://tailscale.com/docs/features/exit-nodes/use | 2026-12-22 crawl | workaround-economy | docs | M4 workaround evidence | Exit-node DNS and routing behavior is explicit enough that admins must tune it by hand. |
| https://github.com/tailscale/tailscale/issues/21773 | 2026-10-13 | operational-risk | github | M2 repeated pain | Split tunnel plus DNS on iOS can stall traffic for long stretches. |
