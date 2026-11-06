# LearnHub

**LearnHub** is an online learning platform (think a small Udemy or Coursera) built as a **Spring Cloud
microservices backend** and a **React web app**, developed end to end with **spec-driven development**
using [GitHub Spec Kit](https://github.com/github/spec-kit) and Claude Code.

Students browse a catalog, enroll in free or (simulated) paid courses, work through lessons, track their
progress, collect a **verifiable certificate**, receive emails, and **rate and review** the courses they took.

Repository: <https://github.com/andrewxyz/sdd-microservices>

## At a glance

| | |
|---|---|
| Backend | Java 21, Spring Boot 3.5.15, Spring Cloud 2025.0.3 (Gateway, Eureka, Config Server, OpenFeign, Resilience4j) |
| Frontend | React 19, TypeScript (strict), Vite, React Router, Tailwind CSS v4, served by nginx |
| Data | PostgreSQL 16, one database per service, Flyway migrations |
| Messaging | RabbitMQ 4.3, one topic exchange `learning.events` |
| Email | Mailpit (local capture only) |
| Monitoring | Prometheus (metrics, 24 h history) and Grafana (2 dashboards, 3 alerts), provisioned from files |
| Packaging | Docker Compose, one command to start everything |
| Services | 3 infrastructure + 7 business + 1 echo/verification service |
| Specs | 8 (001 to 008), each with spec, plan, tasks and contracts |
| Built | 17 to 26 October 2026 |

## Start here

| If you want to... | Read |
|---|---|
| Understand how the project came together | [Project Story](Project-Story) |
| See how the system is built | [Architecture](Architecture) and [Services](Services) |
| Run it on your machine | [Getting Started](Getting-Started) |
| Understand the web app | [Frontend](Frontend) |
| Understand the working method and the rules | [Spec-Driven Development](Spec-Driven-Development) |
| See how it is tested | [Testing](Testing) |
| Read about the reviews feature end to end | [Reviews Feature](Reviews-Feature) |
| Watch the platform with Prometheus and Grafana (dashboards, alerts, queries, every code change) | [Monitoring](Monitoring) |
| See the AI tooling experiments (graphify, Obsidian, Playwright) and their honest results | [Tooling Experiments](Tooling-Experiments) |
| Read the security audit results and what they mean | [Security Audits](Security-Audits) |
| See how the repo keeps AI sessions reliable (CLAUDE.md, feature list, progress log) | [Harness Engineering](Harness-Engineering) |
| Learn what went wrong and what was learned | [Lessons Learned](Lessons-Learned) |
| See what is unfinished and what comes next | [Known Issues and Roadmap](Known-Issues-and-Roadmap) |

## The ten-second tour

```mermaid
flowchart LR
  B[Browser] --> N[nginx :9100]
  N -->|/api/| G[api-gateway :9080]
  G --> A[auth :9001]
  G --> C[course :9002]
  G --> E[enrollment :9003]
  G --> P[payment :9004]
  G --> CE[certificate :9005]
  G --> R[review :9006]
  P -. payment.succeeded .-> Q((RabbitMQ))
  Q -.-> E
  E -. enrollment.created / course.completed .-> Q
  Q -.-> CE
  Q -.-> NO[notification :9007]
  CE -. certificate.issued .-> Q
```

Every client call goes through the gateway. Services never read each other's databases; they ask each
other over HTTP (with circuit breakers) or react to events.

## Documents in the repository

- [README](https://github.com/andrewxyz/sdd-microservices/blob/master/README.md): quick start, ports, feature summaries
- [HOWTORUN](https://github.com/andrewxyz/sdd-microservices/blob/master/HOWTORUN.md): a long, step-by-step walkthrough with expected output
- [ARCHITECTURE](https://github.com/andrewxyz/sdd-microservices/blob/master/ARCHITECTURE.md): the full solution architecture with trade-offs and a migration path
- [Constitution](https://github.com/andrewxyz/sdd-microservices/blob/master/.specify/memory/constitution.md): the rules the code is held to
- [specs/](https://github.com/andrewxyz/sdd-microservices/tree/master/specs): all eight specifications
- [docs/](https://github.com/andrewxyz/sdd-microservices/tree/master/docs): the graphify A/B test and the Playwright guide
