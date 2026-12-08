[](https://vercel.com "Made with love by Vercel")[Skills](/)

[Packs](/packs)[Topics](/topic)[Official](/official)[Audits](/audits)[Docs](/docs)

Navigate

[Packs](/packs)[Topics](/topic)[Official](/official)[Audits](/audits)[Docs](/docs)

[skills](/)/[cursor](/cursor)/[plugins](/cursor/plugins)/deslop

# deslop

Installation

CommandPrompt

`$ npx skills add https://github.com/cursor/plugins --skill deslop`

SKILL.md

# Remove AI code slop

Check the diff against main and remove AI-generated slop introduced in the branch.

## Focus Areas

  * Extra comments that are unnecessary or inconsistent with local style
  * Defensive checks or try/catch blocks that are abnormal for trusted code paths
  * Casts to `any` used only to bypass type issues
  * Deeply nested code that should be simplified with early returns
  * Other patterns inconsistent with the file and surrounding codebase



## Guardrails

  * Keep behavior unchanged unless fixing a clear bug.
  * Prefer minimal, focused edits over broad rewrites.
  * Keep the final summary concise (1-3 sentences).



Installs

13.1K

Repository

[cursor/plugins](https://github.com/cursor/plugins "cursor/plugins")

GitHub Stars

22.4K

First Seen

Feb 18, 2026

Security Audits

[Gen Agent Trust HubPass](/cursor/plugins/deslop/security/agent-trust-hub)[SocketPass](/cursor/plugins/deslop/security/socket)[SnykPass](/cursor/plugins/deslop/security/snyk)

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
