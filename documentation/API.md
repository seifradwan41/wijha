# API Reference

All routes are under `/api`. Every handler uses `NextResponse.json`. Auth via NextAuth session — middleware blocks suspended users on all `/api/*`.

Legend: methods = what each route implements (route handlers may accept GET/POST/PATCH/DELETE).

## Auth & system

| Route                     | Methods   | Roles | Notes                                             |
| ------------------------- | --------- | ----- | ------------------------------------------------- |
| `/api/auth/[...nextauth]` | GET, POST | —     | NextAuth v5 handler                               |
| `/api/health`             | GET       | —     | `SELECT 1` DB check → `{status:'healthy'}` or 503 |

## Onboarding & orientation

| Route                       | Methods | Roles           |
| --------------------------- | ------- | --------------- |
| `/api/onboarding/username`  | POST    | authed          |
| `/api/onboarding/password`  | POST    | authed          |
| `/api/onboarding/complete`  | POST    | authed          |
| `/api/orientation/complete` | POST    | admin assistant |

## Teacher

| Route                          | Methods                  | Notes              |
| ------------------------------ | ------------------------ | ------------------ |
| `/api/teacher/profile`         | GET, PATCH               | own profile        |
| `/api/teacher/courses`         | GET, POST, PATCH, DELETE | own courses        |
| `/api/teacher/events`          | GET, POST, PATCH, DELETE | own events/news    |
| `/api/teacher/notifications`   | GET, POST                |                    |
| `/api/teacher/chat`            | GET                      | list threads       |
| `/api/teacher/chat/[threadId]` | GET, POST, PATCH         | messages by thread |

## Collaborator

| Route                               | Methods          | Notes             |
| ----------------------------------- | ---------------- | ----------------- |
| `/api/collaborator/submissions`     | GET, POST        | own list / create |
| `/api/collaborator/notifications`   | GET, POST        |                   |
| `/api/collaborator/chat`            | GET              |                   |
| `/api/collaborator/chat/[threadId]` | GET, POST, PATCH |                   |

## Admin & Admin Assistant

| Route                                    | Methods       | Notes                             |
| ---------------------------------------- | ------------- | --------------------------------- |
| `/api/admin/users`                       | GET, POST     | list / create account             |
| `/api/admin/users/[id]`                  | PATCH, DELETE | suspend/delete                    |
| `/api/admin/assistants`                  | GET, POST     | manage admin assistants           |
| `/api/admin/assistants/[id]`             | PATCH, DELETE |                                   |
| `/api/admin/assistants/heartbeat`        | GET           | assistant heartbeat               |
| `/api/admin/courses`                     | GET           | all courses                       |
| `/api/admin/courses/[id]`                | PATCH, DELETE | unpublish/delete                  |
| `/api/admin/events`                      | GET           | all events/news                   |
| `/api/admin/events/[id]`                 | PATCH         | approve/reject                    |
| `/api/admin/submissions`                 | GET           | all submissions                   |
| `/api/admin/submissions/[id]`            | PATCH         | approve/reject                    |
| `/api/admin/notifications`               | GET, POST     | list/send                         |
| `/api/admin/chat`                        | GET           | all threads                       |
| `/api/admin/chat/[id]`                   | POST, PATCH   | message / resolve                 |
| `/api/admin/assistant-chat`              | GET, POST     | admin↔assistant 1:1               |
| `/api/admin/teacher-courses`             | GET           | admin view of a teacher's courses |
| `/api/admin/teacher-events`              | GET           | admin view of a teacher's events  |
| `/api/admin/terms`                       | GET, POST     | manage terms                      |
| `/api/admin/settings/support-whatsapp`   | GET, PATCH    | support contact setting           |
| `/api/admin/taxonomy/categories`         | GET, POST     |                                   |
| `/api/admin/taxonomy/categories/[id]`    | DELETE        |                                   |
| `/api/admin/taxonomy/subcategories`      | POST          |                                   |
| `/api/admin/taxonomy/subcategories/[id]` | DELETE        |                                   |
| `/api/admin/taxonomy/levels`             | GET, POST     |                                   |
| `/api/admin/taxonomy/levels/[id]`        | DELETE        |                                   |
| `/api/admin/taxonomy/grades`             | GET, POST     |                                   |
| `/api/admin/taxonomy/grades/[id]`        | DELETE        |                                   |
| `/api/admin/taxonomy/exam-dates`         | GET, POST     |                                   |
| `/api/admin/taxonomy/exam-dates/[id]`    | DELETE        |                                   |

## Public

| Route                           | Methods | Notes                                 |
| ------------------------------- | ------- | ------------------------------------- |
| `/api/public/category-teachers` | GET     | teachers by category for public pages |

## Settings

| Route                          | Methods | Notes               |
| ------------------------------ | ------- | ------------------- |
| `/api/settings/broadcast`      | GET     | public banner       |
| `/api/settings/mobile-warning` | GET     | mobile warning text |

## Terms

| Route                | Methods   | Notes                       |
| -------------------- | --------- | --------------------------- |
| `/api/terms/current` | GET       | current terms version       |
| `/api/terms/check`   | GET, POST | has user accepted? / accept |

## Upload

| Route         | Methods | Notes                   |
| ------------- | ------- | ----------------------- |
| `/api/upload` | POST    | Cloudinary image upload |

## Error conventions

- Auth check failures → 401.
- Role check failures → 403.
- Validation failures → 400 with zod error map.
- Not found → 404.
- Rate limit exceeded → 429 (`{error: "Rate limit exceeded. Try again shortly."}`).

## See also

- For handlers with shared HTTP-metadata wrappers (rate limit, auth), read `src/lib/rate-limit.ts` and inspect a representative route like `src/app/api/teacher/profile/route.ts`.
