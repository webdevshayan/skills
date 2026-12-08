# AI Slop Benchmarks 3

## Trigger
Continuation of slop-benchmark work.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Same protocol as ai-slop-benchmarks-1; after all three parts, write one consolidated 'slop gate' checklist into `agents-db/memory/lessons/`.
- agent-m's job is judgment allocation, not output maximization: before accepting any agent artifact, state what "better" means for that iteration (fewer knobs, clearer state, real problem solved) — treat the first plausible output as a draft to judge, never as done.
- Ship cheap, decide deliberately: f/b agents produce multiple variants quickly; r-agents pick the direction that solves a real problem and go deep on it — measure "done" as problem solved, not artifact produced.
- Time-window reviews of the harness: periodically delete rules and turn-based queuing that only compensated for weaker models; give capable agents full intent plus autonomy to schedule their own subtasks (long-running, asynchronous), and rebuild workflows around each model generation.
- Treat what agents build as product discovery: recurring patterns in agents-db (custom dashboards, handoff tools, claim checklists agents construct for themselves) get reviewed and promoted into fleet-standard skills — claims and handoffs logged so the feedback is visible.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "Judgement Is the Last Job — Ishaan Dey, Google DeepMind" — AI Engineer (https://youtu.be/JNcLmpm7Gds)

1. **Building became cheap; deciding what to build is the bottleneck.** Dey (product lead on Anti-Gravity at Google DeepMind) argues the economics of product development have inverted: building used to be expensive in time, effort, and resources; now a sentence can turn into an operating system. Understanding the problem still matters, but the value has moved to knowing "what the right thing to even make is": "If anything can be made by anyone, then it's more important than ever to know what the right thing to even make is."
2. **The first output is a temptation, not an answer.** Faster construction makes it easier to turn our brains off and blindly accept what's made for us. His deliberately absurd illustration: ask an agent to make a slide better and it may add dashboards and colors — or rewrite the whole slideshow in Rust; it will solve every problem, but "does every problem need to be solved?" The cost of producing an answer has fallen faster than the need to decide whether it is a good answer.
3. **Define what "better" means at each iteration — sometimes show less.** More detail is not automatically more value. The concrete example: an agent asked to improve the agent-manager interface would expose a knob for everything and detail every step; the team instead simplified it to show only the latest meaningful state of each agent, cutting cognitive load so users can multitask, instead of "a wall of text and tool calls that might not actually matter."
4. **Scale with intelligence by deleting old compensations, not just adding features.** Patterns built for weaker models become constraints: turn-based, queued instructions with small scoped edits made sense when models couldn't take everything at once, but with long-running asynchronous agents the better pattern may be to hand the agent the full intent immediately and let it decide whether to orchestrate workers or defer. "Challenge your past assumptions and rebuild your foundations to create good systems that scale with intelligence."
5. **Aim at the time window.** "If you build too far in the past, it'll be obsolete. If you build too far for the future, it could be visionary but impractical." Ideate quickly, build in the right window for current model capability, and treat every new model generation as a trigger to re-examine which old assumptions are now obsolete.
6. **Extensibility turns user ambition into R&D.** Anti-Gravity ships to 100,000+ people inside Google, and users build their own tools: personal dashboards, team visual-collaboration tools, science plugins. The agent swarm feature "actually started as a plugin through our extensibility system" before becoming core. Prescription: "let your users be ambitious and watch it feedback into your product."
7. **Fast isn't done — make room to think.** "Just because you're finished creating something first, which can be done in an instant, it doesn't actually mean you're done." His workflow: try many directions quickly (agents generating hundreds of visualizations he scans broadly before going deep), then pause and use human judgment to pick and deepen the direction that solves a real problem. Judgment is what remains when execution is abstracted away: "human judgment is more important than ever."

### Provenance
- Compiled 2026-12-08 from:
  - https://ai.engineer/code/2026/talks/ishaan-dey (official talk page with timestamped transcript — AI Engineer CODE 2026, Nov 12, 2026, Main stage)
  - https://newsfilter.io/interviews/judgement-is-the-last-job-ishaan-dey-google-deepmind-cbdbdd0ffd8b5123bad0f3a61dad9ecd
  - https://finance.biggo.com/podcast/45ed266a1364827a

## Source
https://youtu.be/JNcLmpm7Gds — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
