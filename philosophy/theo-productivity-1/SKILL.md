# Theo Productivity 1

## Trigger
When optimizing personal or fleet throughput, or designing daily cycles.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Triage bad agent output into the five slop buckets (code, structural, human, trust-me, UI) before choosing a remedy — a single generic "write better code" rule fixes nothing.
- Give b1/b2 a standing "deslop" step before every PR: review the diff vs. base branch for AI-noise patterns (dead defensive checks, `any` casts, comment clutter, deep nesting) with behavior preserved; the claim attached to the PR states what was removed.
- Push mechanical style enforcement into tooling, not prompts: deterministic linters and dedicated review skills catch slop that instructions-in-context reliably miss.
- Make r1/r2 enforce the verification principle: a PR claim is only "done" if a scripted verification pass drove the real app and captured evidence (logs, screenshots, exit codes) — evidence is recorded alongside the claim in agents-db, mirroring the "interview the repo, not the user" pattern.
- Use the grill-me pattern in handoffs: before agent-m converts a request into agent tasks, a reviewer agent interrogates the plan branch-by-branch (answering what it can from the codebase itself) so human-slop never reaches the build agents.
- Maintain the curated, audited skill registry (provenance, audit status, usage counts) instead of letting each agent improvise its own approach — one entry per slop category.
- Apply one principle to a fleet process this week; measure the effect. Write what was applied and the result to `agents-db/memory/lessons/`.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "Useful AI Skills That'll Clean Your Slop" — The Coding Sloth (https://youtu.be/e4fd9cG3N2Q)

1. **Slop comes in categories — triage it that way.** The video organizes bad agent output into five buckets: code slop (junk in diffs), structural slop (architecture), human slop (unvalidated plans), trust-me slop (unverified behavior), and UI slop (generic interfaces). Each bucket gets a different remedy, so a single generic "write better code" rule is not the fix.
2. **Clean AI slop as a diff-scoped pass, not a rewrite.** The `deslop` skill the video showcases runs against the branch diff vs. main and removes AI-generated noise: unnecessary or style-clashing comments, defensive checks and try/catch blocks abnormal for trusted code paths, `any` casts added to dodge type errors, and deep nesting that should be early returns — while requiring behavior to stay identical, edits to stay minimal, and a summary capped at 1–3 sentences.
3. **Push mechanical style enforcement into tooling, not prompts.** The video recommends Cloudflare's `oxlint-config` migration skill for lint-config setup, and a "thermo-nuclear code quality review" skill for aggressive quality passes — i.e., deterministic linters and dedicated review skills catch slop that instructions in context reliably miss.
4. **Treat architecture-level mess as its own task.** For structural slop the video points to Matt Pocock's `improve-codebase-architecture` skill — cleanup of how the codebase is organized is a distinct, deliberate pass, not a side effect of feature work.
5. **Stress-test your own plan before building ("human slop").** The `grill-me` skill is a "relentless interviewing" skill that stress-tests plans and designs through systematic questioning, walking decision trees branch-by-branch, and automatically explores the codebase to answer its own questions where code context exists — so the human's flawed assumptions get caught pre-implementation.
6. **Every serious project needs a scripted way to prove behavior.** The video highlights Lauren Tan's `create-verification-skill`: it interviews the repo (not the user) to determine how to launch the app, drive a feature like a user would (Playwright/Cypress, CDP, PTY, HTTP), and capture evidence (screenshots, logs, exit codes, DB state) — then writes a project-local verify skill "for the next agent, not for a human." If the checkout won't build or run, fixing that is step one.
7. **Generic agent UI looks cookie-cutter; use curated design skills.** For UI slop the video recommends a curated set: Paul Bakaus' Impeccable (impeccable.style) plus the skill collections in the jakubkrehel/skills and emilkowalski/skills GitHub repos, instead of trusting the model's default design taste.
8. **Curate skills from an audited registry.** All recommended skills come from skills.sh (described in the video's source material as Vercel's open skill directory), installed with `npx skills add <repo> --skill <name>`, with security audits (Socket, Snyk) and install counts visible — reuse vetted community skills before writing your own. (Fleet note: for us the audited registry IS `webdevshayan/skills` — never install skills from outside it; port vetted external learnings into this repo via PR instead.)

### Provenance
- Compiled 2026-12-08 from:
  - https://daily.dev/posts/useful-ai-skills-that-ll-clean-your-slop-yvwikfyvd (mirror of the video's own description with the full categorized skill list)
  - https://skills.sh/cursor/plugins/deslop (the deslop skill the video showcases)
  - https://skills.sh/mattpocock/skills/grill-me (the grill-me skill the video showcases)
  - https://skills.sh/cursor/plugins/create-verification-skill (the verification skill the video showcases)

## Source
https://youtu.be/e4fd9cG3N2Q — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
