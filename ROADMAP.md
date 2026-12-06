# `languageswithvlad-server` — Step-by-Step Backend Roadmap

A hands-on, phase-by-phase learning and build plan for creating the **Node.js + NestJS + TypeScript + PostgreSQL + WebSockets** backend for *Cahier de français* (`languageswithvlad`).

You write every line of code yourself; for each step we'll cover the **why**, the **backend concepts**, what to build, and how to verify it before moving on.

---

## Mental Model: Frontend (React / FSD) → Backend (NestJS)

If you already know React + Feature-Sliced Design, NestJS maps cleanly to patterns you use every day:

| Frontend (`languageswithvlad`) | Backend (`languageswithvlad-server`) | Role |
| --- | --- | --- |
| FSD Slice (`entities/lesson`) | **Module** (`LessonsModule`) | Groups everything for one domain |
| Thin `api/*.ts` handler | **Controller** (`LessonsController`) | Defines HTTP routes (`GET`, `POST`…), parses params/body, returns response |
| Pure logic (`model/`, `lib/`) | **Service** (`LessonsService`) | Business logic, database queries, calling external APIs |
| `normalizeX` / `asX` | **DTO + ValidationPipe** | Validates & types incoming request payloads before your code runs |
| `CodeGate` / `useTeacher` | **Guard** (`JwtAuthGuard`, `RolesGuard`) | Runs before a route to check authentication & permissions |
| `ErrorBoundary` + `ERROR_TEXTS` | **Exception Filter** | Catches all errors and formats them as `{ error: 'snake_case_code', ... }` |
| `localStorage` | **PostgreSQL + Prisma ORM** | Persistent, relational, multi-device source of truth |
| Supabase Realtime + 1-min sync | **WebSocket Gateway** (Socket.IO) | Real-time rooms for the live board, presence, and live lesson updates |

---

## Target Architecture

```mermaid
flowchart LR
    FE["React + Vite Frontend\n(languageswithvlad)"]
    REST["NestJS REST API\n(/api/*)"]
    WS["NestJS WebSocket Gateway\n(Socket.IO rooms)"]
    DB[("PostgreSQL\n(Prisma ORM)")]
    AI["Anthropic Claude API"]
    EXT["External Services\n(Zoom, JaaS, Telegram,\nGoogle Docs / Notion import)"]

    FE -- "HTTPS + JWT" --> REST
    FE -- "WSS + JWT" --> WS
    REST --> DB
    WS --> DB
    REST --> AI
    REST --> EXT
```

---

## Phase 1: Project Setup, Tooling & Health Endpoint

**Goal:** Boot a clean, strict-TypeScript NestJS server with the same code-quality discipline as the frontend.

1. **Initialize NestJS** in `/Users/vlad/languageswithvlad-server` (using `@nestjs/cli` with `yarn`).
2. **Strict TypeScript** (`tsconfig.json`): enable `strict`, `noUncheckedIndexedAccess`, and path aliases (`@/`).
3. **Code quality tools**: configure ESLint, Prettier, Husky pre-commit hook, and a `yarn verify` script (`lint`, `format:check`, `typecheck`, `test`).
4. **Configuration & Secrets** (`@nestjs/config`):
   - Create `.env.example` (committed) and `.env` (gitignored).
   - Validate required env vars at startup (using `zod` or `joi`) so the server fails fast on missing config.
5. **Global setup in `main.ts`**:
   - Global prefix `/api`.
   - CORS configured for the Vite dev server (`http://localhost:5173`).
   - Global `ValidationPipe` (`whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`).
6. **First endpoint**: `HealthModule` with `GET /api/health` returning `{ ok: true, ai: false, ... }` (matching the frontend's `Health` shape).

**Concepts you'll learn:** NestJS bootstrap lifecycle, Dependency Injection (DI), Modules/Controllers/Services, CORS, environment validation.

**Done when:** `yarn start:dev` runs, `curl http://localhost:3000/api/health` returns `200 OK`, and `yarn verify` passes.

---

## Phase 2: PostgreSQL, Docker & Prisma ORM

**Goal:** Run PostgreSQL locally and connect NestJS to it cleanly with type-safe queries and migrations.

1. **Docker Compose** (`docker-compose.yml`): spin up PostgreSQL 16 locally with a persistent volume.
2. **Prisma setup**:
   - Install `prisma` (dev) and `@prisma/client` (exact versions).
   - Initialize `prisma/schema.prisma` and point `DATABASE_URL` in `.env` to your local Postgres.
3. **`DatabaseModule` (`PrismaService`)**:
   - Global NestJS module extending `PrismaClient`, connecting on `onModuleInit` and disconnecting cleanly on `onModuleDestroy`.
4. **First migration & health check**:
   - Verify `GET /api/health` runs a lightweight `SELECT 1` against Postgres and reports DB connectivity.
   - Explore your database with `npx prisma studio`.

**Concepts you'll learn:** Docker containers for local infra, relational databases, ORM vs raw SQL, schema migrations, connection lifecycle.

**Done when:** Postgres starts with `docker compose up -d` and `/api/health` confirms the DB is reachable.

---

## Phase 3: Core Data Model & First CRUD (`Courses` & `Lessons`)

**Goal:** Replace the Google Doc / Notion document model with real relational tables in Postgres.

1. **Design the core schema** in `prisma/schema.prisma`:
   - `User`: `id`, `email`, `passwordHash`, `name`, `role` (`TEACHER` | `STUDENT`), `avatarUrl`, `uiLanguage`, `translateTo`, `dailyGoal`, `speechSpeed`, `studiedLanguages` (JSON or join table), `createdAt`.
   - `Course` (replaces a Google Doc/Notion page): `id`, `title`, `teacherId`, `inviteCode`, `nextLessonAt`, `nextLessonTimezone`, `callUrl`, `createdAt`.
   - `Enrollment`: `id`, `courseId`, `studentId`, `joinedAt` (unique on `[courseId, studentId]`).
   - `Lesson`: `id`, `courseId`, `number`, `date`, `title`, `language`, `rawContent`, `homeworkItems` (JSON), `createdAt`, `updatedAt`.
2. **Run your first real migration** (`npx prisma migrate dev --name init_core_models`).
3. **Global `HttpExceptionFilter`**:
   - Standardize every error response to `{ error: 'snake_case_code', details?: ... }` so the frontend's `ERROR_TEXTS` keeps working seamlessly.
4. **Build `CoursesModule` and `LessonsModule`**:
   - `POST /api/courses`, `GET /api/courses`, `GET /api/courses/:id`, `PATCH /api/courses/:id`
   - `POST /api/courses/:courseId/lessons`, `GET /api/courses/:courseId/lessons`, `GET /api/lessons/:id`, `PATCH /api/lessons/:id`, `DELETE /api/lessons/:id`
   - Request validation with DTOs (`class-validator` + `class-transformer`).

**Concepts you'll learn:** Relational modeling (1-to-many, many-to-many, foreign keys, cascades, indexes), RESTful route design, HTTP status codes (`200`, `201`, `204`, `400`, `404`, `409`), DTO validation, custom exception filters.

**Done when:** You can create a course and lessons via HTTP client (Postman / Insomnia / `curl`), see them in Prisma Studio, and invalid payloads return clean `400` errors with `snake_case` codes.

---

## Phase 4: Authentication & Authorization

**Goal:** Replace `APP_ACCESS_CODE` and `APP_TEACHER_CODE` with real user accounts, JWT sessions, and role-based access control.

1. **Password hashing**: hash passwords with `argon2` (never store plaintext, never return `passwordHash` in responses).
2. **`AuthModule` with JWT** (`@nestjs/jwt`):
   - `POST /api/auth/register` (student or teacher)
   - `POST /api/auth/login` → returns short-lived `accessToken` + HTTP-only `refreshToken` cookie (or refresh endpoint `POST /api/auth/refresh`)
   - `POST /api/auth/logout`
   - `GET /api/auth/me`
3. **Guards & Custom Decorators**:
   - `JwtAuthGuard`: verifies the token and attaches the user to `request.user`.
   - `@CurrentUser()` parameter decorator to cleanly inject the logged-in user into controllers.
   - `@Roles('TEACHER')` + `RolesGuard`: locks teacher-only routes (creating/editing lessons, generating homework, managing courses).
   - **Resource ownership / membership checks**: ensure a student can only read lessons of courses they are enrolled in, and a teacher can only edit their own courses.
4. **Student invite flow**:
   - `POST /api/courses/join` with `{ inviteCode }` so teachers can still share a simple link/code with students.

**Concepts you'll learn:** Hashing vs encryption, stateless JWT vs refresh tokens, cookies & `HttpOnly`/`SameSite`, Authentication (who are you?) vs Authorization (what can you access?), IDOR protection.

**Done when:** Unauthenticated requests return `401`, students get `403` on teacher routes or other people's courses, and joining by invite code works.

---

## Phase 5: Student Progress, Words, Homework & Notes

**Goal:** Move everything currently trapped in browser `localStorage` into PostgreSQL so students can switch between phone and laptop without losing progress.

1. **Extend Prisma schema**:
   - `WordProgress`: `userId`, `language`, `wordKey`, `streak`, `correctCount`, `wrongCount`, `isLearned`, `isStarred`, `isRemoved`, `lastPracticedAt` (unique on `[userId, language, wordKey]`).
   - `HomeworkCompletion`: `userId`, `lessonId`, `taskHash`, `isDone`, `writtenAnswer`, `aiFeedback` (JSON), `updatedAt`.
   - `LessonNote`: `userId`, `lessonId`, `content`, `updatedAt`.
   - `DailyActivity`: `userId`, `dayKey` (`YYYY-MM-DD`), `answersCount`, `correctCount` (for streaks & stats).
   - `SavedWordCard`: personal looked-up words from Text Analysis / Word Menu.
2. **Build `ProgressModule`, `HomeworkModule`, `NotesModule`**:
   - Upsert endpoints (`PUT` / `PATCH`) so updates are idempotent.
   - `GET /api/stats` computing streaks, daily goal progress, and top mistakes using SQL/Prisma aggregations.
   - Teacher view: `GET /api/lessons/:id/submissions` so the teacher can see a student's homework progress and corrected written answers directly in the Lesson Space.

**Concepts you'll learn:** Upserts, composite unique constraints, transactions (`prisma.$transaction`), database aggregations, designing APIs for multi-device sync.

**Done when:** Recording quiz answers, starring words, ticking homework, and saving notes all persist in Postgres and return accurate stats.

---

## Phase 6: AI Module (Claude Integration + DB Caching + Rate Limiting)

**Goal:** Port the Claude-powered features from `api/` into NestJS — and add a **shared Postgres cache** so identical lessons/verbs are never paid for twice.

1. **AI Cache table** (`AiCache`):
   - `cacheKey` (SHA-256 hash of `kind + input + language + level + translateTo + explainIn`), `kind`, `payload` (JSONB), `model`, `tokensIn`, `tokensOut`, `createdAt`.
   - Check cache before calling Anthropic; save on miss; support `fresh: true` to bypass cache.
2. **`AiModule`**:
   - Port prompt builders (`prompts.ts`) and Anthropic client (`claude.service.ts`) with timeouts, retries on 529/503, and token usage logging.
   - Map errors to the frontend's codes: `claude_off`, `claude_busy`, `claude_unreadable`, `claude_failed`, `too_many`.
3. **Endpoints** (matching the frontend's needs):
   - Lesson analysis (`words`, `pairs`, `verbs`), `extras` (grammar, homework, book exercises), `phonetics`, `phonetics-practice`, `grammar-practice`, `word-groups`.
   - Verb conjugation (`POST /api/ai/conjugate`).
   - Exercises (`gaps`, `definitions`, `exercise`, `discussion`).
   - Text & Word Menu (`word`, `translate`, `study`, `correct`).
   - Teacher-only `make-homework` (protected by `@Roles('TEACHER')`).
   - Photo & PDF parsing (`paper`: `underlined`, `handwritten`, `textbook`, `translate`, `exercises`) with strict payload size & file type validation.
4. **Rate limiting** (`@nestjs/throttler`):
   - Per-user rate limits on AI endpoints to protect your Anthropic budget.

**Concepts you'll learn:** Calling third-party APIs safely (timeouts, retries, error mapping), caching strategies & cache invalidation, cryptographic hashing (`node:crypto`), rate limiting, handling large payloads / file uploads.

**Done when:** Calling `/api/ai/analyze` twice for the same lesson hits Claude once and serves the second response from Postgres in milliseconds.

---

## Phase 7: WebSockets — Live Board & Real-Time Lesson Space

**Goal:** Replace Supabase Realtime (live Excalidraw board) and 1-minute lesson polling with your own NestJS WebSocket server.

1. **Setup `@nestjs/websockets` + `@nestjs/platform-socket.io`**:
   - Create `RealtimeModule` with a `LessonSpaceGateway`.
2. **WebSocket Authentication**:
   - Verify the user's JWT during the Socket.IO handshake (`handleConnection`), reject unauthorized sockets, and verify course membership before letting them join a room (`course:<courseId>`).
3. **Presence**:
   - Track who is currently in the lesson room and emit `presence:update` when teacher/student joins or leaves.
4. **Live Board (Excalidraw)**:
   - Events: `board:join`, `board:elements` (broadcast deltas to room), `board:pointer` (volatile cursor updates), `board:files`.
   - Persist the latest board snapshot in Postgres (`LessonBoard` table) on a debounced interval so refreshing the page or viewing **My notes** later still shows the board.
5. **Live Lesson Updates**:
   - When the teacher creates/updates a lesson, adds a word, or assigns homework via REST, emit `lesson:updated` to `course:<courseId>` so the student's screen updates instantly with zero polling.

**Concepts you'll learn:** HTTP vs WebSockets, Socket.IO rooms & namespaces, authenticating persistent connections, broadcasting vs emitting to sender, debounced persistence, combining REST + WebSockets.

**Done when:** Two browser tabs (teacher + student) join the same room, see each other's presence and Excalidraw strokes live, and lesson edits appear immediately without refreshing.

---

## Phase 8: Integrations & Migration from Google Docs / Notion

**Goal:** Port the remaining utilities from Vercel `api/` and give existing students a smooth migration path.

1. **`CallsModule`** (`POST /api/calls/token`):
   - Sign Zoom Meeting SDK signatures (`HMAC-SHA256`) and Jitsi JaaS tokens (`RS256` JWT, setting `moderator: true` only when `user.role === 'TEACHER'`).
2. **`FeedbackModule`** (`POST /api/feedback`):
   - Store student bug reports/ideas in Postgres **and** forward them (with screenshots) to your Telegram bot if configured.
3. **`ImportModule`** (optional one-time migration):
   - Port Google Docs / Notion readers so a teacher can click "Import existing document" and convert all historical lessons into Postgres `Lesson` records.

**Concepts you'll learn:** Asymmetric (`RS256`) vs symmetric (`HS256`) signing, webhooks/bot APIs, one-time data migration flows.

---

## Phase 9: Testing & CI

**Goal:** Build confidence that refactors never break auth, data integrity, or API contracts.

1. **Unit tests** (Vitest or Jest):
   - Test pure logic (cache key generation, homework parsing, stats/streak calculations, error mapping) and mock `PrismaService` for service tests.
2. **Integration / E2E tests** (Supertest + real test Postgres database):
   - Spin up a dedicated test DB (`docker-compose.test.yml` or separate schema).
   - Test critical flows end-to-end: register → login → create course → enroll student → student cannot edit course (`403`) → create lesson → record progress → fetch stats.
3. **WebSocket tests**:
   - Connect two `socket.io-client` instances, verify room isolation and message broadcast.
4. **GitHub Actions CI** (`.github/workflows/ci.yml`):
   - Run `yarn verify` + migrations + E2E tests against a Postgres service container on every push and PR.

**Concepts you'll learn:** Test pyramid on the backend, test database isolation/cleanup, Supertest, CI service containers.

---

## Phase 10: Security Hardening, Production Build & Deployment

**Goal:** Ship the backend to production and connect `languageswithvlad` to it.

1. **Security checklist**:
   - `helmet` HTTP security headers, strict CORS origin allowlist, payload size limits, rate limiting, no secrets or student text in logs, `prisma` parameterized queries (SQL injection safe).
2. **Structured logging & monitoring**:
   - `nestjs-pino` for JSON logs with request IDs and latency; graceful shutdown (`app.enableShutdownHooks()`).
3. **Production Dockerfile**:
   - Multi-stage build (builder → slim Node runtime) + running `prisma migrate deploy` on release.
4. **Deploy**:
   - Host NestJS + managed PostgreSQL (e.g., Railway, Render, or Fly.io) with WebSocket support enabled.
5. **Connect the frontend**:
   - Point `languageswithvlad` to your new backend URL, switch features over progressively (Auth → Lessons → Progress → AI → Live Board), and retire the old Vercel `api/` functions.

---

## How We'll Work Together

For every sub-step:
1. I'll explain the **concept** and **what to build** (without writing the files for you unless you ask).
2. You implement it in `/Users/vlad/languageswithvlad-server`.
3. Tell me when you're ready — I'll **review your code**, explain any subtle backend edge cases, and help you test it before we move to the next step.
