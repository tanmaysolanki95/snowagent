# SnowAgent — Design Spec
_2026-05-27_

## Overview

SnowAgent is a conversational CLI trip planner for snowboarders. The user describes their trip goals in natural language and the agent asks clarifying questions, checks live conditions, and produces a structured trip plan — recommended resort(s), travel window, terrain suggestions, and gear checklist.

The project is a learning vehicle for five open-source AI agent techniques, built iteratively so each phase ships a working, testable agent. A smoke test suite is established in Phase 1 and runs unchanged across all phases, providing direct quality comparisons as each technique is added.

---

## User Experience

**Interface:** CLI, conversational multi-turn dialogue.

**Typical session:**
```
> I want to plan a snowboarding trip in February, 5 days, intermediate level.

Agent: Where are you traveling from, and do you have a preferred region or are you open?

> Flying from San Francisco, open to Colorado or Utah.

Agent: Are you looking for groomed cruisers, powder days, or a mix? Any preference on resort size or vibe?

> Mix — mostly groomed but want a few powder runs. Medium-sized resort, not too crowded.

Agent: Got it. Let me check current conditions and forecasts...
[checks live APIs]

Agent: Here's a trip plan for Park City, UT, Feb 14–19...
```

The session ends with a structured trip summary: resort recommendation with rationale, 7-day conditions forecast, terrain suggestions by day, gear checklist based on forecast conditions.

---

## Experiment & Testing Framework

Built in Phase 1, unchanged across all phases.

**Smoke test suite:** ~20 canonical trip planning prompts covering:
- Resort recommendation by skill level and region
- Conditions queries ("Is Tahoe worth visiting in early January?")
- Multi-constraint planning ("Intermediate, powder-focused, 4 days, flying from Chicago")
- Regional comparisons ("Colorado vs Utah for a beginner")

**Evaluation rubric:** Rubric-based scoring, not exact match. Each test checks:
- Did the agent recommend a named resort?
- Did the response address the user's stated skill level?
- Did the response reference conditions or forecast data?
- Was the output actionable (terrain suggestions, gear, dates)?

**Evaluation runner:** Runs the full suite, logs results with phase/version tags, diffs scores across runs so quality improvements per phase are visible.

---

## Phase 1: RAG + Ingestion Pipeline

**Goal:** Answer resort and trip questions grounded in real data.

**Ingestion pipeline pulls:**
- Resort profiles — location, coordinates, elevation, vertical drop, terrain breakdown (% beginner/intermediate/expert), season dates, amenities
- Conditions snapshots — current snowpack, recent snowfall, open run counts
- Regional context — mountain ranges, drive/fly times from major cities, typical seasonal weather patterns

**Storage:** Local vector database (ChromaDB or Qdrant) for semantic retrieval.

**Agent behavior:** Single-turn or shallow multi-turn. User asks, agent retrieves relevant documents, agent answers. No tool calls, no graph traversal.

**Smoke test additions:** All 20 baseline queries. Establishes the quality floor for future phases.

---

## Phase 2: Knowledge Graph + Hybrid Retrieval

**Goal:** Enable relational reasoning that vector similarity alone cannot handle.

**Graph models:**
- Resorts → regions, nearby resorts, mountain ranges
- Terrain types → difficulty ratings, optimal conditions (powder vs groomed vs ice), skill prerequisites
- Conditions → gear recommendations (powder = float-focused board; icy = stiff boots + edge tuning)
- Resorts → seasonal snow reliability by month

**Why graph over RAG alone:** RAG retrieves similar documents. The graph enables traversal reasoning — e.g. "intermediate user, wants sidecountry-adjacent terrain, flying from Seattle in January" requires chaining: skill → terrain type → resorts with that terrain → resorts with reliable January snow → resorts with airport access from Seattle. That's relational, not semantic.

**Hybrid retrieval:** A router decides per-query whether to use vector search (unstructured content, trip reports, descriptions) or graph traversal (structured relational queries, multi-constraint recommendations).

**Smoke test additions:** Multi-constraint recommendation queries and "compare resort A vs B for X" queries. Phase 2 score on these is compared directly to Phase 1.

---

## Phase 3: Live API Tools + Multi-Turn Orchestration

**Goal:** The agent gains tools and becomes a true multi-step planner operating on live data.

**Tools:**
- **Weather forecast** — Open-Meteo (free, no API key) for 7–14 day forecasts at resort coordinates
- **Snow conditions** — Open-Meteo snow depth + precipitation data, or a public conditions scraper
- **Resort calendar** — open/closed status for requested dates

**Conversational orchestration:** The agent proactively asks clarifying questions before planning — skill level, trip dates, departure city, group size, budget tier, terrain preferences (park, groomers, powder, backcountry-adjacent). Builds a user profile across turns before producing the final trip summary.

**Trip plan output:** Structured summary at conversation end — recommended resort(s), travel window with conditions forecast, terrain suggestions by day, gear checklist derived from forecast.

**Smoke test additions:** Multi-turn test cases and tool-use verification — did the agent invoke a conditions tool before recommending? Did it ask about skill level before suggesting terrain?

---

## Phase 4: Agentic Graph + Multi-Agent Collaboration

**Goal:** Decompose the monolithic agent into a graph of specialized agents that collaborate via structured message passing.

**Agent graph:**
- **Planner agent** — orchestrator. Receives user goals, decomposes into sub-tasks, delegates to specialists, synthesizes the final trip plan
- **Conditions agent** — owns all live API calls for weather and snow data. Returns structured conditions summaries, not raw API responses
- **Resort knowledge agent** — queries the RAG + knowledge graph (Phases 1/2). Returns ranked resort candidates with rationale
- **Itinerary agent** — takes resort + conditions snapshot + user profile and produces a day-by-day plan with terrain and gear recommendations

**Agent interaction protocol:** Agents communicate via typed message contracts — structured input/output, not free text — so the planner can reason over results without parsing. Each agent has a defined interface: what it accepts, what it returns, what it does when it has no useful answer.

**Failure handling:** If an agent returns nothing useful (e.g. conditions API is down), the planner has a defined fallback path — uses cached conditions or informs the user explicitly rather than hallucinating.

**What this teaches:** Agent handoff design, composable reasoning units, how decomposition affects response quality vs. the monolithic Phase 3 agent.

**Smoke test additions:** Tests that verify the correct agents were invoked for a given query type, not just that the final answer was good.

---

## Phase 5: Fine-Tuning + Benchmark Evaluation

**Goal:** Adapt a small open-source model to the snowboarding domain and measure the quality delta against the base model using the smoke test suite as a benchmark.

**Base model candidates:** Llama 3, Mistral, or Qwen (all freely available, run locally).

**Fine-tuning data:**
- Snowboarding terminology and conditions vocabulary ("cold smoke", "crud", "hero snow", "sidecountry", "tracked out")
- Synthetic trip planning dialogues generated from the smoke test suite scenarios
- Conditions interpretation pairs — raw weather data (snow depth, wind, temp) → actionable snowboarding advice

**Fine-tuning method:** LoRA / QLoRA (parameter-efficient, runs on consumer GPU).

**Evaluation:** Run the full smoke test suite against the fine-tuned model vs. the base model. The rubric-based scorer from Phase 1 produces directly comparable scores. This makes the fine-tuning experiment concrete — you see exactly where domain adaptation helps and where it doesn't.

---

## Architecture Summary

```
CLI
 └── Conversation loop
      └── Planner agent (Phase 4+)
           ├── Conditions agent → Open-Meteo API
           ├── Resort knowledge agent
           │    ├── Vector store (Phase 1+)
           │    └── Knowledge graph (Phase 2+)
           └── Itinerary agent
                └── LLM (base or fine-tuned, Phase 5)

Experiment runner
 └── Smoke test suite (20 queries)
      └── Rubric evaluator → scored results per phase/version
```

---

## Tech Choices (open-source throughout)

- **LLM:** Ollama for local model serving (Llama 3 / Mistral / Qwen)
- **Vector store:** ChromaDB or Qdrant (local, no managed service)
- **Knowledge graph:** NetworkX (simple, Python-native) or Neo4j (if graph queries get complex)
- **Agent framework:** LangGraph or a lightweight custom message-passing loop
- **CLI:** Python with `rich` for formatted output
- **Evaluation:** Custom rubric scorer (no external eval service needed)

---

## Success Criteria

- Each phase ships a working agent that passes the smoke test suite
- Quality scores are logged and comparable across phases
- Phase 5 fine-tuned model outscores the base model on domain-specific queries in the smoke suite
- The full project runs locally with no paid APIs or managed services
