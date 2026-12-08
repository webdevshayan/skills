[![AI Engineer Summit](/_next/static/media/summit-white.3fc51a93.svg)](/worldsfair/2025)

[Schedule](/worldsfair/2025/schedule)[Workshops](/worldsfair/2025#workshops)

Quick Actions

[Code of Conduct](/conduct)[Volunteer](/nyc/2026/associates)[Jobs](/jobs)[FAQ](/faq)[Sponsor Inquiry](mailto:sponsorships@ai.engineer?subject=AIE%20World%27s%20Fair%202025%20Sponsor%20Inquiry)

Follow Us

[](https://x.com/aidotengineer)[](https://www.youtube.com/@aiDotEngineer)

[![AI Engineer Summit](/_next/static/media/summit-black.b2e3c71a.svg)](/worldsfair/2025)

[![AI Engineer](/aie-logo-wide.svg)](/)Search…`/`[Upcoming Events](/#upcoming-events)[Past Events](/#past-events)[Talks](/talks)[Data/MCP](/data)[Skills](/skills)[About](/about)

[Talks](/talks)[Speakers](/speakers)[Topics](/topics)[Organizations](/orgs)[Data/MCP/Skills](/data)

[CODE 2026](/code/2026)/[All reading editions](/code/2026/talks)

November 12, 2026Main stage3 min read

# Judgement is the last job

When building a prototype becomes cheap, it changes when a team can learn. Instead of spending most of its effort imagining the right interface before implementation, the team can make several versions, try them, and discover details it could not have reasoned out in advance.

Ishaan Dey**Google DeepMind** Software Engineer

[Watch "Judgement is the last job — source recording" on YouTube](https://www.youtube.com/watch?v=y9JtCCZP2MQ)Watch

Day 2 livestream · [6:08:26–6:21:54 on YouTube](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22106s). The player starts and stops at this session’s boundaries.

## Introduction

When building a prototype becomes cheap, it changes when a team can learn. Instead of spending most of its effort imagining the right interface before implementation, the team can make several versions, try them, and discover details it could not have reasoned out in advance.

Ishaan Dey sees that change in the work on **Antigravity**. But faster construction creates a temptation: accepting the first plausible thing because it already exists. The cost of producing an answer has fallen faster than the need to decide whether it is a good answer.

His talk uses product decisions inside an agent interface to make judgment less abstract. What should a more capable model allow the user to do? Which old constraints should disappear? And what should the interface leave out?

[6:11:09 ↗](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22269s)

## Build near the moving frontier

Dey first describes [scaling the product with model capability](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22269s). Earlier models needed fairly prescriptive coordination to work together. Better models allowed looser swarms and more ambitious tasks.

Adding more capability is the obvious response to better intelligence. The less obvious response is to remove a workflow that once compensated for its absence.

His example is queued instructions. In a turn-based assistant, a user asks for a small change, waits, and supplies the next piece. A queue can make sense when the model needs limited instructions delivered progressively. With long-running agents, asynchronous tasks, and external events, the same design may unnecessarily withhold intent from a system capable of deciding how to schedule it.

[![An Antigravity interface example shows a new instruction being supplied while the agent is already working.](/reading/code-2026/images/ishaan-dey-22470.jpg)](/reading/code-2026/images/ishaan-dey-22470.jpg)

_At[06:14:30](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22470s), Dey is reconsidering when intent reaches the agent, rather than simply adding another control to the old turn-based workflow._

Give the agent the intent now, and it may delegate it, postpone it until the current task ends, or reorganize the work. That is a product hypothesis grounded in greater capability, not permission to abandon all scheduling controls.

There is a window to aim for. Build only for yesterday's limitations and the interface becomes obsolete. Build for intelligence that does not yet exist and the experience can be visionary but unusable. Judgment includes deciding which assumptions the current model has actually outgrown.

[6:15:28 ↗](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22528s)

## Let users discover uses the product team did not plan

The [next lesson](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22528s) is extensibility. Dey contrasts manually drawing interfaces with asking agents to generate many visual directions, then choosing where to go deeper. The tool can look familiar while the work inside it changes substantially.

A platform can make room for that discovery instead of prescribing every use. He describes personal dashboards that collect feedback, team tools for collaborating on demos, and specialized scientific plugins. These are examples of users creating their own value through the interface.

The feedback can flow back into the core product. Dey says the agent-swarm work began as a plugin before becoming a more central capability. Extensibility is useful here as an exploration mechanism: it gives users a place to test workflows before the product team decides which ones should become standard.

That does not mean every customization deserves promotion. The product team still has to notice what works, understand why, and turn the useful pattern into something coherent for other users.

[6:17:35 ↗](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22655s)

## “Better” may mean showing less

At [06:17:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22655s), Dey turns to the agent manager itself. Ask an agent to improve an interface and it may add charts, colors, controls, and more detail about every action. Those additions can each sound reasonable while making the whole product harder to use.

For someone supervising several agents, the important information may be the latest meaningful state of each task, not a wall of tool calls. Simplifying the view can reduce cognitive load and make multitasking easier. More implementation is not necessarily more value.

This gives iteration a different purpose. Ship quickly enough to feel the result, but pause at each step to define what improvement means. Is the person making a decision faster? Understanding the state more clearly? Carrying less irrelevant information?

The conclusion is not to return to slow planning. Dey encourages trying more directions, then using the feedback to choose and deepen one. The fast first draft is the beginning of that process. Human judgment remains in deciding what deserves to survive the next iteration.

Full transcript 238 timestamped passages

Machine-generated source transcript; recognition errors remain. Timestamps and subtitles use the selected source recording’s clock, not clip-relative time. Section links use cited source moments; sections without a verified moment return to the talk start.

[6:08:26](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22106s)Hey, everyone. I'm Ishan, and I work on anti-gravity at Google DeepMind.

[6:08:32](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22112s)Today I'm going to talk about the future of building products,

[6:08:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22114s)what judgment looks like,

[6:08:36](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22116s)and some lessons that we've learned

[6:08:38](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22118s)from shipping antigravity at Google.

[6:08:44](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22124s)So, antigravity is a tool to get work done with agents,

[6:08:47](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22127s)and we're trying to make the best interface

[6:08:49](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22129s)for developers and knowledge workers

[6:08:51](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22131s)to do high-intelligence tasks.

[6:08:55](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22135s)The software engineering we used to know

[6:08:57](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22137s)has completely changed.

[6:08:59](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22139s)We can do things now

[6:09:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22140s)that we wouldn't have even dreamed of a year ago.

[6:09:04](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22144s)A sentence can turn into an operating system,

[6:09:06](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22146s)and my voice can create a AAA game.

[6:09:11](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22151s)So what's left for us?

[6:09:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22154s)The tools we use have changed.

[6:09:16](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22156s)We used to use the code editor.

[6:09:17](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22157s)It's been around for decades.

[6:09:19](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22159s)But now, every year, if not more often than that,

[6:09:22](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22162s)there's a new paradigm for how to do our work.

[6:09:25](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22165s)It redefines what our work even looks like.

[6:09:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22168s)And on the side of building products,

[6:09:31](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22171s)That's changed as well.

[6:09:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22174s)We used to spend a lot of time up front,

[6:09:37](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22177s)figuring out the right thing to make,

[6:09:40](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22180s)because building was expensive.

[6:09:42](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22182s)It took a lot of time, effort, and resources,

[6:09:43](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22183s)so we ideated more and invested more in that phase.

[6:09:47](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22187s)This is completely flipped,

[6:09:50](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22190s)where now you should still understand the problem

[6:09:52](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22192s)you're trying to solve and how to go about it,

[6:09:55](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22195s)but if you want to make something, it can exist just like that.

[6:10:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22200s)You can try it, feel it, get feedback, and understand the nuances that you might not have

[6:10:05](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22205s)realized about it before, and use that to inform how to move forward.

[6:10:09](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22209s)This is exciting, but it's also a little bit deceptive.

[6:10:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22214s)It's easier than ever to just turn our brains off and blindly accept what's made for us.

[6:10:19](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22219s)So if anything can be made by anyone, then it's more important than ever to know what

[6:10:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22224s)what the right thing to even make is.

[6:10:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22228s)Everyone knows their own definition for what taste or judgment looks like.

[6:10:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22234s)And I think that's OK.

[6:10:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22235s)That's good.

[6:10:36](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22236s)Because we all work in different ways, and we're all working towards different things.

[6:10:41](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22241s)But by the end of this talk, I'm hoping that I can help you form a little bit of a clearer

[6:10:45](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22245s)idea on what judgment in building products looks like to you.

[6:10:50](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22250s)I've gone from the scale of working at startups to now at Google DeepMind, where the scale

[6:10:54](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22254s)is, it feels pretty incredible.

[6:10:56](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22256s)We're making frontier models, and on the product side,

[6:10:59](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22259s)we're able to use this internal frontier

[6:11:02](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22262s)to build the interfaces that will use the next steps

[6:11:06](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22266s)everyone will see in intelligence.

[6:11:08](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22268s)We're very close to the research,

[6:11:10](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22270s)and we can experiment and iterate really fast

[6:11:12](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22272s)and ship to over 100,000 people inside Google.

[6:11:18](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22278s)These people at Google are using antigravity internally

[6:11:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22280s)in really ambitious and unique ways.

[6:11:22](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22282s)And this creates a really cool feedback loop where we can continue building and do awesome things.

[6:11:27](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22287s)I want to walk you through three big lessons that we've learned from this cycle.

[6:11:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22294s)So I think we've all seen this first pattern of the tools we use scaling up with intelligence.

[6:11:41](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22301s)We used to build products in a pretty relatively straightforward way.

[6:11:45](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22305s)We had to identify a problem, understand it deeply, and make something that people want with a clear target.

[6:11:51](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22311s)Now that target is moving.

[6:11:53](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22313s)The ceiling is going up for what's even possible to make.

[6:11:57](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22317s)And with that, the possible value that you can create

[6:12:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22320s)in the products that you build is changing as well.

[6:12:05](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22325s)So I'm always coming back to a few thoughts whenever I'm

[6:12:08](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22328s)working of what we can achieve now

[6:12:10](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22330s)and what's just past the edge of what we can achieve.

[6:12:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22334s)And we've seen this look like two main ways

[6:12:17](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22337s)building at DeepMind.

[6:12:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22340s)As our models got better earlier in the year, they got better at communicating with and

[6:12:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22344s)orchestrating each other, we created systems for teamwork to do more ambitious work.

[6:12:29](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22349s)We stepped up in intelligence to let users do more.

[6:12:32](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22352s)At the time, it was awesome.

[6:12:33](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22353s)You could create operating systems and really cool things we've never seen before, but it

[6:12:38](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22358s)was also pretty prescriptive because the models needed it at the time.

[6:12:41](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22361s)More recently, this has looked like our version of agent swarms.

[6:12:44](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22364s)You can actually try this now in anti-gravity.

[6:12:45](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22365s)But this has been creating a ton of value inside Google for us.

[6:12:50](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22370s)People can be more ambitious, there's more agents working together, and we're able to

[6:12:54](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22374s)relax the constraints to achieve more.

[6:12:58](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22378s)You can bet that with the next models coming out, we'll see even more cool patterns and

[6:13:03](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22383s)things we didn't expect.

[6:13:05](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22385s)But I think we all already kind of knew this.

[6:13:07](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22387s)We've been seeing this for the past few years.

[6:13:09](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22389s)All the tools we're using are just adding more and more new, cool ways to scale up with

[6:13:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22394s)intelligence.

[6:13:16](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22396s)But the second way I've seen evolving with intelligence look

[6:13:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22400s)is a little bit trickier, because being ambitious does not

[6:13:23](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22403s)always mean adding more.

[6:13:26](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22406s)Let's go back in time a little bit and walk together

[6:13:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22408s)through a decision in the product.

[6:13:32](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22412s)The way we used to use AI tools looked very much

[6:13:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22415s)like a structured turn-based format, like this.

[6:13:38](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22418s)I would ask for some small scoped change,

[6:13:40](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22420s)for example, editing a few files.

[6:13:42](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22422s)The model would do it, and then we'd

[6:13:43](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22423s)move on to the next thing, step by step.

[6:13:46](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22426s)It made sense at the time to be able to cue instructions

[6:13:50](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22430s)so the next things I wanted could be delivered to the model

[6:13:52](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22432s)one at a time.

[6:13:53](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22433s)They might not have been smart enough to get everything at once,

[6:13:56](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22436s)but it made sense to give it limited context progressively

[6:13:59](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22439s)it could get the work done bit by bit.

[6:14:03](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22443s)Fast forward to now.

[6:14:07](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22447s)There's a lot more going on.

[6:14:09](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22449s)Long running agents, asynchronous tasks,

[6:14:11](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22451s)external triggers, and everything else we're doing.

[6:14:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22454s)Things are looking more complicated,

[6:14:15](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22455s)and the agents are also smarter.

[6:14:17](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22457s)So maybe the decision we made in the past

[6:14:19](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22459s)might no longer be correct.

[6:14:21](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22461s)Maybe a better pattern looks like treating the agent more

[6:14:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22464s)as an entity that can make better decisions,

[6:14:25](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22465s)and giving it user intent immediately, just like this.

[6:14:30](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22470s)Maybe it'll choose to orchestrate to a bunch of worker agents,

[6:14:33](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22473s)or do the task after we're done the current task at hand.

[6:14:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22475s)It's smarter, so it can decide for itself.

[6:14:39](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22479s)The decision we made in the past can easily become obsolete as intelligence grows, and you need to challenge your prior assumptions.

[6:14:49](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22489s)If we separate the timeline of what we can achieve into three clear parts, if you build too far in the past, it'll be obsolete.

[6:14:56](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22496s)If you build too far for the future, it could be visionary but impractical.

[6:15:01](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22501s)It's important for us to ideate quickly and work towards building in the right time window

[6:15:07](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22507s)create the most value.

[6:15:08](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22508s)Challenge your past assumptions and rebuild your foundations to create good systems that

[6:15:12](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22512s)scale with intelligence.

[6:15:16](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22516s)With these foundations, we've seen another really awesome pattern evolve or come out

[6:15:21](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22521s)at Google where we see the value in creating a platform for ambition.

[6:15:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22528s)So, something like this might sound familiar.

[6:15:31](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22531s)I used to use design tools in a very manual way.

[6:15:33](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22533s)I'd create frames, build user interfaces manually,

[6:15:37](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22537s)and create things by hand.

[6:15:39](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22539s)And the tool, if we look at how it changed from before to now,

[6:15:44](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22544s)it looks pretty similar, but the way I use it has completely flipped.

[6:15:47](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22547s)Maybe now agents are creating hundreds of visualizations

[6:15:49](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22549s)for me to go over very broadly before I go deeper into something.

[6:15:56](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22556s)building software now doesn't always look like giving the user value in a very clear and

[6:16:01](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22561s)deterministic way users can create their own leverage and make room for their own ambition

[6:16:06](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22566s)let me walk you through how this has looked for us in our product there's a lot of room for

[6:16:12](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22572s)extensibility people can build specialized tools that work for them and this can often end up

[6:16:18](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22578s)leading back into the product.

[6:16:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22580s)I'll show you some examples.

[6:16:22](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22582s)Personal software can come up where I can make a dashboard

[6:16:25](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22585s)where agents will scan across feedback channels and bug

[6:16:29](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22589s)fixes to show me all this information in a way that just

[6:16:32](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22592s)I like.

[6:16:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22594s)Maybe it'll look like software for my team, where designers

[6:16:38](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22598s)can create the tool that works just for them, where they can

[6:16:41](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22601s)collaborate visually on demos.

[6:16:44](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22604s)This can also branch out even more.

[6:16:45](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22605s)The science team at Google is doing some awesome things

[6:16:47](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22607s)with their science plugins.

[6:16:50](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22610s)We're creating this platform for ambition

[6:16:51](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22611s)for a wide range of users to create their own value

[6:16:53](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22613s)and create their own leverage.

[6:16:55](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22615s)And this can actually feed back into the product

[6:16:57](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22617s)you're making at its core.

[6:17:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22620s)The agent swarm example I mentioned earlier

[6:17:02](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22622s)actually started as a plugin through our extensibility system.

[6:17:06](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22626s)It's created a ton of value internally for us at Google.

[6:17:09](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22629s)And by giving the users surface area

[6:17:12](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22632s)to explore and create value for themselves,

[6:17:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22634s)we were able to learn from it and iterate in the product

[6:17:17](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22637s)to make the core better.

[6:17:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22640s)Let your users be ambitious

[6:17:22](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22642s)and watch it feedback into your product

[6:17:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22644s)to create more value for everyone.

[6:17:29](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22649s)The last principle I want to go over

[6:17:30](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22650s)kind of applies to all of this.

[6:17:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22655s)There's a lot of great talks at this conference

[6:17:37](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22657s)about software factories.

[6:17:39](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22659s)You know, it's really exciting.

[6:17:40](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22660s)We can give our agents ways to build more,

[6:17:43](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22663s)verify more reliably, and ship faster.

[6:17:46](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22666s)It's exciting.

[6:17:47](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22667s)But if all the parts of what software engineering used to look like get abstracted away,

[6:17:52](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22672s)then how do we define what the remaining value in our human judgment is?

[6:17:58](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22678s)I'll argue that human judgment is more important than ever.

[6:18:01](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22681s)If I ask an agent to, say, make this slide better,

[6:18:05](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22685s)maybe it'll add some visualizations and a bunch of dashboards and cool colors and everything.

[6:18:09](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22689s)Maybe it'll rewrite the whole slideshow in Rust.

[6:18:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22694s)So it'll solve every problem, but does every problem need to be solved?

[6:18:20](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22700s)Take, for instance, what the agent manager looked like around a year ago when Antigravity

[6:18:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22704s)first launched.

[6:18:27](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22707s)If we want to make it better to an agent, that might look like adding a lot more detail.

[6:18:32](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22712s)Ship everything.

[6:18:34](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22714s)Add more detail into every single step the agent is taking and give the user knobs for

[6:18:38](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22718s)everything.

[6:18:40](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22720s)It might be better in some ways.

[6:18:44](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22724s)But it's easy to blindly accept the first thing that we're given.

[6:18:48](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22728s)What does better even mean to us?

[6:18:49](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22729s)If we're trying to make a better agent-manager interface,

[6:18:52](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22732s)maybe that looks a little bit different.

[6:18:55](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22735s)Maybe we need to ship fast,

[6:18:57](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22737s)but understand at each step of the iteration process

[6:19:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22740s)what better actually means to us and what the next direction is.

[6:19:04](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22744s)Let's start here.

[6:19:08](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22748s)Better might mean simplifying the interface,

[6:19:11](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22751s)only showing the user exactly what the latest thing the agent

[6:19:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22754s)is doing semantically.

[6:19:15](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22755s)So they're not shown a wall of text and tool calls.

[6:19:18](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22758s)That might not actually matter.

[6:19:19](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22759s)Maybe it looks like simplifying the whole interface

[6:19:22](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22762s)to give the user less cognitive load

[6:19:25](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22765s)so that they can multitask easier

[6:19:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22768s)and be able to achieve more in a different way.

[6:19:35](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22775s)So this kind of brings us closer to what antigravity looks like today.

[6:19:40](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22780s)All these steps along the process have brought us closer to what good means.

[6:19:46](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22786s)And we're making a lot of improvements fast, so I'm excited for you all to see it.

[6:19:51](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22791s)Now's the time to try many things.

[6:19:54](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22794s)Be ambitious.

[6:19:55](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22795s)It's more exciting than ever, and it'll actually get more exciting as the models get better.

[6:20:03](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22803s)Try many directions, but take a moment to think. Use your human judgment. Just because

[6:20:08](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22808s)you're finished creating something first, which can be done in an instant, it doesn't

[6:20:12](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22812s)actually mean you're done. Think about what you're actually trying to achieve and how

[6:20:17](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22817s)the thing you're making feels. Iterate quickly, identify many directions you can go in and

[6:20:24](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22824s)try them, but arrive at the right thing and go deep into that.

[6:20:30](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22830s)So make time to think, make room to think, and use your human judgment.

[6:20:36](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22836s)To summarize, some of the lessons we've learned involve scaling up with intelligence, which

[6:20:42](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22842s)doesn't always mean adding more.

[6:20:43](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22843s)It could mean rebuilding your foundations.

[6:20:46](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22846s)Take these foundations and enable your users to be ambitious in new ways you might not

[6:20:49](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22849s)have expected before.

[6:20:51](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22851s)And at the end of all this, when we're shipping faster and faster, make room to think and protect

[6:20:56](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22856s)the human side of software engineering.

[6:21:00](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22860s)At Google, this has led to some awesome things by creating a platform for ambition.

[6:21:04](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22864s)Improvements to YouTube, better video decoders, and memory optimizations.

[6:21:11](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22871s)As for DeepMind and anti-gravity, it's a more exciting time than ever, with new models coming

[6:21:14](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22874s)out.

[6:21:16](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22876s)And on the product side, we're also moving quicker than ever.

[6:21:19](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22879s)These are just some of the future launches we've announced in the last two weeks.

[6:21:28](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22888s)And we're continuing to use the principles we've covered today to work on the future

[6:21:31](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22891s)of interfaces for higher intelligence.

[6:21:33](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22893s)I'm excited for you all to see it, and I'll leave you with this.

[6:21:37](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22897s)This new age of software engineering is actually worth celebrating.

[6:21:41](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22901s)Agents might be doing more and more, but it's also more important than ever to solve real

[6:21:45](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22905s)problems and use good product thinking.

[6:21:48](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22908s)Protect your judgment and build things that people want.

[6:21:52](https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=22912s)Thank you.

[Download transcript](/api/code/reading-download/transcripts/ishaan-dey.md)[Download subtitles](/api/code/reading-download/transcripts/ishaan-dey.srt)

[← Previous sessionGreen Pull Requests Can Still Break the Trunk](/code/2026/talks/online-uber-merging)[Next session →Brownfield factories keep the promises you already made](/code/2026/talks/justin-mccarthy)

In this edition

  1. Introduction
  2. Build near the moving frontier
  3. Let users discover uses the product team did not plan
  4. “Better” may mean showing less

Transcript & downloads ↓

Conferences

[AI Engineer Europe 2027](/europe/2027)[AI Engineer Miami 2027](/miami/2027)[AI Engineer Code 2026](/code/2026)[AI Engineer Europe 2026](/europe/2026)[AI Engineer Miami 2026](/miami/2026)[AI Engineer NYC 2026](/nyc/2026)[AI Engineer Paris 2026](/paris/2026)[AI Engineer Shanghai 2026](/shanghai/2026)[AI Engineer Singapore 2026](/singapore/2026)[AI Engineer World's Fair 2026](/worldsfair/2026)[AI Engineer Code 2025](/code/2025)[AI Engineer Paris 2025](/paris/2025)[AI Engineer Summit 2025](/summit/2025)[AI Engineer World's Fair 2025](/worldsfair/2025)[AI Engineer World's Fair 2024](/worldsfair/2024)[AI Engineer Summit 2023](/summit/2023)

![AI Engineer](/aie-logo-wide.svg)

[GitHub](https://github.com/aiDotEngineer)[Twitter](https://twitter.com/aidotengineer)[LinkedIn](https://www.linkedin.com/company/aidotengineer/)[YouTube](https://www.youtube.com/@aiDotEngineer)[Code of Conduct](/conduct)[Privacy](/privacy)[Terms of Service](/tos)

© 2026 AI Engineer
