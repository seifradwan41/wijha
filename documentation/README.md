# Wijha — Project Documentation

Wijha is an SAT/ACT tutoring platform for the Middle East. This folder is the technical reference for the codebase. Read `ARCHITECTURE.md` first, then dive into the area you need.

## Table of Contents

| Document                           | Purpose                                                   |
| ---------------------------------- | --------------------------------------------------------- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Stack, folder structure, auth & roles, workflows          |
| [DATABASE.md](DATABASE.md)         | Full data model from `prisma/schema.prisma`               |
| [API.md](API.md)                   | Every API route, method, and required role                |
| [DEPLOYMENT.md](DEPLOYMENT.md)     | Environment setup, Vercel builds, known deployment issues |
| [DEVELOPMENT.md](DEVELOPMENT.md)   | Setup, scripts, linting, tests, conventions               |

## Project at a glance

| Item       | Value                                        |
| ---------- | -------------------------------------------- |
| Name       | `wijha`                                      |
| Framework  | Next.js 15 (App Router)                      |
| Language   | TypeScript (strict)                          |
| Styling    | Tailwind CSS 3 + custom design tokens        |
| Database   | PostgreSQL (Neon)                            |
| ORM        | Prisma 5 (15 models)                         |
| Auth       | NextAuth v5 beta (Credentials provider, JWT) |
| Passwords  | bcryptjs                                     |
| Images     | Cloudinary (remote pattern allowlisted)      |
| Logging    | pino                                         |
| Validation | zod                                          |
| Tests      | jest + ts-jest (`src/__tests__`)             |
| Lint       | ESLint (`next lint`)                         |

## Quick links

- Deploy guide & known issues: [DEPLOYMENT.md](DEPLOYMENT.md)
- Clean-build checklist for collaborators: `../push-reports/DEPLOYMENT-ISSUES-REPORT.md`
