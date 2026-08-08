# Architecture

## Tech stack

| Layer         | Technology                            | Notes                                            |
| ------------- | ------------------------------------- | ------------------------------------------------ |
| Framework     | Next.js 15 (App Router)               | Server Components by default                     |
| Language      | TypeScript                            | strict, path alias `@/*` → `src/*`               |
| Styling       | Tailwind CSS 3 + custom CSS variables | Design tokens in `src/app/globals.css`           |
| Database      | PostgreSQL (Neon)                     | `prisma/schema.prisma`                           |
| ORM           | Prisma 5                              | Client singleton in `src/lib/prisma.ts`          |
| Auth          | NextAuth v5 beta                      | Credentials provider, JWT, role in session       |
| Images        | Cloudinary                            | `next.config.js` allowlists `res.cloudinary.com` |
| Rate limiting | In-memory                             | `src/lib/rate-limit.ts` (Map store)              |
| Logging       | pino                                  | `src/lib/logger.ts`                              |
| Validation    | zod                                   | `zod@^4`                                         |
| Tests         | jest + ts-jest                        | `src/__tests__/*.test.ts`                        |
| Git hooks     | husky + lint-staged                   | runs ESLint/Prettier on staged files             |

## Top-level structure

```
wijha/
├── prisma/
│   └── schema.prisma        # 15 models (source of truth)
├── scripts/
│   ├── seed.ts              # Idempotent seed (safe to re-run)
│   ├── backup.ts            # pg_dump to backups/, 30-day retention
│   └── cleanup.ts           # Old backup cleanup
├── src/
│   ├── app/                 # App Router pages + API routes
│   │   ├── page.tsx         # Public homepage
│   │   ├── login/           # Login page
│   │   ├── onboarding/      # Post-login onboarding flow
│   │   ├── orientation/     # Admin-assistant orientation
│   │   ├── category/        # /category/[category]/[subcategory]
│   │   ├── teacher/         # /teacher/[teacherId]
│   │   ├── course/          # /course/[courseId]
│   │   ├── event/           # /event/[eventId]
│   │   ├── search/          # Search w/ filters
│   │   ├── terms/ privacy/ fund/
│   │   ├── dashboard/       # teacher | collaborator | admin (protected)
│   │   └── api/             # Route handlers (see API.md)
│   ├── components/          # Shared client components
│   ├── lib/                 # auth, prisma, rate-limit, logger, etc.
│   ├── __tests__/           # jest unit tests
│   └── middleware.ts        # Auth gate + role protection
├── push-reports/            # Deployment coordination notes
└── documentation/           # This folder
```

## Core modules (`src/lib`)

| File                   | Purpose                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `auth.ts`              | NextAuth config — credentials provider, bcrypt verify, JWT session carries `role`, `_suspended`, `_onboardingCompleted`, `_orientationSeen` |
| `prisma.ts`            | PrismaClient singleton (dev reuse via `globalForPrisma`)                                                                                    |
| `rate-limit.ts`        | In-memory token bucket per IP; `withRateLimit(handler, {windowMs, max})` wrapper returns 429                                                |
| `logger.ts`            | pino instance (`service: 'wijha'`, level from `LOG_LEVEL`)                                                                                  |
| `cloudinary.ts`        | Cloudinary v2 config from env                                                                                                               |
| `platform-settings.ts` | Key-value settings with 30s in-memory cache; `getSetting` / `setSetting`                                                                    |
| `url-utils.ts`         | `isSafeUrl` / `sanitizeHref` — only http/https/whatsapp URLs allowed                                                                        |
| `subcategory-utils.ts` | Qualify/parse `"Category::Subcategory"` strings                                                                                             |

## Important: `src/lib/rate-limit.ts` is in-memory

The IPC rate limiter uses a `Map` keyed by client IP with a periodic 5-minute cleanup.
This only works while **one server instance** exists. On Vercel (multiple/serverless instances) it is not a true global limiter — it is an application-layer complement to any platform-level rate limiting.

## Auth & roles

Roles — `prisma/schema.prisma` (enum `UserRole`):

- `admin`
- `admin_assistant`
- `teacher`
- `community_collaborator`

Flow: credentials → `src/lib/auth.ts` (bcrypt compare) → JWT session with role + flags.
Route protection lives in `src/middleware.ts`:

| Path prefix               | Allowed roles              |
| ------------------------- | -------------------------- |
| `/dashboard/teacher`      | `teacher`                  |
| `/dashboard/admin`        | `admin`, `admin_assistant` |
| `/dashboard/collaborator` | `community_collaborator`   |

Unauthenticated users → `/login?callbackUrl=<path>`. Suspended users blocked on all `/api/*`. `TRACE` method rejected with 405.

## User lifecycle flags (JWT → middleware)

| Flag                   | Meaning                                         |
| ---------------------- | ----------------------------------------------- |
| `_suspended`           | blocks all API + dashboards                     |
| `_onboardingCompleted` | blocks dashboard until `/onboarding` done       |
| `_orientationSeen`     | blocks `admin_assistant` until orientation seen |

## Public site data flow

Public pages (`/`, `/category/*`, `/teacher/[id]`, `/course/[id]`, `/event/[id]`, `/search`) read directly from Prisma in RSC. No hardcoded content.

## Dashboard layout

- `dashboard/teacher/layout.tsx`, `dashboard/collaborator/layout.tsx` — 240px sidebar
- `dashboard/admin/layout.tsx` — 256px, grouped navigation

## Workflows

### Course

`draft` (teacher) → `published` (visible) → `unpublished`/`removed` (admin).
Unpublished == hidden; removed == permanent.

### Event/news

`draft` → `pending_review` (teacher submits) → `published` | `rejected` (admin, with reason).

### Collaborator submission

`pending` → `approved` (admin converts to course/event) | `rejected` (with reason).

### Account

`active` → `suspended` (reason required) | `deleted` (permanent).

## Security hardening (from collaborator branch)

- Security headers set in `next.config.js`: `X-Content-Type-Options`, `X-Frame-Options: DENY`, `HSTS`, `Referrer-Policy`, `Permissions-Policy`, `X-Permitted-Cross-Domain-Policies`.
- `poweredByHeader: false`.
- URL sanitization in `url-utils.ts` against `javascript:`/`data:` URLs.
- Admin Assistant 1:1 chat, heartbeat monitor (`src/lib/heartbeat/ping`), rate-limited chat endpoints.
