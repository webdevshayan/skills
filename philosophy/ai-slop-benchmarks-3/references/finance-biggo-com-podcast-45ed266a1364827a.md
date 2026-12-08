[](/)

Ask AI[News](/topics/Latest)

[Markets](/market)

[Earnings Calls](/earnings-call)[Calendar](/calendar)

[Watchlist](/watchlist)

[Podcasts](/podcast)[Influencers](/influencer)

Earnings CallsCalendarWatchlistPodcastsInfluencersMore

Ask AI[News](/topics/Latest)

[Watchlist](/watchlist)[Holdings](/stocklist)[Markets](/market)[Earnings Calls](/earnings-call)[Calendar](/calendar)[Podcasts](/podcast)[Influencers](/influencer)

All Podcasts

![](https://img.youtube.com/vi/JNcLmpm7Gds/hqdefault.jpg)

[Judgement Is the Last Job — Ishaan Dey, Google DeepMind](https://www.youtube.com/watch?v=JNcLmpm7Gds)

GuestIshaan Dey

3 days ago00:13:41en

![](/images/img_default_profile@2x.png)[AI Engineer](/podcast?source=AI%20Engineer)

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Listen on SourceTimestamp · 11

## Key Takeaways

Google DeepMind's Ishaan Dey argues that as AI makes prototyping instant, product success now hinges on human judgment—defining what "better" means and building extensibility users can leverage.

## Summary

Ishaan Dey, a product lead on Anti-Gravity at Google DeepMind, argues that as AI agents make software cheap to build, the scarce resource shifts from execution to human judgment about what is worth building. The talk spends most of its 13 minutes on three lessons from shipping Anti-Gravity internally at Google — scaling with intelligence without just adding features, rebuilding foundations as models improve, and turning the product into a platform for user ambition — with the "judgment is the last job" theme concentrated in the final third.

Dey speaks from an unusual vantage point: he works close to frontier model research at DeepMind and ships Anti-Gravity to more than 100,000 people inside Google, giving him a fast internal feedback loop between research, product, and real usage. The reader should walk away with a concrete product framework (build in the right time window, let extensibility feed back into the core, protect human taste) and a set of named examples — agent swarms, science plugins, a redesigned agent manager — that illustrate how DeepMind is applying it.

## Building is now cheap, so deciding what to build is the bottleneck

Dey's core claim is that the economics of product development have flipped. Previously teams spent heavily upfront on ideation because building was expensive in time, effort, and resources; now "if you want to make something, it can exist just like that." A sentence can turn into an operating system and a voice prompt can create a AAA game, he says. The consequence he draws is that understanding the problem still matters, but the value has moved to knowing "what the right thing to even make is."

He frames this as a risk as much as an opportunity: it is easier than ever "to just turn our brains off and blindly accept what's made for us." His stated goal for the talk is modest — not to define taste or judgment for the audience, but to help each listener form "a little bit of a clearer idea on what judgment and building products looks like to you," since he says everyone's definition legitimately differs.

The tooling layer reflects the same shift. The code editor dominated for decades, but Dey says a new paradigm for doing the work now arrives every year or more often, and each one "redefines what our work even looks like."

## Scale with intelligence by rebuilding foundations, not just adding features

Dey describes two ways products have evolved alongside better models, and argues the second is harder and more important. The first is straightforward capability scaling: as models got better at communicating with and orchestrating each other earlier in the year, DeepMind built systems for teamwork so users could do more ambitious work. That produced operating systems and other outputs "we've never seen before," but Dey concedes the interfaces were "pretty prescriptive because the models needed it at the time." More recently this has taken the form of agent swarms, which he says are available now in Anti-Gravity and have created significant internal value by letting users be more ambitious with more agents working together and fewer constraints.

The second pattern is subtler: being ambitious "does not always mean adding more." He walks through a concrete product decision — the shift from turn-based AI interaction to long-running, asynchronous agents. In the older model, a user asked for a small scoped change such as editing a few files, the model did it, and the user queued the next instruction. Queuing made sense because models weren't smart enough to take everything at once, and progressive context-limiting made sense because work had to proceed bit by bit. With smarter agents, Dey argues that same design may now be wrong: the better pattern may be to treat the agent as an entity that receives user intent immediately and decides for itself whether to orchestrate worker agents or defer the task until the current one finishes.

Era| Interaction pattern| Why it made sense then| Why it may be obsolete now  
---|---|---|---  
Earlier models| Turn-based, queued instructions, small scoped edits| Models couldn't handle everything at once; limited context was necessary| Smarter models can take full intent and self-orchestrate  
Current models| Long-running, asynchronous agents, external triggers| —| Prior UI decisions built for weaker models become constraints  
  
He turns this into a timing framework: split the timeline of what is achievable into three parts. Build too far in the past and the product is obsolete; build too far in the future and it may be visionary but impractical. The goal is to "ideate quickly and work towards building in the right time window," and to "challenge your past assumptions and rebuild your foundations to create good systems that scale with intelligence."

## A platform for user ambition feeds improvements back into the core product

Dey's third lesson is that Anti-Gravity's extensibility has become a source of product discovery. Users build specialized tools for themselves, and those tools often lead back into the product. He gives three tiers of examples:

  * **Personal software:** a dashboard where agents scan feedback channels and bug fixes and present the information in a layout tuned to one person's preferences.
  * **Team software:** designers building a tool for visual collaboration on demos that works just for their team.
  * **Domain plugins:** the science team at Google building science plugins.



The strongest evidence he offers is that the agent swarm feature "actually started as a plugin through our extensibility system" before becoming a core capability with "a ton of value internally for us at Google." His conclusion: give users surface area to explore and create value for themselves, learn from what they build, and iterate the core accordingly — "let your users be ambitious and watch it feedback into your product."

He also notes how the same tool can change character without changing shape. Design tools look "pretty similar" before and after, but his usage flipped: instead of manually creating frames and building interfaces by hand, agents now generate hundreds of visualizations for him to scan broadly before going deep. Building software, he argues, no longer always means delivering value "in a very clear and deterministic way" — users can create their own leverage.

## Human judgment is the scarce input once agents can ship anything

Dey directly addresses the software-factory framing popular at the conference: agents that build more, verify more reliably, and ship faster are exciting, but if every part of traditional software engineering gets abstracted away, "how do we define what the remaining value in our human judgment is?" His answer is that human judgment matters more than ever.

His illustration is deliberately absurd. Ask an agent to make a slide better and it may add visualizations, dashboards, and colors — or "rewrite the whole slideshow in Rust." It will solve every problem, but "does every problem need to be solved?" The same logic applies to the agent manager interface. An agent asked to improve it might add detail to every step and expose a knob for everything — better in some ways, but the result of blindly accepting the first output.

Dey's alternative is to define what "better" means at each iteration step. For the agent manager, that meant simplifying the interface to show only the latest thing the agent is doing semantically, so users aren't shown "a wall of text and tool calls that might not actually matter," and reducing cognitive load so users can multitask. Those steps, he says, brought the product closer to what Anti-Gravity looks like today, with more improvements coming.

> "Just because you're finished creating something first, which can be done in an instant, it doesn't actually mean you're done."

His prescription: try many directions quickly, but "make time to think, make room to think, and use your human judgment," then go deep on the right thing.

## DeepMind's internal results and what to watch next

Dey closes with outcomes he attributes to these principles inside Google: a platform for ambition, improvements to YouTube, better video decoders, and memory optimizations. He says Anti-Gravity is shipping faster than ever, with multiple feature launches announced in the two weeks before the talk, and that new models are coming. He frames the moment as worth celebrating — agents doing more, but "more important than ever to solve real problems and use good product thinking."

The unresolved tension in the talk is that Dey asserts judgment is the last human job without specifying how it is taught, measured, or preserved at scale. His own examples show the mechanism working at DeepMind, where researchers sit close to the product and 100,000 internal users generate fast feedback, but he does not say how a team without that proximity replicates it. The claim that agent swarms emerged from a user-built plugin is the most concrete evidence in the episode that the platform-for-ambition strategy pays off, and it is the thread worth tracking as the next model generation lands.

## Related Companies

[GOOGL0.85%](/quote/GOOGL)

## Business Highlights

  * Anti-Gravity's extensibility system lets users build personal and team-specific tools, and those plugins can feed back into the core product — the agent swarm feature reportedly started as a plugin. This turns user ambition into a product development channel.
  * Product decisions like queued instructions and progressive context were right for earlier, less capable models but become obsolete as intelligence grows; teams should rebuild foundations rather than keep adding features.
  * Anti-Gravity's extensibility/plugin system lets users build their own tools, and those user-built plugins feed back into the core product — the agent swarm feature itself originated as a plugin. This turns user ambition into an R&D channel.
  * Rather than exposing every agent step and knob, the team chose to simplify the agent manager interface to reduce cognitive load and show only semantically relevant progress — a deliberate decision that "better" can mean less, not more.



## Key Quotes

> If anything can be made by anyone, then it's more important than ever to know what the right thing to even make is.
> 
> Ishaan DeyCaptures the core thesis that cheap building shifts value from execution to judgment.

> Just because you're finished creating something first, which can be done in an instant, it doesn't actually mean you're done.
> 
> Ishaan DeyA contrarian point against speed-obsessed shipping culture in the agent era.

> If you build too far in the past, it'll be obsolete. If you build too far for the future, it could be visionary but impractical.
> 
> Ishaan DeyFrames product timing as a window that shifts as model intelligence grows.

> If all the parts of what software engineering used to look like get abstracted away, then how do we define what the remaining value in our human judgment is? I'll argue that human judgment is more important than ever.
> 
> Ishaan DeyContrarian counterpoint to the software-factory narrative: abstraction raises, not lowers, the value of judgment.

## Topics

[Future of software engineering](/podcast?q=Future%20of%20software%20engineering)[AI agents and agent swarms](/podcast?q=AI%20agents%20and%20agent%20swarms)[Product judgment and taste](/podcast?q=Product%20judgment%20and%20taste)[Scaling with intelligence](/podcast?q=Scaling%20with%20intelligence)[Rebuilding foundations for agents](/podcast?q=Rebuilding%20foundations%20for%20agents)[Platform for user ambition](/podcast?q=Platform%20for%20user%20ambition)[Human judgment in AI era](/podcast?q=Human%20judgment%20in%20AI%20era)[Rapid iteration and prototyping](/podcast?q=Rapid%20iteration%20and%20prototyping)[Agent manager interface design](/podcast?q=Agent%20manager%20interface%20design)

## Related News

[Google DeepMind's Ishaan Dey Says Judgment Is the Last Job as AI Makes Building Free3 days ago](/news/45ed266a1364827a)

‌  
‌  
‌  
‌  
‌  


## Related Episodes

[MTSStop Sending Walls of Unread AI Slop | Dex HorthyDex Horthy, founder of Human Layer (recently acquired by Factory), argues that AI should make work better rather than merely easier, and that sending unread AI-generated output to colleagues is a form of disrespect. The episode's headline topic — the "No AI Slop" manifesto — occupies roughly the firNo AI Slop manifestoAI-generated code reviewHuman Layer acquisition by FactoryFounder acquisition adviceJunior engineer skill developmentAI coding workflowsUnderstanding over speedKeeping up with AI toolsTech debt and future models21 days ago00:30:05en](/podcast/d922b0fc994bc5bb)[MTSSoftware Engineering Is Collapsing Into Agents | Christine YenChristine Yen, co-founder and CEO of Honeycomb, argues that the hardest new engineering skill is turning the implicit intuition in human heads into explicit instructions that agents can act on while no one is watching. The conversation, recorded at the ClickHouse booth at AWS re:Invent, spends most Observability platformsAgentic AI workflowsImplicit knowledge to explicitAgent swarms collaborationAI SRE and incidentsSoftware development lifecycleGoal agents automationDebugging as team sportDefensible career skills14 hours ago00:16:49en](/podcast/31d0392b9e62b6bf)[Bloomberg BusinessweekNeed 'Human Judgement' to Asses AI, Says Ayanna Howard Spelman College PresidentAyanna Howard, president of Spelman College and a former JPL roboticist, argues the AI debate is aimed at the wrong horizon: apocalyptic job-loss and "end of humanity" scenarios dominate, while the near-term harms of profit-driven deployment go unaddressed. Across roughly ten minutes with Bloomberg AI regulation and oversightNear-term AI risksCorporate profit vs. ethicsAI safety and competitionPublic understanding of AIHuman judgment and autonomySpace exploration commercializationData centers in space4 days ago00:10:08en](/podcast/adb9ceee8babf819)

[AI EngineerYour AI Isn't the Advantage. Your Judgment Is - Sid PednekarSid Pednekar, an AI, technology and data executive in asset management, argues that cheap intelligence has made human judgment the scarce resource, and that the firms winning with AI are the ones that spend that judgment on the right problems rather than adding copilots to existing workflows. The taAI competitive advantageDesigning the right problemBuilding shared capabilitiesCompounding AI advantageWorkflow redesign with AIJudgment as scarce resourceEnterprise AI adoptionAI agents in enterpriseCore infrastructure modernizationHigh-value use case investmentlast month00:18:06en](/podcast/e2e62c9157a7abba)[AI EngineerAI Writes the Code. So What's Left for Engineers? - Laurie Voss, Arize AILaurie Voss, Head of Developer Relations at Arize AI and co-founder of npm Inc., argues that AI agents have made writing code nearly free, and that the bottleneck this creates will keep moving until it lands on a job he calls the "product engineer" — someone who finds out what people need, defines wRise of product engineersAI coding agentsCode review bottleneckTheory of constraintsJunior developer employment collapseDefining what good meansAutomated code review toolsTraining next-generation engineersSpecs, rubrics, and evalsFuture of software developmentlast month00:27:03en](/podcast/02b1fb3d7033e3e7)[Every (AI & I)AI Solved Consensus. Here’s What’s LeftDan Shipper, co-founder and CEO of Every, argues that AI capability benchmarks measure the wrong thing: once a model's default output is available to everyone, the value shifts to the perspective and responsibility a specific person brings to the model. His evidence is a single week in which he analFuture of human workAggregate vs intimate forecastingAI benchmarks and capabilityAllocation economyHuman perspective and responsibilityAI agents and automationTeam value in AI eraCustomer survey analysisModel ranking limitations27 days ago00:26:40en](/podcast/e6d704d7a300ecf2)

[a16zOpenAI CEO on The Singularity with Ben Horowitz and Erik TorenbergSam Altman, OpenAI's CEO, says the industry is "on the eve of the singularity" and that his confidence interval on "pushing the button on full RSI and nothing goes wrong for people" is not high — a striking admission from a self-described "natural born tech accelerationist." The episode is mostly a Post-quantum encryptionAI singularity timelineRecursive self-improvement risksAI math breakthroughsAgent swarms scalingAI compute power lawsRobotics ChatGPT momentAI economic impactAI public sentimentRenaissance vs Industrial Revolution2 days ago00:46:17en](/podcast/08b91239f13a7208)[Goldman Sachs: ExchangesHow AI Is Reshaping the Workplace at Goldman SachsMarco Argenti, Goldman Sachs' chief information officer, argues that AI is best understood as "the ultimate compression algorithm of time," collapsing the distance between idea and execution and reshaping how the firm hires, trains, and manages people. The conversation, hosted by Allison Nathan and AI workforce impactDeveloper role transformationAI apprenticeship modelTalent hiring criteriaAI agent managementCulture and AI alignmentContinuous learningProductivity compressionHuman accountability6 days ago00:28:38en](/podcast/14173d9b35b43e46)[AI EngineerExecution Is Free. How Ambitious Are You? — Jason Liu, OpenAIJason Liu, a member of OpenAI's developer experience team, argues that once AI makes execution cheap, ambition becomes a matter of ownership, taste, and curiosity rather than token volume. The talk spends most of its 19 minutes on three fears — that AI produces slop, that it erodes critical thinkingAI and developer ambitionOwning AI-generated workAI slop and self-erasureDeveloping taste and judgmentGenerator-discriminator gapCross-disciplinary curiosityAI replacing developersLearning new creative fieldsInspiring next generation11 days ago00:19:10en](/podcast/190fb7bf21ecdad6)

[AI EngineerContainment Is Lying to You: Measuring AI Agents Like Employees — Druid AIA conversational AI vendor has published a six-pillar, 26-component scoring framework for judging whether a deployed AI agent is actually effective — and its central demonstration is a counterintuitive one: the agent with the highest containment rate (96%, only 4% escalated to humans) loses to the aAI agent evaluation frameworkContainment and escalation metricsGovernance and risk complianceAgent mandate and boundariesBusiness ROI of AI agentsAgent drift monitoringHuman-AI collaborationIndustry AI adoption benchmarksIntern analogy for agentsPlatform and skill orchestration2 months ago00:21:45en](/podcast/80545e9c7805f17a)[AI EngineerIf Your AI Scores 100%, Your Eval Is Wrong - Ramakrishnan Lokanathan, eslams.comRamakrishnan Lokanathan, an AI safety researcher at Lawrence Berkeley Lab and red-teamer for the Nemotron 3 models, argues that evals for high-stakes AI applications fail mainly because teams overcomplicate them, and that a single benchmark score is never a measure of a system's ability. Most of theEvals for AI systemsHigh-stakes AI applicationsHolistic evaluation systemsAgentic workflow testingAI playing gamesRegression testing failuresCustomer feedback loopsBenchmark limitationsAdversarial testinglast month00:18:39en](/podcast/07e099e20d4e2ce7)[AI Engineer当我们什么都能做，还知道自己想做什么吗？When We Can Do Anything, Do We Still Know What We Want? — Ryo Lu, ex-CursorRyo Lu, a designer and founding engineer at Cursor, argues that AI tools powerful enough to build almost anything risk eroding the judgment people need to know what they actually want to build. His talk, delivered at AI Engineer Shanghai, spends most of its time on that question — how tools should bAI and creative identityTools shaping judgmentService counter vs workbenchForming personal preferencesCollaboration and disagreementFinding meaning through makingAI and self-worthHuman connection vs efficiencylast month00:23:00en](/podcast/a82a5212aa191203)

All Podcasts

![](https://img.youtube.com/vi/JNcLmpm7Gds/hqdefault.jpg)

# [Judgement Is the Last Job — Ishaan Dey, Google DeepMind](https://www.youtube.com/watch?v=JNcLmpm7Gds)

GuestIshaan Dey

3 days ago00:13:41en

![](/images/img_default_profile@2x.png)[AI Engineer](/podcast?source=AI%20Engineer)

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

## Key Takeaways

Google DeepMind's Ishaan Dey argues that as AI makes prototyping instant, product success now hinges on human judgment—defining what "better" means and building extensibility users can leverage.

## Summary

Ishaan Dey, a product lead on Anti-Gravity at Google DeepMind, argues that as AI agents make software cheap to build, the scarce resource shifts from execution to human judgment about what is worth building. The talk spends most of its 13 minutes on three lessons from shipping Anti-Gravity internally at Google — scaling with intelligence without just adding features, rebuilding foundations as models improve, and turning the product into a platform for user ambition — with the "judgment is the last job" theme concentrated in the final third.

Dey speaks from an unusual vantage point: he works close to frontier model research at DeepMind and ships Anti-Gravity to more than 100,000 people inside Google, giving him a fast internal feedback loop between research, product, and real usage. The reader should walk away with a concrete product framework (build in the right time window, let extensibility feed back into the core, protect human taste) and a set of named examples — agent swarms, science plugins, a redesigned agent manager — that illustrate how DeepMind is applying it.

## Building is now cheap, so deciding what to build is the bottleneck

Dey's core claim is that the economics of product development have flipped. Previously teams spent heavily upfront on ideation because building was expensive in time, effort, and resources; now "if you want to make something, it can exist just like that." A sentence can turn into an operating system and a voice prompt can create a AAA game, he says. The consequence he draws is that understanding the problem still matters, but the value has moved to knowing "what the right thing to even make is."

He frames this as a risk as much as an opportunity: it is easier than ever "to just turn our brains off and blindly accept what's made for us." His stated goal for the talk is modest — not to define taste or judgment for the audience, but to help each listener form "a little bit of a clearer idea on what judgment and building products looks like to you," since he says everyone's definition legitimately differs.

The tooling layer reflects the same shift. The code editor dominated for decades, but Dey says a new paradigm for doing the work now arrives every year or more often, and each one "redefines what our work even looks like."

## Scale with intelligence by rebuilding foundations, not just adding features

Dey describes two ways products have evolved alongside better models, and argues the second is harder and more important. The first is straightforward capability scaling: as models got better at communicating with and orchestrating each other earlier in the year, DeepMind built systems for teamwork so users could do more ambitious work. That produced operating systems and other outputs "we've never seen before," but Dey concedes the interfaces were "pretty prescriptive because the models needed it at the time." More recently this has taken the form of agent swarms, which he says are available now in Anti-Gravity and have created significant internal value by letting users be more ambitious with more agents working together and fewer constraints.

The second pattern is subtler: being ambitious "does not always mean adding more." He walks through a concrete product decision — the shift from turn-based AI interaction to long-running, asynchronous agents. In the older model, a user asked for a small scoped change such as editing a few files, the model did it, and the user queued the next instruction. Queuing made sense because models weren't smart enough to take everything at once, and progressive context-limiting made sense because work had to proceed bit by bit. With smarter agents, Dey argues that same design may now be wrong: the better pattern may be to treat the agent as an entity that receives user intent immediately and decides for itself whether to orchestrate worker agents or defer the task until the current one finishes.

Era| Interaction pattern| Why it made sense then| Why it may be obsolete now  
---|---|---|---  
Earlier models| Turn-based, queued instructions, small scoped edits| Models couldn't handle everything at once; limited context was necessary| Smarter models can take full intent and self-orchestrate  
Current models| Long-running, asynchronous agents, external triggers| —| Prior UI decisions built for weaker models become constraints  
  
He turns this into a timing framework: split the timeline of what is achievable into three parts. Build too far in the past and the product is obsolete; build too far in the future and it may be visionary but impractical. The goal is to "ideate quickly and work towards building in the right time window," and to "challenge your past assumptions and rebuild your foundations to create good systems that scale with intelligence."

## A platform for user ambition feeds improvements back into the core product

Dey's third lesson is that Anti-Gravity's extensibility has become a source of product discovery. Users build specialized tools for themselves, and those tools often lead back into the product. He gives three tiers of examples:

  * **Personal software:** a dashboard where agents scan feedback channels and bug fixes and present the information in a layout tuned to one person's preferences.
  * **Team software:** designers building a tool for visual collaboration on demos that works just for their team.
  * **Domain plugins:** the science team at Google building science plugins.



The strongest evidence he offers is that the agent swarm feature "actually started as a plugin through our extensibility system" before becoming a core capability with "a ton of value internally for us at Google." His conclusion: give users surface area to explore and create value for themselves, learn from what they build, and iterate the core accordingly — "let your users be ambitious and watch it feedback into your product."

He also notes how the same tool can change character without changing shape. Design tools look "pretty similar" before and after, but his usage flipped: instead of manually creating frames and building interfaces by hand, agents now generate hundreds of visualizations for him to scan broadly before going deep. Building software, he argues, no longer always means delivering value "in a very clear and deterministic way" — users can create their own leverage.

## Human judgment is the scarce input once agents can ship anything

Dey directly addresses the software-factory framing popular at the conference: agents that build more, verify more reliably, and ship faster are exciting, but if every part of traditional software engineering gets abstracted away, "how do we define what the remaining value in our human judgment is?" His answer is that human judgment matters more than ever.

His illustration is deliberately absurd. Ask an agent to make a slide better and it may add visualizations, dashboards, and colors — or "rewrite the whole slideshow in Rust." It will solve every problem, but "does every problem need to be solved?" The same logic applies to the agent manager interface. An agent asked to improve it might add detail to every step and expose a knob for everything — better in some ways, but the result of blindly accepting the first output.

Dey's alternative is to define what "better" means at each iteration step. For the agent manager, that meant simplifying the interface to show only the latest thing the agent is doing semantically, so users aren't shown "a wall of text and tool calls that might not actually matter," and reducing cognitive load so users can multitask. Those steps, he says, brought the product closer to what Anti-Gravity looks like today, with more improvements coming.

> "Just because you're finished creating something first, which can be done in an instant, it doesn't actually mean you're done."

His prescription: try many directions quickly, but "make time to think, make room to think, and use your human judgment," then go deep on the right thing.

## DeepMind's internal results and what to watch next

Dey closes with outcomes he attributes to these principles inside Google: a platform for ambition, improvements to YouTube, better video decoders, and memory optimizations. He says Anti-Gravity is shipping faster than ever, with multiple feature launches announced in the two weeks before the talk, and that new models are coming. He frames the moment as worth celebrating — agents doing more, but "more important than ever to solve real problems and use good product thinking."

The unresolved tension in the talk is that Dey asserts judgment is the last human job without specifying how it is taught, measured, or preserved at scale. His own examples show the mechanism working at DeepMind, where researchers sit close to the product and 100,000 internal users generate fast feedback, but he does not say how a team without that proximity replicates it. The claim that agent swarms emerged from a user-built plugin is the most concrete evidence in the episode that the platform-for-ambition strategy pays off, and it is the thread worth tracking as the next model generation lands.

## Business Highlights

  * Anti-Gravity's extensibility system lets users build personal and team-specific tools, and those plugins can feed back into the core product — the agent swarm feature reportedly started as a plugin. This turns user ambition into a product development channel.
  * Product decisions like queued instructions and progressive context were right for earlier, less capable models but become obsolete as intelligence grows; teams should rebuild foundations rather than keep adding features.
  * Anti-Gravity's extensibility/plugin system lets users build their own tools, and those user-built plugins feed back into the core product — the agent swarm feature itself originated as a plugin. This turns user ambition into an R&D channel.
  * Rather than exposing every agent step and knob, the team chose to simplify the agent manager interface to reduce cognitive load and show only semantically relevant progress — a deliberate decision that "better" can mean less, not more.



## Key Quotes

> If anything can be made by anyone, then it's more important than ever to know what the right thing to even make is.
> 
> Ishaan DeyCaptures the core thesis that cheap building shifts value from execution to judgment.

> Just because you're finished creating something first, which can be done in an instant, it doesn't actually mean you're done.
> 
> Ishaan DeyA contrarian point against speed-obsessed shipping culture in the agent era.

> If you build too far in the past, it'll be obsolete. If you build too far for the future, it could be visionary but impractical.
> 
> Ishaan DeyFrames product timing as a window that shifts as model intelligence grows.

> If all the parts of what software engineering used to look like get abstracted away, then how do we define what the remaining value in our human judgment is? I'll argue that human judgment is more important than ever.
> 
> Ishaan DeyContrarian counterpoint to the software-factory narrative: abstraction raises, not lowers, the value of judgment.

‌  


## Timestamp11

Expand Details

(00:00:44)When a sentence becomes an operating system

(00:02:11)Defining taste and judgment for yourself

(00:03:38)Scaling up with intelligence: orchestrating agents

(00:05:06)Past product decisions become obsolete

(00:06:32)Building in the right time window

(00:07:04)Creating a platform for ambition

(00:08:02)User-built plugins that feed back into the product

(00:09:30)Does every problem need to be solved?

(00:10:32)What 'better' actually means for the agent manager

(00:11:29)Finished first doesn't mean done

(00:12:25)Three lessons and a call to protect judgment

## Related Companies

[‌  
‌  
GOOGLAlphabet Inc.$287.82470.85%](/quote/GOOGL)

## Topics

[Future of software engineering](/podcast?q=Future%20of%20software%20engineering)[AI agents and agent swarms](/podcast?q=AI%20agents%20and%20agent%20swarms)[Product judgment and taste](/podcast?q=Product%20judgment%20and%20taste)[Scaling with intelligence](/podcast?q=Scaling%20with%20intelligence)[Rebuilding foundations for agents](/podcast?q=Rebuilding%20foundations%20for%20agents)[Platform for user ambition](/podcast?q=Platform%20for%20user%20ambition)[Human judgment in AI era](/podcast?q=Human%20judgment%20in%20AI%20era)[Rapid iteration and prototyping](/podcast?q=Rapid%20iteration%20and%20prototyping)[Agent manager interface design](/podcast?q=Agent%20manager%20interface%20design)

## Related News

[Google DeepMind's Ishaan Dey Says Judgment Is the Last Job as AI Makes Building Free3 days ago](/news/45ed266a1364827a)

‌  
‌  
‌  
‌  
‌  


## Related Episodes

[MTSStop Sending Walls of Unread AI Slop | Dex HorthyDex Horthy, founder of Human Layer (recently acquired by Factory), argues that AI should make work better rather than merely easier, and that sending unread AI-generated output to colleagues is a form of disrespect. The episode's headline topic — the "No AI Slop" manifesto — occupies roughly the firNo AI Slop manifestoAI-generated code reviewHuman Layer acquisition by FactoryFounder acquisition adviceJunior engineer skill developmentAI coding workflowsUnderstanding over speedKeeping up with AI toolsTech debt and future models21 days ago00:30:05en](/podcast/d922b0fc994bc5bb)[MTSSoftware Engineering Is Collapsing Into Agents | Christine YenChristine Yen, co-founder and CEO of Honeycomb, argues that the hardest new engineering skill is turning the implicit intuition in human heads into explicit instructions that agents can act on while no one is watching. The conversation, recorded at the ClickHouse booth at AWS re:Invent, spends most Observability platformsAgentic AI workflowsImplicit knowledge to explicitAgent swarms collaborationAI SRE and incidentsSoftware development lifecycleGoal agents automationDebugging as team sportDefensible career skills14 hours ago00:16:49en](/podcast/31d0392b9e62b6bf)[Bloomberg BusinessweekNeed 'Human Judgement' to Asses AI, Says Ayanna Howard Spelman College PresidentAyanna Howard, president of Spelman College and a former JPL roboticist, argues the AI debate is aimed at the wrong horizon: apocalyptic job-loss and "end of humanity" scenarios dominate, while the near-term harms of profit-driven deployment go unaddressed. Across roughly ten minutes with Bloomberg AI regulation and oversightNear-term AI risksCorporate profit vs. ethicsAI safety and competitionPublic understanding of AIHuman judgment and autonomySpace exploration commercializationData centers in space4 days ago00:10:08en](/podcast/adb9ceee8babf819)

[AI EngineerYour AI Isn't the Advantage. Your Judgment Is - Sid PednekarSid Pednekar, an AI, technology and data executive in asset management, argues that cheap intelligence has made human judgment the scarce resource, and that the firms winning with AI are the ones that spend that judgment on the right problems rather than adding copilots to existing workflows. The taAI competitive advantageDesigning the right problemBuilding shared capabilitiesCompounding AI advantageWorkflow redesign with AIJudgment as scarce resourceEnterprise AI adoptionAI agents in enterpriseCore infrastructure modernizationHigh-value use case investmentlast month00:18:06en](/podcast/e2e62c9157a7abba)[AI EngineerAI Writes the Code. So What's Left for Engineers? - Laurie Voss, Arize AILaurie Voss, Head of Developer Relations at Arize AI and co-founder of npm Inc., argues that AI agents have made writing code nearly free, and that the bottleneck this creates will keep moving until it lands on a job he calls the "product engineer" — someone who finds out what people need, defines wRise of product engineersAI coding agentsCode review bottleneckTheory of constraintsJunior developer employment collapseDefining what good meansAutomated code review toolsTraining next-generation engineersSpecs, rubrics, and evalsFuture of software developmentlast month00:27:03en](/podcast/02b1fb3d7033e3e7)[Every (AI & I)AI Solved Consensus. Here’s What’s LeftDan Shipper, co-founder and CEO of Every, argues that AI capability benchmarks measure the wrong thing: once a model's default output is available to everyone, the value shifts to the perspective and responsibility a specific person brings to the model. His evidence is a single week in which he analFuture of human workAggregate vs intimate forecastingAI benchmarks and capabilityAllocation economyHuman perspective and responsibilityAI agents and automationTeam value in AI eraCustomer survey analysisModel ranking limitations27 days ago00:26:40en](/podcast/e6d704d7a300ecf2)

[a16zOpenAI CEO on The Singularity with Ben Horowitz and Erik TorenbergSam Altman, OpenAI's CEO, says the industry is "on the eve of the singularity" and that his confidence interval on "pushing the button on full RSI and nothing goes wrong for people" is not high — a striking admission from a self-described "natural born tech accelerationist." The episode is mostly a Post-quantum encryptionAI singularity timelineRecursive self-improvement risksAI math breakthroughsAgent swarms scalingAI compute power lawsRobotics ChatGPT momentAI economic impactAI public sentimentRenaissance vs Industrial Revolution2 days ago00:46:17en](/podcast/08b91239f13a7208)[Goldman Sachs: ExchangesHow AI Is Reshaping the Workplace at Goldman SachsMarco Argenti, Goldman Sachs' chief information officer, argues that AI is best understood as "the ultimate compression algorithm of time," collapsing the distance between idea and execution and reshaping how the firm hires, trains, and manages people. The conversation, hosted by Allison Nathan and AI workforce impactDeveloper role transformationAI apprenticeship modelTalent hiring criteriaAI agent managementCulture and AI alignmentContinuous learningProductivity compressionHuman accountability6 days ago00:28:38en](/podcast/14173d9b35b43e46)[AI EngineerExecution Is Free. How Ambitious Are You? — Jason Liu, OpenAIJason Liu, a member of OpenAI's developer experience team, argues that once AI makes execution cheap, ambition becomes a matter of ownership, taste, and curiosity rather than token volume. The talk spends most of its 19 minutes on three fears — that AI produces slop, that it erodes critical thinkingAI and developer ambitionOwning AI-generated workAI slop and self-erasureDeveloping taste and judgmentGenerator-discriminator gapCross-disciplinary curiosityAI replacing developersLearning new creative fieldsInspiring next generation11 days ago00:19:10en](/podcast/190fb7bf21ecdad6)

[AI EngineerContainment Is Lying to You: Measuring AI Agents Like Employees — Druid AIA conversational AI vendor has published a six-pillar, 26-component scoring framework for judging whether a deployed AI agent is actually effective — and its central demonstration is a counterintuitive one: the agent with the highest containment rate (96%, only 4% escalated to humans) loses to the aAI agent evaluation frameworkContainment and escalation metricsGovernance and risk complianceAgent mandate and boundariesBusiness ROI of AI agentsAgent drift monitoringHuman-AI collaborationIndustry AI adoption benchmarksIntern analogy for agentsPlatform and skill orchestration2 months ago00:21:45en](/podcast/80545e9c7805f17a)[AI EngineerIf Your AI Scores 100%, Your Eval Is Wrong - Ramakrishnan Lokanathan, eslams.comRamakrishnan Lokanathan, an AI safety researcher at Lawrence Berkeley Lab and red-teamer for the Nemotron 3 models, argues that evals for high-stakes AI applications fail mainly because teams overcomplicate them, and that a single benchmark score is never a measure of a system's ability. Most of theEvals for AI systemsHigh-stakes AI applicationsHolistic evaluation systemsAgentic workflow testingAI playing gamesRegression testing failuresCustomer feedback loopsBenchmark limitationsAdversarial testinglast month00:18:39en](/podcast/07e099e20d4e2ce7)[AI Engineer当我们什么都能做，还知道自己想做什么吗？When We Can Do Anything, Do We Still Know What We Want? — Ryo Lu, ex-CursorRyo Lu, a designer and founding engineer at Cursor, argues that AI tools powerful enough to build almost anything risk eroding the judgment people need to know what they actually want to build. His talk, delivered at AI Engineer Shanghai, spends most of its time on that question — how tools should bAI and creative identityTools shaping judgmentService counter vs workbenchForming personal preferencesCollaboration and disagreementFinding meaning through makingAI and self-worthHuman connection vs efficiencylast month00:23:00en](/podcast/a82a5212aa191203)

English

The news and data on this website are for reference only and do not constitute investment advice or an offer to buy or sell. Information is sourced from exchanges and public sources, and may be delayed, interrupted, or updated. While we strive for accuracy, we do not guarantee timeliness, correctness, or completeness. Content may include external links for which we are not responsible. By using this site, you agree that we and our partners are not liable for any losses. Investment carries full responsibility; please carefully assess risks and consult professionals. If there are errors in the content, please [contact us](mailto:financeplatform@biggo.vip) for correction.



