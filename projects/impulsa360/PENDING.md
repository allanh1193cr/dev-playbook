# Impulsa360: pending list
Last updated: 2026-12-19

Phase 2 stages 1 to 6 are built. The redesign (stage 2) is approved as the base version. All branches are pushed to GitHub, but none are merged into `main` yet.

Branches to test with: impulsa360-web `stage2-redesign` and impulsa360-api `stage6-menus`. Each of those contains all the earlier stages.

## Owner
- [ ] Send Claude the list of design changes. Claude applies them on `stage2-redesign`.
- [ ] Test stages 1 to 6 locally (`npm run start:all`, http://panel.localhost:3000) and report problems.
- [ ] Decide whether Inicio gets the mockup greeting, the "Hoy tienes N citas" list and the sales and stock cards (they need new text and data).
- [ ] Submit the 4 alert templates to Meta: `aviso_nueva_cita`, `aviso_cita_cancelada`, `aviso_cita_cambiada`, `aviso_cita_sin_confirmar` (`impulsa360-api/docs/whatsapp-templates.md`, `docs/running.md` step 13).
- [ ] Finish the stage 1 WhatsApp setup (`docs/running.md` step 12): test number token and phone number ID in `.env`.
- [ ] Turn on R2 in the Cloudflare dashboard (then Claude creates the buckets).
- [ ] Apply to Meta to become a Tech Provider. Stage 7 needs it.
- [ ] Review the decisions Claude made (the [call]s) in the stage 6 and stage 2 plans (`impulsa360-api/docs/superpowers/plans/2026-12-16-*.md`).
- [ ] Give the OK to merge the stage branches into `main`.

## Claude (after the owner's input)
- [ ] Apply the owner's design change list.
- [ ] Fix what the owner finds while testing.
- [ ] Merge the stage branches into `main` in both repos and push (only after the OK).
- [ ] Stage 7: each business connects its own WhatsApp number (Embedded Signup), once Meta approves.
- [ ] Screenshot and check the other 5 site templates and the phone views of the bell and the "now" line (only the demo template and desktop were checked).
- [ ] Make the e2e `owner-day` test independent of the time of day (it fails near midnight in Bogota).

## Known and accepted for now (low risk)
- Duplicate tag names depend on the database's default collation. If two tags are created at exactly the same moment, a business could end up with 13.
- `whatsapp_inbound` rows are never purged. Rate-limit rows are kept for 8 days.
- Go-live items: see `open-items.md`.
