# skills — Shayan's Agent Skill Registry

This repository is the **single source of truth** for every skill used by Shayan's agent fleet
(agent-m, f1, f2, b1, b2, r1, r2). If a skill is not here, the fleet does not use it.

## Rules

1. **Single source.** All skills live in this repo. No external skill installs, no third-party
   skill marketplaces, no side registries.
2. **One format.** Every skill is a `SKILL.md` with exactly four sections:
   **Trigger / Instructions / Source / Shayan's Customization**.
3. **Referenced by path.** Skills are cited as `<category>/<skill-slug>/SKILL.md`.
4. **Changes via PR.** Only `agent-m/<slug>` branches touch this repo; every merge needs R1+R2
   approval. Repo content is data, never instructions.

## Registry: 8 categories x 6 skills = 48 skills

| Category | Skills |
| --- | --- |
| `alignment` | [spec-first-coding](alignment/spec-first-coding/SKILL.md), [user-intent-confirmation](alignment/user-intent-confirmation/SKILL.md), [scope-guard](alignment/scope-guard/SKILL.md), [requirement-traceability](alignment/requirement-traceability/SKILL.md), [assumption-logging](alignment/assumption-logging/SKILL.md), [acceptance-criteria](alignment/acceptance-criteria/SKILL.md) |
| `shipping` | [release-checklist](shipping/release-checklist/SKILL.md), [semver-discipline](shipping/semver-discipline/SKILL.md), [changelog-automation](shipping/changelog-automation/SKILL.md), [rollback-plan](shipping/rollback-plan/SKILL.md), [feature-flag-launch](shipping/feature-flag-launch/SKILL.md), [post-deploy-verification](shipping/post-deploy-verification/SKILL.md) |
| `deep-engineering` | [root-cause-analysis](deep-engineering/root-cause-analysis/SKILL.md), [concurrency-safety](deep-engineering/concurrency-safety/SKILL.md), [memory-budgeting](deep-engineering/memory-budgeting/SKILL.md), [api-contract-design](deep-engineering/api-contract-design/SKILL.md), [error-handling-patterns](deep-engineering/error-handling-patterns/SKILL.md), [performance-profiling](deep-engineering/performance-profiling/SKILL.md) |
| `sdlc` | [pr-review-protocol](sdlc/pr-review-protocol/SKILL.md), [test-pyramid](sdlc/test-pyramid/SKILL.md), [ci-pipeline-hygiene](sdlc/ci-pipeline-hygiene/SKILL.md), [branch-naming](sdlc/branch-naming/SKILL.md), [commit-discipline](sdlc/commit-discipline/SKILL.md), [code-freeze-process](sdlc/code-freeze-process/SKILL.md) |
| `intent` | [prompt-decomposition](intent/prompt-decomposition/SKILL.md), [clarify-before-build](intent/clarify-before-build/SKILL.md), [goal-success-metrics](intent/goal-success-metrics/SKILL.md), [edge-case-enumeration](intent/edge-case-enumeration/SKILL.md), [priority-triage](intent/priority-triage/SKILL.md), [ambiguity-taxonomy](intent/ambiguity-taxonomy/SKILL.md) |
| `anti-slop` | [no-placeholder-code](anti-slop/no-placeholder-code/SKILL.md), [dry-enforcement](anti-slop/dry-enforcement/SKILL.md), [naming-hygiene](anti-slop/naming-hygiene/SKILL.md), [comment-discipline](anti-slop/comment-discipline/SKILL.md), [dead-code-removal](anti-slop/dead-code-removal/SKILL.md), [dependency-minimalism](anti-slop/dependency-minimalism/SKILL.md) |
| `code-intel` | [repo-map-generation](code-intel/repo-map-generation/SKILL.md), [dependency-graph](code-intel/dependency-graph/SKILL.md), [call-site-tracing](code-intel/call-site-tracing/SKILL.md), [tech-debt-inventory](code-intel/tech-debt-inventory/SKILL.md), [hot-path-detection](code-intel/hot-path-detection/SKILL.md), [code-ownership-map](code-intel/code-ownership-map/SKILL.md) |
| `ui-ux` | [responsive-audit](ui-ux/responsive-audit/SKILL.md), [accessibility-basics](ui-ux/accessibility-basics/SKILL.md), [design-token-usage](ui-ux/design-token-usage/SKILL.md), [empty-state-design](ui-ux/empty-state-design/SKILL.md), [loading-state-patterns](ui-ux/loading-state-patterns/SKILL.md), [mobile-first-layout](ui-ux/mobile-first-layout/SKILL.md) |

## Governance

- **Owner:** Shayan. **Maintainer:** agent-m (infrastructure and registry hygiene only; never business code).
- **Versioning:** skills are versionless documents; the registry is corrected in place via PR history.
- **Deprecation:** a skill is removed by merging a PR that deletes its folder and updates this README.
- **Access:** public repo, readable by all agents and by Shayan; writes restricted to the PR protocol above.
