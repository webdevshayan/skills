# AI Slop Benchmarks 1

## Trigger
When evaluating AI-generated code quality or designing fleet quality gates.

## Instructions
Apply the inlined learnings below — the source video is never fetched or watched; everything needed is in this file.

- Convert each slop criterion into a checkable gate (script, review checklist, or test); add missing gates to the fleet check scripts roadmap.
- Treat "cited" and "clicked" as two distinct metrics in agents-db: r-agents log both when our outputs are quoted and when they drive a follow-up action, mirroring GSC's impressions/CTR split — optimize for citations on queries that actually matter (bottom-of-funnel analog), not raw citation counts.
- Write claims and deliverables in the "high-CTR" style: fresh, specific, date-stamped, tied to concrete circumstances, with first-hand evidence (our own test results, screenshots, measurements) instead of generic best-of/evergreen listicle phrasing.
- Run a query-group-style gap analysis in agents-db: which topics/questions the fleet is asked about vs. which of our claims actually get surfaced or cited — fill the documented gaps first.
- Provenance gate: f/b agents must attach verifiable sources and disclosure to every claim; r-agents reject promotional assertions that aren't disclosed or verifiable.
- Record findings in `agents-db/memory/lessons/`.

### Learnings — inlined from the video (no external fetch needed)
**Video:** "Google Just Told Us How to Get Cited in AI Mode. Here's What Actually Gets Clicks" — Edward Sturm (https://youtu.be/3CSgEvzJHak)

1. **Citations and clicks are two different goals.** Being quoted inside an AI answer and earning the click-through are separate outcomes, and Google's Dec 1, 2026 guidance ("How to be heard within the AI search conversation" by Search Liaison Danny Sullivan) treats them as separately measurable. Sturm's prioritization: "Getting cited in AI answers is valuable. Getting cited for searches that lead to customers is far more valuable" — aim citations at bottom-of-funnel queries (people who already want what you sell but don't have your brand in mind).
2. **Classic SEO still governs AI visibility.** Google states AI Mode and AI Overviews are "built on its core search ranking and quality systems," so existing SEO guidance remains valid. New Search Console reporting for generative AI features shows clicks, impressions, average CTR, and impression share — the AI layer is now directly measurable.
3. **AI Mode queries are longer and more specific — mine the gaps.** AI Mode queries average roughly triple the length of traditional searches. Google's Insights report organizes this into query groups; use them to find important topic groups where your presence is weak or missing, then fill those gaps rather than guessing.
4. **What actually earns clicks from AI search.** The episode cites Lily Ray's analysis of three months of generative-AI Search Console data across 13 publisher websites. Highest CTR content types: fresh and specific news; products or visuals people want to see; date-specific information; information relevant to a user's individual circumstances; and things people must visit a website to access or do. Lowest CTR: best-of lists, evergreen how-to articles, recipes, and definitions — the generic, commoditized formats.
5. **Unique, first-hand, non-commodity content is what gets linked.** Google's own examples: a retailer publishing its own shoe testing on concrete, dirt, and sticky clay instead of a generic top-10 buying-shoes post; a restaurant posting a video of its patio dining. Sturm's counterpoint: creating original content *without* keyword targeting is a mistake — search volume, query fan-outs, and keyword placement still matter for SEO and GEO/AEO.
6. **Multimodal and off-site presence feed AI answers.** One in five AI Mode searches globally use voice, images, or documents, so high-quality images and video next to text can win Lens / Circle to Search style queries. Google also brings social and video content into AI responses, so first-hand activity on platforms (TikTok, Instagram, X, YouTube) becomes part of the conversation.
7. **Participate in discussions, but never fake them.** Google says forum/blog/review participation can inform AI responses when genuinely helpful, but explicitly warns that undisclosed paid endorsements are "not authentic, nor as helpful as it might seem" — spam systems that gate AI features will catch it. Engage as yourself, with disclosure.
8. **Favorites and profiles now shape what users see.** Google Favorites (merging Preferred Sources and Discover follows) plus Search profiles influence what appears in AI Mode and AI Overviews for users who favorited you; Google reports Preferred Sources usage grew more than 7x this year and favorited sites see users ~2x more likely to click through. Sturm recommends adding a Favorites button.

### Provenance
- Compiled 2026-12-08 from:
  - https://podcasts.apple.com/us/podcast/the-edward-show/id1700357503 (episode E1250 page — the podcast release of this video, with full show notes/chapters; description text matches the YouTube video's own description)
  - https://developers.google.com/search/blog/2026/12/the-ai-search-conversation (the Google guidance the video breaks down)
  - https://wiseseo.com/news/how-to-be-heard-in-ai-search (independent recap of the Google post)
  - https://www.youtube.com/watch?v=3CSgEvzJHak (video's own description, verified via search-result snippet)

## Source
https://youtu.be/3CSgEvzJHak — attribution only. The learnings above are compiled and inlined; fetching or watching the video is never required to use this skill.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
