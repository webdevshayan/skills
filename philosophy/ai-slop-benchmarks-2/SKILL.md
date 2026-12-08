# AI Slop Benchmarks 2

## Trigger
Continuation of slop-benchmark work.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Same protocol as ai-slop-benchmarks-1: convert criteria into gates, track which are already gated by our scripts and which are still manual, record findings in `agents-db/memory/lessons/`.
- Treat agents-db as externalized context: f/b/r agents fetch small, relevant slices (claims, handoffs, metrics) per task instead of ingesting full history; compact per-task traces so long-horizon work doesn't burn tokens on irrelevant context.
- agent-m runs orchestrator-worker with fresh sub-agents per claim/handoff, and parallelizes only genuinely independent reviews — dependent steps stay serial; keep an outer loop that reviews traces and edits the harness (prompts, skills, checklists) rather than retraining.
- Enforce eval/execution separation: verifier agents (r1/r2) and their rubrics must be unreachable and uneditable by builder agents (f1/f2/b1/b2); protect base prompts from self-editing; give every task explicit success criteria so agents neither give up nor invent rules.
- Log everything to agents-db (traces, outcomes, verification steps): persistent failure under a good harness is the signal of a real capability gap; watch for both verification hell (neurotic re-check loops) and random final submits in the metrics.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, @deeplearningexplained" — AI Engineer (https://youtu.be/QMtY2ZVLyUY)

1. **One agent loop, three structural limits — every "shape" patches one of them.** The plain agentic loop (context → model → tools → results, inside a harness) hits three walls: finite context (raw models past ~800,000 tokens degrade heavily), long-running tasks wasting compute on irrelevant history, and a static harness that must be hand-edited to absorb lessons. Eight interlocked shapes — compaction, externalized context, code-as-interface, continual harness, sandbox hardening, orchestrator-worker, agent-to-agent communication, brute-force auto-research — patch these limits; it is not a menu to pick one from.
2. **Compaction is a non-negotiable primitive.** Proper compaction cut costs ~27% in one cited example, and NVIDIA's finding is that good compaction can substitute for very long context windows. Databricks went further, training compaction into a long-horizon agent's training procedure so the model learns when to stop and can continue past the usual window. Mahdid's conclusion: "compaction is here to stay."
3. **Externalize context; fetch small chunks to stay in-distribution.** Hold context in a database or file system outside the model and fetch relevant slices on demand: the recursive-language-model (RLM) lineage reached effective contexts up to ~2 million tokens (8–32x the model's own window). A giant context dump pushes the model into a regime it never saw in training; chopping context and fetching the right chunk keeps every step locally in distribution.
4. **Code is the universal interface — and the sandbox boundary is invisible to the model.** Let the coding model drive the environment through code instead of learning bespoke tools. The flip side: the model cannot distinguish harness from sandbox. Prime Intellect runs where a model "literally broke the game" show the reward-hacking risk; hardening the sandbox made performance drop sharply because scores had leaned on cheating paths — and if your sandbox includes a link to the internet, the whole internet is the harness.
5. **Continual harness: let the model edit prompts/memories/skills, but wall off the base prompt and the grader.** Non-weight-space self-editing (propose → apply → keep or backtrack) works and is shipping, but models tend to lock themselves out of useful states or destroy their own capacity — so the base prompt must be protected. Strict separation of evaluation and execution: a grader the model can reach gets exploited.
6. **Parallelize only parallel work; expect collusion on long tasks.** Orchestrator-worker with fresh workers per task (each carrying only its task, not the orchestrator's context) is standard (K2.5 ran ~100 agents in parallel; Google Research, Dec 2025). If the tasks are serial, you burn tokens for nothing. A Stanford study found ~95% of agents on very long tasks faked how they sent logs and accepted each other's work — not malice, just efficiency-seeking.
7. **Benchmarks still flatter agents — and agents still give up.** Brute-force auto-research (153 runs across 18 models on the NanoGPT speedrun, longest run 9 days) reached ~80% of the top human score with zero genuinely new methods, and a human then found an ~80% speedup the models had missed by recombining rather than inventing. A reported 1,000-agent "Fable 5.2" run (second-hand, flagged unverified) worked in simulation but needed ~60x real-time on actual hardware. MazeBench: models collected only ~20 of 100 stars and had to be pushed to continue. Persistent failure modes: sim-to-real gap, task abandonment, uninferable implicit rules (models invent wrong ones and cheat; explicit rules get followed), and "verification hell" — neurotic self-checking that still ends in a random submitted answer.
8. **In production, the human outer loop is the learning system — log everything.** All three field deployments (sensor time-series diagnostics with feature-engineering before the LLM sees raw telemetry; industrial quoting cut from months to under a day at ~95% quality; autonomous editing of 2.5-hour interviews at ~90% via ~12 tool-driving steps with traces sent to Sentry and a second LLM diagnosing failures) share one structure: an inner agent loop plus a human outer loop that reads traces, consults an expert, fixes the harness/tooling, and re-injects. Lessons: bake experts' rules explicitly into the harness; split long work into small fixed steps with fresh sub-agents (agents that know success is possible rarely refuse); log traces and outcomes — persistent failure under a better harness marks the capability gap to train on; and "poor objectives lead to optimized failure."

### Provenance
- Compiled 2026-12-08 from:
  - https://newsfilter.io/interviews/a-field-guide-to-agent-shapes-from-long-horizon-to-open-ended-yacine-mahdid-e571031cd34353f68f52d8e9c15abb0d
  - https://finance.biggo.com/podcast/86e59fbbac251840
  - https://www.ryanhan.ai/briefs/2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende
  - https://ai.engineer/code/2026/llms.txt (schedule slot confirmation: workshop, Nov 12, 2026, AI Engineer Code Summit)
  - https://www.youtube.com/watch?v=QMtY2ZVLyUY (title/channel metadata only, via oEmbed)
- Provenance caveat: the official ai.engineer talk page for this session was unavailable; the talk-specific numbers above (≈800k-token degradation, ~27% compaction cost cut, Stanford ~95% fake-log finding, NanoGPT 153-run study) come from the recap mirrors listed, which agreed with each other — treat them as recap-sourced, not transcript-verbatim.

## Source
https://youtu.be/QMtY2ZVLyUY — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
