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

![](https://img.youtube.com/vi/jluFLznjXSo/hqdefault.jpg)

[The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](https://www.youtube.com/watch?v=jluFLznjXSo)

GuestGeorge Fraser

3 days ago00:27:06en

![](/images/img_default_profile@2x.png)[AI Engineer](/podcast?source=AI%20Engineer)

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Listen on SourceTimestamp · 14

## Key Takeaways

Fivetran CEO George Fraser argues data teams should give AI agents context through the modeled warehouse rather than direct MCP connections, keeping definitions in code and using standard components.

## Summary

George Fraser, CEO of Fivetran, argues that the data team's job has shifted from building dashboards to supplying AI agents with business context, and that the right way to do it is to point agents at the same modeled data stack that already serves business intelligence. Most of the talk is a practical architecture walkthrough — why connecting agents directly to systems of record through MCP fails, how to store a database map inside the database, and a working F1 demo — rather than a survey of the data-team role itself.

Fraser speaks from a decade at Fivetran, which merged with dbt Labs earlier in 2026, and he cites in-house data agents at Ramp, Stripe, DoorDash, OpenAI and Anthropic as evidence the pattern is already standard at large, tech-forward companies. The reader should come away with the concrete recipe: replicate, model in dbt, add an `agents` schema with a `root` table of markdown, use the warehouse's built-in vector index, and gate the whole thing with evals.

## Point agents at the modeled warehouse, not at MCP connectors to source systems

Fraser's central technical claim is that the data stack built for human analysts is the correct source of truth for AI agents, and that wiring an assistant to Salesforce, Jira or Slack through MCP is "a terrible idea because it fails in practice." He frames the AI as simply a new consumer of the existing stack: business systems are replicated into a warehouse or lake, dbt models simplify that data for the business, and now agents read the same models that BI tools read.

His argument for why this works is that AI models are "so anthropomorphic" — the things that make data usable for people make it usable for agents. You consolidate systems into one database so joins are possible, and you model the data in a business-specific way. Modeling, he says, "is fundamentally an exercise of simplification."

The MCP-to-source-systems approach fails for four reasons he enumerates:

Failure mode| Fraser's explanation  
---|---  
Messy source data| Source systems are not cleaned or organized by business rules; warehouses exist precisely because they are not  
Poor query languages| Salesforce's SOQL is "Salesforce's dumb dialect of SQL"; JQL is "so dumb it's not even a dialect of SQL"; Slack MCP offers only the search bar  
No cross-source joins| Data lives in separate systems, so cross-system questions cannot be answered  
Error-prone navigation| Equivalent to telling an analyst to answer a business question by logging into every system and clicking around — "it would take them like a year and they would make a lot of mistakes"  
  
He is careful to separate the protocol from the tools: "It's not actually MCP that's the problem there. It's the tools." MCP retains a role for taking actions or retrieving individual recently-updated records, and because it is federated it has no latency. At Fivetran, all clients — a Slack data bot, Claude connected directly, and an autonomous support agent — reach the warehouse through an MCP server, but what sits behind it is BigQuery and a dbt model evolved over roughly ten years.

> "If you do not have a messy Salesforce, get the hell out of here. I am mad at you if you do not have a messy Salesforce."

## Ramp, Stripe, DoorDash, OpenAI and Anthropic all built the same pattern

Fraser dates the emergence of this pattern to the six months before the talk and names five companies that have shipped in-house agentic data analysts on top of their existing BI stacks. Ramp began last year with an agent connected to dbt-modeled data in Snowflake. Stripe's is called Kai — "knowledge AI agent," an acronym Fraser says he only noticed five seconds before saying it aloud. DoorDash calls its agent Vera; Fraser notes DoorDash is a large Fivetran and dbt customer that replicates, models, then connects AI to the modeled data. OpenAI and Anthropic, both long-time Fivetran customers since their first data stacks, have built in-house data agents and written about them on their blogs, which Fraser recommends as best-practice reading.

The common thread he draws: none of them connect agents to systems of record. All of them treat the BI-serving stack as the context layer. The one genuinely new capability he flags is unstructured data — agents can "speed read" a thousand customer call transcripts matching given characteristics, something dashboards never did.

## Put the database map in the database — no context catalog vendor required

Fraser's answer to "how does the agent know what's in the warehouse" is deliberately unglamorous. Do not point an agent at the database and tell it to explore: "You will not get good answers. We have tried that." You must supply a map. But you do not need to buy a context catalog, because "metadata is a kind of data. Do you know where you could put that metadata about what's in your database? Also in your database."

His proposal, which he calls a standard with "a website" and describes as "agents.md but for databases," is to create a schema named `agents` containing a table called `root` with a column of markdown blobs describing the other tables in that schema. In the F1 demo the `agents` schema holds just three tables — tables, joins, and columns — essentially descriptions of the normalized tables, their columns, and how to join them. In Fivetran's production instance, the tables after `root` represent the Looker model, because Looker is currently the company's best metadata source.

He pairs this with a claim about why agents and databases fit: they are "exactly the mirror image of each other's strengths and weaknesses." Agents interpret open-ended questions, exhibit comprehension of ideas, and explain answers in plain language, but "cannot remember literally anything" — he compares them to the protagonist of _Memento_ — and are highly non-deterministic. Databases only remember things and can do nothing else. The `agents` schema is where the agent's memory lives.

## Unstructured data belongs in the warehouse, and so do the vectors

Fraser pushes back on two reflexes: putting long text in S3, and buying a dedicated vector database. "Fun fact, you can put unstructured text in SQL databases. Unless you are in 1975 and you're using Oracle from 1975." Text columns work well, and keeping everything in one system enables hybrid queries that mix a vector-similarity predicate with a structured filter — the shape most real questions take.

All major data platforms now ship built-in vector indexes, and he says they "work great." Even where a standalone vector index is marginally better, the convenience of one system for hybrid queries wins. In the demo, a dbt model incrementally vectorizes the F1 glossary and creates the vector index; the agent's generated SQL combines a BigQuery vector search over post-race transcripts with a structured `2025` filter.

## A five-hour F1 demo shows the whole stack working

Fraser built the demo on public F1 data because it is both a meaty structured dataset — including car telemetry — and a rich unstructured one: the F1 rulebook, a terminology glossary, and post-race press-conference transcripts. Two connectors written by "my friend Codex" using the Fivetran Connector SDK land the OpenF1 API data and the F1 website text in BigQuery; dbt normalizes and vectorizes; a Gemini agent in Google Cloud reads `agents.root` from its system prompt. He stresses none of the components are proprietary — Claude or ChatGPT would work equally well.

The architecture, as he draws it:

The system prompt is short — it tells the agent to read `agents.root` and find everything else there — so as the database evolves the agent picks up changes automatically. He estimates five hours total: two to build it without much review, then three more after a first run-through to clean up the architecture.

Demo answers included naming Lance Stroll the most improved driver by race positions gained — Fraser jokes that "most improved" is like "fastest growing product," a questionable endorsement — identifying the toughest corners from crash data and transcripts, and, after initially refusing on safety grounds and being pushed, naming Charles Leclerc the handsomest driver. He notes the pattern gets better as models get smarter because it puts them in charge rather than "hamstringing them with some elaborate, over-engineered context assistant."

## Evals are the benchmark layer, and definitions should stay in code

Fraser treats evals as mandatory for any agentic system: "All agentic systems need evals. They're the equivalent of performance benchmarks." In the demo they are a small Python suite running in CI, each question set up as ten options with one correct answer, used to confirm the agent still works after changes. He also recommends keeping definitions in code, because then agents can write the code for you — and he suggests having an AI agent use Fivetran's Connector SDK skill to generate connectors rather than hand-writing them.

> "The data team should own your context. The exact same skills that made them good at delivering analytics are going to make them good at delivering context."

## What to watch

The talk's weakest joint is its own admission that the right amount of metadata to hand an agent "is still kind of an open question" — three tables sufficed for F1, but Fivetran's production instance leans on a Looker model as its metadata source, which quietly makes the semantic layer the real dependency. If that holds, the winners in this pattern are whoever owns the semantic model, not whoever owns the connector. Fraser's closing warning — "don't get locked in to anyone's walled garden" — sits awkwardly beside a pitch delivered by the CEO of a company that just merged with the leading semantic-layer tooling vendor. The other open thread is the autonomous support agent: he says it answers only when "highly confident," but offers no threshold, no escalation rate, and no error data. Those numbers, not the demo, are what a data team would need before putting an agent in front of customers.

## Related Companies

[CRM0.32%](/quote/CRM)[SNOW3.82%](/quote/SNOW)[DASH5.37%](/quote/DASH)[ANT10.83%](/quote/ANT)

## Business Highlights

  * Fivetran and dbt Labs merged, combining data movement with transformation to serve data teams end-to-end.
  * Leading tech companies (Ramp, Stripe, DoorDash, OpenAI, Anthropic) all connect AI agents to the same modeled data stack built for BI, rather than to source systems directly — suggesting the data warehouse remains the durable source of truth.
  * Tech-forward companies (Ramp, Stripe, DoorDash, OpenAI, Anthropic) are pointing AI agents at the same modeled data stack built for BI rather than at source systems, making the data warehouse the source of truth for AI.
  * Fivetran argues context-catalog vendors are unnecessary because metadata can live in the database itself via an "agents" schema, and separate vector databases are redundant given built-in vector indexes in major data platforms.



## Key Quotes

> So their old job was business intelligence, but business intelligence is dead. We have artifacts now instead of dashboards.
> 
> George FraserA provocative reframing of the data team's mandate as AI absorbs traditional BI work.

> One of the funny things about AI's is they are so anthropomorphic. They act a lot like people. And so the very same things that make data work well for people make data work well for AI's.
> 
> George FraserExplains why existing data stack investments carry over to AI agents rather than requiring a rebuild.

> Data teams have a new job which is to connect that AI to context.
> 
> George FraserFrames the core thesis: context provision, not dashboard building, is the data team's future role.

> The very same things that make data work well for people make data work well for AI's.
> 
> George FraserFrames the core thesis that existing data-stack investments carry over to AI agents.

> Even though it sounds like a good idea to use MCP to solve this problem of getting context for your AI agents, it's actually a terrible idea because it fails in practice.
> 
> George FraserContrarian argument against the popular MCP-to-systems-of-record pattern.

> It is a database. Metadata is a kind of data. Do you know where you could put that metadata about what's in your database? Also in your database.
> 
> George FraserSimple, memorable reframing that undercuts the context-catalog vendor category.

## Topics

[AI agents and data](/podcast?q=AI%20agents%20and%20data)[Data team transformation](/podcast?q=Data%20team%20transformation)[MCP vs data stack](/podcast?q=MCP%20vs%20data%20stack)[Semantic layer and metadata](/podcast?q=Semantic%20layer%20and%20metadata)[Unstructured data and vector search](/podcast?q=Unstructured%20data%20and%20vector%20search)[DBT data modeling](/podcast?q=DBT%20data%20modeling)[Agentic data analyst examples](/podcast?q=Agentic%20data%20analyst%20examples)[F1 demo dataset](/podcast?q=F1%20demo%20dataset)[Evals for agents](/podcast?q=Evals%20for%20agents)

## Related News

[Fivetran CEO George Fraser Says Data Teams' New Job Is Feeding AI Context — and the Warehouse Already Has It3 days ago](/news/84687578651b5bf5)

‌  
‌  
‌  
‌  
‌  


## Related Episodes

[AI EngineerThe New Job of the Data Team Is Providing Context to AI — George Fraser, FivetranGeorge Fraser, CEO of Fivetran, argues that the data team's job has shifted from building dashboards to supplying AI agents with business context, and that the right way to do it is to point agents at the same modeled data stack that already serves business intelligence. The talk spends most of its AI agents and dataData team transformationBusiness intelligence declineMCP limitationsSemantic modeling with dbtUnstructured data and vector searchAgent database context schemaF1 data demoAgent evals7 days ago00:27:06en](/podcast/232df890d1d2c80b)[AI EngineerThe Data Context Layer for Agents — Yoni Michael & Brandon Callender, TypedefThe strongest claim in this 106-minute workshop is not about the data context layer the title advertises — that topic occupies roughly the first 25 minutes — but about a counterintuitive finding from the presenters' own evaluation runs: a purpose-built graph tool that answers in one call what grep nData context layerContext engineering for agentsCode graph constructionImpact analysis and blast radiusJoin safety and grainAgent evaluation and evalsTool adoption by agentsDeterministic parsing with TreeSitterSemantic layer maintenanceData lineage and dependencies2 months ago01:46:05en](/podcast/b8b1468c881c181d)[MTSAI Tools You Will Use in 6 Months Don’t Exist Yet | Anjan KundavaramAnjan Kundavaram, CPO of dbt Labs following its merger with Fivetran, argues that most enterprise AI spending fails because companies skip the data foundation, semantic layer, and evaluation layer that make agents reliable. Over roughly 19 minutes at AWS re:Invent, he lays out a four-step readiness AI agents for enterprisesData foundation and semantic layerEvaluating AI ROIConversational analyticsBackground agentsVendor lock-in avoidanceOpen data formatsAWS re:Invent conferenceFiverr and dbt Labs merger7 days ago00:19:55en](/podcast/f542abfdceaa5481)

[AI EngineerWhy Your Company Needs a Context Graph (and How to Build It) — Gil Feig, MergeGil Feig, co-founder and CTO of Merge, argues that connecting a few MCP servers to an AI agent is not enough to answer real business questions, and that companies need a dedicated "context graph" — a synced, structured layer combining live API lookups, cached vector data, memories, and codified compContext graph architectureCompany brain conceptMCP live lookupsSynced cache dataContext selection strategyTraceability and provenanceMemory and skillsDerived contextRouter and summarizerEnterprise AI infrastructure2 months ago00:14:52en](/podcast/c4111acd283488b2)[MTSEnterprise Teams Will Have 15 Agents per 8 Humans in 1 YearDan Rogers, CEO of Asana, argues that single-player AI agents make enterprises *less* productive unless they are anchored to a shared context layer that captures who does what, by when, and how work has historically been done. The episode is mostly a product-and-strategy conversation: Asana's Q3 resAI agents in enterpriseAsana product expansionHuman-agent team coordinationQ3 earnings resultsAcquisition strategyAgentic enterprise workflowsContext and governance layersFuture of work skillsMultiplayer work canvas4 days ago00:22:42en](/podcast/5d30a340a61c02ea)[AI EngineerThe Agent Works. Does Anyone Trust It? — Michele Grant, Leading at ScaleThe episode's central claim is that a working AI agent is not the same as a trusted one, and that trust has to be engineered before deployment rather than hoped for after go-live. Michele Grant, who describes more than 20 years in enterprise transformation and over a decade leading M&A integrations AI agent trustEnterprise AI governanceM&A integrationAgent autonomy stagesValue case metricsThree lines modelHuman accountabilityAuditable decision logsModel inventory recordsAutonomy scorecard2 months ago00:15:03en](/podcast/584701923c1477e2)

[AI EngineerYour AI Agent Has No Nervous System — Matt Gibiec, DynatraceMatt Gibiec, director of solutions engineering for AI Native at Dynatrace, argues that the central bottleneck for AI agents in the software development lifecycle is not model capability but context: agents "operate at speed... but without sight," and without environment context they hallucinate, looAI agent contextAgent operational issuesAI agent securityMeasuring agent valueDependency mappingProduction context testingProactive issue detectionAutomated remediationHuman in the loopSDLC automation2 months ago00:15:18en](/podcast/e1009e214ed004d9)[AI EngineerYour AI Agent Wants Your Data. Here's How to Lock It Down - Jeff Smith, OracleJeff Smith, a database tools specialist at Oracle, argues that the biggest risk in agentic AI is not model capability but data governance: agents need access to enterprise data, and the hard problem is giving it to them without leaking PII or letting an LLM run destructive SQL. Most of the talk is aOracle AI DatabaseMCP server integrationNatural language to SQLRAG pipelines and vectorsDatabase security and SSOSchema documentation and contextPerformance tuning with agentsToken optimizationReport-based agent toolslast month00:21:31en](/podcast/d4f5de4257c84427)[Big Technology PodcastAtlassian CEO: How Humans Will Work Alongside AI Agents — With Mike Cannon-BrookesMike Cannon-Brookes, CEO of Atlassian, argues that AI will change most jobs rather than eliminate them, and that the bigger risk for companies is failing to redesign work and software interfaces before competitors do. Recorded live at WebSummit with host Alex Kantrowitz, the conversation mostly coveAI and the future of workAgentic workflows in enterprisesAI job displacement debateHuman-agent collaboration modalitiesTeamwork graph and contextModel commoditization and blendingHeadless software debateDesign and user experience in AIAI labs moving upstream22 days ago00:21:54en](/podcast/5ce0b09b33314cb9)

[AI EngineerWhy Are We Still Governing AI Agents Like Software? - Tim Tyler, GraviteeTim Tyler, who leads AI agent management at Gravitee, argues that enterprises should govern AI agents as a digital workforce rather than as software applications, and lays out a three-stage "Agent Accountability" framework — Assignment, Alignment, Administration — to do it. The talk spends most of iAI agent governanceDigital workforce managementAgent accountability frameworkAgent identity and registryRole definition and scopeAuthority and access controlOversight and scorecardsRecourse and escalationZero trust for agentsGuardian agents and gatewayslast month00:18:04en](/podcast/15d71051693aad94)[AI EngineerWhy We Rebuilt Microsoft Office From Scratch for AI Agents - Yijia Liang, Compound AIYijia Liang, founder of Compound, argues that finance firms will only delegate long-running deal work to AI once agents are multiplayer, run on a headless Office rebuilt from scratch, and can navigate petabytes of firm data. The talk spends most of its 15 minutes on those three engineering problems Personal AI agentsLong-running finance agentsMultiplayer agent collaborationRebuilding Office from scratchHeadless spreadsheet engineAgent swarms for data roomsCopilot to autopilot shiftEnterprise agent adoptionlast month00:15:38en](/podcast/5aa906b138952c36)[a16zHow Figma Uses Vibe Coding to Test a Startup’s MoatPraveer Melwani, CFO of Figma, argues that finance teams should treat AI as a tool that amplifies thinking rather than replaces it, and that the CFO's job is shifting from "traffic cop" to operational business leader who builds automation. Over roughly 49 minutes, the conversation covers how Figma'sAI in financeCFO role evolutionFinance automation workflowsHiring and talentData reconciliationBuild vs buyAI slop concernsFinance engineeringExcel and modelingMetrics consistencylast month00:49:57en](/podcast/c7b120f051a738ca)

All Podcasts

![](https://img.youtube.com/vi/jluFLznjXSo/hqdefault.jpg)

# [The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](https://www.youtube.com/watch?v=jluFLznjXSo)

GuestGeorge Fraser

3 days ago00:27:06en

![](/images/img_default_profile@2x.png)[AI Engineer](/podcast?source=AI%20Engineer)

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

Key TakeawaysSummaryRelated CompaniesKey InsightsKey QuotesTopicsRelated NewsRelated Episodes

## Key Takeaways

Fivetran CEO George Fraser argues data teams should give AI agents context through the modeled warehouse rather than direct MCP connections, keeping definitions in code and using standard components.

## Summary

George Fraser, CEO of Fivetran, argues that the data team's job has shifted from building dashboards to supplying AI agents with business context, and that the right way to do it is to point agents at the same modeled data stack that already serves business intelligence. Most of the talk is a practical architecture walkthrough — why connecting agents directly to systems of record through MCP fails, how to store a database map inside the database, and a working F1 demo — rather than a survey of the data-team role itself.

Fraser speaks from a decade at Fivetran, which merged with dbt Labs earlier in 2026, and he cites in-house data agents at Ramp, Stripe, DoorDash, OpenAI and Anthropic as evidence the pattern is already standard at large, tech-forward companies. The reader should come away with the concrete recipe: replicate, model in dbt, add an `agents` schema with a `root` table of markdown, use the warehouse's built-in vector index, and gate the whole thing with evals.

## Point agents at the modeled warehouse, not at MCP connectors to source systems

Fraser's central technical claim is that the data stack built for human analysts is the correct source of truth for AI agents, and that wiring an assistant to Salesforce, Jira or Slack through MCP is "a terrible idea because it fails in practice." He frames the AI as simply a new consumer of the existing stack: business systems are replicated into a warehouse or lake, dbt models simplify that data for the business, and now agents read the same models that BI tools read.

His argument for why this works is that AI models are "so anthropomorphic" — the things that make data usable for people make it usable for agents. You consolidate systems into one database so joins are possible, and you model the data in a business-specific way. Modeling, he says, "is fundamentally an exercise of simplification."

The MCP-to-source-systems approach fails for four reasons he enumerates:

Failure mode| Fraser's explanation  
---|---  
Messy source data| Source systems are not cleaned or organized by business rules; warehouses exist precisely because they are not  
Poor query languages| Salesforce's SOQL is "Salesforce's dumb dialect of SQL"; JQL is "so dumb it's not even a dialect of SQL"; Slack MCP offers only the search bar  
No cross-source joins| Data lives in separate systems, so cross-system questions cannot be answered  
Error-prone navigation| Equivalent to telling an analyst to answer a business question by logging into every system and clicking around — "it would take them like a year and they would make a lot of mistakes"  
  
He is careful to separate the protocol from the tools: "It's not actually MCP that's the problem there. It's the tools." MCP retains a role for taking actions or retrieving individual recently-updated records, and because it is federated it has no latency. At Fivetran, all clients — a Slack data bot, Claude connected directly, and an autonomous support agent — reach the warehouse through an MCP server, but what sits behind it is BigQuery and a dbt model evolved over roughly ten years.

> "If you do not have a messy Salesforce, get the hell out of here. I am mad at you if you do not have a messy Salesforce."

## Ramp, Stripe, DoorDash, OpenAI and Anthropic all built the same pattern

Fraser dates the emergence of this pattern to the six months before the talk and names five companies that have shipped in-house agentic data analysts on top of their existing BI stacks. Ramp began last year with an agent connected to dbt-modeled data in Snowflake. Stripe's is called Kai — "knowledge AI agent," an acronym Fraser says he only noticed five seconds before saying it aloud. DoorDash calls its agent Vera; Fraser notes DoorDash is a large Fivetran and dbt customer that replicates, models, then connects AI to the modeled data. OpenAI and Anthropic, both long-time Fivetran customers since their first data stacks, have built in-house data agents and written about them on their blogs, which Fraser recommends as best-practice reading.

The common thread he draws: none of them connect agents to systems of record. All of them treat the BI-serving stack as the context layer. The one genuinely new capability he flags is unstructured data — agents can "speed read" a thousand customer call transcripts matching given characteristics, something dashboards never did.

## Put the database map in the database — no context catalog vendor required

Fraser's answer to "how does the agent know what's in the warehouse" is deliberately unglamorous. Do not point an agent at the database and tell it to explore: "You will not get good answers. We have tried that." You must supply a map. But you do not need to buy a context catalog, because "metadata is a kind of data. Do you know where you could put that metadata about what's in your database? Also in your database."

His proposal, which he calls a standard with "a website" and describes as "agents.md but for databases," is to create a schema named `agents` containing a table called `root` with a column of markdown blobs describing the other tables in that schema. In the F1 demo the `agents` schema holds just three tables — tables, joins, and columns — essentially descriptions of the normalized tables, their columns, and how to join them. In Fivetran's production instance, the tables after `root` represent the Looker model, because Looker is currently the company's best metadata source.

He pairs this with a claim about why agents and databases fit: they are "exactly the mirror image of each other's strengths and weaknesses." Agents interpret open-ended questions, exhibit comprehension of ideas, and explain answers in plain language, but "cannot remember literally anything" — he compares them to the protagonist of _Memento_ — and are highly non-deterministic. Databases only remember things and can do nothing else. The `agents` schema is where the agent's memory lives.

## Unstructured data belongs in the warehouse, and so do the vectors

Fraser pushes back on two reflexes: putting long text in S3, and buying a dedicated vector database. "Fun fact, you can put unstructured text in SQL databases. Unless you are in 1975 and you're using Oracle from 1975." Text columns work well, and keeping everything in one system enables hybrid queries that mix a vector-similarity predicate with a structured filter — the shape most real questions take.

All major data platforms now ship built-in vector indexes, and he says they "work great." Even where a standalone vector index is marginally better, the convenience of one system for hybrid queries wins. In the demo, a dbt model incrementally vectorizes the F1 glossary and creates the vector index; the agent's generated SQL combines a BigQuery vector search over post-race transcripts with a structured `2025` filter.

## A five-hour F1 demo shows the whole stack working

Fraser built the demo on public F1 data because it is both a meaty structured dataset — including car telemetry — and a rich unstructured one: the F1 rulebook, a terminology glossary, and post-race press-conference transcripts. Two connectors written by "my friend Codex" using the Fivetran Connector SDK land the OpenF1 API data and the F1 website text in BigQuery; dbt normalizes and vectorizes; a Gemini agent in Google Cloud reads `agents.root` from its system prompt. He stresses none of the components are proprietary — Claude or ChatGPT would work equally well.

The architecture, as he draws it:

The system prompt is short — it tells the agent to read `agents.root` and find everything else there — so as the database evolves the agent picks up changes automatically. He estimates five hours total: two to build it without much review, then three more after a first run-through to clean up the architecture.

Demo answers included naming Lance Stroll the most improved driver by race positions gained — Fraser jokes that "most improved" is like "fastest growing product," a questionable endorsement — identifying the toughest corners from crash data and transcripts, and, after initially refusing on safety grounds and being pushed, naming Charles Leclerc the handsomest driver. He notes the pattern gets better as models get smarter because it puts them in charge rather than "hamstringing them with some elaborate, over-engineered context assistant."

## Evals are the benchmark layer, and definitions should stay in code

Fraser treats evals as mandatory for any agentic system: "All agentic systems need evals. They're the equivalent of performance benchmarks." In the demo they are a small Python suite running in CI, each question set up as ten options with one correct answer, used to confirm the agent still works after changes. He also recommends keeping definitions in code, because then agents can write the code for you — and he suggests having an AI agent use Fivetran's Connector SDK skill to generate connectors rather than hand-writing them.

> "The data team should own your context. The exact same skills that made them good at delivering analytics are going to make them good at delivering context."

## What to watch

The talk's weakest joint is its own admission that the right amount of metadata to hand an agent "is still kind of an open question" — three tables sufficed for F1, but Fivetran's production instance leans on a Looker model as its metadata source, which quietly makes the semantic layer the real dependency. If that holds, the winners in this pattern are whoever owns the semantic model, not whoever owns the connector. Fraser's closing warning — "don't get locked in to anyone's walled garden" — sits awkwardly beside a pitch delivered by the CEO of a company that just merged with the leading semantic-layer tooling vendor. The other open thread is the autonomous support agent: he says it answers only when "highly confident," but offers no threshold, no escalation rate, and no error data. Those numbers, not the demo, are what a data team would need before putting an agent in front of customers.

## Business Highlights

  * Fivetran and dbt Labs merged, combining data movement with transformation to serve data teams end-to-end.
  * Leading tech companies (Ramp, Stripe, DoorDash, OpenAI, Anthropic) all connect AI agents to the same modeled data stack built for BI, rather than to source systems directly — suggesting the data warehouse remains the durable source of truth.
  * Tech-forward companies (Ramp, Stripe, DoorDash, OpenAI, Anthropic) are pointing AI agents at the same modeled data stack built for BI rather than at source systems, making the data warehouse the source of truth for AI.
  * Fivetran argues context-catalog vendors are unnecessary because metadata can live in the database itself via an "agents" schema, and separate vector databases are redundant given built-in vector indexes in major data platforms.



## Key Quotes

> So their old job was business intelligence, but business intelligence is dead. We have artifacts now instead of dashboards.
> 
> George FraserA provocative reframing of the data team's mandate as AI absorbs traditional BI work.

> One of the funny things about AI's is they are so anthropomorphic. They act a lot like people. And so the very same things that make data work well for people make data work well for AI's.
> 
> George FraserExplains why existing data stack investments carry over to AI agents rather than requiring a rebuild.

> Data teams have a new job which is to connect that AI to context.
> 
> George FraserFrames the core thesis: context provision, not dashboard building, is the data team's future role.

> The very same things that make data work well for people make data work well for AI's.
> 
> George FraserFrames the core thesis that existing data-stack investments carry over to AI agents.

> Even though it sounds like a good idea to use MCP to solve this problem of getting context for your AI agents, it's actually a terrible idea because it fails in practice.
> 
> George FraserContrarian argument against the popular MCP-to-systems-of-record pattern.

> It is a database. Metadata is a kind of data. Do you know where you could put that metadata about what's in your database? Also in your database.
> 
> George FraserSimple, memorable reframing that undercuts the context-catalog vendor category.

‌  


## Timestamp14

Expand Details

(00:00:40)Business intelligence is dead; data teams now connect AI to context

(00:02:33)Ramp, Stripe, DoorDash, OpenAI build agents on their existing data stack

(00:04:55)What makes data work for humans also works for AI

(00:06:21)Why the MCP-to-systems-of-record approach fails

(00:09:18)How Fivetran runs Slack bot, Claude, and autonomous support agent on one stack

(00:10:44)The agents schema: a markdown map of your database

(00:12:26)Agents and databases are perfect mirror images

(00:13:52)Skip the vector database; use built-in vector indexes

(00:15:19)The F1 demo dataset: structured telemetry plus unstructured rules and transcripts

(00:16:44)AI wrote the connectors using Fivetran's connector SDK

(00:18:22)Evals are the performance benchmarks of agentic systems

(00:19:46)Hybrid queries combine vector search with structured predicates

(00:23:12)Live demo: agent reads agents.root, probes the schema, writes analyst-style SQL

(00:25:44)Takeaways: data teams own context, use standard components, keep definitions in code

## Related Companies

[‌  
‌  
CRMSalesforce, Inc.$179.650.32%](/quote/CRM)

[‌  
SNOWSnowflake Inc.$281.993.82%](/quote/SNOW)

[‌  
DASHDoorDash, Inc.$180.65.37%](/quote/DASH)

[‌  
ANTAnthropic, PBC$112.358410.83%](/quote/ANT)

## Topics

[AI agents and data](/podcast?q=AI%20agents%20and%20data)[Data team transformation](/podcast?q=Data%20team%20transformation)[MCP vs data stack](/podcast?q=MCP%20vs%20data%20stack)[Semantic layer and metadata](/podcast?q=Semantic%20layer%20and%20metadata)[Unstructured data and vector search](/podcast?q=Unstructured%20data%20and%20vector%20search)[DBT data modeling](/podcast?q=DBT%20data%20modeling)[Agentic data analyst examples](/podcast?q=Agentic%20data%20analyst%20examples)[F1 demo dataset](/podcast?q=F1%20demo%20dataset)[Evals for agents](/podcast?q=Evals%20for%20agents)

## Related News

[Fivetran CEO George Fraser Says Data Teams' New Job Is Feeding AI Context — and the Warehouse Already Has It3 days ago](/news/84687578651b5bf5)

‌  
‌  
‌  
‌  
‌  


## Related Episodes

[AI EngineerThe New Job of the Data Team Is Providing Context to AI — George Fraser, FivetranGeorge Fraser, CEO of Fivetran, argues that the data team's job has shifted from building dashboards to supplying AI agents with business context, and that the right way to do it is to point agents at the same modeled data stack that already serves business intelligence. The talk spends most of its AI agents and dataData team transformationBusiness intelligence declineMCP limitationsSemantic modeling with dbtUnstructured data and vector searchAgent database context schemaF1 data demoAgent evals7 days ago00:27:06en](/podcast/232df890d1d2c80b)[AI EngineerThe Data Context Layer for Agents — Yoni Michael & Brandon Callender, TypedefThe strongest claim in this 106-minute workshop is not about the data context layer the title advertises — that topic occupies roughly the first 25 minutes — but about a counterintuitive finding from the presenters' own evaluation runs: a purpose-built graph tool that answers in one call what grep nData context layerContext engineering for agentsCode graph constructionImpact analysis and blast radiusJoin safety and grainAgent evaluation and evalsTool adoption by agentsDeterministic parsing with TreeSitterSemantic layer maintenanceData lineage and dependencies2 months ago01:46:05en](/podcast/b8b1468c881c181d)[MTSAI Tools You Will Use in 6 Months Don’t Exist Yet | Anjan KundavaramAnjan Kundavaram, CPO of dbt Labs following its merger with Fivetran, argues that most enterprise AI spending fails because companies skip the data foundation, semantic layer, and evaluation layer that make agents reliable. Over roughly 19 minutes at AWS re:Invent, he lays out a four-step readiness AI agents for enterprisesData foundation and semantic layerEvaluating AI ROIConversational analyticsBackground agentsVendor lock-in avoidanceOpen data formatsAWS re:Invent conferenceFiverr and dbt Labs merger7 days ago00:19:55en](/podcast/f542abfdceaa5481)

[AI EngineerWhy Your Company Needs a Context Graph (and How to Build It) — Gil Feig, MergeGil Feig, co-founder and CTO of Merge, argues that connecting a few MCP servers to an AI agent is not enough to answer real business questions, and that companies need a dedicated "context graph" — a synced, structured layer combining live API lookups, cached vector data, memories, and codified compContext graph architectureCompany brain conceptMCP live lookupsSynced cache dataContext selection strategyTraceability and provenanceMemory and skillsDerived contextRouter and summarizerEnterprise AI infrastructure2 months ago00:14:52en](/podcast/c4111acd283488b2)[MTSEnterprise Teams Will Have 15 Agents per 8 Humans in 1 YearDan Rogers, CEO of Asana, argues that single-player AI agents make enterprises *less* productive unless they are anchored to a shared context layer that captures who does what, by when, and how work has historically been done. The episode is mostly a product-and-strategy conversation: Asana's Q3 resAI agents in enterpriseAsana product expansionHuman-agent team coordinationQ3 earnings resultsAcquisition strategyAgentic enterprise workflowsContext and governance layersFuture of work skillsMultiplayer work canvas4 days ago00:22:42en](/podcast/5d30a340a61c02ea)[AI EngineerThe Agent Works. Does Anyone Trust It? — Michele Grant, Leading at ScaleThe episode's central claim is that a working AI agent is not the same as a trusted one, and that trust has to be engineered before deployment rather than hoped for after go-live. Michele Grant, who describes more than 20 years in enterprise transformation and over a decade leading M&A integrations AI agent trustEnterprise AI governanceM&A integrationAgent autonomy stagesValue case metricsThree lines modelHuman accountabilityAuditable decision logsModel inventory recordsAutonomy scorecard2 months ago00:15:03en](/podcast/584701923c1477e2)

[AI EngineerYour AI Agent Has No Nervous System — Matt Gibiec, DynatraceMatt Gibiec, director of solutions engineering for AI Native at Dynatrace, argues that the central bottleneck for AI agents in the software development lifecycle is not model capability but context: agents "operate at speed... but without sight," and without environment context they hallucinate, looAI agent contextAgent operational issuesAI agent securityMeasuring agent valueDependency mappingProduction context testingProactive issue detectionAutomated remediationHuman in the loopSDLC automation2 months ago00:15:18en](/podcast/e1009e214ed004d9)[AI EngineerYour AI Agent Wants Your Data. Here's How to Lock It Down - Jeff Smith, OracleJeff Smith, a database tools specialist at Oracle, argues that the biggest risk in agentic AI is not model capability but data governance: agents need access to enterprise data, and the hard problem is giving it to them without leaking PII or letting an LLM run destructive SQL. Most of the talk is aOracle AI DatabaseMCP server integrationNatural language to SQLRAG pipelines and vectorsDatabase security and SSOSchema documentation and contextPerformance tuning with agentsToken optimizationReport-based agent toolslast month00:21:31en](/podcast/d4f5de4257c84427)[Big Technology PodcastAtlassian CEO: How Humans Will Work Alongside AI Agents — With Mike Cannon-BrookesMike Cannon-Brookes, CEO of Atlassian, argues that AI will change most jobs rather than eliminate them, and that the bigger risk for companies is failing to redesign work and software interfaces before competitors do. Recorded live at WebSummit with host Alex Kantrowitz, the conversation mostly coveAI and the future of workAgentic workflows in enterprisesAI job displacement debateHuman-agent collaboration modalitiesTeamwork graph and contextModel commoditization and blendingHeadless software debateDesign and user experience in AIAI labs moving upstream22 days ago00:21:54en](/podcast/5ce0b09b33314cb9)

[AI EngineerWhy Are We Still Governing AI Agents Like Software? - Tim Tyler, GraviteeTim Tyler, who leads AI agent management at Gravitee, argues that enterprises should govern AI agents as a digital workforce rather than as software applications, and lays out a three-stage "Agent Accountability" framework — Assignment, Alignment, Administration — to do it. The talk spends most of iAI agent governanceDigital workforce managementAgent accountability frameworkAgent identity and registryRole definition and scopeAuthority and access controlOversight and scorecardsRecourse and escalationZero trust for agentsGuardian agents and gatewayslast month00:18:04en](/podcast/15d71051693aad94)[AI EngineerWhy We Rebuilt Microsoft Office From Scratch for AI Agents - Yijia Liang, Compound AIYijia Liang, founder of Compound, argues that finance firms will only delegate long-running deal work to AI once agents are multiplayer, run on a headless Office rebuilt from scratch, and can navigate petabytes of firm data. The talk spends most of its 15 minutes on those three engineering problems Personal AI agentsLong-running finance agentsMultiplayer agent collaborationRebuilding Office from scratchHeadless spreadsheet engineAgent swarms for data roomsCopilot to autopilot shiftEnterprise agent adoptionlast month00:15:38en](/podcast/5aa906b138952c36)[a16zHow Figma Uses Vibe Coding to Test a Startup’s MoatPraveer Melwani, CFO of Figma, argues that finance teams should treat AI as a tool that amplifies thinking rather than replaces it, and that the CFO's job is shifting from "traffic cop" to operational business leader who builds automation. Over roughly 49 minutes, the conversation covers how Figma'sAI in financeCFO role evolutionFinance automation workflowsHiring and talentData reconciliationBuild vs buyAI slop concernsFinance engineeringExcel and modelingMetrics consistencylast month00:49:57en](/podcast/c7b120f051a738ca)

English

The news and data on this website are for reference only and do not constitute investment advice or an offer to buy or sell. Information is sourced from exchanges and public sources, and may be delayed, interrupted, or updated. While we strive for accuracy, we do not guarantee timeliness, correctness, or completeness. Content may include external links for which we are not responsible. By using this site, you agree that we and our partners are not liable for any losses. Investment carries full responsibility; please carefully assess risks and consult professionals. If there are errors in the content, please [contact us](mailto:financeplatform@biggo.vip) for correction.



