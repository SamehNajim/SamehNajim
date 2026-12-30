# Sameh Najim

**Lead .NET Engineer | Microservices | Distributed Systems | Cloud-Native Engineering | AI Engineering**

I build backend systems with .NET in Riyadh, Saudi Arabia. I have 10+ years of
experience, mostly on large government platforms: digital services, financial services
and the integrations between them.

## How I work

- **Start from the domain.** Service boundaries should follow business capabilities.
- **Assume things fail.** Messages arrive twice, dependencies time out and deployments
  go wrong, so I plan for that from the first design.
- **Make it observable.** Logs, metrics and traces are part of the feature.
- **Keep it simple.** I add a service, a queue or a cache when there is a measured need.

## Selected work

| Project | What it shows |
| --- | --- |
| [dotnet-failure-modes](https://github.com/SamehNajim/dotnet-failure-modes) | Lost updates, duplicate messages, cache stampedes and other backend failures, each with a test that reproduces it and a test that shows the fix. Includes guides to [distributed failures](https://github.com/SamehNajim/dotnet-failure-modes/blob/main/docs/distributed-failures.md) and [EF Core query costs](https://github.com/SamehNajim/dotnet-failure-modes/blob/main/docs/ef-core-queries.md) |
| [dotnet-observability-playbook](https://github.com/SamehNajim/dotnet-observability-playbook) | Why traces, metrics and logs fail to explain an incident. Each problem has a test that shows the telemetry broken and a test that shows it fixed, with OpenTelemetry, RabbitMQ and PostgreSQL |
| [dotnet-rag-starter](https://github.com/SamehNajim/dotnet-rag-starter) | Answers from documents, with citations, using pgvector. Vector, full-text and hybrid search are measured on the same questions, including where hybrid search did worse |
| [mcp-server-dotnet-examples](https://github.com/SamehNajim/mcp-server-dotnet-examples) | An MCP server that stays safe when the model is wrong. Covers tenant isolation, authorization, human approval and prompt injection |
| [AIAgent](https://github.com/SamehNajim/AIAgent) | A .NET 10 platform for running AI agents, with Clean Architecture, DDD, CQRS, a transactional outbox, multi-tenancy and provider failover. CI runs the tests, CodeQL and an image scan |
| [microservices-kubernetes-journey](https://github.com/SamehNajim/microservices-kubernetes-journey) | A 12-week lab on sagas, messaging, resilience and Kubernetes, built around one order system. In progress |
| [ai-engineering-journey](https://github.com/SamehNajim/ai-engineering-journey) | An 8-week plan for moving from .NET into AI engineering: RAG, agents, MCP and evaluation. In progress |

## Open source

My contributions and their real status are in the
[open-source contributions log](https://github.com/SamehNajim/open-source-contributions-log).
Selected pull requests, submitted and not yet merged when this was written:

- [npgsql/npgsql#6829](https://github.com/npgsql/npgsql/pull/6829): stop a failed transaction from being reported as committed in two-phase commit
- [DapperLib/Dapper#2331](https://github.com/DapperLib/Dapper/pull/2331): stop large unsigned values from turning negative in mapped members
- [dotnet/yarp#3099](https://github.com/dotnet/yarp/pull/3099): use `TimeProvider` for the rate limiter's delays
- [dotnet/EntityFramework.Docs#5617](https://github.com/dotnet/EntityFramework.Docs/pull/5617): stop the EF Core retry sample from losing data in an async transaction
- [dotnetcore/CAP#1831](https://github.com/dotnetcore/CAP/pull/1831): save the retry count, so failed messages stop being retried at the limit
- [rabbitmq/rabbitmq-website#2769](https://github.com/rabbitmq/rabbitmq-website/pull/2769): update the .NET examples in the RabbitMQ guides to the 7.x client
- [FluentValidation#2384](https://github.com/FluentValidation/FluentValidation/pull/2384): stop a test helper from blaming the wrong property
- [dotnet/docs#57305](https://github.com/dotnet/docs/pull/57305): repair the LDAP injection guidance and add an escaping example

## Skills

| Area | Technologies |
| --- | --- |
| Backend | C#, .NET, ASP.NET Core, Entity Framework Core, SQL Server |
| Architecture | Microservices, Domain-Driven Design, Clean Architecture, CQRS |
| Messaging and caching | RabbitMQ, Redis |
| Integration | Apigee proxies and flows, YARP, REST APIs, Camunda |
| Observability | Elasticsearch, Logstash, Kibana, Elastic APM, OpenTelemetry |
| Delivery | Docker, Kubernetes, Azure DevOps |
| Frontend | Vue.js |
| Current focus | AI engineering: RAG, AI agents, MCP and evaluation, with .NET and Python |

## Contact

Portfolio: [samehnajim.github.io](https://samehnajim.github.io/)

Email: [samehm903@gmail.com](mailto:samehm903@gmail.com)
