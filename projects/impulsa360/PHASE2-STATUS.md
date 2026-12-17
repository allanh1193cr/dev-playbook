# Impulsa360 phase 2: status and handoff

Read this first in a new session. It is the only file that says where phase 2 stands. Update it at the end of every stage (and whenever a session stops mid-stage), commit it and push dev-playbook.

## How sessions work in phase 2

One Claude session per stage (a long stage may take two). A session:

1. Starts with the prompt below.
2. Reads this file, the design (`2026-12-10-phase2-design.md`) and the plan of the current stage.
3. Builds the stage (subagent-driven: a fresh agent per task, a reviewer per task, a whole-branch review at the end). The ledger of tasks done lives in `sdd/phase2-stage<N>-progress.md` here, so a new session can continue mid-stage.
4. Ends by updating this file: stage status, commits, what the owner must do, what is next. Then commits and pushes dev-playbook, and tells the owner "stage N done, open a new session with the prompt in PHASE2-STATUS.md".

Rules carried over from phase 1: commit per task; push and deploy only when the owner says so (the owner said "start with everything" for stage 1 on 2026-12-10, which covers commits and local test deploys on the PC; ask before pushing); never type or read secrets; personal git identity only (`allanh1193@outlook.com`).

### Prompt for a new session

```
Continue Impulsa360 phase 2.
Read C:/Users/allan/Documents/Proyectos/dev-playbook/AGENTS.md, then
dev-playbook/projects/impulsa360/CONTEXT.md and dev-playbook/projects/impulsa360/PHASE2-STATUS.md.
Check git log and git status in impulsa360-api, impulsa360-web and dev-playbook.
Tell me in 5 lines where we are, then continue with the next step in PHASE2-STATUS.md.
```

(On the Mac the repos are under `~/Documents/Code/` instead of `C:/Users/allan/Documents/Proyectos/`.)

## Stages

| # | Stage | Status | Design | Plan |
|---|---|---|---|---|
| 1 | Booking with WhatsApp confirmation | **Built and fully reviewed on branch `stage1-whatsapp-confirmation` in api and web (2026-12-11). Not merged, not pushed. Owner: approve merge; then setup (template, webhook, env vars)** | `2026-12-10-phase2-design.md` §Stage 1 | `impulsa360-api/docs/superpowers/plans/2026-12-10-whatsapp-confirmation.md` |
| 2 | Visual redesign | **Built (2026-12-17) on branch `stage2-redesign` in impulsa360-web (cut from `stage6-menus`, so it contains stages 1 to 6). Restyle only: navy-leaning tokens, borderless cards, navy desktop sidebar, cream PageHeader band on every panel screen, orange now line on the calendar, calmer public site (business colours kept). Web commits 3baa63b..555edc1; 514 unit tests, e2e 21 passed / 1 skip. Not built: the mockup greeting, today list and stat cards on Inicio (need new text and data; owner to decide). Not merged, not pushed.** | mockups https://claude.ai/artifact/XxgE29tPoo1F4wuvPrZ6hh | `impulsa360-api/docs/superpowers/plans/2026-12-16-visual-redesign.md` |
| 3 | Sales | **Built (2026-12-11) on branch `stage3-sales` in api and web (cut from the stage 1 branch); 15 tasks reviewed, e2e green. Final review: 3 Important web fixes pending. Owner answered the open questions (`2026-12-11-owner-answers.md`); stage 3b (review fixes + Mixto, void any time, edit sale, client from sale, cash close) in progress on the same branch, plan `impulsa360-api/docs/superpowers/plans/2026-12-11-sales-3b.md`. Not merged, not pushed. Ledger: `sdd/phase2-stage3-progress.md`** | `2026-12-11-stage3-sales-design.md` | `impulsa360-api/docs/superpowers/plans/2026-12-11-sales.md` |
| 4 | Inventory and commissions | **Built and reviewed (2026-12-13) on branch `stage4-inventory` in api and web (cut from `stage3-sales`). API tasks 1-6; web tasks 7-9 (`5adb19b`, `bd74dfb`, `2cd9352`), e2e (`7758cf3`), final-review fixes (`a1d9c31`). 401 unit tests, full e2e green. Not merged, not pushed. Owner testing it** | in the plan | `impulsa360-api/docs/superpowers/plans/2026-12-11-inventory-commissions.md` |
| 5 | Owner guidance and notifications | **Built and reviewed (2026-12-16) on branch `stage5-guidance` in api and web (cut from `stage4-inventory`). 12 tasks; final-review fixes api `95aa4da`, web `e2922cc`; api `./gradlew check` green, 460 web unit tests, full e2e 13 passed. Not merged, not pushed. Owner: test it; submit the 4 alert templates (`docs/whatsapp-templates.md`, `docs/running.md` step 13)** | `2026-12-11-owner-answers.md` (Stage 5 answers) | `impulsa360-api/docs/superpowers/plans/2026-12-13-owner-guidance-notifications.md` |
| 6 | Finding services on large menus | **Built and reviewed (2026-12-16) on branch `stage6-menus` in api and web (cut from `stage5-guidance`), designed by Claude while the owner was away (decisions are the [call]s in the plan). API `9fd77bd`, `f876a58`, `201a858`; web `36a69f6`..`bea6f12`, review fix `52f6cc7`; e2e `242573d`. api check green, 503 web unit tests, full e2e 21 passed. Not merged, not pushed. Owner: review the [call]s, test search with a long menu, create a tag** | owner answers "Large menus (stage 6)" | `impulsa360-api/docs/superpowers/plans/2026-12-16-large-menus.md` |
| 7 | Each business connects its own WhatsApp number (Embedded Signup) | Not started: needs Meta Tech Provider approval | design `2026-11-29-design.md` | none |

A stage without a plan starts with a design conversation with the owner (brainstorming), then a plan, then the build.

## Next step

Order now: 1 → 3 → 4 → 5 → 6 → 2. The owner said (2026-12-11) to keep everything local for now: no merge, no push.

1. Owner tests stages 2, 4, 5 and 6 locally: impulsa360-web on `stage2-redesign`, impulsa360-api on `stage6-menus` (`npm run start:all`; panel at http://panel.localhost:3000). Fix what the owner finds. Owner decides whether Inicio gets the mockup greeting, today list and stat cards, and whether to merge stages 1 to 6 into `main` locally. Stage 7 waits for Meta Tech Provider approval.
2. Owner + Claude, whenever the owner wants: stage 1 setup (`impulsa360-api/docs/running.md` step 12): submit `confirmar_cita` in WhatsApp Manager, create `WHATSAPP_APP_SECRET` / `WHATSAPP_VERIFY_TOKEN` (owner pastes them into `.env`, never in chat), route `hooks.impulsa360.co` to the API and subscribe the Meta webhook.

### Stage 1 decisions Claude made during the build (owner may override)
- Kept: dropping the per-phone hourly limit was reversed after the final review; the spec's 5/hour stays.
- Existing tests keep CONFIRMED bookings by turning the setting off for their business; new tests cover PENDING.
- The confirmation token is stored in the outgoing-message row (needed when sending), like the manage-link tokens already are.
- `NOT_CONFIRMED` errors now answer 409 everywhere; its text is "Esta reserva ya no se puede cambiar."
- Owner-day browser test runs with confirmation off so it never depends on the time of day; the booking test covers the pending path.
- Left for later (reviewed, low risk): `whatsapp_inbound` rows are never purged; rate-limit rows are kept 8 days; Meta numbers outside Colombia that are not E.164; a tap retried by Meta after the deadline gets "no longer pending"; the `phone_verification` table is dropped in a later release.

## Test environment on the Windows PC (state on 2026-12-10)

- `C:/Users/allan/Documents/Proyectos/impulsa360-pc/`: `compose.prod.yml` + `.env` (secrets, not in git) + README with start, stop and update commands. Images are built locally and tagged in `.env` (`API_TAG`, `WEB_TAG`).
- Cloudflare: tunnel `impulsa360-pc` → `http://web:3000` for `impulsa360.co` and `*.impulsa360.co`; Access app "Impulsa360 (testing, owner only)" lets in only the owner's email.
- Email works: Resend, domain verified, SMTP in `.env`.
- Still pending for the PC: R2 (owner turns it on in the dashboard; then buckets), WhatsApp test number token and phone number ID in `.env`.

## Unpushed commits (owner decides when to push)

- impulsa360-api: `785f765` SMTP STARTTLS, `9bd19c1` owner invitation email, the stage 1 plan (`c46248f`).
- impulsa360-web: `cbef039` forgot-password screen.
- impulsa360-api, branch `stage1-whatsapp-confirmation` (not merged): `cc8f43b` PENDING state and settings, `af02e0c` web bookings wait for confirmation, `9a332c0` book without a code and limits, `2f26674` confirmation request with buttons, `3380cfe` Meta webhook and the client's tap, `227e663` expiry job and owner Confirmar, `2eb959c` message fix, `5d2ce06` setup docs, `102cb43` final-review fixes. Owner setup is in `impulsa360-api/docs/running.md` step 12.
- impulsa360-web, branch `stage1-whatsapp-confirmation` (not merged): `1cf3db6` booking without a code + pending screen, `15cb084` panel Por confirmar / Confirmar / setting / block, `bfdfaa6` e2e fix.
