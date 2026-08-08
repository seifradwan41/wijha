# Deployment

## Environment variables

Required (see `.env.example`):

| Variable                | Purpose                                         |
| ----------------------- | ----------------------------------------------- |
| `DATABASE_URL`          | PostgreSQL connection string (Neon)             |
| `AUTH_SECRET`           | NextAuth JWT secret — `openssl rand -base64 32` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud                                |
| `CLOUDINARY_API_KEY`    | Cloudinary API key                              |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret                           |

Optional:

| Variable    | Default | Purpose        |
| ----------- | ------- | -------------- |
| `LOG_LEVEL` | `info`  | pino log level |

> **Never commit `.env` / `.env.local`.** They are gitignored.

## Build pipeline

`npm run build` runs **`prisma generate && next build`** (see `package.json`).

Vercel runs a **clean `npm install`** (or `npm ci`) followed by `next build`.
The build runs **ESLint** and fails on any **error-level** ESLint rule.

## Known deployment problems (read this first!)

Full write-up for collaborators: `push-reports/DEPLOYMENT-ISSUES-REPORT.md`.

### 1. ESLint `no-html-link-for-pages` blocks the build

**Symptom:** Vercel build error — `Do not use an <a> element to navigate to '/'. Use <Link /> from next/link` — in `src/app/dashboard/{collaborator,teacher}/layout.tsx`, `src/app/login/page.tsx`.

**Cause:** raw `<a href="/">` used for internal navigation. Easily reintroduced when the tag is reformatted across multiple lines.

**Fix:** use `<Link href="/">` from `next/link` for every internal route.

### 2. `@types/react` 19 vs `@types/react-dom` 18 → ERESOLVE

**Symptom:** `npm error ERESOLVE could not resolve` on clean install.

**Cause:** mixed type-package majors. `@types/react-dom@18` peer-requires `@types/react@^18`.

**Fix:** keep both on 19:

```json
"@types/react": "^19.2.18",
"@types/react-dom": "^19.2.4"
```

### 3. Missing package after branch switch

**Symptom:** `Module not found: Can't resolve '@upstash/redis'` (or similar) after switching to a branch that added deps.

**Fix:** run `npm install` (or `npm ci`) after switching branches.

## Pre-push checklist (collaborators)

- [ ] `npm ci` succeeds
- [ ] `npm run lint` → 0 errors
- [ ] `npm run build` passes
- [ ] No raw `<a href="/">` — use `<Link>`
- [ ] `@types/react` & `@types/react-dom` on the same major
- [ ] Branch based on latest `origin/main`

## History-rewrite note (Aug 2026)

`main` was force-rewritten to remove legacy content strings and re-attribute commits to `seifradwan41`. The **working tree is identical**; only history/attribution changed.

**Collaborators must re-sync:**

```bash
git fetch origin
git checkout main
git reset --hard origin/main
```

Do **not** resurrect deleted remote branches (e.g. the old `feat/security-hardening`); create fresh branches from `origin/main`.

## Remote branches

Current remote (`git ls-remote origin`):

- `main` — rewritten clean history
- `feat/security-hardening-clean` — collaborator's hardening branch (includes the security headers, rate limiting, chat features)
