# Impulsa360: project context

Last updated: 2026-12-09

## Goal
A service for local businesses of any type (barbershops first, then salons, nail studios, spas, clinics and vets). Each business gets:
- a website on its own domain
- a Google Business Profile with reviews
- web and WhatsApp booking
- an owner panel with calendar and metrics

We sell it with a setup fee plus a monthly plan. Starting in Manizales, Colombia; Spanish first, English later.

## Repos and how to run
- `github.com/allanh1193cr/impulsa360-api` (Spring Boot) and `github.com/allanh1193cr/impulsa360-web` (Next.js), both private. Clone them side by side (the web e2e uses `../impulsa360-api`).
- How to run, deploy, roll back and test backups: `docs/running.md` in each repo.
- Run everything with `npm run start:all` in the web repo.
- Local URLs:
  - public sites: `<slug>.localhost:3000`
  - owner panel: `panel.localhost:3000`
  - super-admin: `admin.localhost:3000`

## Business rules that matter
- One shared database for all businesses, with `business_id` on every row. No industry-specific tables: wording comes from per-business labels, and starting content comes from template files.
- Services, categories and staff are archived, never deleted. Each booking keeps the price and names it had when it was made.
- Clients pay at the business. We never take payments for them.
- Only the owner logs in (two-step login required). The panel lives at `panel.impulsa360.co`, never on the business's domain.
- Details: `2026-11-29-design.md`. Build plan: `2026-11-29-phase1-plan.md`. Open decisions and small items: `open-items.md`. How the build is run, review practice and build-time decisions: `HANDOVER.md` (read it before continuing the plan).

## Decisions and why
- 2026-11-29: Next.js for the web, so public sites are server-rendered for Google and WhatsApp previews. The admin stays React.
- 2026-11-29: GitHub Actions, not Jenkins. It's free and there's no server to maintain.
- 2026-11-29: name Impulsa360. Main domain `impulsa360.co`, plus `impulsa360.com.co`. `impulsa360.com` belongs to someone else.
- 2026-11-29: Phase 1 sends all WhatsApp messages from our own platform number. Each business connects its own number in Phase 2.
- 2026-12-03: added a visual design milestone (Tasks 24b and 24c) after Task 24. Style is clean and minimal like Booksy (reference only, nothing copied). It covers the Impulsa360 brand, the panel, a distinct public-site look for each of the 6 business types with licensed default images, and an Impulsa360 home page. Reason: the screens were plain and the public site is what we sell.
- 2026-11-29: the business owns its domain, its Google profile and its WhatsApp number. If it leaves, it takes them for free.

## Status

**Phase 2 (from 2026-12-10): read `PHASE2-STATUS.md` first.** It has the stage table, the next step and the prompt for a new session.
- Design approved 2026-11-29.
- Phase 1 plan written, then amended with 23 preflight fixes (2026-11-30).
- Tasks 1–11 of 31 done and reviewed (2026-11-30): skeletons, business/domain tables, phone numbers, six templates, owner/admin login with TOTP, BFF and login screens, catalog (categories, services, staff), create business from template, working hours/time off/booking rules, free-slot calculation (backend only after Task 7). Repos `impulsa360-api` and `impulsa360-web` in `Documents/Proyectos`, commits local only (not pushed).
- Tasks 12–17 done and reviewed (2026-12-01): bookings with double-booking protection, move/cancel/attended/no-show, owner booking and client API (with a test that every owner endpoint refuses another business's data), public business website (SEO, Google structured data, privacy page), WhatsApp phone-code verification with send limits, public booking API and signed client links. API 287 tests, web 82 tests.
- Before go-live: a trusted client IP from the hosting edge so the API can limit per IP (phone codes and public pages); check the WhatsApp code template against Meta's real one.
- Tasks 18–20 done and reviewed (2026-12-02): booking screens on the public site with WhatsApp code, client booking-link page (move/cancel), end-to-end booking test (phone and desktop), owner panel shell (navigation, business labels, read-only banner, installable), calendar (month/week/day, Persona and Categoría filters). Web 128 tests.
- Tasks 21–22 done and reviewed (2026-12-03): calendar booking actions (Atendida, No asistió, Mover with free times, Cancelar with 10 s Deshacer, drag to move on desktop, + Reserva without code) and the Servicios, Equipo (with each person's hours and days off) and Horario (business closures, booking rules) screens; archive also has 10 s Deshacer. API 293+ tests, web 176 tests.
- Task 23 done and reviewed (2026-12-03): Clientes (search, history, export, Ley 1581 delete) and Métricas (income, bookings, no-show rate, new clients vs previous period; 3 charts; plain sentence). API 302 tests, web 187 tests.
- Task 24 done and reviewed (2026-12-03): Mi sitio editor (texts, colour with readability check, links; checked on the server too) and printable A6 Google review QR card. API and web tests green (web 200).
- Tasks 24b–24c done and reviewed (2026-12-04): Impulsa360 brand (violet orbit logo, Plus Jakarta Sans), design system and restyle of the whole panel and super-admin; public site look per business type (6 templates, 53 licensed Unsplash photos, credits in public/images/CREDITS.md); Impulsa360 home page on the main domain; per-site tab icon and WhatsApp preview card. Lighthouse mobile performance 92–95. Web 258 tests, API 337 tests.
- Tasks 25–27 done and reviewed (2026-12-05): WhatsApp notifications (outbox with retries, confirmation, reminders at 18:00 the day before and 2 h before, moved/cancelled messages with a fresh link, monthly usage per business, templates in impulsa360-api/docs/whatsapp-templates.md); photo uploads (logo, cover, gallery, service and staff photos to object storage, type checked by content, metadata and GPS removed, 60 uploads per hour); custom domains through Cloudflare for SaaS and the super-admin screens (business list, new business wizard with invite link, detail with domains, status, payments and Google checklist). Rate limits now live in the database (work with several servers). API 479 tests, web 287 tests.
- Task 28 done and reviewed (2026-12-05): security hardening (CSP, headers, OWASP dependency check set up) and the owner's "Actividad" screen. API 499 tests, web 301 tests.
- Task 29 done and reviewed (2026-12-05): full-stack e2e suite, 6 of 6 green in about 3.3 min; Lighthouse mobile 93.
- Task 30 local part done and reviewed (2026-12-05): CI in both repos (checks, OWASP check, npm audit, e2e with both repos), release workflows (image to GHCR → staging → production after your approval), production compose with Cloudflare tunnel, deploy/rollback script, encrypted daily backups to R2 with a restore test. Checked locally only. First push to GitHub on 2026-12-05.
- Not done in Task 30 (needs you): GitHub secrets and environments, branch protection, staging VPS, first deploy, backup test on staging, Cloudflare Access. Steps: `impulsa360-api/docs/running.md`, "One-time setup".
- Work moves to the owner's Mac. The SDD ledger and shared rules are copied to `projects/impulsa360/sdd/` so they travel with git (see `HANDOVER.md`).
- Task 31 done (2026-12-09): owner guide in plain Spanish with phone screenshots of the demo business (`impulsa360-web/docs/owner-guide.md`).
- Phase 1 complete locally (Tasks 1–31). Not on staging yet: Task 30's GitHub, server and Cloudflare steps wait for you (`impulsa360-api/docs/running.md`, "One-time setup").

## Next steps
1. Task 30 owner steps (above), then deploy to staging and check it there.
2. Phase 0 business tasks:
   - buy `impulsa360.co` and `impulsa360.com.co`
   - check the Instagram handle and the SIC trademark
   - create the company
   - start Meta Business verification
3. Final whole-branch review (covers `open-items.md` §4).
4. Phase 2 (design §15): connect each business's own WhatsApp number, the menu booking bot, automatic review requests, full metrics, a monthly WhatsApp report, a calendar feed for Google Calendar or iPhone, and plan limits enforced.

## Key requests from the owner (in the owner's words)
- "Everything should be done with just few clicks."
- "I want a service app for GENERAL PURPOSE … tables will not be created thinking only in barbers."
- "Companies will be the owners of their content … if they remove a service we need to preserve this in the db because of the stats."
- "Only the owner will be able to see everything."
- "We should be very cautelous with the security."
