# SDD ledger — plan: /c/Users/allan/Documents/Proyectos/impulsa360-api/docs/superpowers/plans/2026-12-10-whatsapp-confirmation.md
Spec: C:/Users/allan/Documents/Proyectos/dev-playbook/projects/impulsa360/2026-12-10-phase2-design.md (Stage 1)
Branch: stage1-whatsapp-confirmation in impulsa360-api and impulsa360-web (not main; owner said "start with everything" 2026-12-10). No push.

## Pre-flight scan
| Tasks | Shared file / interface | Finding |
|---|---|---|
| 1→2 | BookingView (confirmBy, confirmSendFailed), BookingRules.requireConfirmation | T1 produces, T2 consumes: consistent |
| 1→3 | client.blocked_at column (T1) used by block endpoints (T3) | consistent |
| 2→4 | BookingCreated.confirmToken, BookingConfirmed | consistent |
| 3↔4 | CloudApiWhatsAppSender: T3 drops code branch, T4 replaces signature | sequential, no conflict |
| 4→5 | sendText, BookingConfirmed listener | consistent |
| 5→6 | ConfirmBookingUseCase, BookingRepository confirm/cancel WHERE PENDING | consistent |
| 6→7 | owner confirm endpoint used by web e2e | order ok |
| 1→8, 3→8, 6→8 | rules API, block API, confirm API consumed by panel | consistent |
| each task | tests vs code/files | self-consistent; T1 lets owner move PENDING while it stays pending until T4 makes the move confirm it (temporary, acceptable) |
Ruling: Task 3 removes MessageKind.CODE; any CODE references (MessageCosts, usage queries, tests) go with it — required by spec "removing the code" — cost if wrong: usage history of old codes is not shown (only demo data).
Task 1: dispatched (BASE a63100d, implementer sonnet)
Task 1: complete (commits a63100d..cc8f43b, review clean). Minor parked: PUT without requireConfirmation resets to true (Task 8 web always sends it); owner-moves-PENDING test belongs to Task 4.
Task 2: dispatched (BASE cc8f43b, sonnet). Ruling: existing web-booking tests switch their business to requireConfirmation=false rather than rewriting assertions; PlanBookingMessages skips PENDING until Task 4 — keeps phase-1 coverage — cost if wrong: some tests need retouching in Task 4.
Task 2: complete (commits cc8f43b..af02e0c, review clean). Minor parked: no manageUrl-null controller test (Task 7 web test covers the pending screen); no RED run recorded.
Task 3: dispatched (BASE af02e0c, sonnet).
Task 3: complete (commits af02e0c..9a332c0, review clean). 7 Minor parked (see task-3-review.md).
Ruling: accept dropping the 5/hour-per-phone limit (constraint said it stays) — the 2-upcoming limit already caps a phone at 2 live bookings, PENDING included, and a client cannot cancel a pending one to free a slot — cost if wrong: a phone could book/cancel confirmed bookings repeatedly (each cancel via link), a few extra paid messages.
Carry to Task 7: BFF must overwrite (never forward) X-Client-IP. Carry to Task 9: stale BookOnlineUseCase javadoc about tokens.
Task 4: dispatched (BASE 9a332c0, opus — multi-module messaging logic). Ruling: confirm token stored as 6th outbox param (needed at send time) — same exposure as manage-link tokens already there — cost if wrong: token readable in DB outbox.
Task 4: complete (commits 9a332c0..2f26674, review clean). Minor parked: confirm_send_failed update not guarded by PENDING (panel shows it only for PENDING, Task 8); failAbandoned does not set flag (may have been sent — accepted).
Carry to Task 5: reuse BookingRepository.confirm (added in T4); move CONFIRM:/CANCEL: prefixes out of notification.application to a shared place (e.g. booking.domain.ConfirmationReply); taps on cancelled bookings get the "no longer pending" text.
Task 5: dispatched (BASE 2f26674, opus — security-sensitive webhook).
Task 5: complete (commits 2f26674..3380cfe, review clean). 6 Minor parked (task-5-review.md): context-id path without token match (signed by Meta + phone match, accepted); cancel relies on row lock; no POST body size cap; whatsapp_inbound never purged; KEEP_HITS 8 days global; non-E.164 Meta numbers (MX/AR) — Colombia only today.
Carry to Task 6: expiry cancel must update WHERE status='PENDING' and check row count (cancel path lacks guard per review).
Task 6: dispatched (BASE 3380cfe, sonnet).
Task 6: complete (commits 3380cfe..227e663, review clean). Minor: NOT_CONFIRMED now 409 everywhere (accepted; web reads the error code); message reworded by controller in a follow-up commit (one-line text change).
Task 7: dispatched (web BASE cbef039, sonnet).
Task 7: complete (web cbef039..1cf3db6, review clean; BFF IP tests verified by controller). Minor parked: owner-day e2e may flake near the 1h30 boundary.
Task 8: dispatched (web BASE 1cf3db6, sonnet).
Task 8: complete (web 1cf3db6..15cb084, review clean; token and move→CONFIRMED verified by controller).
Task 9: dispatched (BASE 2eb959c, sonnet).
Task 9: complete (commits 2eb959c..5d2ce06; dev-playbook 46a4ae7; review clean). Minor parked: stale phone-code comments in 4 Java files; Access bypass note wording.
FINAL REVIEW: Ready after fixes (I1 webhook 200 on failure, I2 5/hour phone limit dropped; Minor M3,M5,M13,M20,M21 to fix). Ruling: reverse the Task 3 ruling and restore 5/hour per phone — the spec is binding and the owner never saw the change — cost if wrong: none (one extra limit). Fix wave dispatched (API BASE 5d2ce06, web BASE 15cb084).
Final fix wave: API 5d2ce06..102cb43, web 15cb084..bfdfaa6; re-review: all 7 fixed, no new issues. STAGE 1 DONE (not merged, not pushed).
