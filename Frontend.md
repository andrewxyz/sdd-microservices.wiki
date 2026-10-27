# Frontend

`frontend/` is the student web app: a **React 19** single-page app in **TypeScript (strict)**, built with
**Vite**, routed with **React Router**, styled with **Tailwind CSS v4**, and served in production by
**nginx** on host port **9100**. It is its own application root (own `package.json`, own build) and is not
part of the Maven build.

## Pages

| Page | What it does |
|---|---|
| Catalog (`/`) | Public course list with search, category, level and free-only filters; each card shows its **rating and review count** |
| Course detail (`/courses/:id`) | Description, lesson outline, **reviews section and review form**, and the enroll panel (free: one click; paid: three test cards) |
| Register / Login (`/register`, `/login`) | Account creation and sign-in, with a return-to-page after login |
| My courses | The student's enrollments with progress bars |
| Learn (`/learn/:courseId`) | Lesson reader with a sidebar, tick-off per lesson and a live progress bar |
| Account | Profile, payment history, certificates, sign-out |
| Verify | Public certificate check by code |
| Not found | Friendly 404 |

## Rules it follows (constitution XI to XIII)

- **No UI framework and no state library.** React state and context, plus the router's own APIs. Every new runtime dependency needs a written justification.
- **Same-origin only.** The browser only calls `/api/...`; nginx (and the Vite dev server) proxy that to the gateway. No absolute backend URL appears in the code, so no CORS configuration is needed.
- **Generated types.** `npm run gen:api` turns the OpenAPI files in `specs/*/contracts/` into `src/api/generated/*.ts`. A contract change becomes a compile error, not a runtime surprise.
- **Session safety.** The access token lives in memory only; the refresh token in `sessionStorage`; nothing in `localStorage`, cookies or URLs.
- **Single-flight token refresh.** Several requests that hit a 401 at once share one refresh call, because the backend treats reuse of a rotated refresh token as theft and revokes the session.
- **Text is text.** Server-provided text is always rendered as text; `dangerouslySetInnerHTML` is forbidden. A review containing `<b>` is shown literally.
- **Every error has a reference code.** The backend's `correlationId` is shown to the user so a support report can be traced to the exact log line.

## How checkout works in the UI

The `useCheckout` hook is a small state machine and the most carefully specified piece of the app, because
it is the one that handles payment:

- The idempotency key is **reused** across network failures and 503s (a safe retry of the same attempt) and **regenerated** only after a final business outcome such as a decline.
- After a successful payment it **polls enrollment once a second for up to 15 s**, then shows "enrollment is still being confirmed" instead of failing.
- A returning student who already owns the course sees "You're enrolled" instead of a second checkout.

## Source layout

```text
frontend/
  scripts/gen-api.mjs      # registers the OpenAPI contracts and generates types
  nginx/default.conf.template  # SPA fallback, /api proxy, security headers, no-cache index.html
  src/
    api/        client.ts (request, refresh), problem.ts (errors), endpoints.ts, generated/
    auth/       session, provider, useAuth
    components/ CourseCard, StarRating, ReviewForm, ReviewList, EnrollPanel, Field, ErrorNotice ...
    hooks/      useCheckout
    pages/      CatalogPage, CourseDetailPage, LearnPage, AccountPage, ...
```

## Delivery notes

- The nginx container sends `Content-Security-Policy: default-src 'self'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`.
- `index.html` is served with `Cache-Control: no-cache` so browsers pick up a new build after a deploy (a stale bundle was found during browser testing; see [Lessons Learned](Lessons-Learned)).
- The colourful design (gradient headers, level badges, status pills) came from migrating to Tailwind v4 at the owner's request. Constitution XI still says plain CSS, so the deviation is recorded in [Known Issues and Roadmap](Known-Issues-and-Roadmap).

## Theme

The look (currently Shopify Polaris, light only) is defined by semantic tokens in `frontend/src/styles.css`; components never use raw palette colours. See [UI/UX Pro Max](UI-UX-Pro-Max) for how it was chosen, the accessibility trade-offs and how to change it.
