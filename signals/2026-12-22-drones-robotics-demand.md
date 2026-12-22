# 2026-12-22 drones-robotics-demand

- Source date range: 2026-05-10 to 2026-12-22
- Family: `drones-robotics-demand`
- Signal type: `company-launch`
- Source class: `launch`
- Evidence labels: `H hypothesis`, `M2 repeated pain`
- Labels: `H hypothesis`, `M2 repeated pain`
- Notes: Degla is a launch seed for natural-language multi-drone mission execution, but the company-launch signal is still only timing. ArduPilot issues keep showing safety, telemetry, and failsafe pain, yet public spend for a standalone diagnostic wedge is not proven.

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://www.ycombinator.com/companies/degla-inc | 2026-11-27 launch crawl | company-launch | launch | H hypothesis | YC launch seed for multi-drone mission execution; useful as a timing indicator only. |
| https://github.com/ArduPilot/ardupilot/issues/33017 | 2026-05-10 | operational-risk | github | M2 repeated pain | SIM_RC_FAIL still does not produce the expected virtual failsafe behavior in SITL. |
| https://github.com/ArduPilot/ardupilot/issues/32977 | 2026-05-04 | operational-risk | github | M2 repeated pain | EKF failsafe logic still needs edge-case fixes and repeatable reproduction. |
| https://github.com/ArduPilot/ardupilot/issues/32653 | 2026-04-02 | operational-risk | github | M2 repeated pain | Second failsafe / override behavior still leads to crash-prone behavior. |
| https://github.com/ArduPilot/ardupilot/issues/35681 | 2026-12-15 | operational-risk | github | M2 repeated pain | Leak-failsafe behavior before arming still needs careful validation and fix work. |
