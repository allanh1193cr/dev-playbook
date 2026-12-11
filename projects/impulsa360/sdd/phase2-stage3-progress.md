# SDD ledger — plan: impulsa360-api/docs/superpowers/plans/2026-12-11-sales.md

Spec: dev-playbook/projects/impulsa360/2026-12-11-stage3-sales-design.md. Branch `stage3-sales` in api and web (cut from `stage1-whatsapp-confirmation`). Workspace for briefs/reports: impulsa360-api/.superpowers/sdd/2026-12-11-sales (git-ignored). Owner away; Claude rules on everything.

## Pre-flight scan
| Tasks | Shared file / interface | Finding |
|---|---|---|
| 1→3,4,5,7,8 | tables product/sale/sale_line, live_booking_id unique | consistent |
| 2→3,9,10 | CatalogQuery.getProduct, /products endpoints | consistent |
| 3→4,5,6 | SaleLines, SaleRepository, BookingCloser, SaleView | consistent; Task 6 deletes MarkAttendedUseCase still used by tests until then (Task 6 lists them) |
| 3,6 | MarkOutcome / OwnerBookingController /attended | Task 3 keeps /attended on old use case; Task 6 moves it. ok |
| 2,4,5,8 | CrossTenantTest | additive cases per task; Task 8 sweeps. ok |
| 7,13 | Metrics JSON incomePerMethod/topProducts | names match |
| 4,10,12 | SalesDay/Sale JSON | names match (perMethod keys incl NONE) |
| 10→11,12 | SaleSheet props, closeBooking/createSale/voidSale | consistent |
| 15 | e2e owner-day runs with confirmation off (stage 1) | ok |
| each task 1-15 | own text self-consistent | yes, no tests asserting nothing |

Ruling: none needed; scan clean.

## Tasks
Task 1: dispatched (base d187a66, implementer ad6bf2fb0d3686b75, sonnet)
Task 1: complete (commits d187a66..4f18a88, review clean). Cannot-verify (full suite) covered by implementer's green `./gradlew check`.
Ruling: bookings marked ATTENDED by an older API after migration 012 get no sale — no mixed-version rollout here (single deploy, nothing in production) — if wrong, rerun 012-sales-backfill.sql (idempotent).
Task 2: dispatched (base 4f18a88, implementer afd1c910e7f096609, sonnet)
Task 2: complete (commits 4f18a88..c0fccab, review clean; minor parked: product insert uses Instant.now() not Clock — same as pattern, final review may sweep)
Task 3: dispatched (base c0fccab, implementer a1749846c4e8177ca, opus)
Task 3: complete (commits c0fccab..a7a87c2, review clean). Minor parked → carried into Task 4 dispatch: archived-product refusal unpinned; service-line categoryId snapshot unasserted.
Task 4: dispatched (base a7a87c2, implementer a316c5563b79d684e, sonnet)
Task 4: complete (commits a7a87c2..96b393d, review clean). Minor parked for final review: N+1 lines query in JdbcSaleRepository.between.
Task 5: dispatched (base 96b393d, implementer a554b9914f7c04df0, sonnet)
Task 5: complete (commits 96b393d..f02a4e8, review clean). Minor carried into Task 6: tz test that separates local from UTC (sale 20:00 local voided 21:00 local succeeds); HTTP test of void 200/409.
Task 6: dispatched (base f02a4e8, implementer a5ada65a69e88994c, sonnet)
Task 6: complete (commits f02a4e8..2189f93, review clean). Also fixed test MutableClock.withZone (zones resolved to UTC).
Ruling: a second /attended on a charged booking now gives 409 ALREADY_CHARGED (old same-day re-mark gone) — the correction path is "Anular venta" then charge again (spec) — if wrong, web Task 11 can expose re-charge differently. Full suite at HEAD re-proven by Task 7's gate.
Task 7: dispatched (base 2189f93, implementer a7081bd33391caeab, sonnet)
Task 7: complete (commits 2189f93..dd3ad91, review clean). Ruling: top lists rank by quantity then income (brief silent; services unchanged since qty=1). Carried into Task 8: metrics cross-business isolation test for sale lines; topProducts ordering test.
Task 8: dispatched (base dd3ad91, implementer a022ac5a36a80f90e, sonnet)
Task 8 fix round 1: topProducts test doesn't pin quantity-over-income (Important) + totalSpent cross-business minor → resumed implementer
Task 8: complete (commits dd3ad91..3a1884c, review clean after round 1; scoped re-review by controller on 2-file test diff). API tasks 1-8 done.
Task 9: dispatched (web base bfdfaa6, implementer a74138f0d03feee70, sonnet)
Task 9: complete (web bfdfaa6..1141c49, review clean; checked: PRICE_INVALID key exists, undo flushes on unmount). Ruling: errors show translated messages-file text, not raw API message (all text in messages files).
Note: review-package script writes into the cwd repo; for web, write diffs to the api workspace (web has no .superpowers ignore).
Task 10: dispatched (web base 1141c49, implementer aafb649a9d759f137, sonnet)
Task 10: complete (web 1141c49..03afcaa, review clean). Carried into Task 11: useRef double-submit guard in SaleSheet; test that an ApiError code shows translated text (incl. generic fallback); ItemPicker test with services under category headers. 390px check → Task 15 e2e/browser.
Task 11: dispatched (web base 03afcaa, implementer aa9a5b511fddefcf1, sonnet)
Task 11: complete (web 03afcaa..f641a99, review clean). Parked minor for final review: booking SaleSheet closes before the charge resolves, so on failure edited lines are lost (error shows in calendar bar, rollback works).
Task 12: dispatched (web base f641a99, implementer a40d28e3e562f080d, sonnet)
Task 12: complete (web f641a99..fb9ac8b, review clean). Checked: API clientId optional so omitting it is fine; day list excludes voided (API). Parked minor: no test for Calendario "+ Venta"; stale list on failed reload.
Tasks 13+14: dispatched together (web base fb9ac8b, implementer aff3a4a33e4c889fa, sonnet). Ruling: batched — both small, independent files, one commit each.
Task 13: complete (web fb9ac8b..c5b35f3, review clean). Task 14: complete (web c5b35f3..867a45d, review clean). Parked minor: empty products hint uses booking wording.
Task 15: dispatched (web base 867a45d, implementer ab639cf9b82609ea4, sonnet)
Task 15: complete (web 867a45d..d61c241; committed by controller). Full e2e suite green (7 passed, 1 skipped by design). 390px screenshots checked by controller: sale sheet and Ventas look right.
Ruling: Task 15 (test-only diff) reviewed inside the final whole-branch review instead of a separate task review — the e2e run is its proof — cost if wrong: a weak e2e assertion found later.
Final review (opus): ready with fixes — 0 Critical, 3 Important (web: failed Cobrar closes sheet + wrong error text; products not prefilled with booking's person; Anular shown on past days), 11 Minor. Full text: impulsa360-api/.superpowers/sdd/2026-12-11-sales/final-review.md. STOPPED here at owner's request (owner back, will review before fixes).
