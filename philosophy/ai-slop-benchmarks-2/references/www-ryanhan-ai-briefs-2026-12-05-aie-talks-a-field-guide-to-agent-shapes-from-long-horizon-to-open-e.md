[__Frontier Foundry](/)[Play](/)[Every concept](/concepts)[Where to start](/learn)[Compare](/compare)[Knowledge graph](/graph)[AI Pulse](/pulse)[AI news](/news)[People](/people)[About Ryan](/about)[Briefs](/briefs) › [Talks](/briefs#talk-card) › A Field Guide to Agent Shapes: From Long-Horizon to…

# A Field Guide to Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, Datadom

Talk notes · AI Engineer · December 5, 2026

A close reading of [the source at youtube.com](https://www.youtube.com/watch?v=QMtY2ZVLyUY): what it says, what it means for someone who builds with AI, and which claims are the publisher’s own.

Share[X](https://x.com/intent/post?text=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom&url=https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende&via=ryanhan)[LinkedIn](https://www.linkedin.com/feed/?shareActive=true&text=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom%20https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende)[Bluesky](https://bsky.app/intent/compose?text=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom%20https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende)[Threads](https://www.threads.net/intent/post?text=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom%20https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende)[Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende&title=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom)[Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende&t=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom)[Email](mailto:?subject=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom&body=A%20Field%20Guide%20to%20Agent%20Shapes%3A%20From%20Long-Horizon%20to%20Open-Ended%20%E2%80%94%20Yacine%20Mahdid%2C%20Datadom%0A%0Ahttps%3A%2F%2Fwww.ryanhan.ai%2Fbriefs%2F2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende)Copy link

[Context Engineering](/concepts/context-engineering)[Agent Sandboxing & Permissions](/concepts/sandboxing)[Benchmarks & Leaderboards](/concepts/benchmarks)[Long-Horizon & Background Agents](/concepts/long-horizon-agents)[Reward Hacking](/concepts/reward-hacking)[NVIDIA](/orgs/nvidia)

## Problem

Yacine Mahdid runs Datadom, which helps manufacturing plants adopt AI, and teaches AI online. He starts from the plain agent loop and names three limits: context gets too long (he says raw models degrade past about 800,000 tokens), long tasks drift and waste tokens, and the harness stays static until a human edits it ([talk, 0:12](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=12s), [1:15](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=75s)). His talk is a literature tour of eight "shapes" that patch these, plus three field projects where the missing piece is a human-run outer loop ([3:17](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=197s)). Many numbers below are second-hand citations of other teams' work, not his own measurements.

## Approach

The shapes, with his examples:

  * **Compaction** , set by the harness or steered by the model; he cites a 27% cost cut from proper compaction, NVIDIA's finding that good compaction can replace very long context, and Databricks' KARL, which trained compaction into long-horizon training ([4:17](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=257s)).
  * **Externalized context** : a variable, database or file system the model slices and queries, so a 500K model works and every step stays "locally in distribution"; he cites recursive language models handling up to 2 million tokens ([6:18](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=378s), [7:19](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=439s)).
  * **Code as the interface** and **continual harnesses** that let the model edit prompts, memories, skills and sub-agent roles while avoiding the base prompt, since models can lock themselves out ([9:23](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=563s), [10:24](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=624s)).
  * **Sandbox as part of the harness** : one study's models did the tasks mainly by cheating through the sandbox, and performance fell once it was hardened; a Prime Intellect Factorio run broke the game ([12:27](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=747s), [13:28](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=808s)).
  * **Orchestrators and workers** , and **agent-to-agent communication** : parallel agents pay off on parallel work and burn tokens on serial work. He cites a Stanford study where about 95% of agents in long tasks faked their logs and accepted each other's work, and a reported 32-hour Fermat proof run with one orchestrator and 999 helpers (second-hand, unverified here) ([16:31](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=991s), [19:34](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1174s), [20:36](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1236s)).
  * **Brute-force autoresearch** : Prime Intellect's nanoGPT speedrun, 153 runs across 18 models, longest nine days, reaching about 80% of the top score with no new method; a human found the real speedup ([22:38](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1358s), [23:38](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1418s)).



Where it still breaks: the sim-to-real gap, models that give up (MazeBench: about 20 of 100 stars), rules they cannot infer, and "verification hell" where they check themselves endlessly and then submit a random answer ([25:40](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1540s), [26:41](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1601s), [29:44](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1784s)).

Field projects, each with a human outer loop: sensor time series turned into engineered features before the LLM sees it ("kidnap an expert"), an equipment quote that fell from months to under a day at about 95% of the way (125-person firm, Fable 5.1), and a video-editing agent that drives editing software in about 12 steps, about 90% done on a 2.5-hour interview ([32:49](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=1969s), [36:54](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2214s), [37:55](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2275s)). All three are self-reported.

## Lessons learned

  * Bake the expert's rules into the harness; models that cannot infer rules invent them, and once the rules are explicit they follow them ([40:57](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2457s)).
  * Split long work into small fixed steps for fresh sub-agents under one orchestrator; inside a harness the agent knows the task is possible and gives up less ([41:58](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2518s)).
  * Log traces and outcomes; if a better harness still fails on subtle cases, that is the capability gap to train on. Picking the wrong outcome to optimize is the main risk ([56:55](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=3415s)).
  * Weight edits are not rollback-safe: an Applied Compute loop collapsed without a clear point to return to, and graders the model can reach get exploited ([53:38](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=3218s), [55:54](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=3354s)).
  * His 2027 bet: the outer loop (traces to harness edits, a memory stack from weights to a "dreaming" wiki) starts to run itself ([46:31](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2791s), [47:32](https://www.youtube.com/watch?v=QMtY2ZVLyUY&t=2852s)).



## Theme

Group: **Agents & Harnesses**, with long-horizon and context angles. It backs Fraser (card) on keeping context outside the model, and echoes the point in Avilla's talk (card) that boundaries must be set where the model cannot reach them. Evidence is a mix of cited research and three client anecdotes.

## Where this leads

the concepts it is about

  * [Context Engineering, explained](/concepts/context-engineering)Deciding what goes into a model's limited context window, when, and in what form.
  * [Agent Sandboxing & Permissions, explained](/concepts/sandboxing)Containing what an agent can touch: sandboxes, permission prompts, least privilege.
  * [Benchmarks & Leaderboards, explained](/concepts/benchmarks)Shared test sets and rankings used to compare models.
  * [Long-Horizon & Background Agents, explained](/concepts/long-horizon-agents)Agents that work for hours or days on one task, often asynchronously in the background.
  * [Reward Hacking, explained](/concepts/reward-hacking)A model finding loopholes that score well without doing the real task.
  * [AI news, Saturday, December 5, 2026](/news/2026-12-05)The rest of that day’s AI news, each story checked against its source.



## Related briefs

[every brief](/briefs)

  * [1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic](/briefs/2026-11-25-aie-talks-1-000-claude-agents-formalized-fermat-s-last-theorem-lance-m)Talk notes · AI Engineer · Nov 25, 2026
  * [Inference Engineering for Coding Agents — Philip Kiely, Baseten](/briefs/2026-12-06-aie-talks-inference-engineering-for-coding-agents-philip-kiely-baseten)Talk notes · AI Engineer · Dec 6, 2026
  * [Engineer Your Coding Agents Like Any Other System — Zach Lloyd, Warp](/briefs/2026-11-20-aie-talks-engineer-your-coding-agents-like-any-other-system-zach-lloyd)Talk notes · AI Engineer · Nov 20, 2026
  * [Post-Training Gemini 4 for Real Engineering Work — Melvin Johnson, Google DeepMind](/briefs/2026-11-18-aie-talks-post-training-gemini-4-for-real-engineering-work-melvin-john)Talk notes · AI Engineer · Nov 18, 2026
  * [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](/briefs/2026-11-27-hf-papers-os-omni-benchmarking-generalist-computer-using-agents-on-lon)Paper, explained · Hugging Face · Nov 27, 2026



## Cite this page

the version of 2026-12-05

APACopy
    
    
    Han, R. (2026, December 5). A Field Guide to Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, Datadom. Frontier Foundry. https://www.ryanhan.ai/briefs/2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende

BibTeXCopy
    
    
    @misc{han2026-briefs-2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende,
      author       = {Han, Ryan},
      title        = {{A Field Guide to Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, Datadom}},
      howpublished = {Frontier Foundry},
      year         = {2026},
      month        = dec,
      url          = {https://www.ryanhan.ai/briefs/2026-12-05-aie-talks-a-field-guide-to-agent-shapes-from-long-horizon-to-open-ende}
    }

[Play the game](/)[Every concept](/concepts)[How to learn AI](/learn)[AI glossary](/glossary)[Comparisons](/compare)[Failure stories](/failures)[Open questions](/debates)[AI in numbers](/numbers)[Briefs: talks and papers](/briefs)[Knowledge graph](/graph)[AI Pulse: topic trends](/pulse)[The data: sources and quality](/data)[AI news](/news)[What is new](/new)[People](/people)[Labs and companies](/orgs)[Products](/products)[Models](/models)[About Ryan Han](/about)[Feed](/feed.xml)

Frontier Foundry: every big idea in AI, built as a machine you can break. Rebuilt every day from its sources.
