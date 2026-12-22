# 2026-12-22 ai-llm-demand

- Source date range: 2026-10-30 to 2026-12-22
- Family: `ai-llm-demand`
- Signal type: `company-launch`
- Source class: `launch`
- Evidence labels: `H hypothesis`, `M2 repeated pain`
- Labels: `H hypothesis`, `M2 repeated pain`
- Notes: RightNow is a current launch seed with public pricing language for GPU inference optimization, but the external wedge still looks too close to the core model-serving stack. LangGraph issues continue to show replay, checkpoint, and duplicate-execution pain, but direct paid audit demand is still unproven.

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://www.ycombinator.com/companies/rightnow | 2026-11-27 launch crawl | company-launch | launch | H hypothesis | YC profile for RightNow / RunInfra; useful as a timing seed and buyer hint, not demand proof by itself. |
| https://github.com/langchain-ai/langgraph/issues/9491 | 2026-10-30 | operational-risk | github | M2 repeated pain | Replay from an interrupted checkpoint still shows branch/replay edge cases and fix discussion. |
| https://github.com/langchain-ai/langgraph/issues/7361 | 2026-04-03 | operational-risk | github | M2 repeated pain | Resume from a specific checkpoint can still behave like replay, with workaround guidance in the thread. |
| https://github.com/langchain-ai/langgraph/issues/9002 | 2026-10-19 | operational-risk | github | M2 repeated pain | Resume can re-run a handler after a committed write, which is exactly the duplicate-side-effect risk this wedge watches. |
| https://github.com/langchain-ai/langgraph/issues/8039 | 2026-10-19 | operational-risk | github | M2 repeated pain | Durability ordering still makes replay-vs-re-execute behavior host-dependent even under sync durability. |
