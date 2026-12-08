[](https://vercel.com "Made with love by Vercel")[Skills](/)

[Packs](/packs)[Topics](/topic)[Official](/official)[Audits](/audits)[Docs](/docs)

Navigate

[Packs](/packs)[Topics](/topic)[Official](/official)[Audits](/audits)[Docs](/docs)

[skills](/)/[cursor](/cursor)/[plugins](/cursor/plugins)/create-verification-skill

# create-verification-skill

Installation

CommandPrompt

`$ npx skills add https://github.com/cursor/plugins --skill create-verification-skill`

SKILL.md

# Create a verification skill

In Claude Code, read [the Claude Code adapter](https://github.com/cursor/plugins/blob/HEAD/harness/pstack/claude-code/skills/create-verification-skill/../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

Every serious project needs a scripted way to drive the real app and prove behavior: launch it, exercise a feature the way a user would, and capture evidence. This skill generates that as a project-local skill (`.cursor/skills/verify-<app>/`) tailored to the repo. You write the generator's output for the next agent, not for a human: it will be read cold, mid-task, by an agent that has never seen the app.

## 1\. Interview the repo, not the user

Answer these from the codebase and only ask the user what you cannot observe:

  * **Surface:** what does a user actually touch? A web UI, a CLI/TUI, a desktop app, an API, a mobile app, a library? A repo can have several; pick the primary one and note the rest.
  * **Run:** how does the app start locally? Prefer the repo's own documented dev command (package scripts, Makefile, README quickstart). Note ports, env vars, seed data, auth.
  * **Drive:** how can an agent interact with it programmatically? Existing harnesses first — Playwright/Cypress specs, expect scripts, PTY helpers, curl-able endpoints, a debug port. Only then pick a generic recipe: browser/CDP for web and Electron, a tmux/PTY harness for CLI/TUI, plain HTTP for services.
  * **Observe:** what evidence can be captured? Screenshots, terminal transcripts, response bodies, logs, exit codes, DB state.
  * **Isolate:** can two instances run side by side (ports, data dirs, profiles)? If not, say so in the generated skill: refusing to double-drive a shared instance beats corrupting the user's session.



If the checkout doesn't build or start as-is, fix that first (or report it precisely) before generating; a skill written against a broken base teaches wrong steps. When an irrelevant missing asset blocks startup (a static dir the API never serves, a sample config), the generated skill may create it, clearly marked as verification scaffolding, and remove it in cleanup.

## 2\. Generate the skill

Show more

Installs

7.6K

Repository

[cursor/plugins](https://github.com/cursor/plugins "cursor/plugins")

GitHub Stars

22.4K

First Seen

Jul 12, 2026

Security Audits

[Gen Agent Trust HubPass](/cursor/plugins/create-verification-skill/security/agent-trust-hub)[SocketPass](/cursor/plugins/create-verification-skill/security/socket)[SnykWarn](/cursor/plugins/create-verification-skill/security/snyk)

### Browse

  * [All skills](/)
  * [Trending](/trending)
  * [Hot](/hot)
  * [Official](/official)
  * [Packs](/packs)
  * [Security audits](/audits)



### Topics

  * [React](/topic/react)
  * [Next.js](/topic/nextjs)
  * [Design & UI](/topic/design)
  * [Mobile](/topic/mobile)
  * [Agent workflows](/topic/agent-workflows)
  * [Databases](/topic/databases)
  * [Testing](/topic/testing)
  * [Marketing](/topic/marketing)
  * [All topics →](/topic)



### Agents

  * [Claude Code](/agent/claude-code)
  * [Cursor](/agent/cursor)
  * [Codex](/agent/codex)
  * [GitHub Copilot](/agent/github-copilot)
  * [Windsurf](/agent/windsurf)
  * [Gemini](/agent/gemini)
  * [Cline](/agent/cline)
  * [AMP](/agent/amp)
  * [Antigravity](/agent/antigravity)
  * [OpenClaw](/agent/clawdbot)
  * [All agents →](/agent)



### Docs

  * [Overview](/docs)
  * [CLI](/docs/cli)
  * [Customize pages](/docs/customize)
  * [API](/docs/api)
  * [FAQ](/docs/faq)



### Project

  * [About](/about)
  * [Contact](/contact)
  * [Privacy](/privacy)
  * [Terms](/terms)
  * [GitHub](https://github.com/vercel-labs/skills)



Made with care by [Vercel](https://vercel.com).Skills are open source on [GitHub](https://github.com/vercel-labs/skills).
