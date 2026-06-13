# Requiply MCP — tool catalog

Detailed reference for every Requiply MCP tool. Read this when you need a tool's
exact parameters or a reminder of what it returns. The core workflows and rules
live in [SKILL.md](SKILL.md).

Read-only tools are safe to call freely. The two **write** tools
(`bookings_create_request`, `bookings_add_note`) change business data — confirm
with the user first.

## Orientation

### `org_summary` (read)
Comprehensive business overview: profile (name, description, email, **currency**,
language, **timezone**, tier, logos, web URL code, locations, supported payment &
delivery methods) plus scale stats (total clients, item groups, items,
categories, lifetime bookings, currently-active and upcoming bookings). **Call
this first** in any session to anchor currency and timezone for everything else.
No parameters.

### `categories_list` (read)
All item categories the business uses (e.g. "Drones", "Cameras"). Returns
category ids for filtering `inventory_list`. No parameters.

### `services_list` (read)
Add-on services offered (delivery, setup, operator, insurance, …) with `id`,
`name`, `price`, and `priceType` (`fixed` vs per-day). Get `serviceId`s here
before `pricing_quote` or `bookings_create_request`. Archived services excluded.
No parameters.

## Inventory & stock

### `inventory_list` (read)
Lists item groups (rentable products) with `id`, `name`, `sku`,
`type` (`property` | `equipment`), base price, currency, total/available
quantity, pricing tiers, and an image.
- `category` — category id from `categories_list`
- `search` — substring across names / SKUs
- `startDate`, `endDate` — optional; when given, availability is computed for
  that window (otherwise `totalQuantity == availableQuantity`)
- `limit` (≤200, default 50), `cursor` — pagination

### `inventory_get_group` (read)
Full detail for one item group: name, sku, type, base price, currency, category,
images, total quantity, pricing tiers. Use for a specific product or to get tier
breakdowns for a manual quote.
- `groupId` (required, UUID)

### `inventory_status` (read)
**Current** operational snapshot: `totalUnits`, `unitsOnRent`, `unitsAvailable`,
`activeBookingCount`, and a list of groups currently out (returning soonest
first) with booking, client, quantity, and return date. Use for "what's out
right now?", "what's coming back today?", a morning briefing.
- `limit` (≤500, default 100) — max `currentlyOut` entries

## Availability

### `availability_check_items` (read)
Items available for the **entire** date range — like `inventory_list` but only
returns groups with ≥1 unit free across every day in `[startDate, endDate]`. Use
for "what can we offer May 1–3?".
- `startDate`, `endDate` (required, `YYYY-MM-DD`)
- `search`, `limit` (≤200, default 50), `cursor`

### `availability_check_calendar` (read)
Day-by-day availability per `(date, groupId)`: `totalQuantity`,
`reservedQuantity`, `availabilityStatus`. Use to find gaps or visualize a
group's calendar. Cap the range to ~62 days.
- `startDate`, `endDate` (required, `YYYY-MM-DD`)
- `groupIds` — restrict to specific groups; omit for all

## Pricing

### `pricing_quote` (read)
Precise quote for a hypothetical booking: applies pricing tiers, services, and
the client's discount. Returns `itemsSubtotal`, `servicesSubtotal`,
`discountPercentage`, `total`, and a per-line breakdown.
- `startDate`, `endDate` (required, `YYYY-MM-DD`)
- `items` (required) — `[{ groupId, quantity }]`
- `services` — `[{ serviceId }]`
- `clientId` — optional; applies that client's discount

## Clients

### `clients_lookup` (read)
Find existing clients. Provide **exactly one** of:
- `email` — case-insensitive exact match → single `client` or null
- `phone` — exact match → single `client` or null
- `search` — fuzzy across name/last name/email/phone → up to 10 `matches`

Each result: `clientId`, `name`, `lastName`, `email`, `phone`,
`discountPercentage`.

### `clients_create` (write — safe)
Creates a client. Requires `email` **or** `phone` (plus optional `name`,
`lastName`). **Duplicate-safe:** if a client with the same email/phone exists, it
is returned with `created: false` instead of duplicating — so it's safe to call
without a prior lookup. Returns the client with its `id`.

## Bookings

### `bookings_list` (read)
Slim booking records filtered by date/status/client, cursor-paginated. Each:
`id`, `reservationOrgId` (user-visible number), start/end/created dates,
`status`, client info, `totalCost`. Pending requests appear with
`status: "Request"`.
- `dateFrom`, `dateTo` — filter `start_date` (`YYYY-MM-DD`)
- `createdFrom`, `createdTo` — filter `created_at` (ISO datetime)
- `status` — comma-separated, case-insensitive (e.g. `"Confirmed,Completed"`, `"Request"`)
- `clientId`, `limit` (≤200, default 50), `cursor`

For aggregate counts/rates use `reports_bookings_summary` instead.

### `bookings_get` (read)
Full detail for one booking: dates, `total_cost`, currency, status, client,
items grouped with quantities, services with prices, and payment records.
- `id` (required)
- `idKind` — `"internal"` (default) or `"org"`. Use `"org"` when the user gives a
  booking number like "#1042".

### `bookings_create_request` (write)
Creates a booking in **"Request"** status (pending staff approval). Fires
"booking created" automations, but **takes no payment and holds no inventory**
until staff move it out of Request. Availability is still validated at creation
(fails if items are fully booked). Start/end must be on a working day within
working hours (org timezone) — a violation returns the allowed window.
- `startDate`, `endDate` (required) — ISO 8601 **with a time**
- `items` (required) — `[{ groupId, quantity }]` (groupIds from `inventory_list`)
- `services` — `[{ serviceId }]` (from `services_list`)
- `clientId` **or** `client: { name, lastName, email, phone }` (not both; new
  client needs email or phone)
- `deliveryType` — `"pickup"` (default) | `"delivery"`

Returns `reservationId`, `reservationOrgId`, `totalCost`, `currency`.

### `bookings_add_note` (write)
Adds an internal, staff-only note to a booking (not visible to the customer).
- `id` (required) — the **internal** reservation id (resolve via
  `bookings_get` with `idKind: "org"` if you only have the number)
- `content` (required) — plain text, ≤4000 chars

## Reports

All reports are read-only. Ranges default to UTC; state the range you used.

### `reports_revenue`
Totals + buckets. `groupBy`: `day` | `week` | `month` (time series, zero buckets
filled) or `category` | `status` (sorted). Returns currency, period bounds,
`totals { totalRevenue, bookingCount, avgOrderValue }`, breakdown.
- `dateFrom`, `dateTo` (`YYYY-MM-DD`; default last 30 days)
- `groupBy` (default `month`), `dateField` (`startDate` default | `createdAt` | `endDate`), `excludeCancelled` (default true)

### `reports_bookings_summary`
Operational metrics: `totalBookings`, `totalRevenue`, `avgOrderValue`,
`medianOrderValue`, `cancellationRate`, `completionRate`, `avgLeadTimeDays`,
`avgDurationDays`, counts by status with percentages.
- `dateFrom`, `dateTo` (default last 30 days), `dateField` (default `startDate`)

### `reports_utilization`
Fleet utilization = rentedDays / availableDays. `groupBy`: `overall` |
`itemGroup` | `category`. `sort: "lowest"` surfaces dead stock. Range ≤366 days.
- `dateFrom`, `dateTo` (default last 30 days), `groupBy` (default `itemGroup`), `sort` (default `highest`), `limit` (≤100, default 20)

### `reports_top_items`
Top item groups by `rankBy`: `revenue` (default) | `bookings` | `rentedDays` |
`unitsRented`. Pair with `reports_utilization` for "high revenue, low
utilization" insights.
- `dateFrom`, `dateTo` (default last 30 days), `rankBy`, `limit` (≤100, default 10)

### `reports_top_clients`
Top clients by `rankBy`: `spend` (default) | `bookings`. Returns `clientId`,
name/email/phone, `spend`, `bookingCount`, `avgOrderValue`. Same display name may
appear as separate records — flag duplicates.
- `dateFrom`, `dateTo` (default last 30 days), `rankBy`, `excludeCancelled` (default true), `limit` (≤100, default 10)

### `reports_outstanding`
Accounts receivable: reservations with an unpaid balance.
`totals { totalReservations, reservationsWithBalance, totalBilled, totalPaid,
totalOwed }` + `topByBalance`. `paidAmount` counts only `completed` payments.
- `dateFrom`, `dateTo` (default **last 365 days**), `minBalance` (default 0.01), `limit` (≤200, default 20)

### `reports_overdue`
**Now** snapshot (no date range): bookings whose `end_date` passed but status
isn't Completed/Cancelled. Severity: `critical` ≥14 days, `warning` 4–13,
`info` 0–3.
- `minDaysOverdue` (default 0), `limit` (≤200, default 50)

### `reports_pipeline`
Forward-looking: confirmed bookings starting in the next N days, with revenue.
`totals { upcomingBookings, pipelineRevenue }` + `byBucket` (zeros filled).
Excludes cancelled.
- `horizonDays` (default 30, max 365), `groupBy` (`day` | `week` | `month`, default `week`)
