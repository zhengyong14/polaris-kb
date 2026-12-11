# Crothos: Requirements

Status: approved design, 2026-11-09. Backend phase only.

Crothos is a personal, modular backend application. Its first module, **market**, produces a daily brief of the US and Malaysian (Bursa) markets. New personal features are added later as new modules.

> Purpose: self-practice in Spring Boot, Spring Batch, Spring Security, Redis, PostgreSQL, Docker and ELK.
> Not financial advice. Data comes from free sources and may be delayed or incomplete.

## 1. Goals

| Goal | Success looks like |
|---|---|
| Daily brief | A report exists every morning covering the latest US and Bursa sessions, readable through the API |
| Strong module access control | Any user can be given exactly the permissions they need per module, with a data change and no code change |
| Module isolation | A new feature is added as a new module without changing another module or `platform` |
| Practice | Built from scratch by the owner, following the notes, one commit per step |

Claude guides only. The owner writes all code (see the Crothos backend rules (polaris `rules/crothos/backend/_CLAUDE.md`)).

## 2. Scope

### In scope: core

- Login, users, roles and module permissions
- One platform: no separate admin application. Admin abilities are permissions on the same API
- Batch job status, manual run, restart and schedule change
- Market: tickers, watchlist, prices, RSS news, tagging, rule-based summary, reports
- Cron scheduling and Redis (cache, dedupe, rate limit, login lockout)
- Docker Compose for local infrastructure, then the full stack
- ELK for log search, local only
- One CI workflow on GitHub Actions: build and test only

### Extras: after core, each optional and independent

| Extra | Notes |
|---|---|
| LLM summaries | Behind the same `Summarizer` interface, cached by content hash, falling back to rules |
| Email delivery | Spring Mail with Mailpit locally |
| Telegram delivery | Short brief plus link |
| Backfill job | Date range, partitioned step |
| Weekly rollup job | Saturday 09:00 MYT |
| Cleanup job | Old articles and batch metadata |
| ShedLock | Only useful with more than one `batch` instance |
| Move to Spring Boot 4.x | Recommended before exposing the app to the internet |

### Out of scope for this phase

Frontend of any kind (Thymeleaf, Chart.js, Angular), staging environments, image registry, deployment. All testing is through automated tests and Postman.

## 3. Changes from the original market brief idea

| Original idea | Crothos | Reason |
|---|---|---|
| Form login, Thymeleaf, Redis sessions | JWT and refresh tokens, JSON only | Backend-only, tested with Postman |
| Fixed `USER` and `ADMIN` roles | Module permissions grouped into database roles | Strong per-module control |
| One application | `app` and `batch` programs, feature parts split by the build | Matches waven-app; compile-time isolation |
| Admin user seeded by Flyway | Created at startup from environment variables | Keeps credentials out of Git |
| Single package tree | Core, web and jobs parts per feature | Each program loads only what it needs |

## 4. Technology baseline

Based on waven-app, enhanced where needed.

| Item | Version | Note |
|---|---|---|
| Java | 21 | Toolchain, Temurin |
| Spring Boot | 3.5.16 | Last 3.x open-source release; no free fixes after 2026-06-30 |
| Spring Batch | Managed by Boot (5.x) | Do not use `@EnableBatchProcessing` |
| Gradle | Latest 8.x, Groovy DSL, multi-module | Boot 3.5 officially supports 7.6.4+ and 8.4+ |
| PostgreSQL | 16 | |
| Redis | 7 | |
| Flyway | Managed by Boot | With the PostgreSQL database module |
| Lombok | Managed by Boot | |
| MapStruct | 1.6.2 | With lombok-mapstruct-binding 0.2.0 |
| jjwt | 0.12.6 | |
| springdoc-openapi | 2.9.0 | Confirm compatibility when added; local profile only |
| Rome | Latest stable | RSS parsing |
| Testcontainers | Managed by Boot | PostgreSQL and Redis |

## 5. Architecture

### 5.1 Build parts

| Part | Type | Responsibility |
|---|---|---|
| `app` | Runnable, port 8080 | REST API; runs Flyway at startup |
| `batch` | Runnable, port 8081 | Schedules and runs jobs; exposes health only |
| `platform/core` | Library | Users, roles, permissions, audit, job tables, error types, migrations, module contract |
| `platform/web` | Library | Login, JWT filter, security rules, error handler, admin endpoints |
| `platform/jobs` | Library | Job runner, scheduler, request polling |
| `modules/market/core` | Library | Entities, repositories, services, external clients, migrations |
| `modules/market/web` | Library | Controllers, request and response models |
| `modules/market/jobs` | Library | Batch job and step definitions |

Allowed dependencies:

| Part | May depend on |
|---|---|
| `platform/core` | None of the project's parts |
| `platform/web`, `platform/jobs` | `platform/core` |
| `modules/<m>/core` | `platform/core` |
| `modules/<m>/web` | `modules/<m>/core`, `platform/web` |
| `modules/<m>/jobs` | `modules/<m>/core`, `platform/jobs` |
| `app` | `platform/web`, every `modules/<m>/web` |
| `batch` | `platform/jobs`, every `modules/<m>/jobs` |

A module without scheduled work has no `jobs` part.

### 5.2 Module contract

Each module publishes a description of itself to `platform`: its code, its permissions, and its jobs with default schedules. At startup `platform` synchronises its own tables from these descriptions. A module never writes to `platform` tables directly, and adding a module needs no change to `platform`.

### 5.3 Communication between `app` and `batch`

`app` and `batch` share the database and Redis and do not call each other.

- A manual run or restart writes a request row. `batch` polls for requests every 5 seconds by default.
- Schedule changes reach `batch` through the same polling.
- A request made while `batch` is down runs when it returns.
- `app` reads job status directly from the database, using read-only queries for the `BATCH_*` tables.

### 5.4 Isolation

The isolation rules are in the Crothos backend rules (polaris `rules/crothos/backend/_CLAUDE.md`), section 2. In summary: a module depends only on `platform`, owns its prefixed tables and migrations, has no cross-module foreign keys or joins, and prefixes its URLs and Redis keys.

## 6. Platform requirements

### 6.1 Authentication

| ID | Requirement |
|---|---|
| AUTH-1 | `POST /api/auth/login` returns an access token (JWT, default 30 minutes) and a refresh token (default 7 days) |
| AUTH-2 | `POST /api/auth/refresh` rotates the refresh token: each works once |
| AUTH-3 | `POST /api/auth/logout` revokes the refresh token |
| AUTH-4 | Refresh tokens are stored hashed |
| AUTH-5 | Passwords use BCrypt |
| AUTH-6 | Wrong username and wrong password return the same error |
| AUTH-7 | Five failed logins for a username lock it for 15 minutes, using a Redis counter |
| AUTH-8 | There is no public registration |
| AUTH-9 | If no admin exists at startup, one is created from environment variables |
| AUTH-10 | The JWT secret comes only from the environment |
| AUTH-11 | `GET /api/me` returns the user and their permissions |
| AUTH-12 | `PUT /api/me/password` changes the user's own password |

### 6.2 Access control

| ID | Requirement |
|---|---|
| ACC-1 | Permissions are named `module:thing:action` and declared by their module |
| ACC-2 | Roles are database records holding a set of permissions; a user can hold several roles |
| ACC-3 | `ADMIN` is a built-in role that always holds every permission and cannot be edited or deleted |
| ACC-4 | Effective permissions are loaded from the database on every request, so changes apply immediately |
| ACC-5 | Every endpoint declares one of three access levels: a named permission, any logged-in user (only logout, `GET /api/me`, own password change), or public (only login, refresh, health) |
| ACC-6 | An automated test fails the build if an endpoint declares no access level, or uses a level outside the lists in ACC-5 |
| ACC-7 | Access to another user's data returns 404 |
| ACC-8 | Missing or invalid token returns JSON 401; missing permission returns JSON 403 |
| ACC-9 | CSRF is off because tokens travel in a header; CORS is added with the frontend |

Permissions in the core scope:

| Permission | Allows |
|---|---|
| `platform:user:manage` | Create, disable, reset password, assign roles |
| `platform:role:manage` | Create and edit roles and their permissions |
| `platform:job:read` | See job status, history and step details |
| `platform:job:run` | Run, restart, change schedule |
| `market:report:read` | View reports, prices, tickers, articles |
| `market:watchlist:manage` | Manage own watchlist |
| `market:ticker:manage` | Manage tickers |
| `market:feed:manage` | Manage RSS sources |
| `market:holiday:manage` | Manage market holidays |

### 6.3 Admin endpoints

| Path | Permission |
|---|---|
| `/api/admin/users` (list, create, enable or disable, reset password, assign roles) | `platform:user:manage` |
| `/api/admin/roles`, `/api/admin/permissions` | `platform:role:manage` |
| `GET /api/admin/jobs`, `GET /api/admin/jobs/{name}/history`, `GET /api/admin/jobs/executions/{id}` | `platform:job:read` |
| `POST /api/admin/jobs/{name}/run`, `PUT /api/admin/jobs/{name}`, `POST /api/admin/jobs/executions/{id}/restart` | `platform:job:run` |

### 6.4 Job runtime

| ID | Requirement |
|---|---|
| JOB-1 | Job settings (schedule, enabled, manual run allowed) are stored in a table and editable without a deploy |
| JOB-2 | Each run has one overview row: trigger, who, status, start, end, message |
| JOB-3 | Step counts come from Spring Batch's tables |
| JOB-4 | A job does not overlap itself; a request arriving during a run is recorded as skipped |
| JOB-5 | On `batch` startup, runs left as `RUNNING` are marked `FAILED` |
| JOB-6 | Run and restart endpoints return 202 |
| JOB-7 | All schedules use `Asia/Kuala_Lumpur` |
| JOB-8 | Spring Batch does not start jobs by itself at startup |

### 6.5 Audit

Logins and admin actions are written to an audit table: who, what, details, when. There is no read endpoint in the core scope.

### 6.6 Platform tables

| Table | Purpose |
|---|---|
| `platform_user` | Username, password hash, email, enabled |
| `platform_role` | Name, built-in flag |
| `platform_permission` | Code, module, description |
| `platform_role_permission` | Role to permission |
| `platform_user_role` | User to role |
| `platform_refresh_token` | Hashed token, user, expiry, revoked |
| `platform_audit_log` | User, action, details, time |
| `platform_job_definition` | Job name, cron, enabled, manual flag |
| `platform_job_run` | One row per run |
| `platform_job_request` | Pending run or restart requests with parameters |
| `BATCH_*` | Spring Batch metadata, created through Flyway |

## 7. Market module requirements

### 7.1 Daily job: `dailyMarketBriefJob`

Runs at 07:00 Asia/Kuala_Lumpur. Its parameter is `reportDate`, the morning the report is read. It covers the most recent US and Bursa sessions before that morning.

| # | Step | Type | Behaviour | Failure handling |
|---|---|---|---|---|
| 0 | `checkMarketCalendarStep` | Tasklet | Finds which markets traded; stores flags for later steps | Closed markets skip the price fetch |
| 1 | `fetchPricesStep` | Chunk, size 10 | Tickers on any watchlist plus indexes; calls the price client with cache and rate limit; upserts | Retry timeouts and I/O errors 3 times with backoff, then the step fails |
| 2 | `fetchNewsStep` | Chunk, size 5 | Reads enabled feeds, drops seen articles, saves new ones | Skip malformed feeds (limit 10); record status on the feed |
| 3 | `tagArticlesStep` | Chunk, size 50 | Matches title and snippet against symbols, aliases, sector words | Normal failure |
| 4 | `summarizeStep` | Tasklet | Rule-based summary per market | Normal failure |
| 5 | `buildReportStep` | Tasklet | Saves report and items; refreshes the Redis copy | Normal failure |

Re-run behaviour:

- Running again after a failure restarts from the failed step.
- Re-running a completed date adds a unique run id parameter.
- Prices are upserted, article URLs are unique, and each date has one report, so a re-run creates no duplicates.
- A re-run evicts that date's report and watchlist caches.

### 7.2 Endpoints

| Path | Permission |
|---|---|
| `GET /api/market/reports/today`, `GET /api/market/reports`, `GET /api/market/reports/{date}` | `market:report:read` |
| `GET /api/market/tickers`, `GET /api/market/tickers/{symbol}` | `market:report:read` |
| `GET /api/market/tickers/{symbol}/prices?days=30`, `GET /api/market/tickers/{symbol}/articles` | `market:report:read` |
| `GET`, `POST`, `DELETE /api/market/watchlist` | `market:watchlist:manage` |
| Create, update and disable under `/api/market/tickers` | `market:ticker:manage` |
| `/api/market/feeds` (list with last fetch status, add, disable) | `market:feed:manage` |
| `/api/market/holidays` | `market:holiday:manage` |

### 7.3 Tables

| Table | Key columns |
|---|---|
| `market_ticker` | Symbol, exchange (US or MY), kind (stock or index), name, sector, aliases |
| `market_watchlist_item` | User id (plain number), ticker; unique per user and ticker |
| `market_feed_source` | Name, URL, market, enabled, last fetched, last status |
| `market_article` | Source, unique URL, title, snippet, published, market, content hash |
| `market_article_ticker` | Article to ticker |
| `market_daily_price` | Ticker, trade date (unique together), open, high, low, close, volume, change % |
| `market_holiday` | Exchange, date, description |
| `market_daily_report` | Unique report date, status, US summary, MY summary, job execution id |
| `market_report_item` | Report, section, optional ticker and article, order, note |

Seed data through Flyway: a few tickers with aliases, indexes (S&P 500, Nasdaq Composite, Dow, FBM KLCI), 5 to 10 RSS feeds, this year's Bursa and NYSE holidays.

### 7.4 Redis

| Key | Use | TTL |
|---|---|---|
| `platform:login:fail:{username}` | Login lockout | 15 minutes |
| `market:news:seen:{date}` | Article dedupe | 7 days |
| `market:price:{ticker}:{date}` | Price response cache | 24 hours |
| `market:ratelimit:priceapi:{minute}` | Rate limiter | 60 seconds |
| `market:report:{date}` | Report cache | 24 hours |
| `market:watchlist:view:{userId}:{date}` | Watchlist view cache | 1 hour |

Redis is a speed-up only. If it is unavailable, caches count as misses, dedupe relies on the database's unique rules, and the rate limiter and login lockout are skipped with a WARN log.

### 7.5 External data

- `PriceClient`, `NewsClient` and `Summarizer` are interfaces inside the module.
- A fake `PriceClient` comes first, so the whole job runs with no API key.
- The real price provider is chosen in its own step after checking free-plan coverage of Bursa. EODHD is evaluated first.
- News stores only title, snippet and link, never full article text. Respect each site's terms.

## 8. Non-functional requirements

| Area | Requirement |
|---|---|
| Errors | Success returns plain data. Errors use `ProblemDetail` with a `code` property. Paged results use `PageResponse` |
| Database | Flyway only; Hibernate `validate`; open-in-view off; only `app` runs migrations; timestamp-based versions |
| Logging | SLF4J; `requestId` on API lines; job name and run id on batch lines; readable locally, ECS JSON under the `json` profile; never log secrets |
| Testing | Unit, controller, repository, batch and a few integration tests; real PostgreSQL and Redis through Testcontainers; no H2 |
| Configuration | Profiles `local` and `json`; secrets from environment or an uncommitted `.env`; committed `.env.example` |
| Docker | Stage 1: Compose runs Postgres and Redis. Stage 2: Dockerfiles and full stack. Stage 3: ELK in `docker-compose.elk.yml` |
| Git | `main` plus `feature/*`, squash merge, conventional commit messages |
| CI | One GitHub Actions workflow, one job, `gradlew build` on pull requests and on `main` |

## 9. Acceptance criteria for core

- Starting from an empty database, `docker compose up` and starting both programs produces a working system.
- The admin can create a `MARKET_USER` role and a user who holds it, and that user can read reports but gets 403 on job control.
- Removing a permission takes effect on that user's next request.
- A user cannot read or change another user's watchlist item.
- An account locks after 5 failed logins.
- `app` has no endpoint without a permission check, enforced by a test.
- A `market` web class cannot compile against another module's code.
- Manually requesting the daily job makes `batch` run it within seconds, and step counts are visible through the API.
- A malformed feed is skipped and the job completes.
- A price timeout is retried, then the step fails.
- Killing `batch` during the news step and restarting the execution resumes correctly.
- Running the job twice for a date creates no duplicate articles or prices.
- `dailyMarketBriefJob` runs on its schedule without manual action.
- One API request can be found by its `requestId` in Kibana.
- `gradlew build` passes in CI on `main`.

## 10. Items to confirm during the work

| Item | When |
|---|---|
| springdoc 2.9.0 works with Boot 3.5.16 | When adding API docs |
| Whether Boot's managed commons-lang3 needs overriding | When adding it |
| Free price provider covering both US and Bursa | Real price provider step |
| Current exact Gradle 8.x, Rome and Elastic versions | When each is added |
