# 2026-12-08 drones-robotics-demand

- Source date range: 2026-05-10 to 2026-12-08
- Family: `drones-robotics-demand`
- Signal type: `operational-risk`
- Source class: `github`
- Evidence label: `M2 repeated pain`
- Labels: `M2 repeated pain`, `M4 workaround evidence`, `H hypothesis`
- Notes: Degla is a launch seed for natural-language drone execution, while ArduPilot still shows replay and failsafe pain. The commercial wedge is still watchlist-grade because validation likely needs operator logs and stronger money evidence.
- Topic family: `drones-robotics-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://www.ycombinator.com/companies/industry/hard-tech/san-francisco-bay-area | 2026-12-08 crawl | company-launch | launch | H hypothesis | YC hard-tech page shows Degla as a live launch seed for spoken mission execution, but launch presence is not demand proof. |
| https://github.com/ArduPilot/ardupilot/issues | 2026-12-07 crawl | operational-risk | github | M2 repeated pain | The current issue feed still includes telemetry, failsafe, replay, and simulation pain across the stack. |
| https://github.com/ArduPilot/ardupilot/issues/33017 | 2026-05-10 | operational-risk | github | M2 repeated pain | SIM_RC_FAIL does not produce the expected virtual failsafe behavior while SITL is running. |
| https://github.com/ArduPilot/ardupilot/issues/31782 | 2025-12-24 | operational-risk | github | M2 repeated pain | The replay checker still fails even when there is no code change, which shows mission replay remains hard to trust. |
| https://github.com/ArduPilot/ardupilot_wiki/blob/master/rover/source/docs/rover-failsafes.rst | 2026-11-21 crawl | workaround-economy | docs | M4 workaround evidence | The failsafe docs show the manual parameter setup and operator actions needed to make telemetry and failsafes work. |

## Sources
- `https://www.ycombinator.com/companies/industry/hard-tech/san-francisco-bay-area`
  - Signal: `company-launch`
  - Class: `launch`
  - Label: `H hypothesis`
  - Note: YC hard-tech page shows Degla as a live launch seed for spoken mission execution, but launch presence is not demand proof.
- `https://github.com/ArduPilot/ardupilot/issues`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: The current issue feed still includes telemetry, failsafe, replay, and simulation pain across the stack.
- `https://github.com/ArduPilot/ardupilot/issues/33017`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: SIM_RC_FAIL does not produce the expected virtual failsafe behavior while SITL is running.
- `https://github.com/ArduPilot/ardupilot/issues/31782`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: The replay checker still fails even when there is no code change, which shows mission replay remains hard to trust.
- `https://github.com/ArduPilot/ardupilot_wiki/blob/master/rover/source/docs/rover-failsafes.rst`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M4 workaround evidence`
  - Note: The failsafe docs show the manual parameter setup and operator actions needed to make telemetry and failsafes work.
