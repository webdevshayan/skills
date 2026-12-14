# AffectUI

## Trigger
When building UI for AI agents - agent trees, tool call cards, traces, handoffs, decision inboxes, approvals - or any React app UI (buttons, dialogs, forms) in shadcn copy-paste style.

## Instructions

affectUI = React components for what agents do. Source-owned: every item is one `.tsx` file with styles inside - no Tailwind, no CSS setup, no animation library dependency. React 19, with or without TypeScript. Works in Next.js, Vite, Remix, plain React (only needs `@/*` alias for the CLI route). Dark mode via `dark` class or `data-theme="dark"`. Container queries, keyboard support, `prefers-reduced-motion` respected.

Agent-specific components FREE (in repo): Tool Call Card (one-line tool call), Decision Inbox (open decisions, two quick answers), Thinking Loader (working pill for AI replies), Message Actions, Email Draft, Smart Recommendation.

Agent components marked Pro (source NOT in repo, one-time purchase): Agent Tree, Trace Waterfall, Agent Inbox, Context Map, Agent Handoff. Do not assume Pro items exist in code you own.

General components FREE (44): Avatar, Badge, Breadcrumb, Button, Card, Checkbox, Code Block, Color Picker, Comment Thread, Context Menu, Date Picker, Dialog, Dropdown Menu, Empty State, Filter Menu, Form Field, Hover Card, Icon Button, Kbd, Notification Stack, Number Input, OTP Input, Pagination, Popover, Profile Menu, Progress Tracker, Rating, Reaction Bar, Resizable, Scroll Area, Segmented Control, Select, Separator, Skeleton, Spinner, Switch, Tag Input, Text Area, Text Field, Time Picker, Tips Panel, Toggle Group, Tooltip, Tree View. Plus Blocks (Logo Marquee, Testimonial Wall), 18 illustrations (Agent Team, Model Orbit, Integration Grid, ...), 4 motion items (Grid Background, Number Ticker, Shimmer Loader, Text Reveal).

Install (per component):
```bash
npx shadcn@latest add https://www.affectui.com/r/reaction-bar.json
```

Install (namespace once in `components.json`, then any component):
```json
{
  "registries": {
    "@affectui": "https://www.affectui.com/r/{name}.json"
  }
}
```
```bash
npx shadcn@latest add @affectui/reaction-bar
```

Copy-paste alternative: grab the file directly from the repo's `components/`, `illustrations/`, `motion/` directories into your project.

Usage (verbatim from upstream README):
```tsx
import { ReactionBar } from "@/components/ui/reaction-bar";

export function PostActions({ post }) {
  return (
    <ReactionBar
      reactions={{ like: { count: post.likes, active: post.liked }, comment: { count: post.comments } }}
      onReact={(key, state) => api.react(post.id, key, state.active)}
    />
  );
}
```

MCP route (AI-assisted install):
```bash
claude mcp add --transport http affectui https://www.affectui.com/api/mcp
```

Gotchas: components land in `@/components/ui/` - keep the alias intact. Each item is standalone; delete unused ones freely. Pro components fetched via the registry render a purchase gate, not source.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/flohoeller/affectui - MIT, 225 commits, ~1.4k stars. Registry at affectui.com.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. React-only skill: NEVER use in t3code (Rust-only). Free agent components are the default for agent consoles; Pro items need Shayan's purchase decision first.
