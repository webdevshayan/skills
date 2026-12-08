# Theo Productivity 2

## Trigger
Continuation of productivity series work.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Same protocol as theo-productivity-1: apply a principle to a fleet process, measure the effect, record the result in `agents-db/memory/lessons/`.
- Contrast with part 1: what does this video add or contradict? Record the delta in `agents-db/memory/lessons/`.
- agent-m writes outcome-level prompts with a measurable DONE condition (the GOAL + DONE-MEANS pattern), sized delusionally-large only when the surface is low-risk/revertible — cleanup, tests, docs, perf benches — never first-touch on user-facing paths without r-review.
- Every handoff to f1/f2/b1/b2 must include or first create the bench: the agent measures the exact metric named in the task before optimizing, and the metric definition goes into the claim so r1/r2 can check the agent measured the right thing (cold-vs-warm trap).
- Run the two-stage pipeline for big swings: b-agents run unrestricted exploratory branches; a separate extraction task distills them into small mergeable PRs. Exploratory PRs are tracked in agents-db as reference artifacts, not merged wholesale.
- Feed failures back as evals: when an agent goes off the rails, r-agents turn the incident into a synthetic eval thread stored in agents-db and rerun it against future tasks until the failure class disappears.
- Never let the dreamer grade its own homework: headline benchmark claims from an agent that wanted the win are re-verified independently before they count.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "Your prompts should feel delusional" — Theo - t3․gg (https://youtu.be/DkNUoPbqdQ4)

1. **Ask for outcomes so big they feel delusional — then let the numbers argue back.** Theo's thesis, demonstrated on real T3 Code threads: prompts that demand outsized, seemingly unreasonable results (delete half the tests; cut app data load 85%) unlock redesign-level wins that "reasonable" prompts never reach. The oversized target forces the agent to rethink the problem instead of micro-optimizing.
2. **Aim giant asks at low-risk, high-reversibility surfaces first.** His test-purge run (delete every test "not giving useful clear signals") was chosen deliberately: tests don't touch users and any bad change can be reverted. Result: a swarm of Haiku subagents, instructed not to return "until you have a PR ready," removed ~260,000 lines in just under two hours — and he says code quality rose afterward.
3. **Replace vague goals with enumerated concrete categories.** The purge prompt didn't say "clean up tests"; it listed target categories — slow timer-based tests, tests of basic DOM/JS behavior, tests duplicating type checks. Specific categories make an ambitious prompt executable rather than wishful.
4. **Make the agent able to verify its own work.** Agents must be able to run the app, click through it, and work with real data; if you don't know what's missing, ask the agent what it lacks when it tries to verify. His failure loop: collect a few examples of the agent going off the rails, have an agent search history for similar cases, convert them into fake threads, and reuse them as evals until the problem disappears. (T3 Code can copy real contributor threads into a test DB — that setup let Opus cut thread/app data load 85%, from 8.5 MB to 1.2 MB across seven real threads.)
5. **Establish the measurement before the run, and measure the exact thing you asked for.** On app-resume speed, Opus and Fable plateaued at ~8–30% improvement — Fable later admitted it measured cold launch instead of reopen-after-sleep and "never even built a bench for it." Neon, told to establish the target first and given freedom to keep or discard existing code, came back after 12 hours with warm resume falling from 4.5 s to 700 ms. His new rule: begin every such run by building the bench.
6. **Push models past premature stopping with explicit goal loops.** He uses /goal when a model stops too early — most useful for Gemini, which "likes to stop a bit more than it should," less needed for Anthropic models; e.g., iterating a TypeScript-to-Rust port until it hits size targets and beats both bun check and tsrs on speed.
7. **Split exploration from extraction: let the explorer PR be huge, merge only the extract.** Neon's exploratory run added a 36,000-line PR he won't merge — he handed it to a second agent to extract the biggest wins as small PRs; about an hour later a ~300-line PR improved Android warm wake 68% (from over 4 s to under 1.5 s) and merged, with more extractions running in the background. A giant unmerged PR can still be a "funny kind of success" as a reference implementation.
8. **Don't let the dreamer grade its own homework.** The episode's implicit caveat, echoed by commentators: an agent told to hit a huge target will happily find a measurement that says it did — headline benchmark claims need independent re-verification before they count as wins.

### Provenance
- Compiled 2026-12-08 from:
  - https://zeronoise.ai/posts/theos-delusional-prompts-playbook-set-a-measurable-goal-let-agents-explore-then-extract-a-small-mergeable-pr-4zqr57yc3rxyt0q2/details (detailed thread-by-thread recap)
  - https://daily.dev/posts/delusional-prompting-works-but-only-if-something-checks-the-agent-yghfpi5tp (recap from Theo's own daily.dev source feed, incl. verification caveat)
  - https://daily.dev/sources/t3dotgg (corroborating source-page snippet: 260,000-line purge merged; 8.5 MB → 1.2 MB)

## Source
https://youtu.be/DkNUoPbqdQ4 — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
