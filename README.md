# Hi, I'm Ibrahim 👋

### Software Engineer | .NET · Java · Angular · Cloud

I'm a software engineer focused on building secure, maintainable enterprise applications.

My experience and interests include backend and fullstack development, identity and access management, cloud technologies, software architecture, and AI integration.

### 🛠️ Tech Stack

- **Backend:** C#, ASP.NET Core, Java, Spring Boot, Jakarta EE
- **Frontend:** Angular, TypeScript, React
- **Security:** OAuth 2.0, OpenID Connect, Keycloak, Duende IdentityServer, JWT, RBAC
- **Data & Persistence:** PostgreSQL, MySQL, SQL, Entity Framework Core, Redis
- **Architecture:** Clean Architecture, REST APIs, CQRS
- **Tools:** Docker, Git, CI/CD, Automated Testing, OpenTelemetry, Grafana
- **AI Integration:** Semantic Kernel, RAG, LLM Tool Calling

### 🚀 Featured Projects

**[Logistics Tender Workflow](https://github.com/erata/logistics-tender-demo)** — .NET 10 · Blazor · Azure

A logistics procurement case study: buyers compare carrier offers, award exactly one and turn it into a contract with a simulated digital signature. Built with ASP.NET Core, Blazor Interactive Server, EF Core, PostgreSQL and Azure (Blob Storage, Service Bus, Container Apps).

The project demonstrates:

- Concurrency-safe awards with row locks, optimistic concurrency and a partial unique index, proven by deterministic tests
- Idempotent processing of duplicate signature events, also through an Azure Service Bus queue with dead-lettering
- Write-once contract archive in Azure Blob Storage, managed identity instead of keys, Bicep templates for Azure Container Apps
- Azure locally: Azurite and the Service Bus emulator, used by the integration tests through Testcontainers
- OpenTelemetry traces, metrics and logs with Grafana, Prometheus, Jaeger and Loki
- Keycloak login with OpenID Connect, xUnit, bUnit and Playwright tests, Docker, Kubernetes, CodeQL and Trivy in GitHub Actions

**[VirtualBank — Permission-Aware AI Banking Assistant](https://github.com/erata/virtual-bank-agent)**

A security-focused, fullstack banking reference application built with ASP.NET Core, Angular, Keycloak, PostgreSQL and Semantic Kernel.

The project demonstrates:
- Permission-aware AI tool calling
- Fine-grained authorization at data and tool level
- PostgreSQL Row-Level Security (RLS)
- Retrieval-Augmented Generation (RAG) with pgvector
- Clean Architecture and automated testing
- Human-confirmed banking operations

**[Backend Engineering Lab — Java & .NET](https://github.com/erata/backend-engineering-lab)**

A comparative backend engineering lab exploring concurrency, performance, correctness and architectural trade-offs across Spring Boot, Jakarta EE and ASP.NET Core.

The project includes eight practical labs covering:
- Concurrency, thread safety and asynchronous programming
- Virtual threads and multicore processing
- Caching, Redis and distributed locking
- Dependency Injection, SOLID and Domain Events
- Performance benchmarking with JMH, BenchmarkDotNet and k6
- Observability and resource management

### 💼 Professional Focus

My professional experience includes enterprise software development, backend and fullstack applications, API integration, identity and access management, and software quality.

I focus on building secure, maintainable systems and improving existing applications through modern architectures and automated testing.

Alongside my professional work, I explore AI integration, security-focused system design and backend performance engineering through independent projects such as [VirtualBank](https://github.com/erata/virtual-bank-agent), [Logistics Tender Workflow](https://github.com/erata/logistics-tender-demo) and [Backend Engineering Lab](https://github.com/erata/backend-engineering-lab).

### ✍️ Technical Writing

I write technical articles in English and Turkish, sharing practical insights, architectural decisions, and lessons learned from software engineering.

- [Medium](https://medium.com/@ibrahimerata)
- [Webritmi](https://webritmi.com)

---

[Explore my repositories](https://github.com/erata?tab=repositories)
