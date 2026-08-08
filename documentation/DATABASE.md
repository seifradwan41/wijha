# Data Model

Source of truth: `prisma/schema.prisma`. Database: **PostgreSQL**. Prisma 5 client.

15 models (alphabetical dataset):

| #   | Model                             | Purpose                                                  |
| --- | --------------------------------- | -------------------------------------------------------- |
| 1   | `User`                            | Base account — all four roles (discriminator via `role`) |
| 2   | `Course`                          | Course listing w/ lifecycle status                       |
| 3   | `EventNews`                       | Event or news item w/ moderation lifecycle               |
| 4   | `CommunityCollaboratorSubmission` | Collaborator content request                             |
| 5   | `Category`                        | Top-level category (SAT/ACT/Other)                       |
| 6   | `Subcategory`                     | Subject scoped to a category                             |
| 7   | `Level`                           | Course level taxonomy                                    |
| 8   | `TargetGrade`                     | Target grade taxonomy                                    |
| 9   | `TargetExamDate`                  | Exam window taxonomy                                     |
| 10  | `Notification`                    | Admin-to-user messages                                   |
| 11  | `ChatThread`                      | Admin ↔ teacher/collaborator chat                        |
| 12  | `AdminAssistantMessage`           | Admin ↔ Admin Assistant 1:1 chat                         |
| 13  | `TermsVersion`                    | A version of the terms, per role                         |
| 14  | `TermsAcceptance`                 | User acceptance of a terms version                       |
| 15  | `PlatformSetting`                 | Key-value site settings                                  |

## User (the polymorphic-ish base)

One `User` row serves all roles — extra fields are only used when the role matches:

- Teacher fields: `bannerPhoto`, `avatarPhoto`, `description`, `teachingStyle`, `specialties[]`, `categories[]`, `subcategories[]`, `whatsappContact`, `profileStatus`
- Admin Assistant fields: `lastLoginAt`, `lastActiveAt`, `loginHistory[]`, `orientationSeenAt`
- Every user: `username` (unique, login identifier), `contact`, `status`, `password` (bcrypt), `passwordIsTemporary`, `onboardingCompletedAt`

Key transitions: `status` ∈ `active | suspended | deleted`; teacher `profileStatus` ∈ `draft | published`.

## Course

`category` is one of `SAT | ACT | Other`; `subcategory` free-form; `level` is one of the taxonomy; `targetGrades[]` e.g. `["9","10","11","12"]`; `targetExamDate` free-form string; `status` ∈ `draft | published | unpublished | removed`. `price` nullable + `contactForPrice` flag.

## EventNews

`type` ∈ `event | news`; `status` ∈ `draft | pending_review | published | rejected`; optional `rejectionReason`.

## CommunityCollaboratorSubmission

`type` ∈ `course | event | news`. `payload` is a **JSON string** of what the collaborator submitted. `status` ∈ `pending | approved | rejected`. Optional `reviewedBy`, `linkedTeacher`.

## Taxonomy

- `Category` → `Subcategory` (1 — N)
- `Level`, `TargetGrade`, `TargetExamDate` are independent singletons.

## Notifications & chat

- `Notification`: recipientId + sentBy + optional relatedEntity/id + read flag.
- `ChatThread`: `messages` is a **JSON array string** `"[{sender, text, timestamp}]"`. status `open | resolved`.
- `AdminAssistantMessage`: sender/recipient, text, optional image, `linkedEntity` (course/request id), read flag.

## Terms

- `TermsVersion`: roleScope, content, versionNumber, publishedAt.
- `TermsAcceptance`: unique `[userId, termsVersionId]`.

## PlatformSetting

`key` unique, string `value` — general key-value store (read/write through `src/lib/platform-settings.ts` with 30s cache).

## Note

Several relational tables store **JSON as strings** (`Submission.payload`, `ChatThread.messages`, `User.loginHistory[]` as string array of ISO timestamps). This keeps the schema simple but means no DB-level JSON querying — parse/validate in application code (zod where applicable).
