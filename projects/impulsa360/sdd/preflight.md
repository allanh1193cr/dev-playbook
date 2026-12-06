# Pre-flight conflict scan: Impulsa360 Phase 1 plan

Plan: `projects/impulsa360/2026-11-29-phase1-plan.md` (31 tasks). Spec: `projects/impulsa360/2026-11-29-design.md`. Scanned 2026-11-30.

Environment checks run during the scan:
- `prestamos/build.gradle.kts`: Spring Boot 4.1.2, dependency-management 1.1.7, Spotless 8.11.0, SpotBugs 6.4.8, Gradle 9.8.2, toolchain 21. The plan's Boot 4.1.2 matches, so it is fine.
- `JAVA_HOME` in this session, and at User and Machine scope, is already `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot` (`java -version` prints 21.0.13). The jdk1.8 note looks stale. Shells opened before the fix may still have the old value.
- npm registry: `next` 16.4.6 (2026-11-09) is the latest, `next-intl` 4.16.2 (peer `next ^16`), `eslint-config-next` 16.4.6. `prestamos-web` uses React 19.3, Vitest 5, MSW 3, Playwright 1.64 and TypeScript 5.9.
- Maven Central: ShedLock 7.12.0, `dev.samstevens.totp` 1.7.1 (last release 2020, works), libphonenumber 9.0.44, BouncyCastle 1.87, Testcontainers 2.0.5 (artifact names `testcontainers-mysql` / `testcontainers-minio`), Caffeine 3.3.1. `org.wiremock:wiremock-standalone` lists 4.0.0-beta.44 as its "release", so a stable 3.x has to be pinned on purpose.
- Node `Intl.NumberFormat("es-CO",{style:"currency",currency:"COP",maximumFractionDigits:0}).format(25000)` returns `"$\u00A025.000"` (a no-break space after `$`), not `"$25.000"`.

## 1. Shared files and interfaces between tasks

| Tasks | Producer → consumer | Finding |
|---|---|---|
| 1 → all API | `MySqlTestBase`, build, ArchUnit | ArchUnit rule "application depends only on domain, its own application and shared" breaks Tasks 9, 12, 16, 17, 25 (cross-module application ports, Spring `@Transactional`/`@TransactionalEventListener`, `java..`). See C1 |
| 1 → 6 | build copied from prestamos → session auth | prestamos build has `oauth2-resource-server` (JWT). The plan uses opaque session tokens. Copying it as-is makes the resource-server auto-config expect a JWK. See C17 |
| 2 → 7, 15, 18, 19 | `middleware.ts` rewrites every host path → `/api/bff/*`, statics, metadata routes | The rewrite as written also rewrites `/api/bff/...`, `/_next`, `sitemap.xml` and `manifest.webmanifest`. A matcher exclusion is needed. Next 16 renames middleware to `proxy.ts`. See C9 |
| 2 ↔ 2 tests | `PANEL_HOST` env → `resolveArea` tests | One env value can't match both `panel.impulsa360.co` and `panel.localhost:3000` in the same test. See C10 |
| 2/3 ↔ 9 | `<slug>.<PLATFORM_SITE_SUFFIX>` fallback ↔ slug creation | Nothing reserves slugs `panel`, `admin`, `www`, `api`, `sites` or `staging`. A business with slug `admin` would hijack the super-admin host. See C10 |
| 3 → 9, 24, 27 | `business` table → PATCH fields, super-admin list/detail | No column for `next_payment_date`, `paid`, `google_checklist` (JSON) or the site primary host, and no task adds them. See C6 |
| 3 → 12 | `BusinessRepository` (`get`, `save`) → booking rules | `BookingRules` has no repository read method. `business_settings` has no port. Small gap. See C6 |
| 4 → all | `Money` record | Nothing consumes it. Every price is a `long`. Dead code a reviewer would flag. See C20 |
| 5 → 9 | `TemplateCatalog` (`business.application.port`) → `platform.application.CreateBusinessUseCase` | Cross-module application dependency (C1). Field names match |
| 6 → 7 | `/api/auth/*`, `sessionToken`, Bearer | Names match (`challengeId`, `step`, `sessionToken`, `i360_session`) |
| 6 → 19, 29 | 423 = `ACCOUNT_LOCKED` and 423 = read-only business | One status code with two meanings, and the panel banner fires on "any 423". See C16 |
| 6 → 9 → web | reset/invite flow → `/invitacion` page | No web task creates `/invitacion` or a forgot/reset password page. Task 29 step 2 needs it. See C5 |
| 6 → 29 | demo seed (users only) → e2e on `demo` business | No task seeds business `demo` with 2+ staff and "Corte de cabello" $25.000. Tasks 17, 18, 29 assume it exists. A new owner's TOTP secret is random, so `helpers/totp.ts` can't compute it. See C5 |
| 8 → 12, 15, 22 | `CatalogQuery`, `ServiceView` → booking, public site, screens | Fine |
| 9 → 10 | `CreateBusinessUseCase` writes default working hours → `working_hours` table | The table and use cases come in Task 10, after Task 9. See C3 |
| 9 → 15 | `CreateBusinessUseCase` ← also writes `site_content` | Explicit later edit, fine. Task 9's test must be extended |
| 10, 11 → 12 | `FindFreeSlotsUseCase`, `BookingRules` → `CreateBookingUseCase` | Signatures match |
| 12 → 13, 14, 17 | `BookingCommand`, `BookingView`, `SlotTakenException`, `BookingCreated` | Task 17 says "Also publish `BookingCreated`", but Task 12 already publishes it from the use case. Two events mean two confirmations. See C8 |
| 12 → 17 | idempotency key in the body (`idempotencyKey`) | `backend.md` says to use an `Idempotency-Key` header. See C19 |
| 13 → 21, 25 | `BookingMoved/Cancelled(bookingId, notifyClient)` vs `BookingCreated(bookingId, businessId)` | The event shapes differ. Task 25 has to load `businessId`. Works, but inconsistent |
| 14 → 20, 23 | `month-summary` → calendar, `MonthSummaryTest` | The key timezone test (review focus 1) is written in Task 23, 9 tasks after the code (Task 14). See C11 |
| 14 → 19, 23, 24, 26, 28 | `CrossTenantTest` → later `/api/owner/*` endpoints | The suite only covers Tasks 8, 10, 13, 14. `/me`, metrics, site, uploads and activity are never added. Spec §8 requires every owner endpoint. See C7 |
| 15 → 24 | `site_content` (changelog 006) → `PUT /api/owner/site` | The plan lets D and E run in parallel, but Task 24 needs Task 15's table. See C14 |
| 16 ↔ 25 | `WhatsAppSender` port (created in Task 25) → Task 16. CODE via outbox (Task 25) vs direct send (Task 16) | Task 16 can't compile without the port. The app context needs a sender bean before Task 25. The send path is defined twice. See C4 |
| 16 → 17 → 18 | 30-min HMAC `verificationToken` → `i360_vphone` 90-day cookie | A returning client with the cookie has no valid token, so the API returns 401. See C2 |
| 7 → 18 | BFF only allows `owner`/`platform` on their hosts → public booking on site hosts | No public proxy path is defined for site hosts. The httpOnly `i360_vphone` cookie needs a Next server route. See C2 |
| 18 → 25 | `e2e/booking.spec.ts` reads the code from WireMock ← Cloud API adapter (Task 25) | The e2e in Task 18 can't pass before Task 25. See C4 |
| 15 ↔ 23, 24 | `formatMoney` ↔ tests expecting `"$25.000"` | `Intl` emits a no-break space. See C12 |
| 19 → (none) | nav item "WhatsApp" | No Phase 1 screen exists behind it (connecting a number is Phase 2) |
| 25 → 27 | `MessageUsageQuery.month` → super-admin list | Fine |
| 27 ↔ 15 / spec | stores apex `barberiaelpaisa.com`, DNS says CNAME `www` | The Cloudflare custom hostname won't validate for the apex. See C13 |
| 28 ↔ 15, 29 | nonce CSP in `next.config.ts` ↔ Lighthouse ≥ 90 / static site | Nonces can't be set in static `next.config.ts` headers. See C15 |
| 29 ↔ testing.md | Pixel 7, `localhost:3000` | testing.md says 390/1280 widths and an isolated stack on other ports. Lighthouse on the dev server will score below 90. See C18 |
| 30 | e2e job checks out both private repos | `GITHUB_TOKEN` can't read the sibling private repo. Needs a deploy key or PAT. See C21 |
| Milestone B/C trivial pairs (8↔10, 10↔11, 11↔12, 12↔13, 13↔14) | IDs, `BusinessId`, `Actor` | Fine |
| Milestone E trivial pairs (19↔20↔21↔22) | `useBusiness`, `apiFetch`, labels | Fine |

## 2. Per-task self-consistency

| Task | Self-consistent? |
|---|---|
| 1 | Mostly. Step 3 "run `./gradlew check`, expect FAIL" can't run before the wrapper exists. ArchUnit needs `allowEmptyShould(true)` (prestamos does this) or the empty-package rules fail. No `Dockerfile` is listed, but compose has an `api` service. The WireMock stub mappings for `/{id}/messages` aren't listed |
| 2 | No. The env-var hosts contradict the two-panel-host tests (C10). The `/api/bff` exclusion is missing (C9). `middleware.ts` should be `proxy.ts` on Next 16 |
| 3 | Mostly. The `findByHostname("demo.impulsa360.co")` test fixes the suffix to `impulsa360.co`, while local runs use `localhost`, so the suffix must be configurable per profile. Whether non-ACTIVE domain rows match is unspecified |
| 4 | Yes, but `Money` is unused (C20) |
| 5 | Yes. `BarberShop` for barbería is a valid schema.org type (the spec only says "for example `HairSalon`") |
| 6 | Mostly. 423 is used twice (C16). The demo owner's business isn't seeded (C5) |
| 7 | Mostly. No public/site path (C2). The `Secure` cookie on `http://panel.localhost` works in Chromium only because `localhost` counts as a secure context |
| 8 | Yes |
| 9 | No. It writes working hours before Task 10 creates the table (C3). The PATCH fields have no columns (C6) |
| 10 | Yes |
| 11 | Yes |
| 12 | Yes (the `BookingCreated` duplication comes from Task 17) |
| 13 | No. "Only allowed when `CONFIRMED`" contradicts "ATTENDED can be corrected to NO_SHOW and back" (C22). The use-case test asserts an HTTP "400", but that mapping belongs in the controller |
| 14 | Mostly. The cross-tenant scope says "Tasks 8, 10, 13 and 14", but Task 13 has no endpoints, and later endpoints are left out (C7) |
| 15 | Mostly. The `formatMoney` test fails with a plain `Intl` call (C12). `site-page.test.tsx` renders an async server component, which Testing Library can't render directly. Next 16 `params` is a Promise |
| 16 | No. Depends on the Task 25 port (C4) |
| 17 | Mostly. Duplicate `BookingCreated` (C8) |
| 18 | No. The 90-day cookie vs the 30-min token (C2). The e2e needs Task 25 (C4) |
| 19 | Mostly. "Any 423" banner (C16). Dead "WhatsApp" nav item |
| 20 | Yes (2026-11-30 is a Monday, so `weekRange` is correct) |
| 21 | Yes. 10 s delayed-send undo is consistent with the test |
| 22 | Yes. The photo field stays hidden until Task 26 |
| 23 | No. It holds the review-focus timezone test for code written in Task 14 (C11) |
| 24 | Yes (depends on Task 15, see C14) |
| 25 | Mostly. CODE "sent through the outbox immediately" vs a 60 s dispatch job is ambiguous (C4) |
| 26 | Yes |
| 27 | No. Apex vs `www` hostname (C13). Columns missing (C6) |
| 28 | No. Nonce CSP placed in `next.config.ts` (C15). OWASP dependency check needs an NVD API key in CI (C21) |
| 29 | No. Invite page missing, random TOTP secret, demo seed missing (C5). Lighthouse run on the dev server (C18) |
| 30 | Mostly. Private sibling checkout (C21) |
| 31 | Yes |

## 3. Conflicts and proposed rulings (spec wins over plan)

1. **C1 ArchUnit rule too strict (Task 1 vs Tasks 9, 12, 16, 17, 25).** `..application..` may only use its own application and shared, but `CreateBusinessUseCase` uses `business.application.port.TemplateCatalog` and catalog use cases, booking uses `CatalogQuery` and `FindFreeSlotsUseCase`, and listeners use Spring. **Ruling:** application may depend on any module's `application`/`domain`, plus `shared`, `java..`, `org.springframework.transaction|context|scheduling..`. Never on any `adapter..`. Copy prestamos' rule shape with `allowEmptyShould(true)`. **Cost if wrong:** `./gradlew check` fails from Task 9 on, and implementers weaken the rule ad hoc, task by task.
2. **C2 Returning-client code skip and public BFF (Tasks 7, 16, 17, 18).** The verification token lasts 30 min, but `i360_vphone` keeps the phone "verified" for 90 days. There is no BFF path for site hosts. The spec only says "the first time a phone number is used, a code is sent". **Ruling:** add `/api/bff/public/{slug}/...` allowed on site hosts (no session, same CSRF header). Drop `i360_vphone` for Phase 1 and ask for the code each visit (safe, simple), **or** have the API issue a long-lived signed device token bound to the phone and stored httpOnly by the BFF. Owner decides. Default: drop it. **Cost if wrong:** returning clients get 401 on confirm, or a phone-spoofing hole.
3. **C3 Task 9 writes working hours before they exist (Task 9 vs 10).** **Ruling:** move the default-hours part of `CreateBusinessUseCase` (and its test assertion) into Task 10, which extends Task 9 the same way Task 15 adds `site_content`. **Cost if wrong:** Task 9 can't compile, or invents a `working_hours` table that Task 10 then duplicates.
4. **C4 WhatsApp sender ownership and ordering (Tasks 16, 18, 25).** Task 16 consumes a port created in Task 25, sends codes directly while Task 25 routes them through the outbox, and Task 18's e2e reads WireMock, which needs the real Cloud API adapter. **Ruling:** Task 16 creates the `WhatsAppSender` port plus `CloudApiWhatsAppSender` (minimal, synchronous) so local runs hit WireMock. Codes stay **synchronous** (an auth code can't wait up to 60 s for the dispatcher), and Task 25 records them in `outbound_message`/`message_usage` as already sent. Run Task 18's e2e only after Task 16. **Cost if wrong:** no Spring bean at startup in D, a flaky e2e, and a duplicated send path.
5. **C5 Onboarding and e2e prerequisites missing (Tasks 6, 9, 29).** There is no web page for `/invitacion` or password reset, no seed for business `demo` (2+ staff, "Corte de cabello" $25.000, owner linked), and a new owner's TOTP secret can't come from the "local-only demo secrets". **Ruling:** Task 7 adds `src/app/panel/invitacion/page.tsx` and `.../restablecer/page.tsx`. Task 6 adds a Liquibase `context: local` seed for the demo business. `helpers/totp.ts` reads the secret from the enrollment `otpauthUri` shown on screen (a text fallback next to the QR). **Cost if wrong:** Task 29 can't be written, and Tasks 17/18 tests have no data.
6. **C6 Missing columns and ports (Tasks 3, 9, 27).** `next_payment_date`, `paid`, `google_checklist` JSON and a primary-host lookup are used but never created. There is no read port for `business_settings`. **Ruling:** add them to `001-business.yaml` in Task 3 (it is still unshipped) and add `BusinessRepository#rules(BusinessId)`/`saveRules`. Define "paid" as `next_payment_date >= today` instead of a separate column. **Cost if wrong:** Tasks 9 and 27 each invent their own migration, and the definition of "paid" drifts.
7. **C7 Cross-tenant suite stops at Task 14 (spec §8 vs plan).** The spec requires every owner endpoint. **Ruling:** every task that adds `/api/owner/*` (19, 23, 24, 26, 28) adds rows to `CrossTenantTest`. Also add a test that walks every `/api/owner/**` mapping and fails when an endpoint has no case. **Cost if wrong:** a tenant leak in metrics, uploads or site edits ships untested. This is the highest-severity data risk.
8. **C8 Duplicate `BookingCreated` (Task 12 vs 17).** **Ruling:** only `CreateBookingUseCase` publishes it. Delete the Task 17 line. **Cost if wrong:** clients get two confirmations, and message usage is double-billed.
9. **C9 Middleware scope and Next 16 naming (Tasks 2, 7, 15, 19).** **Ruling:** use `src/proxy.ts` (Next 16). Its matcher excludes `api/bff`, `_next`, static files and `favicon.ico`. Metadata routes (`sitemap.xml`, `robots.txt`, `opengraph-image`) are still rewritten to `/site/{host}`. `manifest.webmanifest` is served on the panel. Pin `next@16.4.6`, `react@19.3.x`, `next-intl@4.16.2` exactly. **Cost if wrong:** all BFF calls 404 on the panel host, and every task after 2 is blocked.
10. **C10 Host config and reserved slugs (Tasks 2, 3, 9).** **Ruling:** `PANEL_HOSTS`/`PLATFORM_HOSTS` are comma-separated exact lists (port stripped). Tests inject them. `CreateBusinessUseCase` rejects reserved slugs (`panel, admin, www, api, sites, staging, app, mail`). **Cost if wrong:** the tests can't pass with a single env var, or a business slug takes over the admin host.
11. **C11 Timezone test written after the code (Task 14 vs 23, testing.md "must fail first").** **Ruling:** write `MonthSummaryTest.bookingAt2330BogotaCountsOnBogotaDate` in Task 14, next to `monthSummary`. Task 23 only adds the metrics half. **Cost if wrong:** the test passes on its first run, which by the playbook's rule means a wrong test. The midnight bug stays possible through 9 tasks of UI built on it.
12. **C12 `formatMoney` vs Intl output (Task 15, global constraint).** Intl returns `"$\u00A025.000"`. **Ruling:** spec §9 says `$25.000`, so `formatMoney` removes the space between symbol and number, and the test asserts the exact string `"$25.000"`. **Cost if wrong:** the test fails, or someone "fixes" the test to expect the NBSP and the spec's display rule is lost.
13. **C13 Apex vs `www` custom hostname (Task 27, spec §1 `barberiaelpaisa.com`).** Most registrars can't CNAME an apex, and the plan registers the apex at Cloudflare while telling the owner to CNAME `www`. **Ruling:** register `www.<domain>` as the Cloudflare custom hostname (the CNAME target). Store both rows, apex and `www`. The apex redirects to `www` via registrar forwarding or Cloudflare when the zone allows. `resolveArea` keeps stripping `www.`. **Cost if wrong:** every customer domain stays PENDING or FAILED, and the core sales promise breaks.
14. **C14 Parallel D/E dependency (Tasks 15 → 24, plan's order section).** **Ruling:** Task 24 waits for Task 15. Task 25 waits for Tasks 13 and 17 (it needs the Moved/Cancelled events and the manage link), not only Task 12. **Cost if wrong:** parallel agents create competing `site_content` changelogs, or ship confirmations without the manage link.
15. **C15 Nonce CSP location (Task 28).** Nonces are per request, so static `next.config.ts` headers can't carry them, and a nonce CSP makes every page dynamic. **Ruling:** set the CSP in `proxy.ts`. Public site pages use a hash/`'strict-dynamic'` policy or no inline scripts, so they can stay static/ISR. Panel and admin use nonces. Check Lighthouse after. **Cost if wrong:** either the CSP breaks hydration, or the public site falls below the spec's ≥ 90 performance target.
16. **C16 423 meaning two things (Task 6 vs 19).** **Ruling:** keep 423 for both, but the body carries `code` (`ACCOUNT_LOCKED` vs `BUSINESS_READ_ONLY`), and the banner shows only on `BUSINESS_READ_ONLY`. **Cost if wrong:** a misleading read-only banner (low).
17. **C17 Copied prestamos build includes JWT resource server and Mail (Task 1 vs spec §8 session design).** **Ruling:** drop `spring-boot-starter-security-oauth2-resource-server`. Keep mail (resets go through Mailpit). Add `testcontainers-minio`, `wiremock-standalone` 3.x (the shaded jar avoids Jetty conflicts with Boot 4), `shedlock-spring` 7.x plus the JDBC provider, `libphonenumber`, `bcprov-jdk18on`, `caffeine`, and AWS SDK v2 `s3`. **Cost if wrong:** auth auto-config conflicts with the session filter, or the beta WireMock 4 gets picked.
18. **C18 E2E and Lighthouse environment (Task 29 vs testing.md).** testing.md says 390 and 1280 widths on an isolated stack with its own ports. Task 29 uses Pixel 7 (412 wide) and `:3000`, and runs Lighthouse against `next dev`. **Ruling:** follow testing.md: `npm run e2e` builds and starts an isolated stack (for example web `:3100`, API `:8180`, `*.localhost` still works). Lighthouse runs against `next build && next start`. **Cost if wrong:** e2e runs trample the dev DB, and Lighthouse fails the ≥ 90 gate on dev-mode bundles.
19. **C19 Idempotency key placement (Tasks 12, 17, 18 vs backend.md).** **Ruling:** use the `Idempotency-Key` header on `POST /api/public/{slug}/bookings` and `POST /api/owner/bookings`. `BookingCommand` keeps the field. **Cost if wrong:** low (a reviewer flags it as a standards deviation).
20. **C20 Unused `Money` type (Task 4 vs global "money is a `long`").** **Ruling:** remove `Money` and `MoneyTest` from Task 4 (KISS, playbook hard rule). Validate non-negative prices at the controllers. **Cost if wrong:** dead code and a reviewer defect (low).
21. **C21 CI prerequisites (Tasks 28, 30).** The OWASP dependency-check plugin needs an `NVD_API_KEY` secret, or the first run takes hours or is rate-limited. The web e2e job needs a deploy key or fine-grained PAT to check out private `impulsa360-api`. **Ruling:** add both secrets in Task 30 step 2, and cache the NVD data. **Cost if wrong:** CI is red or very slow, which blocks branch protection.
22. **C22 Attended/no-show correction rule (Task 13 internal).** **Ruling:** `markAttended` and `markNoShow` are allowed from `CONFIRMED`, `ATTENDED` or `NO_SHOW` when `start <= now + 15 min` and the change happens on the booking's local date. Never allowed from `CANCELLED`. **Cost if wrong:** owners can't fix a wrong tap. Spec §5.2 wants actions to be quick and forgiving.
23. **C23 Test data uses a real person's first name (Tasks 14, 20: "Allan 8, Diana 2").** It mirrors the spec §5.2 example, but standards say tests use invented names only. **Ruling:** rename it in the tests (for example "Andrés 8, Diana 2"). **Cost if wrong:** negligible, a policy nit.

Not conflicts, noted only: Next.js was chosen by the spec over the playbook's Vite/React Router, and next-intl JSON replaces `es.ts`. Both are spec-approved deviations. `npm run check` in the plan omits Prettier, while `frontend.md` requires a format check. Add `prettier --check` to `check`.
