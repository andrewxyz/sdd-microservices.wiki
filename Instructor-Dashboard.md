# Instructor Dashboard (spec 009)

Instructors see how their own courses are doing; administrators see platform-wide totals. It is a new backend service, `analytics-service` (port 9008), one small addition to `course-service`, a gateway route and the first instructor pages in the web app.

## What users see

- **Overview** (`/instructor`): totals (students enrolled, revenue, completions, certificates) and a sortable table with one row per course, including drafts and archived courses (zeros when quiet). Completion rate is completions divided by enrollments, 0% when there are no enrollments. Administrators also get the top courses by revenue.
- **Course detail** (`/instructor/courses/:id`): totals, a funnel (enrolled, completed, certificate), and enrollments per day for 7, 30 or 90 days (default 30) with zero-filled gaps. The chart has a data-table alternative for keyboard and screen-reader users.
- **Freshness:** figures appear within about 10 seconds of the event. A Refresh button and a "Last updated (UTC)" time are shown; there is no polling.
- Money is USD from whole cents; days are UTC.

## How it works

```
payment / enrollment / certificate  --events-->  RabbitMQ analytics.q  -->  analytics-service  -->  analytics DB
                                                                                   ^
browser --> gateway /api/v1/instructor/** (INSTRUCTOR, ADMINISTRATOR) ------------+--> course-service (Feign, at query time)
```

- **Consumer:** one queue bound to four events on `learning.events`. Each message runs in one transaction: record the event id in `processed_events` (a duplicate is acknowledged and skipped), then an atomic upsert into `course_daily_stats` for the course and the UTC day of the event. Three attempts with a one-second backoff, then the message goes to `analytics.q.dlq`; malformed messages go straight there.
- **No personal data** is stored: only course id, day and four counters.
- **Ownership at query time:** which courses belong to an instructor is asked of `course-service` over Feign when the dashboard is opened, never while an event is processed. A non-owner gets the same 404 as an unknown course.
- **Fail closed:** if `course-service` is unreachable or the circuit is open, the API returns 503 with problem details and no numbers; the page shows "temporarily unavailable" and a reference code.
- **Access:** the gateway allows only INSTRUCTOR and ADMINISTRATOR (student 403, anonymous 401); the service checks the role again. The frontend `RequireRole` guard is a convenience, the backend enforces access.

## Verification

- analytics-service: 52 unit tests and 13 Testcontainers classes (duplicate delivery counts once, 20 concurrent events give exact sums, out-of-order events give the same totals, malformed message reaches the DLQ, UTC day boundary, access control, no personal data, circuit open gives 503).
- Frontend: 155 Vitest tests; browser walkthrough in Edge (sorting, 7/30/90 toggle, data table, phone width, 404, student not-allowed, 503 and recovery).
- Live stack smoke test: 6 of 6 new checks plus the 28 earlier ones.

## Things learned

- The test payment token is `sim-success`, not `tok_success`.
- Resilience4j settings in YAML did not apply to Feign circuits (the circuit id is per method, not the client name), so the circuit never opened. The service sets them in code. Other services probably share this gap.
- Adding a service touches several hand-kept lists (Dockerfile poms, `ProvisionScriptIT`, `ComposeFileTest`, preflight fixture, smoke test).
- The constitution gained Principle XIV (read-model services) and port 9008 (v1.3.2).

Spec and plan: `specs/009-instructor-dashboard/` in the repository.
