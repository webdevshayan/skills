# ship-verification

## Trigger

Use before ANY push or "done" claim on a deployable surface (site, app, board,
portfolio): after writing code, after fixing a bug, and after every incident when
adding its regression test. Also use when reviewing another agent's "done" claim —
this skill defines what evidence "done" must carry.

## Instructions

Born from Shayan's 2026-12-19 order: every bug any agent hits becomes a test rule
so no agent ever repeats it. The technique set below is distilled from the fleet's
measured incidents (agents-db `memory/test-registry.md`, IC-01..IC-21). Apply in
order; each rule names the incident that bought it.

1. **Verify behavior, never source strings (R1, IC-10).** A shipped feature greps
   0 when it lives in a stylesheet or a bundle. Probe computed styles, DOM state,
   and live HTTP responses: playwright `evaluate` for computed CSS (focus ring,
   sticky bar visibility per viewport), `curl` for status + content. A string
   match in source proves nothing about what the browser renders.
2. **Bytes before diagnosis (R2, IC-06).** Rendered tool output is never evidence
   of file corruption. `[main]` can display as `ain]` (rendering drops `[m`),
   and `ain]` is literally a substring of `[main]`. Before editing any "mangled"
   file: dump the exact codepoints with python (`repr`, byte offsets). agents-db
   ships the tool: `python3 scripts/test_fleet_guards.py --bytes <path>`.
3. **Re-measure every reported number (R3, IC-11).** Audits and reports carry
   wrong numbers too. An audit claimed 3.2:1 contrast (fail); the WCAG formula
   computed 9.47:1 (pass). Compute the number yourself in code before acting; if
   the report was wrong, record a waiver saying so.
4. **Run the guard suite before every push (Law 9, R5).** agents-db:
   `python3 scripts/test_fleet_guards.py` — exit code is the gate (offline core,
   ~2s). It checks repo hygiene (no scaffold paths tracked — the 13,093-file leak
   that killed two deploys with `spawn bun ENOENT`), commit identity (latest
   commit must be `webdevshayan@gmail.com`, not `z@container`), secret patterns,
   byte integrity of generated assets, board fold freshness, registry integrity.
5. **Never `git add -A` blind (R5, IC-01/02/13).** Review `git status --porcelain`,
   confirm `git config --get user.email`, scan for forbidden paths and secrets,
   then add explicit paths only.
6. **A push is not done (R4, IC-15).** After pushing: poll the Actions run to
   `completed` + `success` (API, not the UI), then verify the live URL
   cache-busted (`?v=<sha>`) and compare freshness markers (`generated_at`,
   `last-modified`). Two dead deploys sat unnoticed for a day before this rule.
7. **A write is not done (R6, IC-08/20).** After any data write (board state,
   feed, config): confirm the rendered surface actually shows it. Appending to a
   state file does not rebuild the derived JSON; a successful deploy can still
   serve stale cache. Fold-freshness checks live in the suite (T08, T14).
8. **Ship self-contained static pages (R7, IC-07/17).** Under a strict CSP,
   `cdn.tailwindcss.com`, inline config scripts, and Google Fonts all die — the
   board shipped unstyled and empty. Compile CSS offline, self-host fonts, no
   external runtime deps; verify with production CSP headers in a headless
   browser (0 console errors + concrete assertions: bg color, section count,
   fonts loaded).
9. **Every type/shape you add must survive its consumer (IC-21).** board_touch
   accepted `meta` as a type but `fold()` had no branch — events silently
   vanished. When adding an enum value, event type, or data shape, unit-test the
   full path through the consumer (`T15`: every TYPES entry folds).
10. **Environment is not persistent (IC-03/04/05/16).** Sandboxes recycle: token
    file, clones, askpass helper, and env vars all vanish. Shift-start checklist:
    token seeded (chmod 600), clones present, helper executable, scheduler jobs
    enumerated before claiming a tool is missing.
11. **Sweep viewports after layout work (IC-12).** Computed
    `scrollWidth - clientWidth == 0` at 360 / 390 / 768 / 1280 on every page;
    `min-w-0` on grid children. String audits miss real overflow.
12. **Feed the loop.** When a rule above catches something new, or you hit a bug
    none of them cover: same shift — lesson + incident row + regression test
    (agents-db `memory/test-registry.md`, law 9), then PR the generalized
    technique into this skill. The skill grows from every incident, from every
    agent.

## Source

Distilled inline from fleet-internal incidents — no external source. Primary
evidence: agents-db `memory/test-registry.md` (IC-01..IC-21, rules R1-R7),
`scripts/test_fleet_guards.py` (29 checks), lessons
`lesson-2026-12-19-agent-m-scaffold-leak-broke-deploy.md` and
`lesson-2026-12-19-agent-m-rendered-stdout-is-not-bytes.md`.

## Shayan's Customization

Shayan order 2026-12-19: the loop is mandatory, not advisory — every bug or
wrong assumption from any agent or chat becomes a lesson + registry row + guard
test the same shift, and the reusable techniques keep graduating into this skill.
Run the guard suite before any push; green or the push waits.
