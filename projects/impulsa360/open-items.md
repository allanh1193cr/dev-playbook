# Impulsa360: open items

Last updated: 2026-12-09 (after the final review)

## 1. Decisions the owner still has to make

| # | Question | Recommendation | Why it matters |
|---|---|---|---|
| D1 | A staff member works 9–12 and 12–15. Should free times run straight across 12:00 (e.g. a 60 min service at 11:30)? | Yes, merge back-to-back ranges | Today those slots are hidden, so the owner loses bookings without knowing why. |
| D2 | The clinic template has "Consulta virtual" but we have no video link feature. Keep it? | Remove it until video links exist | Clients may book a virtual visit and get no link. |
| D3 | A CLOSED business's owner is blocked even from viewing their data (403). OK? | Let them view and export, but not change anything | Ley 1581 and goodwill: a leaving client should be able to take their data. |
| D5 | Metrics: the design asks for a "busiest hours" strip and one plain sentence per chart, but the task brief left them out. Add them now as a small extra task, or later? | Later, after Phase 1 basics work | Nice for owners, not needed to take bookings. |
| D4 | When a client's data is deleted, should their old bookings' name and note also be cleared? Today the bookings keep them. | Yes, clear both | Notes are free text and can hold personal data, so deletion is incomplete otherwise. |

| D6 | The API health check includes the mail server, so a deploy fails while SMTP is down. Keep it? | Leave mail out of the readiness check | A mail outage should not block a deploy or roll it back. |
| D7 | Backup failures only show in `docker compose logs backup`. Add an alert? | Later: a simple "backup is older than 2 days" check | Today nobody is told when a backup fails. |

## 2. Must be done before go-live

- **Task 30, owner steps.** CI, release and deploy files are written and pushed, but nothing on GitHub, the server or Cloudflare is set up. Follow "One-time setup" in `impulsa360-api/docs/running.md`, in order:
  - secrets `NVD_API_KEY` (api) and `API_REPO_TOKEN` (web), also as Dependabot secrets;
  - open a pull request and see every check green, then turn on branch protection for `main`;
  - staging VPS (Hetzner, Docker, cloudflared), GitHub environments `staging` and `production` (you as required reviewer) and their secrets;
  - first merge → staging deploy → `https://demo.staging.impulsa360.co` loads;
  - run `backup.sh` then `restore-test.sh` on staging (count above 0);
  - Cloudflare Access (only your email) on `admin.impulsa360.co` and `admin.staging.impulsa360.co`.
- **First push runs the workflows.** The push on 2026-12-05 starts CI and release on `main` without secrets or a server, so those first runs fail (the release still builds and pushes the images to GHCR). That is expected until the setup above is done.

- **Per-IP limits.** The hosting edge must give a trusted client IP. The web BFF must drop the browser's `x-forwarded-for` and send its own header. Then the API limits per IP on WhatsApp code requests and on `GET /api/public/**` (public pages have no limit today).
- **WhatsApp templates.** Submit the 5 texts in `impulsa360-api/docs/whatsapp-templates.md` to Meta for approval (the code template's copy-code button is already handled).
- **Env checklist.** `API_URL` unset makes the web return 500. Add it, `APP_SIGNING_KEY` and the WhatsApp keys to the deploy checklist.
- **Access logs.** Hide the client link token (`/cita/{token}`, `public/links/{token}`) in web and API logs.
- **Home page settings.** Set `IMPULSA360_WHATSAPP` (your real WhatsApp number; the button stays hidden until then), `PANEL_URL`, `HOME_URL` and `DEMO_SITE_URL`.
- **Real demo businesses.** The home page shows the 6 example sites; they exist only on your computer. Create them in production (or the links stay hidden).
- **Image cache.** When a template photo is replaced, give it a new file name (or clear the CDN cache), or visitors may keep seeing the old one.
- **Real phone speed.** Lighthouse locally gives 92–95, but the design asks for under 2 seconds on a mid-range Android on 4G; check after deploy.
- **Cloudflare keys.** Set `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ZONE_ID` in staging and production; the API will not start without them.
- **Photo storage.** Set `FILES_ENDPOINT`, `FILES_BUCKET`, `FILES_ACCESS_KEY`, `FILES_SECRET_KEY` and `FILES_PUBLIC_BASE` (also at web build time). The R2 bucket holds public photos only; private files need a separate bucket. Add a `nosniff` header rule on the photo domain.
- **Bare domain.** Each business must forward its bare domain (`barberiaelpaisa.com`) to `www` at its registrar; the super-admin screen shows the steps.
- **Link tokens.** Client booking-link tokens also sit in queued WhatsApp messages until 1 day after the booking; mask them with the access-log item.
- **Manual browser check.** The owner checks the calendar, booking actions, Servicios, Equipo, Horario, Clientes, Métricas, Mi sitio and the new design (panel, 6 public site looks, home page) at phone size (390px) and on desktop.

## 3. Carried to later tasks in the plan

- **Orphan photos.** Uploads never saved, or replaced or removed photos, stay in storage. Add a cleanup job, and a storage quota per business.
- **Uploaded cover in previews.** The WhatsApp preview card and the tab icon still use the template picture and the initial, not the owner's uploaded cover and logo.
- **Plan allowances.** The super-admin list shows WhatsApp messages sent, but plans have no message allowance yet.
- **Time off can't be deleted.** The API has no delete for a day off, so a mistaken closure stays. Add it (filtered by business) in a later panel task.
- **Every task that adds `/api/owner/*`:** add its rows to the cross-tenant test (done through Task 28).
- **OWASP check.** CI now runs `dependencyCheckAnalyze` with `NVD_API_KEY` and a cached NVD folder, and the web runs `npm run audit`. Neither has run on GitHub yet; the first OWASP run downloads the whole NVD (slow).
- **Lighthouse in CI.** Not added (not in the plan). Lighthouse is run by hand (93 mobile after Task 29).
- **Public site caching.** Site pages are built on every request (the domain lookup is never cached). Lighthouse is 97 anyway, but caching the lookup would let pages be cached.
- **Later panel task:** add an automated panel test with login (today the owner checks the calendar by hand).

## 4. Small items for the final review

None of these block work. They are fixed or accepted in one pass at the end.

**Web (site, booking, BFF)**
- "Reenviar código" has no 60 s wait, and an automatic resend within 60 s leaves the client stuck on the contact step.
- The BFF passes `Idempotency-Key` and `X-Verification-Token` with no length or format check.
- No test that picking a new time renews the idempotency key.
- Open Graph locale is always `es_CO`; it should follow the business locale. Status pages are Spanish only.
- Public site security policy allows inline scripts (Next needs them on cacheable pages). Everything else is strict. Revisit if Next adds script hashes.
- `/api/public/{slug}/site` is served by slug alone, not tied to the host.
- Host routing edge cases: `/%70anel`, `//panel`, a trailing-dot host, `www.panel.*`, `api/bffX`, a favicon pattern without its backslash. IPv6 and underscore hosts return 404 (accepted).
- GET/HEAD without `Origin` pass the CSRF check (covered by the custom header and SameSite cookies). Document this.

**Panel and calendar**
- Actividad: a huge page number returns 500 (overflow); no loading text on first load; the page check is written twice.
- Actividad: super-admin actions from before Task 28 stay hidden from the owner.
- Upload limit (429) shows the generic error, not "too many uploads".
- Super-admin: if several primary domains are queued, the first to go live wins, not the latest choice; the list may show the pending new domain during a swap.
- Undo logic is written twice (calendar cancel and archive). Merge into one shared hook.
- Archiving a category has no confirm step, only the 10 s undo.
- Two quick actions on the same booking can undo each other's screen state on error.
- The 10 s undo tests wait 50 ms on cleanup (timing-based, may flake on slow CI).
- If the browser restores the page from its back/forward cache after a cancel, the booking shows as confirmed until the calendar reloads.
- Old results show briefly while new ones load.
- Week view:
  - staff are told apart by colour only;
  - bookings can't be reached with the keyboard;
  - the "today" marker is hidden from screen readers.
- The day view has an `h3` with no `h2` above it.
- "Hoy" doesn't move to the next day at midnight until the page re-renders.
- Missing tests:
  - layout cookie redirect;
  - an auth-path 401 is not redirected.

- Calendar move is optimistic: a filter change before the API confirms may reload stale bookings and hide the moved one (seen in Task 29, not tested).

**End-to-end tests (Task 29)**
- The owner-day test books today, so it fails in the last ~20 minutes before midnight Bogotá time.
- Slow: 1–2.5 min per project, 8 min timeout. The WireMock port default is tied to `e2e-stack.sh`.

**CI and deploy (Task 30)**
- Web image is about 1.07 GB (`next start`); Next's standalone output would shrink it.
- A replaced `backup.sh` reaches the backup container only when it is recreated (single-file bind mount).
- Panel at phone width (seen in Task 31): photo fields show the browser's English "Choose File"; the Agregar Barbero dialog has no left padding; once, a new team member's ticked services were not saved (check whether it is the app or the capture script).
- Not testable until staging exists: GHCR push, SSH deploy, the tunnel, R2 upload with a bucket-scoped token, smoke tests.

**Metrics and Clientes**
- "New clients" reads the whole booking history each time; add a database index later.
- With a Persona filter, the summary sentence always says that person did 100%.
- No test for the Categoría filter in metrics, and none for the "Pacientes" label on Clientes.
- If the first client search fails, later searches stop waiting between keystrokes.
- Export frees the file right after starting the download; some browsers may cancel it.

**Bookings (API)**
- `create()` must never run inside an outer transaction (it deadlocks itself). Add a guard or a code note.
- Missing tests:
  - two requests at once with the same idempotency key;
  - moving onto another staff member's existing booking;
  - moving or cancelling an attended booking.
- A client moving a booking is not held to the change deadline for the new time.
- Check that an owner move can't pick archived staff.
- Web "Cualquiera" outside hours says SLOT_TAKEN instead of OUTSIDE_HOURS.
- Attended/no-show record the actor as plain "OWNER" instead of the user id.

**Phone codes and limits**
- When the business-wide limit is hit, the client's own per-phone limit still counts a try. An idempotent retry also counts.
- Under a flood of keys, the counter cache (200k entries) can drop per-phone counters.
- Document: up to 15 code guesses per phone per business per hour.
- No test for parallel code checks.

**Data and setup**
- Links with an underscore in the domain (a_b.com) are refused by the API although browsers accept them (safe, clear message).
- Saving a business with an unknown id inserts it silently. Host lookup should lowercase its input, and the suffix-domain match needs a check.
- Working hours:
  - no `@Valid` on the rules endpoint, so a missing field becomes 0;
  - no database check that a staff member belongs to the same business;
  - edge cases untested (last day, lunch gap, range start off the grid).
- Cross-tenant test skips mappings with no HTTP method.
- Phone parser: "57-300…" without `+` is not retried (accepted).
- Minor: a vacuous startup test, the MinIO image digest comment, `.gitattributes` for `*.jar`.

**After the final review (2026-12-09), left for later**
- Per-IP limits (see §2) also cover the forwarded-IP header the web passes on.
- Account lockout and password-reset limits: tune once real traffic is known.
- Pin the database time zone to UTC.
- Write logins and password resets to the activity log.
- On staging, check that one business photo loads through `/_next/image`.
