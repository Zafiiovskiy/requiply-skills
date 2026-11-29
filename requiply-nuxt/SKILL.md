---
name: requiply-nuxt
description: >-
  Builds rental business websites with Nuxt on Requiply using the @requiply/nuxt
  module. Use whenever a Nuxt (or Vue/Nuxt-based) site has to show a rental
  catalog, product pages, availability for dates, prices, a booking cart or
  checkout, or read Requiply data on the server (bookings, clients, reports), and
  whenever someone asks to style, translate or rebuild the Requiply booking
  widgets in their own design. Covers setup and API keys, which component or
  composable fits which page, server rendering for SEO, the headless
  <RequiplyProduct>, theming (tokens, wording, CSS parts), server routes with the
  secret key, and how to verify the result.
---

# Requiply websites with Nuxt

Requiply is rental and booking software. A rental business keeps its products
(item groups), stock, prices, working hours and bookings in Requiply; its website
shows the catalog and sends visitors to check out in the Requiply **booking
portal** (`portal.requiply.com/<org>` or the business's own domain). The
`@requiply/nuxt` module gives a Nuxt site three things:

1. **Booking widgets** as components (`<RequiplyBookButton>`, `<RequiplyProductCard>`,
   `<RequiplyDatePicker>`, a cart). They show live prices and availability for the
   visitor's dates and hand the cart to the portal at checkout.
2. **The Requiply API** through `useRequiply()` (publishable key, pages and SSR) and
   `useRequiplyServer(event)` (secret key, `server/` only).
3. **Your own UI** on top of the widgets: `useRequiplyEmbed()` for the cart,
   `<RequiplyProduct>` / `useRequiplyProduct()` for products in your own markup,
   and theme tokens, wording, CSS parts and injected CSS to restyle the widgets.

Full API, every prop, option, token and part: [reference.md](reference.md).

## Golden rules

1. **Two keys, two places.** The publishable key (`rq_pk_...`) is public and goes in
   `NUXT_PUBLIC_REQUIPLY_PUBLISHABLE_KEY`; use it through `useRequiply()` anywhere.
   The secret key (`rq_sk_...`) goes only in `NUXT_REQUIPLY_SECRET_KEY` and is used
   only through `useRequiplyServer(event)` inside `server/`. Never put a secret key
   in `runtimeConfig.public`, `nuxt.config` committed to git, or client code. Never
   return raw secret-key results: pick the fields the page needs, and put your own
   auth in front of any route that uses the secret key, because it acts as the
   whole business.
2. **Widgets need only `org`.** `requiply.org` is the end of the booking page
   address (`portal.requiply.com/my-rental` gives `my-rental`). Keys are only for
   the API. Do not ask for keys a page does not use.
3. **Products are named by slug.** `<RequiplyBookButton item="...">` and friends take
   the product **slug**. API results carry `slug` (typed `string | null`; it is set
   for every product, so `item.slug ?? item.id` satisfies TypeScript, and
   `<RequiplyProduct>` accepts either). Look one product up with
   `inventory.list({ slugs: [slug] })`. Category filters take category **ids**.
4. **Checkout happens in the portal.** The cart (widgets or `useRequiplyEmbed()`)
   ends in `checkout()`, which opens the portal with the cart. Do not rebuild
   payment or checkout. Only build a custom booking form when explicitly asked,
   and then send it with `bookings.create({ ..., asRequest: true })` and handle
   `success: false` (see reference).
5. **Server-render content, hydrate live state.** Fetch names, descriptions and
   prices with `useAsyncData(() => useRequiply()...)` or `<RequiplyProduct>` so
   crawlers see them. Live values (availability for dates, formatted price, cart
   contents) exist only after the widgets load: gate them on `ready` and render a
   neutral fallback first, or you get hydration mismatches.
6. **Restyle with the lightest tool that works**: theme tokens, then `messages`,
   then CSS parts / `embed.css`, then `<RequiplyProduct>` for fully custom markup.
   Page CSS cannot reach inside the widgets by class (they render in a shadow
   root); use `::part()` instead.
7. **Cards in a row line up.** Images, names, prices and buttons sit on the same
   level across a grid whatever the name length, photo size or state; a ragged
   grid reads as unfinished. The built-in widgets do this already; your own cards
   must too (see "Product card in your own design"): a fixed image box, a fixed
   two-line name, a status line that keeps its height when empty, the footer at the
   bottom, and one size for the button and the quantity stepper. Put no grey fill
   behind product photos (most are shot on white, and `object-fit: contain` then
   shows bars); keep a fill only for the no-photo placeholder.
8. **Use the module's APIs, not internals.** Do not call
   `/api/portal/...` endpoints, read `window.RequiplyEmbed`, or wrap the
   components in `<ClientOnly>` (that throws away their server-rendered
   fallback). `useRequiplyEmbed().whenReady()` is the escape hatch.

## Setup

```bash
npx nuxt module add @requiply/nuxt
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@requiply/nuxt'],
  requiply: {
    org: 'my-rental',
    // embed: { theme, messages, css, floatingCart, ... } (see reference)
  },
})
```

```bash
# .env (keys from Requiply: Settings > API keys, admins only)
NUXT_PUBLIC_REQUIPLY_PUBLISHABLE_KEY=rq_pk_...
NUXT_REQUIPLY_SECRET_KEY=rq_sk_...
```

Products' slugs are also listed in Requiply under Settings > Integrations > Website
embed ("Find a product slug").

## Which tool for which page

| Need | Use |
| --- | --- |
| "Book" control on a page you designed | `<RequiplyBookButton item="slug">` |
| Ready-made card / grid with search | `<RequiplyProductCard item>`, `<RequiplyProductList category limit show-search>` |
| Dates field in a hero or header | `<RequiplyDatePicker>` (fills its container's width; wrap it to size it) |
| Cart in the header | `<RequiplyCartButton>`, or your own button with `useRequiplyEmbed()` (`count`, `openCart`) |
| Product card or page in your own markup | `<RequiplyProduct item v-slot="{ product, price, available, inCart, add }">` |
| Product page `/products/[slug]` with SEO | `useAsyncData` + `useRequiply().inventory.list({ slugs })`, `useSeoMeta`, 404 when missing |
| Catalog page with your own filters | `useRequiply().inventory.list({ category, search, limit, cursor })` + `<RequiplyProduct>` per item |
| Categories menu | `useRequiply().categories.list()` (tree via `parentId`) |
| Price for dates before adding | `useRequiply().pricing.quote({ startDate, endDate, items })` |
| Owner dashboard, reports, booking lists | server route with `useRequiplyServer(event)` |
| "Call us" / sign-in links | `<RequiplyCallButton>`, `<RequiplyAccountLinks>` |

## Recipes

### Product page by slug (SSR + SEO + widget)

```vue
<!-- app/pages/products/[slug].vue -->
<script setup lang="ts">
const route = useRoute()
const slug = computed(() => String(route.params.slug))
const requiply = useRequiply()

// The list finds the product by slug; the details call adds description, images and category.
const { data: product } = await useAsyncData(
  () => `product-${slug.value}`,
  async () => {
    const found = (await requiply.inventory.list({ slugs: [slug.value] })).items[0]
    return found ? (await requiply.inventory.getGroup(found.id)).itemGroup : null
  },
)
if (!product.value) throw createError({ statusCode: 404, statusMessage: 'Product not found', fatal: true })

const image = computed(() => product.value?.images.find(i => i.isDefault)?.url ?? product.value?.images[0]?.url)
// Descriptions are multi-line plain text and can be long: one line, about 160 characters.
const summary = computed(() => {
  const text = product.value?.description?.replace(/\s+/g, ' ').trim()
  if (!text) return `${product.value?.name}: rent online, check availability for your dates.`
  return text.length > 160 ? `${text.slice(0, 157).trimEnd()}…` : text
})
useSeoMeta({
  title: () => product.value?.name,
  description: () => summary.value,
  ogDescription: () => summary.value,
  ogImage: () => image.value,
})
</script>

<template>
  <article>
    <h1>{{ product?.name }}</h1>
    <img v-if="image" :src="image" :alt="product?.name">
    <p v-if="product?.description" style="white-space: pre-line">{{ product.description }}</p>
    <RequiplyBookButton :item="slug">
      <!-- server-rendered fallback, covered by the widget once it loads -->
      <p>{{ product?.basePrice }} {{ product?.currency }} / {{ product?.priceType }}</p>
    </RequiplyBookButton>
    <RequiplyPriceTiers :item="slug" />
  </article>
</template>
```

### Header cart badge

```vue
<script setup lang="ts">
const { ready, count, openCart } = useRequiplyEmbed()
</script>
<template>
  <button type="button" :disabled="!ready" @click="openCart">Cart <span>{{ count }}</span></button>
</template>
```

`count` is 0 on the server and fills in right after hydration. With your own cart
button, set `embed: { floatingCart: false }` unless you want both.

### Product card in your own design

```vue
<script setup lang="ts">
// The list says which products to show (and gives `currency` for the fallback price).
// The <RequiplyProduct> of one page then read the catalog together, in one request.
const { data } = await useAsyncData('shop', () => useRequiply().inventory.list({ limit: 8 }))
const items = computed(() => data.value?.items ?? [])
</script>

<template>
<div class="grid">
  <RequiplyProduct
    v-for="item in items"
    :key="item.id"
    v-slot="{ product, ready, price, hasDates, available, soldOut, inCart, add, setQuantity }"
    :item="item.slug ?? item.id"
  >
    <article v-if="product" class="card">
      <!-- the box keeps its size without a photo or with an odd-sized one -->
      <div class="card__img"><img v-if="product.imageUrl" :src="product.imageUrl" :alt="product.name"></div>
      <h3 class="card__name" :title="product.name">{{ product.name }}</h3>
      <div class="card__foot">
        <!-- price is null until ready: fall back to the number and the list's currency -->
        <p>{{ price ?? `${product.price} ${item.currency}` }} / {{ product.priceType }}</p>
        <!-- always rendered, so cards keep one height whatever their state -->
        <p class="card__status">{{ ready && hasDates && available !== null ? `${available} free for your dates` : '\u00a0' }}</p>
        <div v-if="inCart" class="card__action card__qty">
          <button @click="setQuantity(inCart - 1)">−</button><span>{{ inCart }}</span>
          <button :disabled="available !== null && inCart >= available" @click="setQuantity(inCart + 1)">+</button>
        </div>
        <button v-else class="card__action" :disabled="!ready || soldOut" @click="add()">Rent</button>
      </div>
    </article>
  </RequiplyProduct>
</div>
</template>
```

```css
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 16px; }
.card { box-sizing: border-box; height: 100%; display: flex; flex-direction: column; gap: 8px; }
/* overflow: hidden stops a large photo from stretching the 4:3 box; no grey fill behind photos */
.card__img { aspect-ratio: 4 / 3; overflow: hidden; }
.card__img img { display: block; width: 100%; height: 100%; object-fit: contain; }
/* a fixed two-line height, not min-height: grids size rows by the unclamped text */
.card__name { margin: 0; line-height: 1.3; height: calc(2 * 1.3em); display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.card__foot { margin-top: auto; display: flex; flex-direction: column; gap: 6px; }
.card__status { margin: 0; min-height: 1.4em; font-size: 13px; }
/* the button and the stepper share one size, so adding a product moves nothing */
.card__action { box-sizing: border-box; height: 42px; width: 100%; }
.card__qty { display: grid; grid-template-columns: 42px 1fr 42px; align-items: center; text-align: center; }
```

Many `<RequiplyProduct>` on one page load in one request. `add()` behaves like
"Add to booking": it may open the date picker first (organizations can require
dates first), then the cart.

### Server route with the secret key

```ts
// server/api/owner/summary.get.ts
export default defineEventHandler(async (event) => {
  await requireOwner(event) // your own auth helper: the secret key acts as the whole business
  // Reports take dateFrom/dateTo as YYYY-MM-DD in the org's time zone; the default is the last 30 days.
  const report = await useRequiplyServer(event).reports.revenue({ groupBy: 'month' })
  // Money is in major units of report.currency (83041 means 83 041 UAH), never cents.
  return { revenue: report.totals.totalRevenue, bookings: report.totals.bookingCount, currency: report.currency }
})
```

### Matching the site's design

```ts
requiply: {
  org: 'my-rental',
  embed: {
    theme: { primary: '#1f6f5c', font: 'inherit', radiusControl: '4px', controlHeight: '46px', surface: '#fff' },
    messages: { add: 'Rent it', uk: { add: 'Орендувати' } },
    css: '.rq-btn { text-transform: uppercase; letter-spacing: .04em; }',
  },
}
```

```css
/* page or scoped component CSS: parts are the rq- classes without the prefix */
.requiply-button::part(btn) { border-radius: 0; }
.requiply-button::part(price__amount) { color: var(--brand); }
[data-requiply="cart"]::part(drawer) { width: 480px; }
.dark { --rq-surface: #111827; --rq-text: #f3f4f6; --rq-border: rgba(255,255,255,.12); }
```

Read the site's existing design tokens (Tailwind config, CSS variables) and map
them onto `theme` rather than inventing colors.

## Gotchas

- **Hydration**: never render `ready`-dependent values (price string, availability,
  `inCart`) without a fallback that matches the server. `cart` and `count` are
  already safe.
- **Language**: widgets follow `embed.locale`, else `<html lang>`, else the
  organization's language, read once at page load. With `@nuxtjs/i18n`, set
  `<html lang>` (`useLocaleHead`) and reload on language switch, or set `embed.locale`.
- **Dates** are ISO date-times in the organization's time zone and must fall in
  working hours for bookings. Availability numbers are only meaningful after the
  visitor picks dates (`hasDates`).
- **Changing a prop** (another product on the same page component) swaps the widget
  automatically; no `:key` needed.
- **`<RequiplyAccountLinks>`** renders where you place it; the WordPress plugin's
  "mount into menu" trick does not apply.
- **Hidden products** (hidden from clients in Requiply) never reach a publishable key
  or the widgets: `addToCart` returns false, `<RequiplyProduct>` gives `product: null`.
- **Errors** are `RequiplyError` with `status`, `reason` and `data`. A refused
  booking is not an error: `bookings.create` resolves `{ success: false, reason }`.
- **CSP**: allow scripts from the portal origin (`portal.requiply.com` or the
  business's domain) and fetch to `api.requiply.com`.

## Verify before you say it works

1. Start the dev server (`npx nuxi dev`). Read each page's server HTML (`curl`):
   product names and prices are in it, and `rq_sk_` appears nowhere.
2. Run the project's type check (`npx nuxi typecheck` or `vue-tsc --noEmit`).
3. In a browser: no hydration warnings in the console, and widgets mounted
   (`document.querySelectorAll('[data-rq-mounted]').length` > 0).
4. Grids line up: across a row, the `top` of every card's image, name, price and
   button is the same (`getBoundingClientRect()`), also after adding a product
   and after picking dates, and cards fill their cell.
5. Click through: add a product, the cart badge updates, `checkout()` (or the
   cart's checkout button) asks for dates or opens the portal.

Without a browser, do 1 and 2 and say which checks you could not run.
