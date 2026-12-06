## Global constraints

- Owner's playbook applies (`dev-playbook/AGENTS.md`, `standards/*`). **Commit steps run only once the owner has authorized commits for that batch.** Use the personal git identity. Repos are private under `allanh1193cr`.
- Repos live next to prestamos: `C:\Users\allan\Documents\Proyectos\impulsa360-api` and `...\impulsa360-web`. Base Java package `co.impulsa360`.
- Backend modules, each with `domain/`, `application/`, `adapter/in/web/`, `adapter/out/`, enforced by ArchUnit (`standards/architecture.md`): `business`, `catalog`, `schedule`, `booking`, `client`, `whatsapp`, `notification`, `metrics`, `security`, `platform`, `shared`.
- Layer rule (C1): `..application..` may depend on any module's `application` or `domain`, on `shared`, `java..`, and `org.springframework.transaction|context|scheduling..`, and never on any `..adapter..`. Cross-module ports (for example `TemplateCatalog`, `CatalogQuery`, `FindFreeSlotsUseCase`) are fine.
- No table, column, class or route is named after an industry. The wording users see comes from the business's `labels` (§6).
- Money is a `long` in the business's currency unit, with `currency` on the business. Times are stored in UTC (`TIMESTAMP(6)`, Java `Instant`). Business rules use `business.timezone` (default `America/Bogota`).
- Defaults copied from §6:
  - booking slot grid of 15 minutes
  - at least 60 minutes notice
  - book up to 30 days ahead
  - clients can cancel or reschedule up to 120 minutes before
  - 0 minutes buffer between bookings
  - when the owner moves or cancels a booking, the panel asks whether to notify the client
- Archive, never delete, any category, service or staff member that bookings point to. Each booking keeps its own price, service name and category name.
- Booking statuses: `CONFIRMED`, `ATTENDED`, `NO_SHOW`, `CANCELLED`. Channels: `WEB`, `WHATSAPP`, `ADMIN`. Business statuses: `ACTIVE`, `READ_ONLY`, `CLOSED`.
- Endpoint prefixes:
  - `/api/public/{slug}/…` needs no login and is rate limited.
  - `/api/owner/…` gets the business from the session.
  - `/api/platform/…` is for the super-admin only.
  - `/webhooks/whatsapp` is reserved for Phase 2, not built now.
- Public sites have **no login, "Entrar" or admin link**.
- Web text lives in `messages/es.json` and `messages/en.json` (no text in components). Backend message texts live in `messages_es.properties` and `messages_en.properties`. The UI is in Spanish; code, docs and chat are in English.
- Prices are always shown formatted (`$25.000`, `es-CO`, no decimals). Touch targets are at least 44 px. Every common action is at most 2 taps from the calendar. Lighthouse mobile performance on the public site is at least 90.
- Tests use invented names and phones (for example `+573001112233`). No real data and no secrets in the repo.
- Two-step login (TOTP) is required for owners and super-admins. Passwords are hashed with Argon2.
- Checks before any push:
  - `./gradlew check` (tests, Spotless, Checkstyle, SpotBugs, ArchUnit, cross-tenant suite)
  - `npm run check` (types, lint, `prettier --check`, Vitest)
- CI is GitHub Actions only (no Jenkins).

## Review focus
