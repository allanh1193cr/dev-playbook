# Impulsa360 stage 3: sales

Date: 2026-12-11. Status: designed by Claude while the owner was away (the owner asked Claude to take the decisions and review them on return). Every point marked **[call]** is Claude's decision; the owner may change any of them.

## Why

Today a visit ends with "Atendida" and one number, "Valor cobrado". The owner cannot record the keratina added on the spot, the shampoo sold at the counter, the person who walked in without booking, or how the client paid. Stage 3 makes every visit a **sale** (venta) so the panel becomes the record of what really happened and what was charged.

Success: closing a visit takes a few seconds when nothing changed (one tap on "Cobrar"); adding an extra service or a product is two taps more; a walk-in is recorded in under 20 seconds; at the end of the day the owner sees how much came in and how (cash, transfer, card).

Anti-goals: a point-of-sale screen full of buttons; anything that slows down the common case (the booked service at its price, paid in cash); accounting features (invoices, taxes, cash-register closing).

## What the owner said (from the phase 2 design)

- Closing a visit replaces "Marcar como atendida": it opens a sale prefilled with the booked service and its price; the owner can change the price, add more services and products, and pick who did or sold each line.
- A walk-in is a sale with no booking in front of it: choose service and person; the price comes from the service and can be changed.
- Each sale records the payment method (cash or transfer at least).
- Products are recorded as sold items with a price; stock comes in stage 4.
- Metrics move from attended bookings to sales.

## Decisions on the open points

- **Payment methods [call]:** a fixed list: Efectivo, Transferencia, Tarjeta. Nequi, Daviplata and bank transfers all count as Transferencia (the hint under the option says so). A per-business list adds settings for little gain now; it can come later if owners ask.
- **Split payments [call]:** no. One method per sale. If a client pays half and half, the owner picks the larger one. Non-goal for now.
- **Discounts [call]:** no discount concept; the owner edits the line price (0 is allowed, for a courtesy).
- **Walk-in then booking [call]:** no. A walk-in is only a sale. It does not block the calendar either (it is recorded after the fact).
- **Client on a walk-in [call]:** optional. The owner can search an existing client by name or phone, or leave it empty ("Sin cliente"). Creating a new client from the sale is left for later.
- **Owner notifications [call]:** moved out of stage 3 to stage 5 (owner guidance), where warnings already live. Stage 3 stays about money.
- **Correcting a sale [call]:** a sale can be **anulada** (voided) on the same local day it was made, with a confirmation. Voiding the sale of a booking returns the booking to Confirmada so it can be closed again or marked no-show. After that day a sale is final. This replaces today's "re-mark the same day to correct a mistake". There is no editing of a saved sale; void and redo is one simple rule.
- **Who did each line [call]:** required for services (prefilled with the booking's person); optional for products (prefilled with the visit's person on a booking, empty on a walk-in). Stage 4 commissions read it.
- **Quantity [call]:** products have a quantity (2 shampoos); services are always 1.
- **Where products are managed [call]:** inside the Servicios page, with two tabs "Servicios | Productos", not a new menu item (the menu already has nine). A product has a name and a price, can be archived and restored, and is ordered like services. Stage 4 adds stock.
- **Where sales are seen [call]:** a new menu item **Ventas** right after Calendario: one day at a time (today by default, arrows to move), the totals per payment method at the top, then the list of sales (time, client, what was sold, method, total). Tapping a sale opens its detail with "Anular venta". The "+ Venta" button for walk-ins lives on this page and next to "+ Reserva" on the calendar.
- **Old visits [call]:** every booking already marked Atendida gets a sale created by the migration (one line: the booked service, the person, the amount charged) with **no payment method** ("Sin dato" in the panel). Metrics then read only sales, with no special cases.

## What the owner sees

Booking sheet of a confirmed booking, inside the marking window (from 15 minutes before the start to the end of that day; unchanged):

```
 Laura Gómez · 12:15–12:45
 Corte de cabello · Andrés
 [ Cobrar ]   [ No vino ]   [ Mover ]  [ Cancelar ]
```

"Cobrar" opens the sale sheet:

```
 Cobrar visita
 ──────────────────────────────
 Corte de cabello        $25.000
   Andrés                    (✎)
 Shampoo x2              $36.000
   Andrés                    (✎)  (🗑)
 + Servicio   + Producto
 ──────────────────────────────
 Pago   (Efectivo) Transferencia  Tarjeta
 Total                   $61.000
 [        Cobrar $61.000        ]
```

- Tapping a line opens a small editor: price, person, quantity (products), remove.
- "+ Servicio" and "+ Producto" open a searchable list (categories as headers), like the new-booking dialog.
- Efectivo is preselected; the button shows the total.

Walk-in ("+ Venta"): the same sheet titled "Nueva venta", with an optional "Cliente" search at the top and no lines until the owner adds one; "Cobrar" is disabled until there is at least one line.

Ventas page:

```
 Ventas                         [+ Venta]
 ‹  Hoy, jueves 11 dic  ›
 Efectivo $120.000 · Transferencia $45.000 · Tarjeta $0
 Total $165.000

 12:45  Laura Gómez      Corte de cabello, Shampoo x2   Efectivo   $61.000
 13:10  Sin cliente      Barba                          Transfer.  $15.000
 ...
```

Metrics: income, income per week and top services now come from sales; new: income per payment method and top products. Bookings count and no-show rate still come from bookings. The person and category filters apply to sale lines (income of a person = the lines that person did or sold).

Clients: a client's "Total gastado" sums their sales (closed visits and walk-ins where they were picked). "Visitas" stays the count of attended bookings.

## Rules (for the builder)

- New API module `sales` (domain, application, adapters, like the others). Products live in `catalog` (they are part of what a business offers).
- Tables: `product` (business_id, name, price, display_order, archived_at, created_at); `sale` (business_id, booking_id nullable and unique among non-voided sales, client_id nullable, sold_at, payment_method nullable only for migrated rows, total, voided_at, voided_by, created_by, created_at); `sale_line` (sale_id, kind SERVICE|PRODUCT, service_id or product_id, name snapshot, category id snapshot for services, staff_id nullable, quantity, unit_price, line_total). Money stays whole pesos in `long`.
- Closing a booking: one transaction locks the booking, checks the existing rules (not cancelled, not pending, inside the marking window, no live sale yet), saves the sale, sets the booking to ATTENDED with `amount_charged` = sale total, and writes a `booking_event`.
- `POST /bookings/{id}/attended` keeps working for one release (an older web may still call it): it closes the booking with one line (the booked service, the booking's person, the amount given) and no payment method. Remove it in stage 4.
- Voiding: same local day only; a booking's sale returns the booking to CONFIRMED and clears `amount_charged`. Voided sales are kept and excluded everywhere.
- Lines: at least one; services must be active services of the business and need a person who is active; products must be active products; prices 0 or more; quantity 1–99 (services always 1). Snapshots of names so later renames do not change history.
- Tenant: the business always from the session; a sale's booking, client, services, products and people must belong to it (404 otherwise).
- Audit: `product.created/updated/archived/restored`, `sale.created`, `sale.voided` in `audit_log`, shown in Actividad.
- Read-only businesses cannot write (existing 423 guard).
- Metrics read `sale` and `sale_line` (non-voided, by `sold_at` in the business time zone).
- Text only in the messages files; wording from the business labels (the person label, for example "Barbero").

## Non-goals for stage 3

Stock, commissions, split payments, discounts as a concept, tips, invoices, cash-register closing, editing a saved sale, sales by staff logins (only the owner logs in), owner notifications (stage 5), new look (stage 2, now last).

## Done when

- An owner closes a booking with one tap when nothing changed, or adds services and products, changes prices and people, and picks the method.
- An owner records a walk-in, with or without a client.
- The Ventas page shows the day's sales and totals per method; a sale can be voided the same day.
- Products can be created, edited, archived, restored and ordered.
- Metrics and client totals read sales; old attended visits still count.
- Tests cover the rules above, including tenant isolation, and the e2e owner day closes a visit through the new sheet.
