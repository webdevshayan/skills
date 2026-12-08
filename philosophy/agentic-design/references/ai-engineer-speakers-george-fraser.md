[![AI Engineer](/aie-logo-wide.svg)](/)Search…`/`[Upcoming Events](/#upcoming-events)[Past Events](/#past-events)[Talks](/talks)[Data/MCP](/data)[Skills](/skills)[About](/about)

[Talks](/talks)[Speakers](/speakers)[Topics](/topics)[Organizations](/orgs)[Data/MCP/Skills](/data)

[← All speakers](/speakers)

# George Fraser

Conference affiliation: Fivetran · 2026

BiographyWatch talksTopics

![George Fraser, AI Engineer conference speaker](https://courses.getdbt.com/dbt-summit/speakers-cvent/eae1f116-ee35-4742-91d3-6f06e96caf3e-f676856b.png)

## On this page

From neurobiology to FivetranHow the connectors became a businessHow much computing power does a query need?What data teams should maintain when reports are disposable

**George Fraser** co-founded **Fivetran** with Taylor Brown and is CEO of [Fivetran + dbt Labs](https://www.fivetran.com/press/fivetran-dbt-labs-complete-merger-to-create-the-data-infrastructure-for-trusted-ai-agents). He helped make **data pipelines** a repeatable product by drawing a distinction between two jobs. **Fivetran** would copy records from business applications into a warehouse and keep them current. Each customer would decide how to turn those records into measures such as revenue. George now argues that those business definitions, developed over years for human analysts, are among the most valuable things a data team can give an **AI agent**.

On this pageFrom neurobiology to FivetranHow the connectors became a businessHow much computing power does a query need?What data teams should maintain when reports are disposable

## From neurobiology to Fivetran

George earned a PhD in neurobiology at the University of Pittsburgh in 2011. In a [2009 study of brain–computer interfaces](https://doi.org/10.1088/1741-2560/6/5/055004), he and Steven M. Chase, Andrew Whitford and Andrew B. Schwartz investigated whether decoding movement required identifying which neuron produced each recorded electrical spike. Two rhesus monkeys controlled a cursor about as well when the researchers skipped that sorting step.

George subsequently worked as a scientist at Emerald Therapeutics. When he and Taylor began working on **Fivetran** in 2012, their first idea was to build the data analysis environment George had always wanted as a scientist. Within weeks, he had come to suspect he was its only prospective customer. The founders switched to business analytics.

By 2014, George, Taylor and engineering leader Meel Velliste were [building connectors](https://www.fivetran.com/blog/fivetran-origins) to feed application data into a pivot-table product running on Amazon Redshift. Some prospective customers already liked their analytics tools and wanted to buy just the connectors. Taylor recalls that George initially dismissed the idea. Then Zenefits offered to pay them to keep its own Redshift warehouse supplied with Salesforce data. The founders dropped the pivot table.

## How the connectors became a business

George credits [two early engineering decisions](https://www.alation.com/podcast/episodes/modern-data-stack-launch-george-fraser-and-taylor-brown/) with making it possible to serve many customers with the same connector.

  * **Incremental replication.** The team turned down a request to copy the entire database afresh every night. Tracking changes was harder to implement, but it meant that the work of each subsequent run depended on how much data had changed. A growing customer could keep using the same pipeline.
  * **Normalized tables.** **Fivetran** kept Salesforce concepts such as accounts and contacts in separate, related tables. Customers still had to define their own reporting models. Each could apply its own rules for combining subscriptions, discounts and other records into revenue without needing a custom connector.



**Fivetran** took responsibility for keeping those pipelines running as APIs and database schemas changed. In the early months, George watched the Salesforce logs scroll by at midnight so he could fix failures as the sync ran. He also wrote Fivetran’s original Jira connector. His ambition was for developers to build products on top of Fivetran whose users might never know it was there.

The [2021 acquisition of HVR](https://www.fivetran.com/press/fivetran-completes-acquisition-of-hvr) brought expertise in replicating heavily used enterprise databases with little delay or disruption. George [expected Oracle and SQL Server to endure](https://www.alation.com/podcast/episodes/modern-data-stack-launch-george-fraser-and-taylor-brown/) even as companies moved analytics to the cloud. A business could keep running on its existing database while analysts worked on a copy elsewhere.

The June 2026 merger with dbt Labs brought the other half of **Fivetran** ’s original division of labor into the company. With dbt, customers can define, test and maintain their own transformations in code. George continued as CEO, with dbt co-founder Tristan Handy as president.

## How much computing power does a query need?

George has a longstanding interest in benchmarking databases. His [2023 DuckDB benchmarks](https://www.fivetran.com/blog/how-fast-is-duckdb-really) compared the embedded database with a commercial analytical warehouse on similar hardware. DuckDB was faster on smaller configurations. The commercial system did better at keeping query times steady as George doubled both the data and the CPU count. What surprised him most was that his MacBook Pro outperformed a 16-core server. He disclosed a small investment in MotherDuck, which builds on DuckDB.

In 2026, George took the experiment a step further and [benchmarked Databricks against his iPhone](https://www.fivetran.com/blog/i-benchmarked-databricks-against-my-iphone). Running DuckDB, the phone beat three Databricks cluster configurations at all but the largest of four dataset sizes. George attributed much of the advantage to the overhead of distributing a query across machines, particularly the time spent moving records between them for joins and aggregations.

The practical distinction for George is between distributing one query and distributing many independent queries. A company can give each job a single machine and still put a large fleet to work. The combined company’s Lake Compute service follows that approach, assigning each worker one dbt model at a time.

## What data teams should maintain when reports are disposable

George expects AI to make it economical to generate far more reports for a single occasion. That shifts much of the data team’s work toward maintaining the definitions and models those reports depend on.

For questions that span several business systems, George [favors giving agents the warehouse models analysts already use](https://www.youtube.com/watch?v=jluFLznjXSo). Direct access to Salesforce or Jira is useful for taking an action or fetching a recently changed record. Asking an agent to investigate a business trend through those connections leaves it juggling several query languages with no straightforward way to join the records. **Fivetran** itself uses the Model Context Protocol to connect agents to its modeled data in BigQuery.

Even there, George found that agents gave poor answers when left to explore the warehouse unaided. His preferred solution is to keep a guide inside the database. In the open [Agents Schema](https://fivetran.com/docs/context-layer/agents-schema), an agent starts at `AGENTS.ROOT`, a directory pointing to tables that explain business terms, metrics and relationships between datasets. **Fivetran** draws much of that information from its existing Looker models. The data team can update the guide once for every agent that consults it.

That arrangement also gives companies a way to change AI providers without having to teach each new agent their business from scratch. George, Taylor and Tristan made that a central argument of their [November 2026 founders’ letter](https://www.fivetran.com/blog/founders-letter). Companies should retain control of their data, the rules that give it meaning and the tests they use to judge an agent’s answers, even as they change the software that does the work.

## Read the topics behind these talks

[Context engineering1](/topics/context-engineering)

## 1 conference talk

[![](https://i.ytimg.com/vi/jluFLznjXSo/hqdefault.jpg)▶ Watch ↗](https://www.youtube.com/watch?v=jluFLznjXSo)

AI Engineer Code Summit 202627:21

### [The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](/talks/jluFLznjXSo-new-job-data-team-is-providing-context)

[Explore the talk →](/talks/jluFLznjXSo-new-job-data-team-is-providing-context)

At a glance

The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran

Loading more talks and highlights…

Load more talks and highlights now

## References

  * [ai.engineer/talks/jluFLznjXSo-new-job-data-team-is-providing-context ↗](https://ai.engineer/talks/jluFLznjXSo-new-job-data-team-is-providing-context)



Conferences

[AI Engineer Europe 2027](/europe/2027)[AI Engineer Miami 2027](/miami/2027)[AI Engineer Code 2026](/code/2026)[AI Engineer Europe 2026](/europe/2026)[AI Engineer Miami 2026](/miami/2026)[AI Engineer NYC 2026](/nyc/2026)[AI Engineer Paris 2026](/paris/2026)[AI Engineer Shanghai 2026](/shanghai/2026)[AI Engineer Singapore 2026](/singapore/2026)[AI Engineer World's Fair 2026](/worldsfair/2026)[AI Engineer Code 2025](/code/2025)[AI Engineer Paris 2025](/paris/2025)[AI Engineer Summit 2025](/summit/2025)[AI Engineer World's Fair 2025](/worldsfair/2025)[AI Engineer World's Fair 2024](/worldsfair/2024)[AI Engineer Summit 2023](/summit/2023)

![AI Engineer](/aie-logo-wide.svg)

[GitHub](https://github.com/aiDotEngineer)[Twitter](https://twitter.com/aidotengineer)[LinkedIn](https://www.linkedin.com/company/aidotengineer/)[YouTube](https://www.youtube.com/@aiDotEngineer)[Code of Conduct](/conduct)[Privacy](/privacy)[Terms of Service](/tos)

© 2026 AI Engineer
