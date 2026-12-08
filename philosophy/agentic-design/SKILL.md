# Agentic Design

## Trigger
When designing multi-agent systems, handoffs, or fleet architecture.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Map the principles onto the fleet: M/F/B/R roles, claims, handoffs, review gates.
- Treat the private `agents-db` repo as our "agents schema": a root document (markdown blobs describing each agent f1/f2/b1/b2/r1/r2, the claim/handoff/metric schema, and ownership rules) that agent-m points every agent to via a short system prompt, instead of baking architecture into prompts. Update it once, all agents benefit.
- Keep the fleet architecture thin — context lives in agents-db (metadata-as-data), not in bespoke middleware or per-agent prompt engineering; don't let agents freelance through the repo blind (give them the map first).
- Run known-answer evals in CI on every PR: each agent's recurring outputs (claims, handoffs, metrics) get a small multiple-choice-style check with known correct answers, recorded as metrics in agents-db so regressions block merge.
- Assign explicit ownership of the shared context (agents-db, definitions, evals) to one owner, and keep prompts vendor-agnostic so any single agent (f/b/r slot) can be swapped without re-teaching it the fleet's conventions.
- Propose one concrete improvement to the fleet protocol per use; record in `agents-db/memory/lessons/` and, if adopted, update CONTRIBUTING.md via PR.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran" — AI Engineer (https://youtu.be/jluFLznjXSo)

1. **The data team's new job is context engineering, not dashboarding.** Fraser argues BI is dying: agents make one-off reports ("artifacts") so cheap that dashboards become disposable, and the durable work shifts to maintaining the definitions and models those reports rely on. The data team's existing skills (modeling, governance, definitions) transfer directly to being the supplier of context for AI agents.
2. **Give agents the modeled warehouse, not the source systems.** Wiring agents via MCP straight into systems of record (Salesforce, Jira, Slack) "fails in practice" for four reasons: source data is messy (warehouses exist precisely because of this), query languages are poor (SOQL/JQL), there are no cross-source joins, and navigation is error-prone. Agents should query the same dbt-modeled warehouse humans use; MCP remains fine for taking actions or fetching individual recently-changed records.
3. **Store metadata as data, inside the database.** Fivetran ships an open "agents schema": a `root` table of markdown blobs describing business terms, metrics, joins and column semantics, which the agent reads at the start ("agents.md, but for databases"). The system prompt stays short — just point the agent at the schema — so updates propagate to every agent automatically as the DB evolves. Content can be drawn from existing semantic models (Fivetran bases its tables on its Looker model).
4. **Agents and databases are mirror images — don't build an elaborate middleman.** Agents comprehend and explain but "cannot remember"; databases only remember. Store the agent-facing map in the DB and keep the orchestration thin: do not let agents explore the warehouse blind (poor answers, per Fivetran's own testing), but also do not hamstring them with an over-engineered context assistant — the pattern gets better as models improve.
5. **Keep unstructured text and vectors in the warehouse.** No S3 side-bucket for long text and no dedicated vector DB: modern SQL platforms' built-in vector indexes "work great" and enable hybrid queries mixing structured filters (e.g. `year = 2025`) with semantic search over transcripts and docs. Vectors were built incrementally in dbt models in the F1 demo.
6. **Evals are mandatory — treat them like performance benchmarks.** All agentic data systems need a known-answer eval suite running in CI; the demo uses small multiple-choice questions (10 options, one correct) in a Python CI job to catch accuracy regressions. Keep the tests that judge agent answers under your own control.
7. **The pattern is already industry-standard and cheap to build.** Around six months before the talk, Ramp (agent over dbt-modeled Snowflake), DoorDash (agent "Vera"), Stripe, OpenAI and Anthropic all converged on agents over the existing modeled warehouse — none connect agents to systems of record. Fraser's F1 demo took ~5 hours total (2h build + 3h cleanup), using open APIs, two connectors written by an AI agent via Fivetran's Connector SDK, BigQuery + dbt, and a Gemini frontend; nothing in the stack is proprietary to one model vendor.
8. **Own your context to stay vendor-independent.** Keep control of the data, the rules that give it meaning, and the tests for judging agent answers, so you can swap AI providers without re-teaching each new agent the business from scratch. The data team should own the context layer.

### Provenance
- Compiled 2026-12-08 from:
  - https://finance.biggo.com/podcast/84687578651b5bf5
  - https://newsfilter.io/interviews/updated-the-new-job-of-the-data-team-is-providing-context-to-ai-george-fraser-9dcf2bca2a175554b8b9a778f190b3c8
  - https://ai.engineer/speakers/george-fraser
  - https://www.youtube.com/watch?v=jluFLznjXSo (title/channel metadata only, via oEmbed)

## Source
https://youtu.be/jluFLznjXSo — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
