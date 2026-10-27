# Services

Three infrastructure services, seven business services and one verification service. Every service follows
the same layout under `com.example.learnhub.<service>`: `api`, `application`, `domain`, `infrastructure`.
All REST paths start with `/api/v1`.

## Infrastructure

| Service | Port | Responsibility |
|---|---|---|
| **discovery-server** | 9761 | Eureka registry. Every other service registers here; hosts and ports are never hard-coded. Basic auth outside the `local` profile (health probes stay open). |
| **config-server** | 9888 | Serves `backend/config-repo/` (shared defaults, per-service files). Services start with a non-optional config import and fail fast if it is unreachable. Editing a file there changes a running service within about 10 s, with no restart. |
| **api-gateway** | 9080 | The only client entry point. Routes by service name, verifies JWTs, applies CORS and rate limits (a general bucket and a stricter one for certificate verification), adds correlation IDs, converts errors to problem details. Every route is **protected unless explicitly marked public**. |
| **echo-service** | 9099 | Platform verification only: routing, load spreading and failover smoke tests. Not part of the product. |

## Business services

### auth-service (9001)
Accounts, login and sessions. BCrypt password hashing, JWT access tokens (15 min) and **rotating refresh
tokens** (30 days). The first administrator is created once at startup from `ADMIN_EMAIL` / `ADMIN_PASSWORD`.
- Public: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`
- Protected: `GET /auth/me`, logout, `PATCH /auth/accounts/{id}/role` (administrator only)
- Database: `auth`. No events.

### course-service (9002)
The catalog: categories, courses, lessons, and the publish/archive lifecycle.
- Public: `GET /courses` (search, filter, sort, paging), `GET /courses/{id}`, `GET /categories`
- Protected: instructor create/edit/delete of courses and lessons (with `ETag`/`If-Match`), publish, archive, `GET /my/courses`, `GET /courses/{id}/content` (**only for enrolled students**)
- Internal (not routed): `GET /internal/courses/{id}` used by payment, enrollment, certificate and notification services
- Calls: `enrollment-service` to check enrollment before releasing lesson content. Database: `course`. No events.

### payment-service (9004)
Checkout with an **idempotency key**, and a **simulated payment provider** driven by three test tokens
(`sim-success`, `sim-decline`, `sim-unavailable`). No real card data is ever handled.
- Protected: `POST /checkouts`, `GET /payments/**` (your own only)
- Publishes `payment.succeeded` through the outbox. Calls `course-service` for price and published state. Database: `payment`.

### enrollment-service (9003)
Turns successful payments into enrollments, tracks lesson progress and detects course completion exactly once.
- Protected: `GET /enrollments`, `PUT`/`DELETE /enrollments/{courseId}/lessons/{lessonId}/complete`, `GET /enrollments/{courseId}/progress`
- Internal (not routed): `GET /internal/enrollments/{courseId}/{userId}` returning `{enrolled, enrolledAt}`; used by course-service and review-service
- Consumes `payment.succeeded`; publishes `enrollment.created` and `course.completed`. Calls `course-service` for the lesson set. Database: `enrollment`.

### certificate-service (9005)
Issues exactly one certificate per student per course when `course.completed` arrives.
- Protected: `GET /certificates/mine`
- Public (strict rate limit): `GET /certificates/verify/{code}`: says whether a code is valid, the course title and the date, and nothing about the holder
- Consumes `course.completed`; publishes `certificate.issued`. Calls `course-service` for the title. Database: `certificate`.

### notification-service (9007)
Sends a plain-text email for each `enrollment.created` and `certificate.issued`, captured locally by Mailpit
at <http://localhost:9825>. A redelivered event never sends a second email; a failing message is retried
three times, then set aside in a dead-letter queue. No gateway route. Calls `auth-service` for the email
address and `course-service` for the title. Database: `notification` (a sent-notification log for de-duplication).

### analytics-service (9008)
Read model behind the instructor dashboard. See [Instructor Dashboard](Instructor-Dashboard) for the details.
Consumes `payment.succeeded`, `enrollment.created`, `course.completed` and `certificate.issued`; database `analytics`.

### review-service (9006)
Ratings and reviews. See [Reviews Feature](Reviews-Feature) for the details.
- Public: `GET /reviews/courses/{courseId}`, `GET /reviews/courses/{courseId}/summary`, `GET /reviews/summaries?courseIds=a,b,c` (batch, up to 50)
- Protected: `POST /reviews/courses/{courseId}` (create or update your review), `PUT` / `DELETE /reviews/{reviewId}` (owner only)
- Calls `enrollment-service`. Publishes and consumes nothing. Database: `review`.

## Who calls whom

| Service | Calls (Feign + circuit breaker) | Publishes | Consumes |
|---|---|---|---|
| auth | none | none | none |
| course | enrollment | none | none |
| payment | course | `payment.succeeded` | none |
| enrollment | course | `enrollment.created`, `course.completed` | `payment.succeeded` |
| certificate | course | `certificate.issued` | `course.completed` |
| review | enrollment | none | none |
| notification | auth, course | none | `enrollment.created`, `certificate.issued` |
| analytics | course (at query time only) | none | `payment.succeeded`, `enrollment.created`, `course.completed`, `certificate.issued` |

Every Feign client has timeouts, a Resilience4j circuit breaker and a fallback, and every Feign client has
a contract test.

## Shared libraries

| Library | Contents |
|---|---|
| `shared-events` | The versioned event envelope and routing-key rule |
| `platform-common` | Problem-details error handling, correlation-ID propagation, structured JSON logging, `IdentityHeaders` (`X-User-Id`, `X-User-Role`), registry and config wiring |

## API contracts

Each spec keeps OpenAPI files under `specs/<nnn>/contracts/`. The frontend generates its TypeScript types
from them. Browse them in the repository: [specs](https://github.com/andrewxyz/sdd-microservices/tree/master/specs).
