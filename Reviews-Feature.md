# Reviews Feature (specs 007 and 008)

The last feature built, delivered in two specs: **007** the backend service and **008** the web UI. It is
also the feature used to test AI tooling, so it is the best-documented one.

## What a student can do

- Rate a course **1 to 5 stars** with an optional comment (up to 500 characters), **only if enrolled**.
- Have **one review per course**: submitting again updates it.
- **Edit or delete** their own review (delete asks for confirmation).
- Anyone, signed in or not, can **read a course's reviews** and see its **average rating and count**, on the course page and on every catalog card.

## Spec 007: review-service (backend)

| Aspect | Decision |
|---|---|
| Port / database | 9006, database `review` (its own) |
| Enrollment check | A Feign call to the **existing** internal endpoint `GET /api/v1/internal/enrollments/{courseId}/{userId}`; enrollment-service was not changed |
| If the check fails | The write is **rejected with 503**, never silently allowed (fail closed) |
| One review per student per course | A unique constraint on `(user_id, course_id)`; a second submit updates the row (a deleted review is reactivated) |
| Delete | **Soft delete** (`status = DELETED`), excluded from lists and the average |
| Aggregate rating | **Computed on every read** from the service's own table; there is no stored copy that could drift |
| Validation | Rating 1 to 5, comment at most 500 characters, a small static blocked-word list; failures are 400 problem details |
| Messaging | **None.** No outbox, no RabbitMQ listener |

### Why no messaging

Every other state-changing service publishes events because another service reacts. Nothing reacts to a
review, so an outbox would be machinery with no reader. Constitution X (simplicity) points the same way. If
a later spec needs a cached rating on `course-service`, an outbox can be added then, following the
certificate-service template.

### Endpoints

| Method and path | Access | Purpose |
|---|---|---|
| `GET /api/v1/reviews/courses/{courseId}` | public | Paged list of active reviews, 20 per page (no explicit sort order yet, see [Known Issues and Roadmap](Known-Issues-and-Roadmap)) |
| `GET /api/v1/reviews/courses/{courseId}/summary` | public | Average rating and review count |
| `POST /api/v1/reviews/courses/{courseId}` | signed in | Create or update your review (201 or 200); 403 if not enrolled |
| `PUT /api/v1/reviews/{reviewId}` | owner | Edit |
| `DELETE /api/v1/reviews/{reviewId}` | owner | Delete (204); someone else's review is an identical **404** |
| `GET /api/v1/reviews/summaries?courseIds=a,b,c` | public | Batch summaries for 1 to 50 courses (added by spec 008) |

The gateway has two routes: reads are public, writes are protected by default.

## Spec 008: the UI

- **Catalog cards** show the star rating and count, or "No reviews yet". The catalog makes **one** batch request for all cards instead of one per card, and still works if that call fails.
- **Course page** shows the summary, the review list ("show more" paging) and the review form. A signed-out visitor is invited to sign in instead.
- A refusal (for example "not enrolled") is shown **with its reference code**.
- Review comments are rendered as text, so `<b>` shows literally.
- Types are generated from `specs/007-review-service/contracts/` and `specs/008-review-ui/contracts/`.

## Polish found by browser testing

A real-browser walkthrough with playwright-cli found, and the team fixed (each with a unit test):

1. A gateway timeout on the course page said "this course is no longer available". Now only a real 404 says that; other failures show the error and a **Try again** button.
2. The "you must be enrolled" error stayed on screen after enrolling. It now clears.
3. **Delete** had no confirmation. It now asks.
4. An empty login form said "wrong email or password". It now says "Enter your email and password" without calling the server.
5. A returning student saw "Enroll for free" for a course they already owned. The page now checks and shows "You're enrolled".
6. nginx sent no cache header for `index.html`, so browsers could keep an old build after a deploy. It now sends `Cache-Control: no-cache`.

## Out of scope (deliberately)

Moderation workflows, admin screens, replies, helpfulness votes, analytics, and sorting or filtering the
catalog by rating.
