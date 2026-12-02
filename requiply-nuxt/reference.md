# @requiply/nuxt reference

## Module options (`requiply` in `nuxt.config`)

| Option | Env variable | Default | What it is |
| --- | --- | --- | --- |
| `org` | `NUXT_PUBLIC_REQUIPLY_ORG` | | Booking page code (`portal.requiply.com/<org>`). Needed by the widgets. |
| `publishableKey` | `NUXT_PUBLIC_REQUIPLY_PUBLISHABLE_KEY` | | `rq_pk_...`, public, for `useRequiply()`. |
| `secretKey` | `NUXT_REQUIPLY_SECRET_KEY` | | `rq_sk_...`, private runtime config, for `useRequiplyServer()`. Prefer the env variable. |
| `apiUrl` | `NUXT_PUBLIC_REQUIPLY_API_URL` | `https://api.requiply.com` | |
| `portalUrl` | `NUXT_PUBLIC_REQUIPLY_PORTAL_URL` | `https://portal.requiply.com` | Where the widget runtime loads from. |
| `embed` | | `true` | `false` turns the widgets off (API-only site), or an options object below. |
| `components` | | `true` | Registers the `<Requiply*>` components. |

A secret key in `publishableKey` (or its env variable) stops the build and every render.

### `embed` options

| Option | Values | Default |
| --- | --- | --- |
| `locale` | `en`, `uk`, `es`, `pl` | `<html lang>`, then the organization's language |
| `color` | hex | booking page color (same as `theme.primary`) |
| `corners` | `sharp`, `soft`, `rounded` | booking page setting |
| `floatingCart` | boolean | `true`; off by itself on pages with `<RequiplyCartButton>` |
| `cartPosition` | `right`, `left` | `right` |
| `currencyDisplay` | `symbol`, `code` | `symbol` |
| `startFrom` | `items`, `dates` | organization setting |
| `returnUrl` | URL | the page booked from |
| `siteUrl` | URL | site origin (the portal logo leads back there) |
| `phones` | `['+380...']` or `[{ number, label }]` | organization phone |
| `callButton` | `off`, `icon`, `label` | `off` |
| `callFloating` | `off`, `mobile`, `all` | `off` |
| `callNote` | text | |
| `callHours` | boolean | `true` |
| `cartIcon` | `cart`, `calendar`, `truck`, `none` | `calendar` |
| `buttonIcon` | `cart`, `calendar`, `truck`, `plus`, `none` | `plus` |
| `iconStyle` | `outline`, `filled` | `outline` |
| `theme` | tokens, see below | |
| `messages` | texts, see below | |
| `css` | CSS text injected into every widget | |
| `scriptUrl` | URL | `<portalUrl>/embed/v1/requiply-embed.js` |

## Components

All render a placeholder the widget runtime fills (in a shadow root). The default
slot is server-rendered fallback, hidden once the widget mounts.

| Component | Props | Notes |
| --- | --- | --- |
| `<RequiplyBookButton>` | `item` (slug, required), `call` (`boolean` or `off`/`icon`/`label`) | Price, quantity, availability, "Add to booking". |
| `<RequiplyProductCard>` | `item` | Photo, name, price, button. |
| `<RequiplyProductList>` | `category` (id), `limit`, `search`, `showSearch`, `kind` (`rental`/`sale`/`all`) | Grid of cards. |
| `<RequiplyPriceTiers>` | `item` | Price per rental length. |
| `<RequiplyBundle>` | `bundle` (bundle id) | Kit card. |
| `<RequiplyDatePicker>` | | Rental period field and picker. |
| `<RequiplyCartButton>` | `label` | Hides the floating cart. |
| `<RequiplyPortalButton>` | `label`, `ghost` | Checkout with the cart, or the booking page. |
| `<RequiplyAccountLinks>` | `loginLabel`, `registerLabel`, `hideRegister`, `showName` | Portal sign-in, register, or the customer's initials. |
| `<RequiplyCallButton>` | `label`, `iconOnly` | Opens the call window. |
| `<RequiplyProduct>` | `item` (slug or id) | Headless: renders only its slot with the `useRequiplyProduct()` values unwrapped. |

## Composables

### `useRequiply()` (pages, components, SSR)

The `@requiply/api-sdk` client with the publishable key. Throws if no key is set.
Use inside `useAsyncData` for server rendering.

### `useRequiplyServer(event?)` (`server/` only, auto-imported)

The client with the secret key. Throws if no key or not an `rq_sk_` key. Works on Nitro 2 and on Nitro v3 / Nuxt 5 (from 0.1.1, through `nuxt/server`); in a Nitro v3 or Nuxt 5 server route, import `defineEventHandler` from `nuxt/server`.
`RequiplyError` is auto-imported in `server/` too.

### `useRequiplyEmbed()`

| Field | Type | Notes |
| --- | --- | --- |
| `ready` | `Ref<boolean>` | True after hydration once the widgets loaded. |
| `cart` | `Ref<RequiplyCart>` | `items[{ groupId, quantity }]`, `bundles[{ bundleId, quantity, choices? }]`, `saleLines[{ saleItemId, quantity }]`, `serviceIds`, `startDate`, `endDate`, `count`. Empty on the server. |
| `count` | `ComputedRef<number>` | Units in the cart. |
| `addToCart(slugOrId, qty?)` | `Promise<boolean>` | Like "Add to booking"; may ask for dates first, then opens the cart. False if unknown or hidden. |
| `setQuantity(groupId, n)`, `remove(groupId)`, `clear()` | | 0 removes. |
| `setDates(start, end)` | | ISO date-times in the org time zone, or nulls. |
| `openCart()`, `openDatePicker()`, `openCall()` | | |
| `checkout()` | `Promise<void>` | Portal checkout with the cart (asks for dates if missing), or the booking page when empty. |
| `whenReady()` | `Promise<runtime>` | Escape hatch to the widget runtime. |
| `rescan()` | | Mount placeholders inserted by hand (`v-html`). |

### `useRequiplyProduct(item)`

`item` is a slug or id (string, ref or getter). All `useRequiplyProduct()` and
`<RequiplyProduct>` of one page render read the catalog in one request (per 100
products), on the server and in the browser, so pairing `inventory.list` (which
products to show) with a `<RequiplyProduct>` per item costs two requests, not
one per card. The catalog item has no currency: take it from the list item or use
the formatted `price` once `ready`.

| Field | Type | Notes |
| --- | --- | --- |
| `product` | `ComputedRef<RequiplyProduct \| null>` | Server-rendered from the public catalog, live copy after `ready`. Null if unknown or hidden. |
| `pending` | `Ref<boolean>` | Server read running. |
| `ready` | `Ref<boolean>` | Live values below are null/0 until true. |
| `price` | `ComputedRef<string \| null>` | Base price formatted in the org currency and widget language. |
| `hasDates` | `ComputedRef<boolean>` | |
| `available` | `ComputedRef<number \| null>` | Units free for the dates (stock for sale products, all units before dates); null when unknown or unlimited. |
| `soldOut` | `ComputedRef<boolean>` | Dates chosen and none free. |
| `inCart` | `ComputedRef<number>` | Units in the cart. |
| `add(qty?)`, `setQuantity(n)`, `remove()` | | |

`RequiplyProduct`: `id`, `name`, `sku`, `slug`, `kind` (`rental`/`sale`), `price`,
`priceType` (`day`/`hour`/`month`/`quote`), `depositAmount`, `description`,
`categoryId`, `categoryName`, `imageUrl`, `images`, `totalQuantity`,
`availableQuantity`, `unlimited` (partner product with no cap: do not show counts),
`pricingTiers[{ fromUnit, toUnit, amount }]` (`amount` = percent of base price),
`properties[{ key, name, type, value }]`.

Types: `import type { RequiplyProduct, RequiplyCart, InventoryItem, ... } from '#requiply'`.

## Theme tokens (`embed.theme`, or `--rq-*` in your CSS)

`theme.surface` becomes `--rq-surface` on `:root`. Variables you set in your own
CSS (any selector) win over the booking page settings too.

| Token | Default | Used for |
| --- | --- | --- |
| `primary` | booking page color | Buttons, selected states. A hex value derives `onPrimary`, `link` and the `--rq-brand-100..900` shades when those are not set. |
| `onPrimary` | white or dark, by contrast | Text on primary. |
| `link` | primary or a darker shade | Links, outlined buttons. |
| `font` | page body font | |
| `fontSize` | `14px` | |
| `text` | `#1f2933` (dialogs `#1d1d1b`) | |
| `surface` | `#fff` | Cards, fields, steppers, cart drawer, dialogs. |
| `mutedBg` | `#f3f4f6` | Image placeholders, call hours box. |
| `border` | `rgba(0,0,0,.08)` | Card borders, dividers. |
| `inputBorder` | `rgba(0,0,0,.14)` | Fields, steppers. |
| `controlHeight` | `42px` | Buttons, fields, steppers. |
| `radiusCard`, `radiusControl`, `radiusPill`, `radiusImage` | booking page corner style | |
| `success`, `successBg` | `#1b7f4b`, `#e8f5ee` | Available, savings, "in booking" badge. |
| `danger` | `#b42318` | Unavailable, errors, booked days. |
| `range`, `rangeSoft`, `onRange` | `#4ade80`, translucent green, white | Chosen days and times in the date picker. |
| `overlay` | dark translucent | Backdrop behind the cart and dialogs. |

## CSS parts

Every widget element with an `rq-` class is a part of the same name without the
prefix: `.requiply-card::part(card__name)`. Parts cannot select descendants or
`:hover` of inner elements combined with other parts; use `embed.css` (which can
use the `rq-` classes directly) for that.

Main parts: `btn`, `btn--ghost`, `btn--text`, `btn--call`, `stepper`, `price`,
`price__amount`, `price__unit`, `deposit`, `stock`, `stock--ok`, `stock--none`,
`badge`, `card`, `card__img`, `card__name`, `grid`, `list__search`, `period`,
`period__value`, `tiers`, `tiers__table`, `account__link`, `account__register`,
`avatar`, `tag`. Cart and dialogs: `fab`, `drawer`, `drawer__head`, `drawer__body`,
`drawer__foot`, `line`, `line__name`, `line__total`, `services`, `totals`,
`totals__row--total`, `overlay`, `modal`, `modal__title`, `cal`, `day`,
`day--edge`, `pill`, `pill--on`, `callfab`, `call__phone`.

Global widgets live on hosts marked `[data-requiply="cart"]`, `"datepicker"`,
`"call"` and `"kit"` at the end of `<body>`:
`[data-requiply="cart"]::part(drawer) { ... }`.

## Messages (`embed.messages`)

`{ key: 'text' }` for every language, `{ uk: { key: 'text' } }` for one (wins).
`{n}`, `{time}`, `{amount}`, `{duration}`, `{percent}`, `{items}`, `{item}`,
`{price}`, `{unit}` are placeholders kept from the original. Unknown keys are ignored.

| Key | English default |
| --- | --- |
| `add` | Add to booking |
| `buy` | Buy |
| `inCart` | In your booking |
| `checkAvailability` | Check availability |
| `chooseDates` | Choose dates |
| `chooseDatesHint` | Choose dates to see availability |
| `datesFirstHint` | Pick your dates first, then add products. |
| `availableCount` | {n} available |
| `unavailable` | Not available for these dates |
| `pickup` / `return` | Pickup / Return |
| `apply` / `clearDates` | Apply / Clear dates |
| `cartTitle` / `orderTitle` | Your booking / Your order |
| `cartEmpty` | Nothing added yet. Pick a product and press "Add to booking". |
| `checkout` | Continue to checkout |
| `continueShopping` | Continue browsing |
| `subtotal`, `services`, `discount`, `deposit`, `total` | Subtotal, Additional services, Discount, Deposit, Total |
| `openCart` | Open your booking |
| `bookOnline` | Book online |
| `openPortal` | Open the booking page |
| `search` / `noProducts` | Search products / No products found. |
| `perDay`, `perHour`, `perMonth` | per day, per hour, per month |
| `onRequest` | Price on request |
| `forSale`, `inStock`, `outOfStock`, `onlyInStock` | For sale, In stock: {n}, Out of stock, Only {n} in stock |
| `tiersTitle` / `tiersHint` | Longer bookings cost less / The rate per unit drops as the booking gets longer. |
| `call`, `callUs`, `callTap`, `workingHours` | Call, Call us, Tap a number to call., Working hours |
| `login`, `register`, `myAccount` | Sign in, Register, My account |
| `kitTag`, `kitAdd`, `kitBuild`, `kitIncludes` | Bundle, Add bundle, Build your kit, Includes: {items} |

The runtime source (`embed/src/i18n.ts` in the portal) has about 110 keys; the
table lists the ones sites change.

## API keys: what each can do

| Resource | Publishable and secret | Secret only |
| --- | --- | --- |
| `org` | `info()` | `summary()` |
| `categories`, `services` | `list()` | |
| `inventory` | `list()` (filters `category`, `search`, `ids`, `slugs`, `startDate`+`endDate` for availability, `limit` 1-100, `cursor`), `getGroup()` | `updateGroup()`, `updateUnit()`, `status()` |
| `bundles` | `list()`, `get()` | |
| `availability` | `calendar()`, `items()` | |
| `pricing` | `quote()` | |
| `bookings` | `create()` | `list()`, `get()`, `addNote()` |
| `clients` | | `lookup()`, `create()` |
| `saleItems` | `list()`, `get()` | |
| `sales` | `create()` | `list()`, `get()` |
| `reports` | | `revenue()`, `bookingsSummary()`, `utilization()`, `topItems()`, `topClients()`, `outstanding()`, `overdue()`, `pipeline()`, `profit()`, `itemPerformance()` |

A secret-only call with a publishable key answers 403. Products and services hidden
from clients never reach a publishable key.

**Money** is always in major units of the response's `currency` (`83041` is 83 041
UAH), never cents. **Dates** for reports are `YYYY-MM-DD` in the organization's time
zone; booking, quote and availability dates are ISO date-times there
(`2026-07-01T09:00`).

### Common parameters

| Method | Parameters |
| --- | --- |
| `inventory.list` | `category` (id, includes subcategories), `search`, `ids`, `slugs` (string or array, up to 1000), `startDate` + `endDate` (adds availability), `limit` (1-100, default 25), `cursor` (from `nextCursor`) |
| `pricing.quote` | `startDate`, `endDate`, `items[{ groupId, quantity }]`, `bundles?`, `services?` |
| `reports.revenue` | `dateFrom`, `dateTo` (default: last 30 days), `dateField` (`endDate` default, `startDate`, `createdAt`), `groupBy` (`month` default, `day`, `week`, `category`, `status`), `excludeCancelled` (default true) |
| `reports.bookingsSummary` | `dateFrom`, `dateTo`, `dateField` |
| `reports.utilization` | `dateFrom`, `dateTo`, `groupBy` (`overall`, `itemGroup`, `category`), `sort` (`highest`, `lowest`), `limit` |
| `reports.topItems` | `dateFrom`, `dateTo`, `rankBy` (`revenue`, `bookings`, `rentedDays`, `unitsRented`), `limit` |
| `reports.topClients` | `dateFrom`, `dateTo`, `rankBy`, `excludeCancelled`, `limit` |
| `reports.outstanding` | `dateFrom`, `dateTo`, `minBalance`, `limit` |
| `reports.overdue` | `limit`, `minDaysOverdue` |
| `reports.pipeline` | `horizonDays`, `groupBy` (`day`, `week`, `month`) |
| `reports.profit` | `dateFrom`, `dateTo`, `rankBy`, `limit`, `itemGroupId` |
| `reports.itemPerformance` | `itemGroupId` (required), `dateFrom`, `dateTo` |

`reports.revenue()` answers `{ currency, dateFrom, dateTo, timeZone, totals: { totalRevenue, bookingCount, avgOrderValue, standaloneSalesRevenue, standaloneSalesCount }, ... }`.

## Booking requests from your own form

Prefer the cart and portal checkout. When a custom form is required:

```ts
const result = await useRequiply().bookings.create({
  startDate: '2026-07-01T09:00',   // org time zone, inside working hours
  endDate: '2026-07-03T18:00',
  items: [{ groupId: product.id, quantity: 1 }],
  deliveryType: 'pickup',
  asRequest: true,                 // publishable keys: staff approve it; no paymentType needed
  client: { name, email, phone },
})
if (!result.success) {
  // result.reason: 'unavailable' (result.unavailableGroups), 'working_hours' or 'minimum_duration'
}
```

A request does not hold stock until staff approve it; say so in the confirmation.

## Errors

`RequiplyError` has `status`, `reason`, `data`, `details` and `retryAfter`
(seconds, on 429). Reasons: `request_only`, `out_of_stock`, `selling_disabled`,
`feature_disabled`, `invalid_lines`, `invalid_payment`,
`payment_method_unavailable`, `client_email_required`, `duplicate_line`,
`sale_item_not_found`, `sale_item_archived`, `sale_not_found`, `sale_cancelled`,
`sale_on_booking`, `not_found`, `stale`, `client_contact_required`,
`client_fields_required`, `invalid_client_field`, `invalid_client_email`,
`invalid_client_phone`, `invalid_custom_field`, `custom_fields_required`,
`invalid_inventory_edit`, `record_not_found`.
