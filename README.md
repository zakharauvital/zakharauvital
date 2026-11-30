## Vital Zakharau

Senior Backend Developer with 15+ years of experience in e-commerce, music tech and large distributed systems.

I build production microservices in **PHP (Symfony)** and, since 2025, **Go** — currently the checkout domain of
[21vek.by](https://www.21vek.by), the largest online hypermarket in Belarus (90+ microservices,
hundreds of thousands of orders a month). I contributed to more than 20 services; designed the
delivery, parcels and auto parts services from scratch, and develop and maintain the cart,
geo locations and delivery aggregator services. Tech Lead of an 18-developer backend department
in 2022–2023. Before that — a Big Data analytics platform for music distribution at
Cinq Music Group (ClickHouse).

I own services end to end: domain model, API, Kafka integrations, Helm charts, pipelines,
dashboards and alerts. A few results:

- Took part in migrating the delivery service to FrankenPHP worker mode, cutting p95 latency by about 20%,
  validated with k6 load tests
- Introduced WireMock across the company, removing test and dev environment dependency on adjacent systems
- Event-driven integrations over Kafka and RabbitMQ, including ERP (1C), with topic contracts in AsyncAPI
- Mutation testing with Infection at 90% MSI, enforced in CI

### Stack

- **Languages** — PHP 8, Go, SQL, Bash
- **PHP** — Symfony, Laravel, Doctrine ORM, FrankenPHP, PHPStan, Psalm, Deptrac
- **Go** — fasthttp, Gin, pgx, go-redis, goose, confluent-kafka-go, testify, zap, golangci-lint
- **Architecture** — microservices, DDD, CQRS, Clean and Onion Architecture, event-driven, Outbox and Inbox, Circuit Breaker
- **Data and Messaging** — PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, ClickHouse, Apache Kafka, RabbitMQ
- **API** — REST, OpenAPI, AsyncAPI, WebSockets
- **Infra** — Kubernetes, Helm, Docker, Istio, Kong, GitLab CI/CD, Grafana, Prometheus, Graylog
- **Testing** — TDD, PHPUnit, Codeception, testify, mutation testing (Infection), WireMock, k6
- **AI-assisted development** — Claude Code, MCP

### What's in here

Most of my production work lives in private corporate repositories. What is public here are
small experiments and benchmarks I run when a design decision needs numbers rather than opinions:

- [**php-rapira-example**](https://github.com/zakharauvital/php-rapira-example) —
  the Rapira application server in Dispatcher mode on PHP 8.5 and Alpine: Rapira and the PHP
  embed SAPI built from source for musl, k6 load and stress tests with CPU limits
- [**go-sharded-ttl-cache**](https://github.com/zakharauvital/go-sharded-ttl-cache) —
  thread-safe sharded in-memory TTL cache in Go: RWMutex shards, maphash, background cleanup,
  deterministic tests on `testing/synctest`, benchmarks, CI with golangci-lint and the race detector
- [**go-protobuf-example**](https://github.com/zakharauvital/go-protobuf-example) —
  Protocol Buffers in Go: buf code generation, binary and JSON serialization, schema compatibility
  checks and a byte-by-byte walkthrough of the wire format
- [**redis-mget-get-pipeline-benchmark**](https://github.com/zakharauvital/redis-mget-get-pipeline-benchmark) —
  MGET vs sequential GET vs pipeline in Redis, measured from PHP
- [**tarantool**](https://github.com/zakharauvital/tarantool) — hands-on research into Tarantool as an
  application server and data store
- [**LoD**](https://github.com/zakharauvital/LoD) — the Law of Demeter in PHP: what breaking it costs
  and how to fix it
- [**go-binary-search-example**](https://github.com/zakharauvital/go-binary-search-example) — binary
  search in Go

### Certifications

Thank Go! Golang in Practice (Stepik, with distinction) · Dive Into Refactoring (Refactoring.Guru) ·
Non-Relational Databases (OTUS)

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/vital-zakharau-01329833/) · zakharau.vital@gmail.com · Telegram: @vitalzak
