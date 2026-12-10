---
name: deep-research
description: Conduct deep, multi-agent research on complex topics by spawning parallel subagents that independently search, analyze, and synthesize information. Use for broad surveys, multi-angle investigations, or exhaustive comparisons. Do not use for simple factual lookups.
license: Apache-2.0
compatibility: Requires the `subagent` tool and the Firecrawl web tools.
metadata:
  author: Google Gemini
  origin: gemini-original
  version: "1.0.1"
  copilot-enabled-agents: copilot,opencode
---

# Deep Research

Decompose a complex topic into independent research tracks, run them with parallel subagents, and synthesize a grounded report.

## Workflow

1. **Orient first.** Clarify scope only if genuinely ambiguous. If the topic is unfamiliar, run one quick search to map the landscape. For narrow or single-fact lookups, answer directly or use at most 2 subagents; for broad topics, decompose into 2 to 3 non-overlapping sub-questions. Parallelize only tracks that are genuinely independent and worth the cost.
2. **Gather in parallel.** Spawn concurrent `general` subagents in the background (`background=true`) — general-purpose workers that can call any research tool below — one per sub-question, each with a distinct angle, time frame, source scope, and a budget of at most 8 to 12 web searches or tool steps. Use `explore` only to map what the vault or codebase already holds. If subagent tools are unavailable, execute the search tracks directly.
3. **Keep evidence primary.** Tell subagents to verify claims against primary sources rather than search snippets, include exact quotes or raw outputs for key numbers, and return partial verified findings plus remaining gaps when they hit their search budget instead of looping.
4. **Resolve gaps.** Read findings as they arrive. Background subagents cannot be cancelled, so let stragglers finish or proceed without them and note which tracks returned. Run one targeted follow-up pass only if important gaps remain, and spawn a fresh verification subagent only for high-stakes or data-heavy reports. Begin Step 5 only once every launched track has returned or been abandoned as a straggler, including any follow-up pass.
5. **Synthesize.** Reply in chat with a two-sentence top-line summary, inline clickable citations, and a brief Unresolved section whenever sources conflict or data is missing. Write a vault note only when asked, at the requested path or the vault's established location; otherwise keep the report in chat. Follow the user's language and vault style; Simplified Technical English only on request.

## Research tools

Available beyond ordinary vault search — use the ones that fit the sub-question:

- `firecrawl_search` — web search.
- `firecrawl_agent` — multi-site research when the URLs are unknown; it returns a job id, so poll `firecrawl_agent_status` until complete.
- `firecrawl_research_*` — paper search, metadata, full-text passages, citation graph, protein lookup.
- `firecrawl_gov_search`, `firecrawl_developer_search` — primary legal/regulatory and code documentation sources.
- `alexandria_library_search` / `alexandria_library_read` — typed, sourced records from Firecrawl's provider library.
- `query-wolfram-alpha` — math, symbolic and quantitative checks.
- Wikipedia tools (`search_wikipedia`, `get_summary`, `get_article`, `get_sections`, `get_related_topics`) — orientation and background only; verify contested claims against primary sources.
- Check the vault first with grep for exact names and terms; use `miyo_search` only when the topic concerns the user's own notes or prior work.