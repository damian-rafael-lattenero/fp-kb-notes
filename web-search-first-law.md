# Search first, reason second (the web-search-first law)

Owner law since 2026-11-12: **at the start of a task — before reasoning anything from
scratch — run a quick Serper web search and then think with the LLM over its results.**
~99% of questions are already answered somewhere: APIs, error codes, library versions,
configs, prices, prior art. Fresh reasoning is the LAST resort, not the first.

The blessed mechanism is the `serper` MCP server already configured in ZCode (stdio,
`npx -y serper-search-mcp`, env `SERPER_API_KEY`, timeout 30000 ms, protocol auto) —
it is optimal and must NOT be modified. All web searches go through its tools
(`mcp__serper__search_web`, `search_news`, `search_scholar`, `scrape`, ...), never the
built-in WebSearch.

## The procedure (run it BEFORE thinking hard)

1. **Frame the checkable kernel.** Extract the exact checkable part of the task: the
   API name, error code, version, concept. Specific beats broad (`"GLM 1210 invalid
   API parameter coding plan"` beats `"glm error"`).
2. **One quick search first** (`mcp__serper__search_web`). Cheap, fast, zero reasoning
   spent.
3. **Read the results, then think.** Reason WITH the LLM over the found material;
   scrape the best 1–2 sources (`mcp__serper__scrape`) when snippets are not enough.
4. **Persist what is durable.** A verified fact, a confirmed gotcha, a working recipe →
   permanent memory (`agent-brain memory save fact "..."`) and, when it deserves a full
   note, the RAG corpus (fp-kb/notes, nushell-kb/notes, kotlin-kb/notes) — commit+push,
   then reindex (`agent-brain index`). The next session must not need to re-search it.
5. **Reason from scratch only** when the search truly returns nothing — and then the
   new knowledge MUST be persisted (step 4), so the corpus grows and the exception
   retires itself.

## Why

- Reasoning from scratch re-derives what the web already settled — slow, and it
  hallucinates exactly on the details a search would pin down: versions, flags,
  schemas, error codes.
- The corpus compounds: every persisted finding makes every later prompt cheaper.
  [[minimal-code-law]] applied to knowledge — the cheapest reasoning is the one never
  repeated.
- Grounded answers carry citations; from-scratch answers carry only confidence.

## Self-check

- [ ] Did I search before spending tokens reasoning?
- [ ] Did I persist the durable finding so nobody ever searches for it again?
- [ ] Did I use serper (never the built-in WebSearch)?

Related: [[minimal-code-law]] (reuse applies to knowledge as much as to code),
[[bibliography]].

Blessed config verified 2026-11-12: ZCode → MCP server `serper` (stdio,
`npx -y serper-search-mcp`, env `SERPER_API_KEY`, timeout 30000 ms, protocol auto).
Codified the same day in `~/.zcode/hooks/prompt-laws.nu` (per-prompt injection).
