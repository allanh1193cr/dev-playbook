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

## Stage 3b (plan impulsa360-api/docs/superpowers/plans/2026-12-11-sales-3b.md; workspace impulsa360-api/.superpowers/sdd/2026-12-11-sales-3b)
Owner answers: dev-playbook/projects/impulsa360/2026-12-11-owner-answers.md. Plan calls accepted as written (Mixto = MIXED + cash_amount split into Efectivo/Transferencia; void of a past day's booking sale keeps booking ATTENDED; edit any time except voided, sale_revision JSON snapshot; client find-or-create by phone; cash close one per day, overwrite + audit).
3b Task 1: dispatched (api base b2bd62e, web base d61c241, implementer a90ad7e0f24048d1b, sonnet)
3b Task 1: complete (api b2bd62e..e197600, review clean). Ruling: rolling the API back after MIXED sales exist would break reads — accepted, nothing deployed. Carry: Task 2 metrics must split MIXED via PaymentSplit; Task 6 cash close must use PaymentSplit.cashPart.
3b Task 2: dispatched (api base e197600, implementer a0a1ed8181f2a0ead, sonnet)
3b Task 2: complete (api e197600..9d77d64, review clean). Null cash_amount on MIXED impossible: MIXED only exists via new code that validates cash_amount. Parked: filtered halves may differ from unfiltered by 1 peso (floor per query) — by design.
3b Task 3: dispatched (api base 9d77d64, implementer a22d216da94f142ac, sonnet)
3b web carry (from Task 3): remove VOID_WINDOW_CLOSED in web salesApi.ts:45, SalesPage.test.tsx:69, messages en/es:522
3b Task 3: complete (api 9d77d64..ae257d9, review clean). Carry to Task 4: rename voidWindowFollowsTheLocalDayNotUtc to fit (e.g. voidSameLocalDayReopensNotUtc).
3b Task 4: dispatched (api base ae257d9, implementer a33462ad02a2575c1, opus)
3b Task 4: complete (api ae257d9..e68a8ad, review clean; metrics read sale/sale_line rows directly, so edits flow through). Parked minors: silent no-op update when 0 rows; snapshot keeps old revisionCount.
3b Task 5: dispatched (api base e68a8ad, implementer a2c4460089ab7fd92, sonnet)
3b Task 5 fix round 1: unconditional client.created audit (Important). Ruling: drop the audit — no other findOrCreate path audits; cost if wrong: panel-created clients don't show in Actividad.
3b Task 5: complete (api e68a8ad..6e1bad7, clean after round 1; fix re-reviewed by controller).
3b Task 6: dispatched (api base 6e1bad7, implementer ad18060a772130bd8, sonnet)
3b Task 6 fix round 1: missing cross-tenant read guard + cash_close not in B_ROWS; UTC-date test flaky in Bogotá evenings (Important) + minors → resumed implementer
3b Task 6: complete (api 6e1bad7..a8a2d39, clean after round 1; fix checked by controller). API tasks 1-6 of 3b done.
3b Task 7: dispatched (web base d61c241, implementer a6dab6b8de8cbeed4, sonnet)
3b Task 7: complete (web d61c241..bb1dc5c, review clean). Carry to Task 8: dedicated cancel label for new-client form; maxLength 120 on name.
3b Task 8: dispatched (web base bb1dc5c, implementer a044dfba2b040b35a, sonnet)
3b Task 8: complete (web bb1dc5c..fcbbeeb, review clean; defaultStaffId wiring confirmed by controller).
3b Task 9: dispatched (web base fcbbeeb, implementer a0bc16c6d89845505, sonnet)
3b Task 9: complete (web fcbbeeb..63b912a, review clean). Carry to Task 10: remove unused page.voidConfirm key; test walk-in edit with client cleared.
3b Task 10: dispatched (web base 63b912a, implementer a30d2fe3b55df69f0, sonnet)
3b Task 10 fix round 1: old day's data shown under new date; cash close actionable with wrong expected (Important) → gate day view on data.date === date
3b Task 10: complete (web 63b912a..467f4d4, clean after round 1; fix checked by controller).
3b Task 11: dispatched (web base 467f4d4, implementer aecd2382e48cd9ba0, sonnet)
3b Task 11: complete (web 467f4d4..0cb714c; e2e 11 passed 1 skipped; screenshots checked by controller — reviewed in final review).
3b final review (opus): ready with one fix — 0 Critical, 1 Important (anonymize leaves client name in sale_revision snapshots, Ley 1581), 6 Minor. Fix dispatched (a0d9007f6523d6a65).

## Stage 4 (plan impulsa360-api/docs/superpowers/plans/2026-12-11-inventory-commissions.md) — written, waiting for the 3b fix to commit; branch stage4-inventory will be cut from stage3-sales after it. Calls accepted as written (running stock + movements, all products start at 0, pre-stage-4 sales don't move stock, commission % in hundredths, payouts per sale with signed adjustments next period, payout undo, metrics unchanged).
3b: final fix committed (api 0a3f7df, web b3c57f8; checked by controller). Stage 3b DONE. Left minors: legacy null-method sale defaults to Efectivo in edit sheet (#2).
Stage 4: branches stage4-inventory cut from stage3-sales; workspace C:/Users/allan/Documents/Proyectos/impulsa360-api/.superpowers/sdd/2026-12-11-inventory-commissions; api base 0674d3a, web base b3c57f8
Stage 4 Task 1: dispatched (implementer a09d32fa1c0fe7d1a, sonnet)
Stage 4 Task 1: complete (api 0674d3a..28b94f9, review clean).
Stage 4 Task 2: dispatched (api base 28b94f9, implementer a985cc2fd7974371d, sonnet)
Stage 4 Task 2: complete (api 28b94f9..29d6b96, review clean; nullable columns confirmed in Task 1 review).
Stage 4 Task 3: dispatched (api base 29d6b96, implementer ae9f56aaa5a5c19d5, opus)
Stage 4 Task 3 fix round 1: FK S-lock on product during sale_line insert then X on stock update → concurrent same-product sales deadlock (Important). Ruling: lock product rows FOR UPDATE ascending before writing lines.
Stage 4 Task 3: complete (api 29d6b96..d0764e5, clean after round 1; scoped re-review approved). Parked: only walk-in/walk-in has a concurrency test; other pairs safe by inspection.
Stage 4 Task 4: dispatched (api base d0764e5, implementer aee78cc857c4d045b, sonnet)
Note for stage 4 final review: product.stock/min_stock NOT NULL + SimpleJdbcInsert may break an older API creating products after migration 014 (rollback compatibility). Nothing deployed; decide at final review.
Stage 4 Task 4 fix round 1: claimed COALESCE/explicit-0 missing; NULL rates would break SQL commission math (Important) → resumed implementer. Ruling: nullable columns accepted for rollback safety.
Stage 4 Task 4: complete (api d0764e5..144f138, clean after round 1; fix checked by controller). Carry to Task 5: COALESCE commission columns in SQL.
Stage 4 Task 5: dispatched (api base 144f138, implementer a119ba44bf24fc4f6, opus)
Stage 4 Task 5: implemented c6f47de. Carries: web must read report.until (not to); payout tables created here (Task 6 fills rates); paid sale recomputed at its payout's rates (Ruling: accepted — keeps "rate changes affect unpaid only").
Stage 4 Task 5 review: approved. Follow-ups sent (JSON "to" via @JsonProperty, moved-line B-side test, messages).
Ruling: rate snapshot on payout (design said "avoid snapshotting") — needed so rate changes affect unpaid only and paid adjustments stay at paid rates — owner to confirm on return.
Ruling: moved paid line → A gets negative adjustment in later report, B's credit appears only in a report covering the sale date (consistent with "unpaid older sales not shown") — owner to confirm.
Carry to Task 6: insertPayout must fill service_commission_bp/product_commission_bp (NOT NULL). Parked: report loads all live payout items (unbounded history) — fine for now.
Stage 4 Task 5: complete (api 144f138..673f711, review approved + follow-ups; JSON to restored via web-adapter DTO).
Stage 4 Task 6: dispatched (api base 673f711, implementer aad71bb4d44f47674, opus)
Carry to web Task 9: activity labels commission_paid, commission_payout_voided (es/en).
Stage 4 Task 6 fix round 1: pay (staff X → sale S via FK) vs sale edit (sale X → staff S via FK) deadlock (Important). Ruling: retry pay once on lock failure, second failure → 409 COMMISSION_CHANGED; sale lock order unchanged — cost if wrong: rare extra 409.
Stage 4 Task 6: complete (api 673f711..b9dded9, fix checked by controller; 738 tests green; pay-vs-edit race test 8/8). Ruling: implementer went beyond the retry — pay takes paid sale rows FOR SHARE NOWAIT (FORCE INDEX PRIMARY) after locking the person, so pay yields to an in-progress edit (retry, then 409) — needed because MySQL often killed the edit instead — accepted; not separately re-reviewed: include in stage 4 final review.
STOPPED here at owner's request (2026-12-11 ~22:30). Next: stage 4 web Tasks 7-9, e2e Task 10, then stage 4 final review. Speed-ups proposed to owner (cheaper model for web tasks, focused tests during fix rounds) — not yet decided.
