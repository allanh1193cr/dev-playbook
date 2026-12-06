# Impulsa360: handover for new sessions

Read this first in any new session that continues the Phase 1 build. It covers how the work is run and what was decided along the way. It links to the other docs instead of repeating them.

Last updated: 2026-12-05, after Task 30 (local part). Work continues on the owner's Mac.

## 1. Read in this order

1. `dev-playbook/AGENTS.md` and `standards/communication.md`: how to talk to the owner.
2. `projects/impulsa360/CONTEXT.md`: goal, status, and the owner's own words.
3. This file.
4. `projects/impulsa360/open-items.md`: the owner's open decisions, the go-live list, carries, and small items for the final review.
5. The next task in `projects/impulsa360/2026-11-29-phase1-plan.md`. Extract it with the script in §3.
6. Only when needed:
   - the design, `2026-11-29-design.md`;
   - the shared rules in `.superpowers/sdd/2026-11-29-phase1-plan/`, listed in §3.

The app repos have their own `AGENTS.md`, plus `docs/running.md` in both and `docs/design.md` in the web repo. Their contents are not repeated here.

## 2. Where we are

- **Done:**
  - Tasks 1–29, plus the visual design milestone (24b, 24c).
  - Task 30, local part: workflows, Dockerfiles, deploy files, backup and restore scripts. The owner-gated steps are not done (see the table).
  - Every task was reviewed, and every fix was re-reviewed.
- **Commits:**
  - Committed on `main` in `impulsa360-api`, `impulsa360-web` and `dev-playbook`.
  - First pushed to GitHub on 2026-12-05, at the owner's request, to move to the Mac. Push again only when the owner asks.
- **Tests:** api 499; web 301 plus the e2e suite (6 of 6).

### What is left, in order

| Step | What | Notes |
|---|---|---|
| Task 30, owner steps | Secrets, branch protection, staging VPS, first deploy, backup test on staging, Cloudflare Access | Each needs the owner's explicit OK. Order and exact names: `impulsa360-api/docs/running.md`, "One-time setup". |
| Task 31 | Owner guide and project context | Update `CONTEXT.md` and this file. |
| Final review | One review of the whole branch | Covers every "minor (deferred)" line in the ledger and `open-items.md` §4. |
| Owner decisions | D1–D5 in `open-items.md` §1 | Ask at a stop. Don't block on them. |

## 3. How we implement

- **Method:** the `superpowers:subagent-driven-development` skill. Run one fresh implementer agent per task. The main session only coordinates; it doesn't write feature code.
- **Shared folder:** `dev-playbook/.superpowers/sdd/2026-11-29-phase1-plan/`. It is git-ignored, so it does not travel between computers. On a new computer, create it, copy in the files from `projects/impulsa360/sdd/` (tracked copies of the rules and the ledger, saved 2026-12-05), and write the plan path into a `plan-path` file. Briefs and reports are not copied; regenerate a brief with the script. It holds:
  - `implementer-rules.md`, `reviewer-rules.md`, `global-constraints.md`, `preflight.md` (rulings C1–C23) and `milestone-e2-rules.md`;
  - `task-N-brief.md` and `task-N-report.md` for each task;
  - `progress.md`, the ledger. Every dispatch, review, ruling and deferred minor is logged there.
- **Scripts:** set `S` to the skill's `scripts` folder, `~/.claude/plugins/cache/superpowers-marketplace/superpowers/<version>/skills/subagent-driven-development/scripts` (version 7.0.2 on the Windows PC).
  - Brief: `cd dev-playbook && bash $S/task-brief projects/impulsa360/2026-11-29-phase1-plan.md N`.
  - Review diff: `cd <repo> && bash $S/review-package <abs path to plan> BASE HEAD`.
- **Implementer prompt:**
  - one line of context;
  - "read implementer-rules.md, task-N-brief.md, global-constraints.md";
  - the repo paths and BASE commits;
  - the interfaces from earlier tasks to read first;
  - the carries for this task (§6);
  - the security rules that apply;
  - the report path.
- **Models:** use Opus for implementing and reviewing anything touching security, booking or concurrency, the BFF, money or privacy. Sonnet is fine for plain screens.
- **Gates** (the implementer must pass them before committing):
  - API: `./gradlew spotlessApply check`.
  - Web: `npm run check`, plus `npm run e2e -- booking` when the booking flow changes.
- **Commits:** commit per task; push only when the owner asks. The git identity is already set per repo; never change it. End every commit with `Co-Authored-By: Claude <model> <noreply@anthropic.com>`.
- **Stop points:** the owner sets them ("finish N, then N+1, then stop"). Record the current rule in the ledger. At each stop:
  1. Update `CONTEXT.md` and `open-items.md`.
  2. Commit dev-playbook.
  3. Report in plain words: what was built, what the reviews caught, how to test, and the open decisions.

### Environment quirks

These are from the Windows PC. On the Mac, check JDK 21 (`java -version`), Docker, Node and the ports below before the first run.

- **JDK:** JDK 21 is at `C:\Users\allan\.jdks\temurin-21.0.13`. Use `export JAVA_HOME=/c/Users/allan/.jdks/temurin-21.0.13`. Something on the PC empties the Program Files copy.
- **Docker:** Docker Desktop is sometimes stopped. Start it with `Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"`, then wait for `docker info`.
- **The owner's dev stack** is on :3000 (web), :8080 (API), :3308 (MySQL) and :8089 (WireMock). Agents must never stop it or touch its data.
  - Tests use Testcontainers.
  - Screenshots and e2e run on the separate `impulsa360-e2e` Docker project, on :3100, :8180, :3318 and :8189.
- **Starting the app:** `npm run start:all` rebuilds the API image. Plain `npm run dev` reads `.env.development`.
- **Checkstyle** rejects names shorter than 3 characters: use `until`, not `to`; `when`, not `at`; `error`, not `e`.
- **Usage limit:** when it hits, wait for the reset, then `SendMessage` the same agent to continue. Don't start a new agent; it would lose the work.

## 4. How we review

1. **First review.** Dispatch a fresh reviewer. Its prompt has these parts:
   - read `reviewer-rules.md`;
   - the brief, constraints and report;
   - the repo, BASE, HEAD and the diff file;
   - a **task-specific focus list**. The list is where most real bugs were found, so always write one. Use the most common catches below.
2. **Severities:**
   - Critical or Important goes back to the **same** implementer through `SendMessage`, with every item listed.
   - Minors are usually batched into the same round.
   - Anything deferred is logged as `Task N: minor (deferred)` and added to `open-items.md` §4.
3. **Re-review.** Send the fixes back to the **same** reviewer with `SendMessage`. Keep the scope to the findings plus anything the fix touched, and ask for under 25 lines.
4. **Screens.** Agents can't use a browser. From Task 24b on, the implementer captures screenshots at 390 px and 1280 px with `npm run screenshots` and looks at them. The reviewer looks at them too. The coordinator spot-checks a few with the Read tool before reporting to the owner.
5. **Rulings.** When an agent asks or deviates, rule in one line in the ledger: the decision, the reason, and the cost if wrong. Ask the owner only for product, security, data, billing or hard-to-undo choices.

### What reviews caught most often (put these in the focus list)

- **Tenant isolation:** owner data must come only from `CurrentBusiness`. Every new `/api/owner/**` endpoint needs rows in `CrossTenantTest`, which fails if one is missing.
- **Keys and IDs supplied by the owner or client:** another business's keys, `template:` keys and path traversal (Tasks 24c and 26).
- **Privacy:**
  - Anonymizing a client (Ley 1581) must also clear copies of their data, for example the WhatsApp outbox (Task 25).
  - Phone numbers must never be hashed without a key (Task 25).
  - Uploaded photos must have location data removed, including data after the JPEG end marker (Task 26).
- **Exact wording:** texts must match the brief word for word (Tasks 19 and 24).
- **Async and timing bugs:**
  - The undo bar was lost when another action happened (Task 21).
  - Times arrive as `.000Z` vs `Z`, so compare with `Date.parse` (Task 21).
  - DST and the business timezone (Tasks 14 and 25).
- **Null and partial answers from outside services** must not crash jobs (Task 27).
- **UX rules from design §9:**
  - a 10 s undo for cancel and archive;
  - plain-words confirms;
  - empty states that say what to do next;
  - touch targets of at least 44 px;
  - formatted money (`$25.000`).

## 5. Decisions taken (not recorded in other committed docs)

The decisions with dates are in `CONTEXT.md`. The ones below were made during the build and are otherwise only in the git-ignored ledger.

**Process**
- Work goes directly on `main` in the new repos, with one commit per task and a separate commit for each fix round.
- The 23 preflight conflicts (C1–C23 in `preflight.md`) were all ruled with "spec wins".
- The owner adds tasks between existing ones as needed. Example: the visual design milestone (24b, 24c), added on 2026-12-03.

**Booking engine**
- **Locking.** `StaffLock` locks the staff member's row (`FOR UPDATE`) in its own transaction, so two bookings can't take the same time.
  - Never wrap `create()` in an outer transaction; it deadlocks itself.
  - Only `CreateBookingUseCase` publishes `BookingCreated`.
- **Owner and ADMIN bookings** skip the notice, horizon, opening-hours and time-off checks. They still respect the 15-minute grid and the overlap check.
- **Event listeners** run `AFTER_COMMIT` in `REQUIRES_NEW` and swallow their own errors, so a WhatsApp problem can never fail a booking.
- **Replay protection.** A replayed `Idempotency-Key` only returns the original booking to the same verified phone. Anyone else gets 409 `IDEMPOTENCY_KEY_REUSED`.

**Identity and limits**
- **Device token.** "Skip the code for 90 days" uses a signed device token in an httpOnly cookie.
- **WhatsApp code sends** are capped at 60 per hour per business, to limit fraud costs.
- **Rate limits** live in the database (`JdbcRateLimiter`, with keyed hashes), so they work across several servers.
- **Per-IP limits are still missing.** They wait for a trusted client IP from the hosting edge; see the go-live list.

**API additions requested by the web**
- `BookingView.serviceId`, so Move can list free times.
- `ServiceView.description` and `photoKey`, so an edit doesn't wipe them.

**Notifications (Task 25)**
- The texts are neutral and never say who made the change.
- Messages always go out in Spanish (`es`) until English templates are approved.
- Each message is sent at most once per claim. After a read timeout it is retried and may be sent twice.

**Photos (Task 26)**
- **Storage keys.** Photos are stored as `b/{businessId}/{uuid}.{ext}`. Template defaults use the key `template:<code>/<file>.webp`, which maps to the web's `public/images/templates`.
- **Upload endpoint and limits.** Photos are saved through a separate `PUT /api/owner/site/images`. Old-style keys are refused. There are 60 uploads per hour per business.
- **Metadata.** EXIF is removed without re-encoding the image.

**Domains (Task 27)**
- **When a domain resolves.** Only ACTIVE domains resolve or become the main address, and the old main address stays until the new one is ACTIVE.
- **Order of steps.** Cloudflare is called first, then the database rows are written in one transaction.
- **Hostnames.** Non-ASCII hostnames are refused; `xn--` is allowed.

**Dev setup**
- `.env.development` is committed with local, non-secret defaults.
- Demo data lives in local-only changesets 900–902, which run last. New schema changesets go before 900.

## 6. Carries for the remaining tasks

`open-items.md` §2 and §3 have the full list. These are the ones to put in the next briefs:

- **Task 28 (security, Actividad):**
  - per-IP limits once a trusted client IP exists;
  - mask `/cita/{token}` and `public/links/{token}` in web and API access logs (the tokens also sit in `outbound_message.params`);
  - "Actividad" reads the existing `audit_log`; Task 27 already writes `business.status_changed`;
  - add `CrossTenantTest` rows for any new owner endpoint;
  - a "too many uploads" message for 429 in the panel.
- **Task 29 (e2e):**
  - a panel login with TOTP (the demo secret is in `impulsa360-web/docs/running.md`);
  - cover the calendar actions, the catalog screens and uploads;
  - reuse the isolated e2e stack.
- **Task 30 (owner steps, after the local part):**
  - follow "One-time setup" in `impulsa360-api/docs/running.md`; every step needs the owner's explicit OK;
  - R2 holds public photos only, with a `nosniff` rule;
  - production demo businesses for the home page links;
  - a check of phone speed on a real device.
- **Task 31 (guide):**
  - the owner guide in Spanish;
  - update `CONTEXT.md` and this file;
  - list everything the owner must do by hand: Meta template approval, Cloudflare setup, registrar forwarding, and the WhatsApp number.

## 7. Keep this file useful

At every stop:
- update §2;
- add new process rules or lessons to §3 and §4;
- add decisions to §5 only if no committed doc records them.

Don't copy content from `CONTEXT.md`, `open-items.md` or the repos' docs; link to them.
