# Hardening

## Trigger
After an audit or when a service is about to go live.

## Instructions

- Apply least privilege: scopes, roles, network access, file permissions — everything minimal.
- Validate all input at trust boundaries; encode all output by context.
- Add rate limits and lockouts to every unauthenticated path.
- Log security-relevant events (auth failures, permission denials) without logging secrets or PII.
- Re-run the audit skill afterward and show the delta.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/danielmiessler/LifeOS

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
