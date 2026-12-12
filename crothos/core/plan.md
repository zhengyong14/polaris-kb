# Crothos: Backend Implementation Plan

**Goal:** a working Crothos backend with module permissions and the daily market brief, built by the owner one commit at a time.

**Architecture:** two programs, `app` and `batch`, built from `platform` and `modules/market` libraries split into core, web and jobs parts. The database connects `app` and `batch`.

**Tech stack:** Java 21, Spring Boot 3.5.16, Gradle 8.x, PostgreSQL 16, Redis 7, Flyway, Spring Batch, JWT, Testcontainers, Docker, ELK, GitHub Actions.

**Spec:** [requirement.md](requirement.md). **Rules:** the Crothos backend rules (polaris `rules/crothos/backend/_CLAUDE.md`).

## How to use this plan

This plan contains no code, by design (rule 1 in the Crothos backend rules (polaris `rules/crothos/backend/_CLAUDE.md`)). You write everything.

1. Tell Claude "start step X". Claude explains it and answers questions.
2. Create the branch, if the phase needs a new one.
3. Read the listed note tabs. Your notes use Boot 3 examples, which apply directly.
4. Write the listed tests first, then the code until they pass.
5. Check the **Done when** items.
6. Say "step X done". Claude runs the build, reviews the code (and any migration) in words, and saves the review.
7. Go through the pre-commit list (section 12 of the Crothos backend rules (polaris `rules/crothos/backend/_CLAUDE.md`)), commit, then say "committed". Claude records the commit and ticks the box.

Use one branch per phase, `feature/<phase-name>`, merged to `main` when the phase is done. Each step is one commit.

Run Gradle from `backend/`. On Windows that is `.\gradlew.bat build`. Compose runs from the repo root.

## Global constraints

- Java 21. Spring Boot 3.5.16. Gradle latest 8.x. PostgreSQL 16. Redis 7. MapStruct 1.6.2. jjwt 0.12.6.
- Timezone for schedules and report dates: `Asia/Kuala_Lumpur`.
- Default access token 30 minutes. Default refresh token 7 days. Lockout after 5 failures, for 15 minutes.
- Hibernate `validate`, open-in-view off, Flyway only.
- No H2. Tests use real PostgreSQL and Redis through Testcontainers.

## Names to use everywhere

Later steps rely on these, so keep them exact.

| Thing | Name |
|---|---|
| Base package | `com.crothos` |
| Main classes | `com.crothos.CrothosApp`, `com.crothos.CrothosBatch` |
| Feature packages | `com.crothos.platform.<area>`, `com.crothos.market.<feature>` |
| Gradle projects | `:app`, `:batch`, `:platform-core`, `:platform-web`, `:platform-jobs`, `:market-core`, `:market-web`, `:market-jobs` |
| Gradle folders | `backend/app`, `backend/batch`, `backend/platform/core`, `web`, `jobs`, `backend/modules/market/core`, `web`, `jobs` |
| Migration folders | `db/migration/platform`, `db/migration/market` |
| Migration file names | Version is a timestamp: `V20261109120000__create_platform_user.sql` |
| Exceptions | `NotFoundException`, `BusinessException` |
| Error handler | `GlobalExceptionHandler` |
| Paging | `PageResponse` |
| Log filter | `RequestIdFilter` |
| Module contract | `ModuleDescriptor`, holding `PermissionDeclaration` and `JobDeclaration` lists |
| Current user API | `CurrentUser` |
| Security classes | `JwtService`, `JwtAuthFilter` |
| Access markers | `@PublicEndpoint`, `@AnyLoggedInUser`, or `@PreAuthorize` with a permission |
| Job contract | `ManagedJob` |
| External clients | `PriceClient`, `FakePriceClient`, `NewsClient`, `Summarizer`, `RuleBasedSummarizer` |

Three decisions behind these names, each preventing a known problem:

- **Unique Gradle project names.** Two projects both called `core` share coordinates and produce identically named jars, which breaks packaging.
- **Main classes sit directly in `com.crothos`.** Component, entity and repository scanning then find every module with no extra configuration.
- **Keep `backend/` as the Gradle root**, as in waven, so a `frontend/` can sit beside it later.

## Review focus

Likely real-life cases the requirements don't spell out. Each has a test in the step named.

| Case | Expected behaviour | Step |
|---|---|---|
| Disabling or removing `ADMIN` from the last enabled admin | Rejected with 422 | 4.7 |
| Valid token for a user who has since been disabled | 401 on the next request | 4.6 |
| Report requested for a date with no report | 404 with the standard error format | 8.6 |
| Bursa closed while the US traded, or the reverse | Report still built; closed market marked closed | 8.6 |
| The same article URL appearing twice in one feed or chunk | One row saved; the step does not fail | 8.3 |

---

## Phase 0: Repository

- [ ] **0.1 First commit and GitHub repo**
  - **Build:** `.gitignore` covering `.idea/`, `build/`, `.gradle/`, `.env`. Commit `CLAUDE.md` and `.claude/`. Push to the GitHub repo. This is the one direct commit to `main`.
  - **Done when:** `git status` is clean and `.idea/` is not tracked; the repo is on GitHub.
  - **Commit:** `chore: add project docs and gitignore`

## Phase 1: Build skeleton

Branch: `feature/skeleton`

- [ ] **1.1 Gradle multi-module build**
  - **Read:** Project Template: Creating the project (Gradle section and the multi-module trap).
  - **Build:** Under `backend/`: wrapper on latest 8.x, settings with the eight projects from the names table, root build with Java 21 toolchain, Boot 3.5.16 plugin and BOM, Lombok and MapStruct processors for every subproject. Set the allowed dependencies from requirements section 5.1.
  - **Done when:** `gradlew build` passes. `gradlew :market-web:dependencies` shows `market-core` and `platform-web` and no other module.
  - **Commit:** `chore(build): add gradle multi-module skeleton`

- [ ] **1.2 Two runnable programs**
  - **Read:** Spring Core: Configuration. Project Template: application.yml.
  - **Build:** `CrothosApp` on 8080 with web and actuator. `CrothosBatch` on 8081 with web and actuator. Each gets `application.yml` and `application-local.yml`, with `local` as the default profile.
  - **Tests:** one context-loads test per program.
  - **Done when:** both start together and `/actuator/health` returns UP on each port.
  - **Commit:** `feat(build): add app and batch programs`

## Phase 2: Local infrastructure

Branch: `feature/infra`

- [ ] **2.1 PostgreSQL and Redis in Compose**
  - **Read:** Docker and ELK: 1. Docker Basics, 3. Docker Compose (env vars, health checks).
  - **Build:** Root `docker-compose.yml` with Postgres 16 and Redis 7, named volumes and health checks. `.env.example`. Connect both programs. Add Data JPA, Redis and PostgreSQL driver to `platform-core`. Set `validate` and open-in-view off.
  - **Done when:** `docker compose ps` shows both healthy. `redis-cli ping` works through `docker compose exec`. Health on both programs shows db and redis UP.
  - **Commit:** `chore(infra): add postgres and redis compose stack`

## Phase 3: Platform foundations

Branch: `feature/platform-foundations`

- [ ] **3.1 Flyway**
  - **Read:** PostgreSQL Notes: Migrations.
  - **Build:** Flyway in `platform-core`, scanning both migration folders. Enabled in `app`, disabled in `batch`. First migration creates `platform_audit_log`.
  - **Done when:** `app` creates the table on an empty database, `flyway_schema_history` has one row, and `batch` starts without running Flyway.
  - **Commit:** `feat(platform): add flyway migrations`

- [ ] **3.2 Error format**
  - **Read:** Project Template: API responses (convention A). Validation and Error Handling.
  - **Build:** `NotFoundException` and `BusinessException` in `platform-core`. `GlobalExceptionHandler` in `platform-web`, extending Spring's handler, adding `code`. `PageResponse`.
  - **Tests** (using a controller defined only in the test): `notFound_returns404WithCode`, `business_returns422WithCode`, `invalidBody_returns400WithFieldErrors`, `unexpected_returns500WithoutDetails`.
  - **Done when:** tests pass.
  - **Commit:** `feat(platform): add standard error responses`

- [ ] **3.3 Request ids in logs**
  - **Read:** Logging: Request ids with MDC.
  - **Build:** `RequestIdFilter` in `platform-web`, reusing an incoming `X-Request-Id` or creating one, and returning it in the response. Add it to the log pattern.
  - **Tests:** `generatesIdWhenHeaderMissing`, `reusesIncomingHeader`, `clearsMdcAfterRequest`.
  - **Done when:** one request's log lines share an id.
  - **Commit:** `feat(platform): add request ids to logs`

## Phase 4: Identity and access

Branch: `feature/access-control`. Start a Postman collection at step 4.2 and grow it in every later step. Export to `postman/` at the repo root before each commit.

- [ ] **4.1 Users and first admin**
  - **Read:** Spring Security: Users and passwords. Testing: Repositories and specifications.
  - **Build:** Migration for `platform_user`, entity, repository. Startup task in `platform-web` that creates the admin from environment variables when no admin exists. Set up shared Testcontainers configuration.
  - **Tests:** `findByUsername_returnsUser` on real PostgreSQL. `bootstrap_createsAdmin_whenNone`, `bootstrap_doesNothing_whenAdminExists`.
  - **Done when:** starting twice creates one user, and the stored password is a BCrypt hash.
  - **Commit:** `feat(platform): add users and first admin bootstrap`

- [ ] **4.2 Login**
  - **Read:** Spring Security: Setup, JWT login flow, 401 vs 403. Project Template: Spring Security files.
  - **Build:** Security config (stateless, CSRF off), `JwtService`, `JwtAuthFilter`, `POST /api/auth/login`, JSON 401 and 403.
  - **Tests:** `login_returnsTokens_whenValid`, `login_sameError_forWrongUserAndWrongPassword`, `protected_returns401_withoutToken`, `protected_returns401_withTamperedToken`.
  - **Done when:** in Postman you can log in and use the token; the app won't start without the JWT secret.
  - **Commit:** `feat(platform): add jwt login`

- [ ] **4.3 Refresh and logout**
  - **Read:** Spring Security: Refresh tokens.
  - **Build:** `platform_refresh_token` with hashed tokens. `POST /api/auth/refresh` with rotation. `POST /api/auth/logout`.
  - **Tests:** `refresh_returnsNewTokens`, `refresh_rejectsReusedToken`, `refresh_rejectsExpiredToken`, `logout_revokesToken`, `token_isStoredHashed`.
  - **Done when:** a refresh token works once in Postman.
  - **Commit:** `feat(platform): add refresh token rotation and logout`

- [ ] **4.4 Login lockout**
  - **Read:** Claude explains Redis counters and TTLs here, as your notes don't cover Redis.
  - **Build:** Redis counter `platform:login:fail:{username}` with 15-minute TTL. Reset on success. If Redis is unavailable, allow the login and log WARN.
  - **Tests** (real Redis): `locks_afterFiveFailures`, `successResetsCounter`, `counter_hasFifteenMinuteTtl`, `loginStillWorks_whenRedisDown`.
  - **Done when:** the 6th attempt in Postman is refused even with the right password.
  - **Commit:** `feat(platform): add login lockout with redis`

- [ ] **4.5 Roles, permissions, module contract**
  - **Read:** Spring Security: Roles.
  - **Build:** Tables for roles, permissions and their links. `ModuleDescriptor` and `PermissionDeclaration` in `platform-core`. Platform declares its 4 permissions. Startup sync in `platform-web` upserts declared permissions and gives `ADMIN` all of them.
  - **Tests:** `sync_insertsNewPermissions`, `sync_isSafeToRunTwice`, `admin_receivesNewPermissions`.
  - **Done when:** a test-only descriptor adds rows with no change to `platform`.
  - **Commit:** `feat(platform): add roles and module permission sync`

- [ ] **4.6 Enforcement**
  - **Build:** `JwtAuthFilter` loads permissions from the database per request and sets them as authorities. Method security on. `@PublicEndpoint` and `@AnyLoggedInUser` markers. `CurrentUser`. `GET /api/me`. `PUT /api/me/password`.
  - **Tests:** `every_endpoint_declares_an_access_level` (walks all registered mappings). `me_returnsPermissions`. `permissionRemoval_appliesOnNextRequest`. `disabledUser_gets401_withValidToken`. `changePassword_requiresCurrentPassword`.
  - **Done when:** adding a temporary endpoint with no marker makes the build fail. Remove it afterwards.
  - **Commit:** `feat(platform): enforce module permissions on every endpoint`

- [ ] **4.7 User administration**
  - **Build:** `/api/admin/users`: list, create, enable or disable, reset password, assign roles.
  - **Tests:** `create_requiresUserManage`, `create_rejectsDuplicateUsername`, `disable_invalidatesAccess`, `lastEnabledAdmin_cannotBeDisabledOrLoseAdmin`.
  - **Done when:** a new user can log in and has no permissions.
  - **Commit:** `feat(platform): add user administration`

- [ ] **4.8 Role administration**
  - **Build:** `/api/admin/roles` and `/api/admin/permissions`.
  - **Tests:** `admin_cannotBeEditedOrDeleted`, `create_rejectsUnknownPermission`, `role_changes_applyImmediately`.
  - **Done when:** in Postman you create a role, assign it, and see the user's access change.
  - **Commit:** `feat(platform): add role administration`

- [ ] **4.9 Audit log**
  - **Build:** Record successful and failed logins and all admin actions.
  - **Tests:** `login_isAudited`, `failedLogin_isAudited`, `adminAction_recordsWho`, `audit_neverContainsPasswords`.
  - **Done when:** rows appear for each Postman action.
  - **Commit:** `feat(platform): add audit log`

- [ ] **4.10 API docs (local only)**
  - **Build:** springdoc active only under `local`. Confirm 2.9.0 works with Boot 3.5.16 first.
  - **Done when:** Swagger UI works locally with a bearer token, and is absent without the `local` profile.
  - **Commit:** `chore(platform): add local api docs`

## Phase 5: Continuous integration

Branch: `feature/ci`

- [ ] **5.1 Build workflow**
  - **Read:** CI/CD Notes: 1. Basics, 2. CI Workflow, keeping only the backend job. Change the branch list to `main`.
  - **Build:** One workflow with one `backend` job: `gradlew build` from `backend/` on pull requests and pushes to `main`, keeping test reports on failure. Make `gradlew` executable in Git (your notes cover this Windows trap).
  - **Done when:** a pull request shows a green check, including Testcontainers tests. A deliberately failing test turns it red; remove that test afterwards.
  - **Commit:** `ci: add backend build workflow`

## Phase 6: Job runtime

Branch: `feature/job-runtime`

- [ ] **6.1 Job tables and declarations**
  - **Read:** Project Template: A table to manage your own jobs. Batch Jobs: Setup.
  - **Build:** Migrations for job definition, run and request tables, plus `BATCH_*` taken from Spring Batch's PostgreSQL schema script. `JobDeclaration` with default cron. The startup sync in `app` inserts missing definitions and leaves edited schedules alone.
  - **Tests:** `sync_insertsNewJobs`, `sync_keepsEditedCron`.
  - **Done when:** tables exist through Flyway, with Spring Batch auto-creation off.
  - **Commit:** `feat(platform): add job tables and declarations`

- [ ] **6.2 Job runner and scheduler**
  - **Read:** Project Template: The manager. Batch Jobs: Level 1, Level 2 (The idea, Running it).
  - **Build:** `ManagedJob` and the runner in `platform-jobs`. Schedules from the table. Overview row per run. Job name and run id in MDC. At startup, mark stale `RUNNING` rows `FAILED`, and also Spring Batch's own stale execution records, because Spring Batch refuses to restart an execution it still believes is running. Add a small temporary `sampleTickJob` in `market-jobs` that counts to 5 in a chunk step, declared through a minimal market `ModuleDescriptor`. Step 8.1 deletes the job.
  - **Tests:** `run_recordsSuccess`, `run_recordsFailureMessage`, `job_doesNotOverlapItself`, `startup_marksStaleRunsFailed`, `startup_marksStaleBatchExecutionFailed`.
  - **Done when:** with a one-minute cron, `sampleTickJob` writes a run row and `BATCH_*` rows.
  - **Commit:** `feat(platform): add job runner and scheduler`

- [ ] **6.3 Run requests and polling**
  - **Build:** `batch` polls the request table every 5 seconds and reloads changed schedules. Each request is claimed by one poll only. A request during a run is recorded as skipped.
  - **Tests:** `pendingRequest_isRunOnce`, `requestDuringRun_isMarkedSkipped`, `changedCron_isRescheduled`, `requestMadeWhileBatchDown_runsOnStart`.
  - **Done when:** a row inserted by hand starts the job within seconds.
  - **Commit:** `feat(platform): add job requests between app and batch`

- [ ] **6.4 Job administration endpoints**
  - **Build:** Requirements section 6.3 endpoints, with read-only queries on `BATCH_*`. Run and restart return 202. Reject invalid cron and disabled manual runs.
  - **Tests:** `run_returns202AndCreatesRequest`, `run_returns403_withoutJobRun`, `read_allowedWithJobRead`, `update_rejectsInvalidCron`, `execution_returnsStepCounts`.
  - **Done when:** from Postman you run `sampleTickJob` and read its step counts through `app` alone.
  - **Commit:** `feat(platform): add job administration endpoints`

- [ ] **6.5 Restart failed runs**
  - **Read:** Batch Jobs: Running it (job parameters).
  - **Build:** Restart request type. Restart a `FAILED` execution with the same parameters. Reject restarting anything else. Add the unique run id for forced re-runs of completed parameters.
  - **Tests:** `restart_resumesFailedExecution`, `restart_rejectsCompletedExecution`, `forcedRerun_addsUniqueRunId`.
  - **Done when:** a deliberately failing test job can be restarted through the API.
  - **Commit:** `feat(platform): add job restart and forced rerun`

## Phase 7: Market catalog

Branch: `feature/market-catalog`

- [ ] **7.1 Tickers and module registration**
  - **Read:** The Big Picture (feature checklist). JPA and Repositories. MapStruct. Search: Specification and Pagination.
  - **Build:** `market_ticker` migration with seed tickers and indexes. Add market's 5 permissions to its `ModuleDescriptor`. Read and manage endpoints.
  - **Tests:** `list_requiresReportRead`, `create_requiresTickerManage`, `create_rejectsDuplicateSymbolOnExchange`, `get_returns404_forUnknownSymbol`.
  - **Done when:** market permissions appear in `/api/admin/permissions` with no `platform` change.
  - **Commit:** `feat(market): add tickers and module registration`

- [ ] **7.2 Watchlist**
  - **Read:** Spring Security: Ownership. Data Types and Tables and Constraints in the PostgreSQL Notes.
  - **Build:** `market_watchlist_item`, with a plain user id and unique per user and ticker. List, add, remove using `CurrentUser`.
  - **Tests:** `add_savesForCurrentUser`, `add_rejectsDuplicate`, `remove_returns404_forAnotherUsersItem`, `list_returnsOnlyOwnItems`.
  - **Done when:** two Postman users can't see or remove each other's items.
  - **Commit:** `feat(market): add watchlist`

- [ ] **7.3 Feeds and holidays**
  - **Build:** Tables with seed feeds and holidays for 2026 and 2027. Admin endpoints.
  - **Tests:** `create_requiresFeedManage`, `disable_keepsFeedRow`, `holiday_rejectsDuplicateForExchangeAndDate`.
  - **Done when:** seed data shows through the API.
  - **Commit:** `feat(market): add feed and holiday management`

## Phase 8: Daily brief job

Branch: `feature/daily-brief`

- [ ] **8.1 Job and market calendar**
  - **Read:** Batch Jobs: tasklet, @StepScope, parameters.
  - **Build:** `dailyMarketBriefJob` declared at 07:00 MYT with `reportDate`. `checkMarketCalendarStep` saves which markets traded and each market's session date. Delete `sampleTickJob`.
  - **Tests** (with a fixed `Clock` and holidays): `weekday_bothOpen`, `monday_usesFridaySessions`, `bursaHoliday_marksMyClosed`, `usHoliday_marksUsClosed`.
  - **Done when:** the job completes step 0 through the API.
  - **Commit:** `feat(market): add daily job and calendar step`

- [ ] **8.2 Prices**
  - **Read:** Batch Jobs: Reader, processor, writer; Skip. SQL Basics: Upsert.
  - **Build:** `PriceClient`, `FakePriceClient`, `market_daily_price`. `fetchPricesStep`, chunk 10: watchlist tickers plus indexes. Retry timeouts and I/O errors 3 times with backoff. Skip this step for closed markets.
  - **Tests:** `writer_upsertsWithoutDuplicates`, `retriesThenFails_onTimeout`, `closedMarket_skipsFetch`, `changePct_isNull_whenNoPreviousClose`.
  - **Done when:** two runs for one date leave one row per ticker and date.
  - **Commit:** `feat(market): add price fetch step`

- [ ] **8.3 News**
  - **Build:** `NewsClient` using Rome. `market_article`. `fetchNewsStep`, chunk 5, skip limit 10. A `StepExecutionListener` records feed status.
  - **Tests:** `malformedFeed_isSkippedAndJobCompletes`, `sameUrlTwice_savesOneRow`, `rerun_addsNoDuplicates`, `feedStatus_isRecorded`, `storesOnlyTitleSnippetLink`.
  - **Done when:** real RSS feeds load, and a deliberately broken feed URL is skipped and marked.
  - **Commit:** `feat(market): add news fetch step`

- [ ] **8.4 Tagging**
  - **Build:** `market_article_ticker`. `tagArticlesStep`, chunk 50, matching symbols, aliases and sector words.
  - **Tests:** `matchesAlias`, `matchesSymbolAsWholeWord`, `noMatch_leavesUntagged`, `isCaseInsensitive`.
  - **Done when:** "Maybank" headlines are tagged to ticker `1155`.
  - **Commit:** `feat(market): add article tagging step`

- [ ] **8.5 Summary**
  - **Build:** `Summarizer`, `RuleBasedSummarizer`, `summarizeStep`. Output covers index moves, top movers and headline counts per market.
  - **Tests:** `summarizesUpAndDownDays`, `closedMarket_saysClosed`, `noHeadlines_stillProducesSummary`.
  - **Done when:** the job stores a readable summary for each market.
  - **Commit:** `feat(market): add rule-based summary step`

- [ ] **8.6 Report and read endpoints**
  - **Build:** Report tables. `buildReportStep`. Report list, today and by date. Ticker price history and articles.
  - **Tests:** `oneReportPerDate_onRerun`, `missingDate_returns404`, `oneMarketClosed_reportStillBuilt`, `prices_respectsDaysParameter`.
  - **Done when:** after a full run, Postman shows today's brief.
  - **Commit:** `feat(market): add daily report and read endpoints`

- [ ] **8.7 Failure drills**
  - **Build:** `@SpringBatchTest` coverage for the full job with fake clients. No new features.
  - **Tests:** `fullJob_completes`, `failedStep_restartsFromThatStep`.
  - **Done when:** you kill `batch` during the news step, start `batch` again (which marks the run failed), restart the run through the API, and it resumes without duplicates.
  - **Commit:** `test(market): add daily job failure and restart coverage`

## Phase 9: Redis and real data

Branch: `feature/market-redis`

- [ ] **9.1 Article dedupe**
  - **Build:** `market:news:seen:{date}` set, 7 days, checked before the database.
  - **Tests:** `seenUrl_isDropped`, `emptyRedis_stillNoDuplicates`, `redisDown_stepStillCompletes`.
  - **Done when:** the second run makes no article inserts.
  - **Commit:** `feat(market): add article dedupe with redis`

- [ ] **9.2 Price cache and rate limit**
  - **Build:** `market:price:{ticker}:{date}` for 24 hours. `market:ratelimit:priceapi:{minute}` for 60 seconds, with the limit from configuration.
  - **Tests:** `cacheHit_skipsClient`, `limitReached_waitsForNextMinute`, `redisDown_callsClientAndWarns`.
  - **Done when:** the second run makes no calls to the client.
  - **Commit:** `feat(market): add price cache and rate limit`

- [ ] **9.3 Report and watchlist caches**
  - **Build:** `market:report:{date}` and `market:watchlist:view:{userId}:{date}`. A re-run evicts that date.
  - **Tests:** `report_servedFromCache`, `rerun_evictsCache`, `watchlistChange_evictsThatUser`, `oneUser_cannotReadAnothersCache`.
  - **Done when:** logged SQL shows no query on the second read.
  - **Commit:** `feat(market): add report and watchlist caching`

- [ ] **9.4 Real price provider**
  - **Build:** Compare free plans against your needs: US and KLSE coverage, daily calls versus ticker count, terms. Start with EODHD. Write the chosen provider behind `PriceClient`, selected by configuration, with the key from the environment.
  - **Tests:** `parsesProviderResponse` from a saved sample. `http429_isHandled`. `missingKey_failsAtStartup`.
  - **Done when:** a real run stores US and Bursa closes. Check them against a public source.
  - **Commit:** `feat(market): add real price provider`

- [ ] **9.5 Schedule check**
  - **Build:** No new features. Change the daily job's cron through the API to two minutes from now, then set it back to 07:00.
  - **Done when:** the job fires from the schedule alone with `reportDate` correct for Malaysia time.
  - **Commit:** none, unless you fixed something.

## Phase 10: Containers and logs

Branch: `feature/containers`

- [ ] **10.1 Images and full stack**
  - **Read:** Docker and ELK: 2. Dockerfiles, 3. Docker Compose.
  - **Build:** Multi-stage Dockerfile with `app` and `batch` targets. Both join Compose, with health-based start order: Postgres and Redis, then `app`, then `batch`.
  - **Done when:** after `docker compose down -v`, a single `docker compose up -d --build` reaches healthy and login works.
  - **Commit:** `chore(infra): add images and full compose stack`

- [ ] **10.2 JSON logs**
  - **Read:** Docker and ELK: 5. Logs into Kibana (the Boot 3.4+ built-in option, not the encoder).
  - **Build:** ECS structured console logging under the `json` profile only. Service names `crothos-app` and `crothos-batch`.
  - **Done when:** container logs are one JSON object per line and include `requestId`; IntelliJ logs stay readable.
  - **Commit:** `chore(infra): add structured json logging`

- [ ] **10.3 ELK**
  - **Read:** Docker and ELK: 4. Elasticsearch and Kibana, 5. Logs into Kibana, Troubleshooting.
  - **Build:** `docker-compose.elk.yml` with Elasticsearch, Kibana and Filebeat. Set a retention delete phase.
  - **Done when:** in Kibana you find one API request by `requestId` and one job run by its run id.
  - **Commit:** `chore(infra): add local elk stack`

## Phase 11: Acceptance

Branch: `feature/acceptance`

- [ ] **11.1 Walk the acceptance list**
  - **Build:** Go through requirements section 9 line by line from an empty database. Add missing tests. Tidy the Postman collection and write a short `README.md` on how to run everything.
  - **Done when:** every line is checked and CI is green on `main`.
  - **Commit:** `docs: add run guide and complete core acceptance`, then tag `v0.1.0-core`.

---

## Extras (optional, any order, after core)

Each is one branch. Ask Claude to expand one into steps when you pick it up.

| Extra | Outline | Commit |
|---|---|---|
| LLM summaries | New `Summarizer`, cached by content hash, falls back to rules, chosen by config | `feat(market): add llm summaries` |
| Email delivery | User delivery settings, `notifyStep`, Mailpit in Compose, failed sends skipped | `feat(market): add email delivery` |
| Telegram delivery | Bot client, short brief, per-user chat id | `feat(market): add telegram delivery` |
| Backfill job | `fromDate` and `toDate`, one partition per date | `feat(market): add backfill job` |
| Weekly rollup | Saturday 09:00 MYT: changes, most-mentioned tickers, sectors | `feat(market): add weekly rollup job` |
| Cleanup job | Articles over 90 days, old batch metadata | `feat(market): add cleanup job` |
| ShedLock | Only if running two `batch` instances | `feat(platform): add job locking` |
| Spring Boot 4.x | Follow the official migration guide. Do this before exposing the app to the internet | `chore(build): upgrade to spring boot 4` |
