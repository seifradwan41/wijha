# Development

## Prerequisites

- Node.js 18+ (LTS recommended)
- PostgreSQL database (local or Neon) for `DATABASE_URL`
- Cloudinary account for image uploads

## Setup

```bash
# 1. Install dependencies
npm install

# 2. Copy env and fill in values
copy .env.example .env
#   DATABASE_URL, AUTH_SECRET, CLOUDINARY_*

# 3. Generate Prisma client
npm run db:generate

# 4. Push schema to your database
npm run db:push

# 5. Seed sample data (idempotent — safe to re-run)
npm run db:seed

# 6. Start dev server
npm run dev
```

Open http://localhost:3000.

## Scripts (`package.json`)

| Script        | Command                         | Purpose                                  |
| ------------- | ------------------------------- | ---------------------------------------- |
| `dev`         | `next dev`                      | Dev server                               |
| `build`       | `prisma generate && next build` | Production build                         |
| `start`       | `next start`                    | Serve production build                   |
| `lint`        | `next lint`                     | ESLint                                   |
| `test`        | `jest`                          | Run jest unit tests                      |
| `typecheck`   | `tsc --noEmit`                  | TypeScript check                         |
| `db:generate` | `prisma generate`               | Regenerate Prisma client                 |
| `db:push`     | `prisma db push`                | Push schema to DB                        |
| `db:seed`     | `tsx scripts/seed.ts`           | Seed data                                |
| `backup`      | `tsx scripts/backup.ts`         | `pg_dump` → `backups/`, 30-day retention |
| `prepare`     | `husky`                         | Install git hooks                        |

## Quality gates

| Gate       | Command             | Notes                                   |
| ---------- | ------------------- | --------------------------------------- |
| Lint       | `npm run lint`      | ESLint — errors fail CI/build           |
| Typecheck  | `npm run typecheck` | `tsc --noEmit`                          |
| Tests      | `npm test`          | `src/__tests__` (auth, routes, schema)  |
| Pre-commit | husky + lint-staged | lints/stages staged files automatically |

Run all four before pushing:

```bash
npm run lint; npm run typecheck; npm test; npm run build
```

## Conventions

- **Path alias:** `@/` → `src/` (tsconfig + jest moduleNameMapper).
- **Internal links:** always `Link` from `next/link`, never `<a href>` for app routes.
- **Type packages:** keep `@types/react` and `@types/react-dom` on the same major.
- **Auth:** read session via NextAuth (`auth()` from `src/lib/auth.ts`); check `role` in session; don't trust client-side role alone.
- **URLs from DB:** pass through `sanitizeHref`/`isSafeUrl` (`src/lib/url-utils.ts`) before rendering or use as href.
- **API handlers:** return `NextResponse.json` with conventional status codes (400/401/403/404/429).
- **Prisma:** import the singleton from `@/lib/prisma`, not `new PrismaClient()`.
- **Logging:** use `logger` from `@/lib/logger` instead of `console.log`.
- **No comments in code unless asked** — rely on clear naming.

## Tests

Located in `src/__tests__/`:

| File             | Covers                    |
| ---------------- | ------------------------- |
| `auth.test.ts`   | Auth helpers              |
| `routes.test.ts` | Route/middleware behavior |
| `schema.test.ts` | Prisma schema invariants  |

## Environment / git

- Never commit `.env*`, `backups/`, `.next/`, `node_modules/`.
- This repo's history was rewritten once (Aug 2026); always base new branches on latest `origin/main`. See `DEPLOYMENT.md` → "History-rewrite note".
