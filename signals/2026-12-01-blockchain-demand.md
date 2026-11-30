# 2026-12-01 blockchain-demand

- Source date range: 2026-03-13 to 2026-12-01
- Family: `blockchain-demand`
Signal type: `paid-demand`
Source class: `pricing`
Evidence label: `M1 paid demand`
Labels: `M1 paid demand`, `M2 repeated pain`, `M3 competitor proof`, `M4 workaround evidence`
Notes: Blockscout still exposes explicit PRO API pricing, migration guidance, and live multichain tooling. The paid workflow is concrete enough to keep a sell-before-build review wedge alive.
- Topic family: `blockchain-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://dev.blockscout.com/ | 2026-12-01 crawl | paid-demand | pricing | M1 paid demand | The dev portal exposes the paid multichain API workflow, plan tiers, and a single-key interface across many chains. |
| https://www.blog.blockscout.com/going-pro-api/ | 2026-03-13 | paid-demand | news | M1 paid demand | The going-PRO post makes pricing and the production API pitch explicit. |
| https://www.blog.blockscout.com/switch-to-the-blockscout-pro-api/ | 2026-06-24 | paid-demand | news | M1 paid demand | The migration guide shows buyers moving from legacy APIs to a paid universal endpoint. |
| https://www.blog.blockscout.com/news-api-discovery/ | 2026-10-09 | competitor-proof | news | M3 competitor proof | The API-discovery post shows active builder usage and rising signups, which is better than a pure launch signal. |
| https://mcp.blockscout.com/ | 2026-12-01 crawl | competitor-proof | product | M3 competitor proof | The MCP server wraps the same indexed data into agent-friendly access, confirming the workflow continues to be productized. |

## Sources
- `https://dev.blockscout.com/`
  - Signal: `paid-demand`
  - Class: `pricing`
  - Label: `M1 paid demand`
  - Note: The dev portal exposes the paid multichain API workflow, plan tiers, and a single-key interface across many chains.
- `https://www.blog.blockscout.com/going-pro-api/`
  - Signal: `paid-demand`
  - Class: `news`
  - Label: `M1 paid demand`
  - Note: The going-PRO post makes pricing and the production API pitch explicit.
- `https://www.blog.blockscout.com/switch-to-the-blockscout-pro-api/`
  - Signal: `paid-demand`
  - Class: `news`
  - Label: `M1 paid demand`
  - Note: The migration guide shows buyers moving from legacy APIs to a paid universal endpoint.
- `https://www.blog.blockscout.com/news-api-discovery/`
  - Signal: `competitor-proof`
  - Class: `news`
  - Label: `M3 competitor proof`
  - Note: The API-discovery post shows active builder usage and rising signups, which is better than a pure launch signal.
- `https://mcp.blockscout.com/`
  - Signal: `competitor-proof`
  - Class: `product`
  - Label: `M3 competitor proof`
  - Note: The MCP server wraps the same indexed data into agent-friendly access, confirming the workflow continues to be productized.
