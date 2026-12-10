# Impulsa360: road to the first live version

Last updated: 2026-12-10. Tick items as they are done. Details for each infrastructure step: `impulsa360-api/docs/running.md`, "One-time setup".

**Live means:** `impulsa360.co` and one real business site work in production, a client can book on the web with a WhatsApp code from +57 320 856 3274, and the owner manages it from the panel.

**Already done:** code for Phase 1 (31 tasks, final review), domain `impulsa360.co` (Cloudflare, renews Dec 2027), `admin@impulsa360.co` forwarding, Meta business portfolio Impulsa360 (`2739038306512887`), Meta app Impulsa360 (`1518351643516914`) with WhatsApp and a test number, GitHub environments `staging` and `production`, manual production deploys.

## Phase A. Start now (no dependencies)

1. [ ] **Cloudflare two-factor login** (My Profile → Authentication). Owner.
2. [ ] **WhatsApp Business app** on +57 320 856 3274: business profile (Impulsa360, logo, description, `admin@impulsa360.co`, `https://impulsa360.co`) and normal use every day. Coexistence needs some history. Owner.
3. [ ] **Company:** register it (Cámara de Comercio, RUT with NIT) and check the trademark at SIC. It takes the longest and Meta business verification needs it. Owner.
4. [ ] **CI keys:** `NVD_API_KEY` and `API_REPO_TOKEN`, as Actions and Dependabot secrets. Then CI turns green. Owner (5 min, commands in running.md step 8).
5. [ ] **Submit the 5 WhatsApp templates** (`impulsa360-api/docs/whatsapp-templates.md`) in WhatsApp Manager. Owner + Claude.
6. [ ] **Decisions:** D1, D2, D3, D5, D7 in `open-items.md`; server provider (Vultr Miami or Hetzner Europe); staging domain (Advanced Certificate Manager ~$10/month, or a separate cheap domain). Owner.

## Phase B. Code still needed before go-live (Claude)

7. [ ] Per-IP limits: the web stops passing the browser's `x-forwarded-for` and sends Cloudflare's client IP; the API limits WhatsApp code requests and public pages per IP.
8. [ ] Hide client link tokens (`/cita/{token}`) in web and API logs.
9. [ ] The changes from the decisions in step 6 (D1–D3) and the staging domain choice.
10. [ ] Production check of `FILES_PUBLIC_BASE`: one business photo loads through `/_next/image` on staging (part of step 21).

## Phase C. Staging (needs step 6)

11. [ ] Email provider (Resend or Brevo) for `impulsa360.co`: DNS records, SMTP user → `SMTP_*`. Owner + Claude.
12. [ ] Backup key (`age-keygen`), kept offline. Owner.
13. [ ] R2: buckets for photos and `impulsa360-backups`, one token each. Claude with `cf`.
14. [ ] Cloudflare for SaaS: fallback origin `sites.impulsa360.co`, API token → `CLOUDFLARE_API_TOKEN`; zone ID is `5f96292eaa971ad094c748fef479d859`. Claude with `cf`.
15. [ ] Rent the staging server; `deploy` user, Docker, firewall, `/opt/impulsa360/.env`. Owner rents and pays, Claude guides the setup.
16. [ ] Cloudflare tunnel for staging, Access on `admin.staging.impulsa360.co`, rate-limit rule on `/api/bff/public/`. Claude with `cf`.
17. [ ] GitHub environment secrets `SSH_*` for staging. Owner (pastes the values).
18. [ ] First pull request in each repo, all checks green, merge. Owner approves.
19. [ ] First staging deploy (set `API_TAG`/`WEB_TAG` once), create the demo business, `https://demo.staging.impulsa360.co` loads.
20. [ ] Backup and restore test on staging (`Businesses restored:` above 0).
21. [ ] Full test on staging with the Meta **test number**: book, receive the code, confirm, panel, photos.
22. [x] Branch protection: not available on the free plan for private repos. Instead staging deploys only after CI passes on `main` and production only when the owner runs Release by hand (see `impulsa360-api/docs/running.md`).

## Phase D. Real WhatsApp number (needs step 2 for a few days, likely step 3)

23. [ ] Check how to connect with coexistence: Tech Provider status for the Impulsa360 app, or a partner (360dialog / Gupshup). Business verification once the NIT exists.
24. [ ] Connect +57 320 856 3274 with coexistence (Embedded Signup), display name Impulsa360. Owner types the codes.
25. [ ] System user with a permanent token → `WHATSAPP_TOKEN`; phone number ID → `PLATFORM_PHONE_NUMBER_ID`. Owner creates the token; it goes only into GitHub secrets and the server `.env`.
26. [ ] Templates approved on the account that holds the number (resubmit if coexistence lands on a different account).
27. [ ] Payment method in WhatsApp Manager. Owner.
28. [ ] Repeat the step 21 test on staging with the real number.

## Phase E. Production (needs C and D)

29. [ ] Rent the production server and set it up like step 15 (own keys, `APP_ENV=prod`).
30. [ ] Production tunnel (`impulsa360.co`, `*.impulsa360.co`), Access on `admin.impulsa360.co`.
31. [ ] Production `.env`: `IMPULSA360_WHATSAPP=+573208563274`, `PANEL_URL`, `HOME_URL`, `DEMO_SITE_URL`, Cloudflare, R2, SMTP, WhatsApp.
32. [ ] Production deploy by hand (Actions → Release → Run workflow, with the SHA that passed staging).
33. [ ] Create the 6 demo businesses in production so the home page links show.
34. [ ] Checks: home page, demo site, a real booking end to end, speed on a mid-range Android on 4G (under 2 s), backup ran.

## Phase F. First customer

35. [ ] Create the business in super-admin, invite the owner, set up services and hours.
36. [ ] Connect the customer's domain (Cloudflare for SaaS) and forward its bare domain to `www`.
37. [ ] Owner guide (`impulsa360-web/docs/owner-guide.md`) handed over; Google Business Profile started.

## Monthly costs once live (estimates, check at purchase)

| Item | Cost |
|---|---|
| Domain `impulsa360.co` | $30 / year |
| Two servers | ~$30–35 / month (Vultr) or ~€15–25 (Hetzner) |
| Cloudflare (R2, tunnel, Access, first 100 custom domains) | $0 at the start |
| Email (Resend / Brevo free plan) | $0 at the start |
| WhatsApp | Meta's per-message prices |
| Staging certificate (only if no separate staging domain) | ~$10 / month |
