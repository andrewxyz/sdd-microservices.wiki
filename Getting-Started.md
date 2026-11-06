# Getting Started

The shortest path from a fresh clone to a running platform. The long version, with the expected output of
every step, is [HOWTORUN.md](https://github.com/andrewxyz/sdd-microservices/blob/master/HOWTORUN.md).

## You need

- **Docker** with Compose v2 (`docker compose version` must work). On Windows the project was run with Docker inside **WSL2**.
- About **8 GB of RAM** available to Docker. Building every image at once can exhaust a smaller WSL VM; see the tip below.
- **Java 21 and Maven** only if you want to run the backend tests outside Docker.
- **Node 24+** only if you want to run the frontend tests or the dev server.

## Start everything

```bash
git clone https://github.com/andrewxyz/sdd-microservices.git
cd sdd-microservices
cp .env.example .env        # then replace the change-me values with your own secrets
scripts/up.sh               # preflight checks, build, start, wait until healthy
```

`up.sh` checks that Docker works, every setting in `.env` is present, and every host port is free before it
starts anything. A cold start (no images yet) took about **457 s** when measured; a warm start about **104 s**.

> **Tip for small machines:** build images one at a time before starting, for example
> `for s in discovery-server config-server auth-service ...; do docker compose build $s; done`, then run
> `scripts/up.sh`. Building all at once crashed a 7.5 GB WSL VM during development.

> Services register with the registry a few seconds after they report healthy, so the first request
> through the gateway can answer 503 for up to about 30 s. Retry and it clears.

## Where things are

| What | URL |
|---|---|
| **The web app** | <http://localhost:9100> |
| API gateway | <http://localhost:9080> |
| Eureka registry | <http://localhost:9761> |
| Config server | <http://localhost:9888> |
| RabbitMQ console | <http://localhost:9673> |
| Mailpit (captured emails) | <http://localhost:9825> |
| Grafana (dashboards and alerts; needs `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` in `.env`) | <http://localhost:9030> |
| Prometheus (metrics, scrape targets) | <http://localhost:9090> |

## First steps in the app

1. If the catalog is empty, run `scripts/seed-demo.sh` (it only seeds an empty catalog).
2. Open <http://localhost:9100>, click **Create account**, and register.
3. Open a free course and click **Enroll for free**. A paid course shows three **test cards**; pick "succeeds". No real money is involved, ever.
4. Read the lessons and tick them off. When the last one is done, a **certificate** appears under your account.
5. Open <http://localhost:9825> to see the enrollment and certificate emails.
6. On a course page, leave a **rating and review**.

## Stop, restart, reset

| Action | Command | Effect |
|---|---|---|
| Stop | `docker compose down` | Containers removed, data kept |
| Restart | `scripts/up.sh` | Starts again with the same data |
| Reset | `docker compose down -v` | Containers **and all data** removed |

## Check that it works

```bash
scripts/smoke-test.sh              # health, databases, broker, mail, gateway, registry
scripts/smoke-test.sh --scale      # also: two echo copies, load spread, a crashed copy
scripts/smoke-test.sh --lifecycle  # also: data survives a restart, and down -v wipes it
```

## Developing

```bash
mvn -f backend/pom.xml verify          # unit + Testcontainers integration tests (needs Docker)
cd frontend && npm ci && npm test      # 89 Vitest tests
cd frontend && npm run dev             # dev server on :9100 proxying /api to the gateway
cd frontend && npm run gen:api         # regenerate API types from the OpenAPI contracts
```

Changing a setting: edit a file in `backend/config-repo/` and a running service picks it up within about
ten seconds, with no rebuild or restart.

Adding a service: copy `backend/echo-service`, register it in `backend/pom.xml`, add its settings in
`config-repo`, a gateway route in `api-gateway.yml`, and a Compose entry. Registration, health probes,
logging and correlation IDs arrive from `platform-common`; you write no wiring code.
