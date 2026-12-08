# ISA

## Trigger
When asked to audit a codebase, repo, or service for security posture.

## Instructions

- Enumerate the attack surface: entry points, auth flows, admin paths, third-party integrations.
- Check secrets hygiene first (run agents-db/scripts/security checks), then authn/authz, then injection classes.
- List dependency CVEs (govulncheck / npm audit / cargo audit as applicable).
- Output findings ranked: severity, exploitability, effort-to-fix. No fear-mongering, just facts.
- Verify every finding is reproducible before reporting it.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/danielmiessler/LifeOS

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
