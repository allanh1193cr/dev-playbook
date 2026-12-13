# Impulsa360 phase 2: owner answers (2026-12-11)

The owner answered Claude's open questions after stage 3 was built. These answers override the matching [call]s in `2026-12-11-stage3-sales-design.md` and settle the open points of the stage 4 to 6 and stage 2 outlines in `2026-12-10-phase2-design.md`. The owner asked Claude to continue with all stages and finish everything from these answers.

## Sales (stage 3, changes to what was built)

- **Payment methods:** keep the fixed three: Efectivo, Transferencia, Tarjeta. Nequi and Daviplata count as Transferencia.
- **Split payment:** add a split option. The owner said: "an option to say that the payment was split in digital (transfer or Nequi or things like that) and cash". Claude reads it as a fourth choice "Mixto" where the owner types the cash part and the rest is digital (Transferencia). Totals per method count each part where it belongs.
- **Discounts:** keep editing the line price ($0 allowed). No discount concept.
- **Voiding:** allowed **any time**, not only the same day, with a clear warning that asks the owner to confirm they are sure about voiding that specific sale (show what is being voided).
- **Added to stage 3:**
  - **Cash register close** (end of day): expected cash vs counted cash, difference recorded.
  - **New client from the sale:** create a client (name and phone) from the walk-in sheet.
  - **Edit a saved sale:** change a sale after saving, with the history of changes kept.
- **Not now:** tips, employee logins, electronic invoices (DIAN) or receipts.

## Owner notifications (stage 5)

Panel and WhatsApp: a bell in the panel, plus a WhatsApp to the owner's number for new bookings and cancellations; the owner can turn each off.

## Inventory and commissions (stage 4)

- **Stock changes:** "Entrada" (units bought, optional cost) and "Ajuste" (correct a count with a reason: broken, lost, recount). Every movement listed per product.
- **Low stock:** each product has a minimum; the panel warns "Poco stock". Selling at 0 still works: stock goes negative and is flagged.
- **Commissions:** a % per person for services and a % per person for products, on the price actually charged.
- **Report and payouts:** report by any date range (presets: this week, last 15 days, this month); the owner marks a period as paid to each person, and paid lines are not counted again.

## Owner guidance (stage 5)

Setup checklist on the panel's first screen (disappears when done) and warnings on services nobody does and people who do no service, with a button to fix them. Not chosen: asking "¿Quién lo hace?" while creating.

## Large menus (stage 6)

Category chips that scroll sideways, a search box and a compact list (name, duration, price). Optional tags defined by the owner (for example Hombre, Mujer, Niños) to filter; hidden when the owner creates none.

## Visual redesign (stage 2, last)

No dark mode. The owner has no reference apps and handed the direction to Claude.

## Stage 5 answers (2026-12-13)

All final.

1. **Guidance:** a setup checklist on the panel's first screen, above the calendar, gone when every step is done. Steps: (a) business basics: name, address, contact phone, business hours; (b) services and team: at least one active service and one active person, every active person does at least one service and has hours, every active service has at least one person; (c) my site: logo or photo and description; (d) WhatsApp connected. Each step links to the screen that fixes it. "Ocultar" hides it; it is reopened from "Más"; remembered per business.
2. **Warnings** on the Servicios and Equipo screens for services nobody does and people who do no service, each with a button that opens the existing assign flow. Not chosen: asking "¿Quién lo hace?" while creating.
3. **Bell** in the panel for: new booking, cancellation, client confirmed (pending to confirmed), not confirmed in time (pending expired), client changed time, low stock (product enters LOW or NEGATIVE). New booking, cancellation and changed time only when the client did it, not the owner or team. The bell is always on.
4. **WhatsApp alert to the business** for new booking, cancellation, client changed time and not confirmed in time (client-caused only). Sent from the platform number through the existing outbox, counted in message usage, with new Meta templates the owner must submit. Recipient: a new per-business field "Número para avisos", prefilled from the contact phone. The owner can turn each WhatsApp alert kind off.
5. **Roadmap:** "each business connects its own WhatsApp number (Embedded Signup)" becomes stage 7, after stages 5, 6 and 2.

Plan: `impulsa360-api/docs/superpowers/plans/2026-12-13-owner-guidance-notifications.md`.
