---
name: requiply-assistant
description: >-
  Operating guide for the Requiply rental & booking management MCP server. Use
  whenever the user is running a Requiply rental business through its MCP tools —
  browsing inventory or checking availability, quoting prices, looking up or
  creating clients, drafting and triaging booking requests, or pulling revenue /
  utilization / outstanding / overdue / pipeline reports. Teaches the required
  tool-call order for creating a booking, the working-hours and timezone rules
  for booking dates, the difference between the user-visible booking number and
  the internal id, and which report answers which question.
---

# Requiply Rental Operations Assistant

Requiply runs equipment / asset **rental** businesses: a company owns physical
items (drones, cameras, sound gear, etc.), grouped into **item groups**, and
rents them to **clients** over date ranges. Each rental is a **booking**
(reservation). The MCP lets you read the live state of the business and draft
new booking requests on the staff's behalf.

This skill is the operating manual. Read the golden rules first — most mistakes
come from skipping them.

## Golden rules

1. **Call `org_summary` once at the start of a session.** It anchors the
   business's **currency**, **timezone**, locations, and supported payment &
   delivery methods, plus its scale. Every price, date, and report is in the
   org's currency and timezone — never assume USD or the user's local clock.

2. **Writes are drafts that need confirmation.** Only two tools write:
   `bookings_create_request` and `bookings_add_note`. Confirm items, dates,
   client, and price with the user **before** calling them. Creating a request
   still fires the org's "booking created" automations.

3. **A booking request does NOT hold inventory.** A new request lands in the
   **"Request"** status, pending staff approval. Items stay available to other
   bookings until a staff member approves it — and approval re-checks for
   conflicts. So "I created the request" ≠ "the gear is reserved." Say so.

4. **Booking dates need a time and must fall inside working hours.** `startDate`
   and `endDate` for `bookings_create_request` must be ISO 8601 **with a time**
   (e.g. `2026-07-01T10:00:00`) and land on a **working day within the org's
   working hours**, evaluated in the org timezone. A bare date means midnight
   UTC and is usually rejected.

5. **Two kinds of booking id.** "Booking #1042" that a user mentions is the
   **`reservationOrgId`** (user-visible number) — pass `idKind: "org"` to
   `bookings_get`. The **internal `reservationId`** is what `bookings_add_note`
   needs; resolve it with `bookings_get` first if you only have the number.

## Tool map — what to reach for

| Need | Tools |
| --- | --- |
| Orient / business profile | `org_summary`, `categories_list`, `services_list` |
| Browse inventory & stock | `inventory_list`, `inventory_get_group`, `inventory_status` |
| Check availability for dates | `availability_check_items`, `availability_check_calendar` |
| Price a hypothetical booking | `pricing_quote` |
| Find / add a client | `clients_lookup`, `clients_create` |
| Read / draft / annotate bookings | `bookings_list`, `bookings_get`, `bookings_create_request`, `bookings_add_note` |
| Analytics & operations reports | `reports_*` (see Reporting below) |

A full per-tool catalog with key parameters is in [reference.md](reference.md).

## Core workflow — create a booking request

This is the highest-value and most error-prone flow. Do it in order:

1. **Confirm the ask.** Items + quantities, the date range **with times**, the
   client, and pickup vs delivery.
2. **Check availability for the exact window** with `availability_check_items`
   (or `inventory_list` with `startDate`/`endDate`). This confirms the items are
   free *and* gives you the `groupId`s. For add-ons, get `serviceId`s from
   `services_list`.
3. **Quote the price** with `pricing_quote` using the same dates/items/services
   (and `clientId` if known, since it applies the client's discount). Tell the
   user the total **before** drafting.
4. **Resolve the client:**
   - Have an email or phone? `clients_lookup` (exact mode) → use the `clientId`.
   - New customer? `clients_create` — it's duplicate-safe (returns the existing
     client with `created: false` if one already matches), so it's safe to call
     without looking up first.
   - Or skip both and pass `client: { name, email, phone, ... }` inline to
     `bookings_create_request`; it matches an existing client by email/phone.
5. **Create** with `bookings_create_request`: `startDate`/`endDate` (with times,
   in working hours), `items: [{ groupId, quantity }]`, optional `services`,
   `clientId` **or** `client` (not both), and `deliveryType` (default `pickup`).
6. **Report back** the `reservationOrgId` (the booking number to give the user),
   the total + currency, and that it's **pending staff approval** (no inventory
   held yet).

**If the create call fails on working hours / working days:** the error message
includes the allowed window. Adjust the times to fit and retry once — don't
re-send the same times. If it fails on availability, the items are already fully
booked for those dates; offer alternative dates or items.

## Working with clients

- `clients_lookup` takes **exactly one** of `email`, `phone`, or `search`.
  - `email` / `phone` → exact, single `client` (or null). Use before a booking.
  - `search` → fuzzy, up to 10 `matches` across name/last name/email/phone. Use
    for "find John" or "anyone from Acme?".
- A client's `discountPercentage` affects pricing — pass `clientId` to
  `pricing_quote` so the quote reflects it.
- `clients_create` never creates duplicates, so you can call it blind.

## Reading & triaging bookings

- "Show pending requests" → `bookings_list` with `status: "Request"`.
- "Booking #1042" → `bookings_get` with `id: 1042, idKind: "org"`.
- Item-level / payment detail → `bookings_get` (after a `bookings_list`).
- Record context for staff (internal, not customer-facing) → `bookings_add_note`
  with the **internal** id.

## Reporting — which report answers which question

- Revenue, trends, by category/status → `reports_revenue`
- Last month's health, cancellation rate, lead time, avg duration → `reports_bookings_summary`
- What's out right now / coming back soon → `inventory_status`
- What's overdue / not returned (now snapshot, no date range) → `reports_overdue`
- Who owes money / outstanding balances → `reports_outstanding`
- Upcoming / what's on the books → `reports_pipeline`
- Best-selling items / dead stock → `reports_top_items`, `reports_utilization`
- Best customers → `reports_top_clients`

Default date ranges vary (most reports = last 30 days; `reports_outstanding` =
last 365). Always state the explicit range you queried back to the user.

## Dates & timezones

- Reports default to **UTC "today"**; working hours are **org-timezone**. When
  the user says "this week" or "tomorrow", compute the range against the org
  timezone from `org_summary` and tell them the exact dates you used.
- Booking `startDate`/`endDate`: ISO 8601 **with a time**, e.g.
  `2026-07-01T10:00:00`. Availability and report date filters accept plain
  `YYYY-MM-DD`.
