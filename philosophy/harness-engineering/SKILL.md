# Harness Engineering

## Trigger
When designing agent workflows, harnesses, or evaluating agent output.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Core idea: capability = model + harness. The loop, tools, checks and memory around the model decide output quality as much as the model does.
- Give agents deterministic verification (scripts, tests, benchmarks) — taste cannot be prompted, but checks can.
- Design our agent harnesses with explicit, budgeted resources (token caps, tool-call caps, context-window limits) so runaway exploration fails loudly with a reportable status instead of silently draining the fleet — the same budgets BLA exploits are the ones a well-behaved harness should surface and meter.
- Run red/blue rounds on our own pipeline: periodically dispatch an independent agent (r-slot) with only the shipped artifacts — PR text, handoff docs, agents-db dumps minus metadata — and reward anything it can reconstruct or strip; then fix the harness, not just the artifact, and re-round with fresh seeds.
- Make claims fail closed like BLA's self-seal: every claim/handoff recorded in agents-db carries a machine-checkable verification gate (and a digest of what it summarizes), so stale, stripped, or tampered handoffs are rejected rather than trusted downstream by agent-m.
- Report measured token/time/cost in agents-db metrics, never modeled projections, and keep credentials and crown-jewel data server-side — out of client artifacts, prompts, and anything an agent could exfiltrate.
- Keep context small and structured; feed evidence, not raw dumps. Design the loop to stop: bounded iterations, explicit exit conditions.
- Write the resulting principles into `agents-db/memory/lessons/` after applying.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "AI Agents Are Reverse-Engineering Apps. This Tool Fights Back (BLA)" — Better Stack (https://youtu.be/2dT6H0qyCk4)

1. **Reverse-engineering is now an agent job, not a specialist job.** Open-source toolkits like REA bolt a full RE workflow onto a coding agent — unpack Electron `.asar` archives, recover SourceMaps, trace IPC bridges, inspect `.wasm` / `.sqlite` / `.safetensors` — with default analyzer settings and modest budgets. BLA's own benchmark puts an unprotected analysis at ~38 seconds, ~4,800 tokens, ~$0.20: your shipped app is effectively readable by anyone with an agent.
2. **Identifier renaming alone is dead; attack the agent's budgets and evidence rules.** BLA's core design insight is that classic obfuscation gives an LLM agent little extra work. Its "Poison → Exhaust → Hallucinate" pipeline targets analyzer resource limits (e.g. REA's 16 MiB ASAR-header budget, 32 MiB WASM interface cap, 32-level metadata nesting) and plants self-consistent decoys (honey SourceMaps, shadow state machines, fake enclave-delegation manifests) so real logic demotes to "unknown" and the agent may rebuild fake logic instead.
3. **The realistic goal is cost asymmetry, not secrecy.** BLA-protected targets in the official benchmark burn ~198,400 tokens (41.3x) and 17+ minutes with status "Limited" (~$14.88 vs $0.20). The README is blunt that this is not cryptographic secrecy: constant-folding the runtime seed, unkeyed SHA-256 re-sealing, or in-memory hooking still peel the client layer — keep signing keys and master secrets on a server.
4. **Honest evaluation means measuring against real agents, not modeling.** BLA publishes four evidence tiers: live probes of real REA, a black-box agent red team (round 1: four independent agents recovered all secrets and stripped 97.6–99.98% of shield bytes; round 2 after fixes: the listed low-effort vectors were blocked 0/24), and a real shell-agent study where token cost rose only 1.86–3.58x and the agent still passed 12/12 functional reconstruction checks. It separates "modeled" multipliers from metered bills, and warns most REA budgets are caller-adjustable — a size-based trap can cost the attacker one retry.
5. **Hardening must preserve behavior — verify it.** BLA runs on build artifacts (not source) and claims runtime equivalence, checked by 14/14 (site) / 16/16 (bundled fixtures) targets passing execution, query or structural gates plus `bla verify` structural checks; the workflow is one command with `--dry-run` / `--apply` / `--restore`, plus bundler plugins and an MCP server for coding agents. Anti-strip "entanglement" (sibling SHA-256 seals) makes tampering fail closed.
6. **Defense tools leak into offense — plan for dual use.** SentinelLabs found BLA's traps already inside malware (banking toolkit, browser-extension installers masquerading as legitimate agent components): it slows but does not fully prevent analysis of malicious samples. Counter-intuitively, the traps are themselves reliable detection signatures — 210 matching files from 101 sources surfaced shortly after release — so defenders gain IOCs from the same mechanism.
7. **Coverage breadth matters because agents read every artifact type.** BLA ships 26 format shields (JS/TS bundles, Electron ASAR+fuses, WASM, Python, ELF/Mach-O/PE, SQLite, AI model files, DEX/Unity, PCAP) precisely because an agent will read whichever artifact is weakest; protecting only the main bundle leaves the model files and databases readable.

### Provenance
- Compiled 2026-12-08 from:
  - https://github.com/qybaihe/bla (README, fetched via raw.githubusercontent.com)
  - https://bla.tools
  - https://toknow.ai/posts/bla-blind-llm-agents-defense-against-ai-reverse-engineering
  - https://radar.offseq.com/threat/tools-to-defeat-ai-assisted-reverse-engineering-analysis-of-bla-blind-llm-agents-obfuscator-7a076dddf3ee5a4a
  - https://www.youtube.com/watch?v=2dT6H0qyCk4 (title/channel metadata only, via oEmbed)

## Source
https://youtu.be/2dT6H0qyCk4 — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
