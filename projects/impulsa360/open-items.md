# Impulsa360: open items

Last updated: 2026-12-04 (after Task 24c). Keep this list current at every stop.

## 1. Decisions the owner still has to make

| # | Question | Recommendation | Why it matters |
|---|---|---|---|
| D1 | A staff member works 9–12 and 12–15. Should free times run straight across 12:00 (e.g. a 60 min service at 11:30)? | Yes, merge back-to-back ranges | Today those slots are hidden, so the owner loses bookings without knowing why. |
| D2 | The clinic template has "Consulta virtual" but we have no video link feature. Keep it? | Remove it until video links exist | Clients may book a virtual visit and get no link. |
| D3 | A CLOSED business's owner is blocked even from viewing their data (403). OK? | Let them view and export, but not change anything | Ley 1581 and goodwill: a leaving client should be able to take their data. |
| D5 | Metrics: the design asks for a "busiest hours" strip and one plain sentence per chart, but the task brief left them out. Add them now as a small extra task, or later? | Later, after Phase 1 basics work | Nice for owners, not needed to take bookings. |
| D4 | When a client's data is deleted, should their old bookings' name and note also be cleared? Today the bookings keep them. | Yes, clear both | Notes are free text and can hold personal data, so deletion is incomplete otherwise. |

## 2. Must be done before go-live

- **Per-IP limits.** The hosting edge must give a trusted client IP. The web BFF must drop the browser's `x-forwarded-for` and send its own header. Then the API limits per IP on WhatsApp code requests and on `GET /api/public/**` (public pages have no limit today).
- **WhatsApp template.** Check the code template against Meta's real one; it probably needs the code as a button value too (Task 25).
- **Env checklist.** `API_URL` unset makes the web return 500. Add it, `APP_SIGNING_KEY` and the WhatsApp keys to the deploy checklist.
- **Access logs.** Hide the client link token (`/cita/{token}`, `public/links/{token}`) in web and API logs.
- **Home page settings.** Set `IMPULSA360_WHATSAPP` (your real WhatsApp number; the button stays hidden until then), `PANEL_URL`, `HOME_URL` and `DEMO_SITE_URL`.
- **Real demo businesses.** The home page shows the 6 example sites; they exist only on your computer. Create them in production (or the links stay hidden).
- **CI checks out both repos** so the image check between web and API runs.
- **Image cache.** When a template photo is replaced, give it a new file name (or clear the CDN cache), or visitors may keep seeing the old one.
- **Real phone speed.** Lighthouse locally gives 92–95, but the design asks for under 2 seconds on a mid-range Android on 4G; check after deploy.
- **Shared rate-limit store.** Limit counters live in memory on one server. With more than one server they must move to a shared store.
- **Manual browser check.** The owner checks the calendar, booking actions, Servicios, Equipo, Horario, Clientes, Métricas, Mi sitio and the new design (panel, 6 public site looks, home page) at phone size (390px) and on desktop.

## 3. Carried to later tasks in the plan

- **Task 25 (notifications)**
  - The "booking moved" message must carry a fresh client link, because links expire 1 day after the original time.
  - Write the wording for changes the client made themselves.
  - Listeners must run only after the booking is saved (`AFTER_COMMIT`).
- **Task 27 (domains):** store the domain status and provider id, and allow only one primary domain per business.
- **Time off can't be deleted.** The API has no delete for a day off, so a mistaken closure stays. Add it (filtered by business) in a later panel task.
- **Every task that adds `/api/owner/*` (23, 24, 26, 28):** add its rows to the cross-tenant test.
- **Later panel task:** add an automated panel test with login (today the owner checks the calendar by hand).

## 4. Small items for the final review

None of these block work. They are fixed or accepted in one pass at the end.

**Web (site, booking, BFF)**
- "Reenviar código" has no 60 s wait, and an automatic resend within 60 s leaves the client stuck on the contact step.
- The BFF passes `Idempotency-Key` and `X-Verification-Token` with no length or format check.
- No test that picking a new time renews the idempotency key.
- Open Graph locale is always `es_CO`; it should follow the business locale. Status pages are Spanish only.
- `/api/public/{slug}/site` is served by slug alone, not tied to the host.
- Host routing edge cases: `/%70anel`, `//panel`, a trailing-dot host, `www.panel.*`, `api/bffX`, a favicon pattern without its backslash. IPv6 and underscore hosts return 404 (accepted).
- GET/HEAD without `Origin` pass the CSRF check (covered by the custom header and SameSite cookies). Document this.

**Panel and calendar**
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
