# 2026-12-01 ai-llm-demand

- Source date range: 2026-11-24 to 2026-12-01
- Family: `ai-llm-demand`
Signal type: `company-launch`
Source class: `launch`
Evidence label: `M1 paid demand`
Labels: `M1 paid demand`, `M2 repeated pain`, `H hypothesis`
Notes: RightNow is a live company-launch seed for paid AI inference infrastructure, while LangGraph continues to surface production checkpoint and replay pain. The launch is a timing seed, not demand proof for a separate wedge.
- Topic family: `ai-llm-demand`

| URL | Source date | Signal type | Source class | Evidence label | Notes |
|---|---|---|---|---|---|
| https://www.ycombinator.com/companies/rightnow | 2026-12-01 crawl | company-launch | launch | H hypothesis | YC profile shows a live inference company launch and a paid stack, but it is still a timing seed rather than proof for an external audit wedge. |
| https://github.com/langchain-ai/langgraph/issues | 2026-12-01 crawl | operational-risk | github | M2 repeated pain | The live issue feed still shows checkpoint, replay, and persistence pain across recent 2026 threads. |
| https://github.com/langchain-ai/docs/blob/main/src/oss/langgraph/checkpointers.mdx | 2026-12-01 crawl | workaround-economy | docs | M2 repeated pain | The checkpointer docs explain replay and pending writes, which underscores how much runtime behavior buyers still need to reason through manually. |

## Sources
- `https://www.ycombinator.com/companies/rightnow`
  - Signal: `company-launch`
  - Class: `launch`
  - Label: `H hypothesis`
  - Note: YC profile shows a live inference company launch and a paid stack, but it is still a timing seed rather than proof for an external audit wedge.
- `https://github.com/langchain-ai/langgraph/issues`
  - Signal: `operational-risk`
  - Class: `github`
  - Label: `M2 repeated pain`
  - Note: The live issue feed still shows checkpoint, replay, and persistence pain across recent 2026 threads.
- `https://github.com/langchain-ai/docs/blob/main/src/oss/langgraph/checkpointers.mdx`
  - Signal: `workaround-economy`
  - Class: `docs`
  - Label: `M2 repeated pain`
  - Note: The checkpointer docs explain replay and pending writes, which underscores how much runtime behavior buyers still need to reason through manually.
