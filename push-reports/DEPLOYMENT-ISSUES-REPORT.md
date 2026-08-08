# Deployment Issues Report

**Repository:** github.com/seifradwan41/wijha
**Date:** August 2026
**Audience:** All collaborators (review before pushing to any deploy branch)

This report documents deployment-blocking problems found while shipping the rewritten history and the `feat/security-hardening*` branches. Each issue includes the error, the root cause, and the fix.

---

## 1. ESLint `no-html-link-for-pages` — `<a href="/">` blocks the build

**Error (Vercel build):**

```
Error: Do not use an <a> element to navigate to `/`. Use <Link /> from next/link instead.
./src/app/dashboard/collaborator/layout.tsx
./src/app/dashboard/teacher/layout.tsx
./src/app/login/page.tsx
Error: Command "npm run build" exited with 1
```

**Root cause:** Next.js runs ESLint during `next build` and treats **errors** as fatal. The sidebar logo used a raw `<a href="/">` instead of `<Link href="/">`. This occurred **twice**:

- First time: in `collaborator/layout.tsx`, `teacher/layout.tsx`, and `login/page.tsx`.
- Second time: a "visual polish" refactor reformatted the logo into a **multi-line** tag (`<a\n  href="/"`), silently re-introducing the same error.

**Fix:**

```tsx
// ❌ blocks build
<a href="/" style={{...}}>Wijha</a>

// ✅ builds
<Link href="/" style={{...}}>Wijha</Link>
```

Remember: both files already `import Link from 'next/link'`, so only the tag needs changing. Also check the tag when it is split across multiple lines (e.g. `<a\n  href="/"`).

**Rule:** Use `<Link>` from `next/link` for every internal navigation. Do NOT use `<a href>` for routes inside the app.

---

## 2. Dependency peer conflict — `@types/react` 19 vs `@types/react-dom` 18 (ERESOLVE)

**Error (Vercel, clean `npm install`):**

```
npm error ERESOLVE could not resolve
While resolving: @types/react-dom@18.3.7
Found: @types/react@19.2.18
Could not resolve dependency:
peer @types/react@"^18.0.0" from @types/react-dom@18.3.7
```

**Root cause:** The app runs React 19 (`react`/`react-dom` `^19.2.8`), but the type packages were mixed: `@types/react` bumped to 19 while `@types/react-dom` stayed at 18. `@types/react-dom@18` peer-requires `@types/react@^18`, so npm refuses to resolve.

**Fix:** keep both type packages on the same major:

```json
"@types/react": "^19.2.18",
"@types/react-dom": "^19.2.4"
```

**Rule:** When bumping `@types/react`, always bump `@types/react-dom` to the matching major in the same commit.

---

## 3. Missing dependency after branch switch — `@upstash/redis`

**Error (local build):**

```
Module not found: Can't resolve '@upstash/redis'
Import trace: ./src/app/api/admin/assistant-chat/route.ts → ./src/lib/rate-limit.ts
Build failed because of webpack errors
```

**Root cause:** `src/lib/rate-limit.ts` uses a dynamic `import("@upstash/ratelimit")` / `import("@upstash/redis")` for production rate limiting on Vercel, and those packages were added to `package.json`. The build failed locally only because `node_modules` had been installed from an older lockfile.

**Fix:** after switching branches, always install the new lockfile:

```
npm install     # or: npm ci
```

**Rule:** If a branch adds packages, run `npm install` (or `npm ci`) before building locally.

---

## 4. Branch / history drift (coordination, not a build error)

**Symptom:** A stale `feat/security-hardening` branch kept being re-pushed, based on the **old** history (58 commits attributed to `openhands`), with **no shared history** with the rewritten `main`. This kept `openhands-agent` visible in GitHub's contributor sidebar.

**Current state:** `main` is a fully rewritten history — all birthday/watchword strings removed from every commit, and all commits re-attributed to `seifradwan41`. The live working tree is identical to the rewritten tree.

**Rule for collaborators:**

- Always base new work on the **latest** `origin/main`.
- After this rewrite, sync your local clone:
  ```
  git fetch origin
  git checkout main
  git reset --hard origin/main
  ```
- Do NOT resurrect old branches that were deleted remotely (`feat/security-hardening` was deleted). Create a fresh branch from `origin/main` instead.
- Keep `@types/react` and `@types/react-dom` on the same major version (currently 19.x).

---

## Checklist before pushing to a deploy branch

1. [ ] `npm ci` succeeds (no ERESOLVE)
2. [ ] `npm run lint` → 0 errors (warnings are OK)
3. [ ] `npm run build` passes
4. [ ] No raw `<a href="/">` for internal routes (use `<Link>`)
5. [ ] `@types/react` and `@types/react-dom` on the same major
6. [ ] Branch is based on the latest `origin/main`
