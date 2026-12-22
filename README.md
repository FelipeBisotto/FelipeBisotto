# Felipe Bisotto

Full Stack Software Engineer in Porto Alegre, Brazil, with a strong backend focus.
4+ years building APIs, ERP integrations, async workflows and AI-powered automation.

### Core stack
TypeScript · Node.js · NestJS · PostgreSQL · React · Next.js

### Also worked with
- **Languages:** JavaScript, SQL, Python, Java, C#, Go
- **Backend:** FastAPI, Spring Boot, REST APIs, Prisma, TypeORM
- **Data and messaging:** MySQL, MongoDB, Redis, RabbitMQ, Kafka; outbox, idempotent consumers, sagas
- **Cloud and DevOps:** AWS (S3, Cognito), Docker, Kubernetes, Terraform, GitHub Actions
- **Quality and observability:** TDD, Vitest, pytest, Testcontainers, OpenTelemetry,
  Grafana (Tempo, Loki, Prometheus), Sentry, SigNoz
- **AI:** AI agents, RAG, MCP, structured outputs

### Portfolio
- **[Requirements Guide](https://github.com/FelipeBisotto/requirements-guide)**
  Critical systems, such as aircraft, cars, trains and medical devices, depend on carefully
  written requirements. Why doesn't the software we use every day?
  A practical guide to functional and non-functional requirements based on INCOSE writing rules,
  EARS and ISO/IEC 25010, with criticality levels, templates, worked examples, an agent skill and
  an experimental AI agent that turns a product brief into requirements.
- **[FbbStock: Inventory Management Platform](https://github.com/FelipeBisotto/inventory-management-platform)**
  Full stack inventory system built solo: FastAPI, PostgreSQL, React and TypeScript.
  Stock as an auditable ledger with concurrency-safe sales, dashboard, CSV/PDF reports and a
  natural-language assistant. A RabbitMQ worker reserves and releases stock for orders,
  idempotently. Traces, metrics and logs over OpenTelemetry. 146 tests (95% backend coverage),
  CI, requirements docs and ADRs.
- **[FbbStock Platform](https://github.com/FelipeBisotto/fbbstock-platform)**
  The services around FbbStock. An Order & Checkout service (NestJS, PostgreSQL, RabbitMQ)
  that confirms orders through a saga with the inventory, with a transactional outbox, idempotent
  consumers, retries and a dead letter queue, tested against real databases with Testcontainers.
  A shared OpenTelemetry stack (Collector, Tempo, Prometheus, Loki, Grafana) where one trace
  follows an order across both services and the broker. 52 tests (93% line coverage), CI and ADRs.


### University projects
Team projects from my Software Engineering degree at PUCRS.

- **[Amores Fati Hub API](https://github.com/amores-fati/hub-backend)**
  NestJS, TypeORM, hexagonal architecture. My part: database migrations, e2e tests,
  reports and XLSX export, password reset.
- **[WimBelemDon+ API](https://github.com/AGES-WimBelemDon/backend)**
  NestJS, Prisma. My part: student, activity and assessment modules, unit tests.
- **[Escapa! API](https://github.com/AGES-ESCAPA/Backend)**
  Java, Spring Boot. One of the project managers; also built the course modules feature,
  admin endpoints and tests.
- **[RSA-PSS digital signatures](https://github.com/FelipeBisotto/assinatura-digital-rsa)**
  Python, cryptography.

[LinkedIn](https://www.linkedin.com/in/felipe-bento-bisotto) · [felipebisotto.com](https://felipebisotto.com)
