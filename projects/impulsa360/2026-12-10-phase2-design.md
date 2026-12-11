# Impulsa360 phase 2: roadmap and stage 1 design

Date: 2026-12-10. Owner: Allan. Status: approved by the owner on 2026-12-10 (stage 1 in full; stages 2 to 6 as outlines).

## Why

After testing Phase 1 on the real setup, the owner wants Impulsa360 to be the one place a local business runs from: simple booking for clients, full control of the day for the owner (walk-ins, extras, products, payments, stock, staff commissions), easy setup, and screens that look good. Phase 1 is a booking site with a calendar. Phase 2 turns it into the business's daily tool.

What success looks like: a client books in under a minute without codes; an owner records everything that happens in the shop, including people who never booked; an owner sets up a business without hitting dead ends; and the panel looks clean and attractive, "beautiful but not full of things".

Anti-goals: a cluttered panel; flows that ask the client for anything not strictly needed; features that only fit one industry (rules in the repo AGENTS.md still hold: no industry names in code, wording from the business's labels).

## How the work is organised

Each stage is designed, planned, built, reviewed and deployed on its own, in this order. Only stage 1 is designed in full here; each later stage gets its own short design conversation (with mockups where the look matters) before its plan.

| Stage | What | Why this position |
|---|---|---|
| 1 | Booking with WhatsApp confirmation instead of a code | What clients notice first; small surface. |
| 2 | Visual redesign of panel, super-admin, login and booking flow | Before stages 3 to 6 add many screens, so they are built once in the new look. |
| 3 | Sales: closing a visit, walk-ins, extra services, products sold, payment method, owner notifications | Turns bookings into the record of what really happened and what was charged. |
| 4 | Inventory and commissions | Builds on the sales lines of stage 3. |
| 5 | Owner guidance: setup checklist and warnings | Easier once the screens it guides through exist in their final form. |
| 6 | Finding services on large menus (public site) | Independent; needs its own research and mockups. |

"Refactor everything" is read as: rework each area properly when its stage comes, not a rewrite from zero. The architecture (Spring Boot modules, Next.js BFF, MySQL, Liquibase, the deploy setup) stays. The order of stages 2 and 3 is a call made here; the owner had agreed to booking, then sales, then guidance, then the menu, and the redesign was added second for the reason above.

---

## Stage 1: booking with WhatsApp confirmation

### What the owner decided

- The verification code is removed from online booking. The client gives name and phone and books.
- Each business chooses in the panel whether the client must confirm by WhatsApp: a checkbox **"Es necesario confirmar la reserva por WhatsApp"** in Reglas de reserva.
- With the box checked, the client confirms by tapping a button in a WhatsApp message (option B). Without an answer the booking is cancelled and the time frees up.
- With the box unchecked, the booking is confirmed at once and the client just receives the WhatsApp confirmation.

### Calls made here (the owner can correct them)

- The checkbox is **on by default** for new businesses and for the existing ones (only demo businesses exist), because it is what protects the agenda once there is no code.
- Deadline to answer: **2 hours after booking or 1 hour before the appointment, whichever comes first, and never less than 30 minutes after booking.** If that floor cannot be met (the appointment starts less than 1 hour 30 minutes after booking), the booking skips confirmation and is confirmed at once. Decided by the owner after the review.
- **When the owner moves a pending booking, that counts as the owner confirming it:** it becomes confirmed, the confirmation token is invalidated, and the client gets the existing `cita_cambiada` template with the manage link. A tap on the old question then gets the "no longer pending" text. Decided by the owner after the review.
- Basic limits always apply, with or without confirmation: at most **2 upcoming bookings per phone per business** (pending and confirmed, future start); the existing per-phone (5/hour) and per-business (100/hour) limits stay; a per-connection limit (10 bookings per client IP per day) once the BFF sends Cloudflare's client IP (that change is go-live step 7 and moves into this stage).
- The owner can **block a phone number** from the client's page in the panel. A blocked phone gets the same generic refusal as a limit, so the client is not told they are blocked.
- Bookings the owner creates in the panel never need confirmation.

### What the client sees

Web booking keeps its steps (service, person, date and time, contact) minus the code step:

1. Contact step: name, phone, the optional attendee name and note the business asks for, and the consent checkbox. Button "Reservar".
2. Checkbox on, and the start is at least 1 hour 30 minutes away: the result screen says the booking is waiting for confirmation, shows the deadline time ("Confírmala antes de las 4:30 p. m."), and says a WhatsApp is on its way. Checkbox off (or less than 1 hour 30 minutes away): today's result screen ("¡Listo!").
3. WhatsApp, checkbox on: "Hola {nombre}, ¿confirmas tu cita de {servicio} en *{negocio}* el {día} a las {hora}?" with quick-reply buttons **Confirmar** and **Cancelar**.
   - Confirmar: the booking becomes confirmed; the client gets the usual confirmation text with the link to change or cancel.
   - Cancelar: the booking is cancelled; the client gets a short "Listo, cancelamos tu cita" text.
   - No answer by the deadline: cancelled automatically; the client gets the existing `cita_cancelada` template.
   - A tap after the deadline or on an already handled booking: a short text saying the booking is no longer pending and how to book again (the business page).

The manage link (`/cita/{token}`) is only sent once the booking is confirmed. Reminders (day before, 2 hours before) are only planned for confirmed bookings, as today.

### What the owner sees

- Reglas de reserva: the new checkbox with one line of help ("Si está activo, el cliente confirma con un botón en WhatsApp. Si no confirma a tiempo, la reserva se cancela y el horario queda libre.").
- Calendar: pending bookings look different (lighter, labelled "Por confirmar") and occupy their time, so nobody else can book it. The booking sheet shows the deadline and a **Confirmar** button for when the client confirmed another way (a call). The owner can also cancel it, or move it, which confirms it (see the calls above).
- Client page: **Bloquear número** / **Desbloquear**.
- Metrics ignore pending bookings; an expired one counts as cancelled.

### Rules (for the builder)

- New booking state `PENDING` ("Por confirmar") alongside CONFIRMED, ATTENDED, NO_SHOW, CANCELLED. A pending booking holds its slot exactly like a confirmed one in availability and double-booking checks. It cannot be marked attended or no-show until confirmed.
- New stored deadline on the booking (`confirm_by`, UTC). Cancellations record why (client tapped Cancelar, expired, owner, client link), using the existing booking event history.
- Only the business's own settings decide whether a web booking starts pending. Changing the setting affects new bookings only.
- A scheduled job (same scheduling and lock setup as the message dispatcher) cancels pending bookings past their deadline every minute and queues the cancellation message.
- One confirmation question per booking. If the WhatsApp send fails for good (number not on WhatsApp, rejected), the booking stays pending until the deadline, and the booking sheet in the panel shows "No se pudo enviar el WhatsApp" so the owner can call.
- A reply only counts if it comes from the booking's phone number and carries that booking's reference. The button payload is an opaque random token per booking (never the database id), stored hashed like the other tokens.
- Replies are processed once even if Meta delivers the webhook twice.
- Texts sent after the client's tap (confirmed, cancelled, too late) are plain session messages: they fall inside the 24-hour window the client's tap opens, so they need no template and cost nothing.

### Removing the code

- The code step, the phone code endpoints, `RequestPhoneCode`, `VerifyPhoneCode`, the device token that skipped the code, the `codigo_verificacion` template use and the `RecordSentCode` usage accounting are removed.
- The `phone_verification` table is dropped in a later release, not in this one (the repo rule: add first, remove in a later release, so a rollback still works). This release stops writing to it.
- The client is still found or created by phone (`FindOrCreateClient`), as today. Without the code, a mistyped number attaches the booking to whoever owns that number at this business; with confirmation on, that booking expires unconfirmed. Accepted.

### WhatsApp side

- New template `confirmar_cita` (UTILITY, Spanish) with two quick-reply buttons whose payloads are set per message. Submitted in WhatsApp Manager by the owner with Claude, like the first five; added to `impulsa360-api/docs/whatsapp-templates.md`.
- Receiving replies: a webhook endpoint in the API (Meta's GET verification with a verify token, POST messages checked with the `X-Hub-Signature-256` signature using the app secret). New settings: `WHATSAPP_APP_SECRET`, `WHATSAPP_VERIFY_TOKEN`.
- Reachability: the tunnel today sends every hostname to the web app, and Cloudflare Access covers `*.impulsa360.co`. The builder picks how Meta reaches the API, recommended: a dedicated hostname (for example `hooks.impulsa360.co`) routed by the tunnel straight to the API for the webhook path only, with an Access bypass for that hostname, the signature check being the protection. Documented in `running.md`.
- In Meta: subscribe the app to the `messages` webhook field for the WhatsApp account.
- Local and tests: the fake WhatsApp API (WireMock) gains the new template; tests post signed webhook payloads to the API.

### Cost

The confirmation question replaces the code message (both are one paid template per booking). The texts after a tap are free. The cancellation on expiry uses the existing paid `cita_cancelada` template. Net cost per booking stays about the same as Phase 1.

### Non-goals for stage 1

No SMS or email confirmation; no deposits or payment at booking; no free-text understanding of replies beyond the two buttons (a typed message gets one short text pointing to the buttons, at most once per booking); no change to how reminders work.

### Done when

- A client books on the web with no code; with the setting on, taps Confirmar on WhatsApp and the booking turns confirmed in the panel; taps Cancelar and the time frees up; does nothing and the booking cancels itself at the deadline.
- With the setting off, booking is immediate and the confirmation arrives.
- The owner can switch the setting, confirm a pending booking by hand, and block a number.
- Limits refuse a third upcoming booking from one phone.
- Tests cover the states, the deadline rule, the webhook signature and duplicate deliveries; `./gradlew check`, `npm run check` and the end-to-end tests pass; deployed on the PC setup and tried with the Meta test number.

---

## Stage 2: visual redesign (outline)

Goal: panel, super-admin, login screens and the client booking flow look attractive and calm: the brand kit's navy and orange, good spacing, clear hierarchy, few elements per screen, consistent components. Business sites keep their own templates (their look belongs to each business).

Known: the brand kit (logo, palette, Plus Jakarta Sans) is in the app since 2026-12-10. Approach: refresh the shared design tokens and components first, then each area. Before building, the owner reviews mockups of the main screens (calendar, booking sheet, services, team, metrics, super-admin list, booking flow) side by side and picks a direction. No new features in this stage.

Open, for its own conversation: the direction itself (shown as mockups), dark mode or not, how the calendar should feel on a phone.

## Stage 3: sales (outline)

Goal: every visit becomes a **sale**; walk-ins and extras are recorded; the owner knows what was charged and how.

Known from the owner:
- Closing a visit replaces "Marcar como atendida": it opens a sale prefilled with the booked service and its price; the owner can change the price, add more services (the keratina) and products (the shampoo), and pick who did or sold each line.
- A walk-in is a sale with no booking in front of it: choose category, service, person; the price comes from the service and can be changed.
- Each sale records the payment method (cash or transfer at least).
- Products are recorded in this stage as sold items with a price; stock comes in stage 4.
- Metrics move from "attended bookings" to sales.

Open, for its own conversation: the payment methods list (fixed or per business; Nequi, Daviplata, card), split payments, discounts, whether a walk-in can also create a booking afterwards, and **owner notifications** (new booking, cancellation, pending expired): inside the panel only, or also WhatsApp or email to the owner.

## Stage 4: inventory and commissions (outline)

Goal: each business controls the products it sells and what its people earn.

Known from the owner: a product catalog per business with stock; stock drops when a product is sold in a sale; who sold each product is recorded; employees earn commissions on what they sell.

Open: restocking and adjustments (and who can do them), low-stock warnings, commission rules (a percentage per employee, per product or service, on the charged price), the commissions report and period, whether payouts are tracked.

## Stage 5: owner guidance (outline)

Goal: an owner sets up the business without getting lost.

Known: the problem found while testing (a team member who does not appear because no service is assigned to her). Ideas to design: a setup checklist on the panel's first screen, warnings on services nobody does and people who do no service, and asking "¿Quién lo hace?" with an "everyone" option where services and people are created.

## Stage 6: finding services on large menus (outline)

Goal: a client finds "Corte cabello y barba hombre" fast, even when a business has 50 services or 50 categories.

To design with research and mockups: category tabs or chips, search, filters the owner defines (for example Hombre, Mujer, Niños), and a card grid (4 per row on a computer, 2 on a phone) versus a compact list. Applies to the public site and the service step of booking.
