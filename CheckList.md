# Senior .NET Full-Stack Interview Prep Checklist

**Profile:** 9 years .NET / .NET Core · 5 years Angular, SQL Server, AWS, Web API, microservices

**Legend:** `[x]` = covered in your notes · `[ ]` = to prepare (tick it off as you finish)

At this level, interviewers expect design decisions and trade-offs, not just definitions. Back up every skill with one real example from your work.

---

## Tier 1: Highest Weight at Your Level

### 1. Project story (prepare 1–2 projects)
- [x] Architecture and tech stack, explained end to end
- [x] Your exact role and the decisions you made
- [ ] Trade-offs you chose (and what you rejected)
- [ ] Scale numbers: users, requests per minute, data size
- [ ] Performance wins and measurable results

### 2. Production issues and scenarios (use STAR: Situation, Task, Action, Result)
- [x] Slow API, 10,000 requests/min, production-only bugs, concurrent updates, external API failures
- [ ] One real incident you debugged: logs, root cause, fix (e.g. the Socket Exhaustion story)
- [ ] One performance optimization story with before/after numbers
- [x] One story where you handled a failed deployment or rollback

### 3. Leadership and process
- [x] Code reviews and how you give feedback
- [x] Mentoring juniors
- [ ] Design discussions and handling disagreement
- [x] Agile / Scrum, estimation, working with stakeholders
- [x] Why you are moving, notice period, and salary answers

---

## Tier 2: Core Technical Depth

### C# and .NET
- [x] OOPS, generics, delegates, collections, DI lifetimes, middleware, Options pattern, filters, CancellationToken, Task.Run, `async` / `await`, Memory and GC
- [ ] `async` / `await` internals, ConfigureAwait
- [ ] Threading: `lock`, `SemaphoreSlim`, thread safety, `Parallel`
- [ ] The `IDisposable` pattern
- [ ] Newer C# features: records, nullable reference types, pattern matching
- [ ] What changed from .NET Framework to .NET 6 / 8 / 9

### Web API and Security
- [x] REST, status codes, idempotency, JWT, CORS, refresh-token flow
- [ ] OAuth2 / OpenID Connect, 
- [ ] Role-based vs Claim-based vs policy-based authorization
- [ ] OWASP basics: SQL injection, XSS, CSRF, secrets management
- [x] API versioning, rate limiting, pagination and filtering design, DTO vs entity

### SQL Server (5 years means deep questions)
- [x] Indexes, joins, CTE, window functions, deadlocks, ACID
- [x] Execution plans and index tuning
- [ ] Isolation levels and transactions
- [x] Stored procedure optimization
- [ ] Pagination approaches, normalization

### EF Core
- [x] Loading strategies, repository and unit of work
- [ ] Change tracking and `AsNoTracking`
- [ ] Migrations
- [ ] Concurrency with RowVersion
- [ ] EF Core vs Dapper

### Angular (5 years)
- [x] Lifecycle hooks, RxJS, change detection, signals, lazy loading, guards
- [x] HTTP interceptors
- [ ] NgRx / state management
- [ ] Standalone components and the new `@if` / `@for` syntax
- [x] Performance tuning (OnPush, `trackBy`, `@defer`)
- [ ] Jasmine / Karma testing
- [ ] Project and module structure for large apps

---

## Tier 3: Architecture, Microservices, and Cloud

### Microservices and design
- [x] SOLID, CQRS, Saga, API Composition, Circuit Breaker, gRPC, RabbitMQ, Polly, Option Pattern
- [ ] Clean architecture and DDD basics
- [ ] Outbox pattern
- [ ] Distributed tracing
- [ ] Eventual consistency
- [x] Why, or why not, to choose microservices over a monolith

### AWS (5 years: explain a real setup, not definitions)
- [ ] **Compute:** EC2, ECS / EKS, Lambda
- [x] EC2, S3, CloudWatch, CodePipeline or GitHub Actions, API Gateway
- [ ] **Data:** RDS, DynamoDB
- [ ] **Messaging:** SQS, SNS
- [ ] **Edge and API:** CloudFront
- [ ] **Security and operations:** IAM, VPC, Secrets Manager
- [ ] **Infrastructure and delivery:** CloudFormation / CDK, 
- [x] How your .NET app was deployed, monitored, scaled, and secured on AWS

---

## Tier 4: Supporting Skills

### Testing
- [ ] xUnit / NUnit, Moq
- [ ] Unit vs integration tests
- [ ] SonarQube and code coverage

### DevOps
- [ ] Git workflows: merge vs rebase, cherry-pick, resolving conflicts
- [ ] CI/CD pipeline design
- [ ] Docker basics (Dockerfile, multi-stage builds, compose)
- [ ] Kubernetes concepts: pod, deployment, service

### Observability
- [ ] Logging with Serilog
- [ ] Metrics and alerts
- [ ] Health checks

---

## How to Use This

- **Back up every claim.** "5 years of AWS" invites questions about real usage, so prepare one concrete example per skill.
- **Fill the unchecked items in Tiers 1 and 2 first.** That is where senior candidates lose the most points.
- Rehearse your self-introduction and the C# vs .NET answer aloud.
