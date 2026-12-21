# Sanalliset: how the platform is built

[Sanalliset](https://sanalliset.fi) sells personalised engraved jewellery: custom text, handwriting, children's
drawings, paw prints and fingerprints. I co-founded it in 2023 and built the whole platform myself. It has handled
4,100+ orders since then.

The source code is private. This page shows what is in it and why it is built the way it is.

**Contents:** [Why custom](#why-custom-not-shopify) · [Architecture](#architecture) ·
[The storefront](#the-storefront) · [The admin panel](#the-admin-panel) · [Decisions](#decisions) ·
[How I work](#how-i-work) · [About the screenshots](#about-the-screenshots)

## Why custom, not Shopify

Every order is personal. Customers type their own engraving text, pick a font or upload their own file. The price
depends on the engraving, gift bags and discounts. A hosted store would have needed paid add-ons for all of that.
We could not afford them as students, and they still would not have handled our pricing rules. Reviews with photos
and translation would have been one more paid add-on.

The first version (2023) was React, Redux and Firebase. As the shop grew I rewrote it on Next.js App Router. Later I
moved from Firebase to Supabase to get a database schema that is enforced.

## Architecture

Shoppers use the storefront, which runs on Vercel. We run the shop from the admin panel, which runs in Docker on our
own server. Both use the same Supabase database.

```mermaid
flowchart LR
    shopper([Shopper]) --> store
    owner([Shop owner]) --> admin

    subgraph Vercel
        store[Storefront<br/>Next.js App Router]
        cron[Cron jobs]
    end

    subgraph Self-hosted Docker
        admin[Admin panel<br/>Next.js]
    end

    store --> db[(Supabase<br/>Postgres, Storage,<br/>Edge Functions)]
    admin --> db
    cron --> db
    store --> stripe[Stripe]
    stripe -- webhook --> store
    admin --> stripe
    store --> brevo[Brevo email]
    admin --> brevo
    admin --> carriers[Carrier APIs<br/>labels and tracking]
    admin --> printer[Label printer]
    store --> redis[Upstash Redis<br/>rate limits]
    store --> r2[Cloudflare R2<br/>product videos]
    db -- webhooks --> store
```

| | Storefront | Admin panel |
|---|---|---|
| Stack | Next.js 16 App Router, React 19, TypeScript, Mantine, Tailwind CSS, next-intl | Next.js 14, React 18, TypeScript, Tailwind CSS, Radix |
| Size | about 1,350 commits, 314 merged PRs, about 47,000 lines of TS/TSX | 107 commits, about 59,000 lines of TS/TSX, 33 pages |
| Tests | about 535 Vitest cases, 14 Playwright end-to-end tests, CI in GitHub Actions | 283 Jest cases |
| Hosting | Vercel, 5 cron jobs | Docker, 3-stage build |

Shared by both: Supabase Postgres with 70 migrations, 63 tables and row-level security on every table.

## The storefront

### Personalisation

There are 11 engraving types and 7 fonts. The rules for each one (what is valid, how text fits, what can be uploaded)
are pure functions with tests. Customer photos are made smaller in the browser and uploaded straight to Supabase
Storage through a signed URL. That gets around Vercel's 4.5 MB request limit.

<img src="images/storefront-personalisation.png" alt="Product page: colour, engraving side, engraving text in the Corsiva font, symbols, engraving ideas and the font picker" width="380">

### Live engraving preview

A canvas renderer draws the typed text on photos of the real blanks: 2 cuff widths in 3 colours.

- The cuff is treated as an oval seen from the front. Text is laid out in real millimetres along that oval, so
  letters near the sides get narrower, just as they do on the metal. Text is never squeezed to fit. Whatever runs
  past the side goes out of view, as it would on the real cuff.
- Each width is measured from its photos. Letter height and spacing come from the engraver's own machine settings
  for each font, so the preview matches what gets engraved.
- The letters are tinted with the cuff's own colour, so they look cut into the metal, not printed on it.
- The admin uses the same renderer to make the shop's product images. Each image is saved under a hash of its text,
  blank, measurements and renderer version. When any of these change, new images are made.

![Engraving previews: AINA RINNALLASI on a gold 3.5 mm cuff, Elias ja Ella in Corsiva on a silver 6 mm cuff, ALWAYS WITH YOU in Serif on a rose gold cuff](images/storefront-engraving-preview.png)

### Checkout

Embedded Stripe Checkout with Apple Pay, Google Pay and PayPal, and the 5 closest parcel pickup points from two
carriers.

- The server never trusts the cart in the browser. Before payment it prices the whole cart again from the database
  and checks stock.
- Discount codes are checked and applied by our server too (see [Decisions](#decisions)).
- A Stripe webhook creates the order. Stripe can send the same event more than once, so the webhook is idempotent:
  an order is created once per checkout session.

![Checkout: contact details, delivery address, two pickup points to choose from, and the order summary with each piece's engraving](images/storefront-checkout.png)

### Everything else

- **Ordering stock before it arrives.** When a purchase order is on its way, the product page takes preorders and
  shows an estimated ship date.
- **Abandoned checkouts.** When a checkout expires, the shopper gets a reminder email. An hourly cron sends a second
  one with a single-use code. Every email has a one-click unsubscribe.
- **Reviews.** Customers get a review link by email that needs no login. They can add photos. Reviews written in
  another language are machine translated with DeepL. Ratings go into JSON-LD, so search results can show stars.
- **SEO.** A sitemap per domain, hreflang, localised URLs, structured data and a live Google Merchant feed.
- **Cache.** Pages are cached so they load fast. When a product changes, a Supabase webhook tells the storefront
  which pages show it, and only those pages are rebuilt.
- **Speed and accessibility.** Stripe.js, the Supabase client and Sentry are kept out of the JavaScript that loads
  first. Lighthouse accessibility scores 100 on the listing, product and info pages.

![Reviews section: a review with a photo, a review from the Estonian shop shown in Finnish, and a third review](images/storefront-reviews.png)

## The admin panel

It is built around the problems we hit running the shop. The screenshots use made-up customers, orders and stock
(see [About the screenshots](#about-the-screenshots)).

### Orders

Six tabs, from unfulfilled to shipped. Orders update live on every open device through Supabase Realtime. An order's
lines can be edited in place. A failed engraving can be recorded, so the ruined piece leaves stock.

The sidebar shows what to pack next. The pick list counts the blanks to take off the shelf for every order that is
ready to engrave, split into bracelets and necklaces. Below it, the envelope count says how many envelopes of each
size to get out, worked out from each order's pieces and gift bags. Both update live as orders come in.

![Orders list: unfulfilled orders with their engraving text, colour, chain and discount code. Bottom left: the envelope count and the pick list](images/admin-orders.png)

<img src="images/admin-order.png" alt="One order: customer, address, pickup point, and each line's engraving text, font, chain and stock status" width="620">

### Shipping labels

Labels are created through the carriers' APIs and sent straight to the label printer, one at a time or in a batch.
Warnings flag phone numbers and email domains that look mistyped, so we can ask the customer before the parcel
ships. Parcels are tracked live.

### Stock and purchasing

This replaced a stock spreadsheet that nobody kept up to date, and we kept running out.

- Each stock item shows what is on the shelf, what paid orders have promised, what is on its way, and a risk level
  with a date to reorder by.
- A purchase order records what the goods cost and any extra costs, such as freight. Those costs are shared over the
  lines by value, so each item gets its real landed cost.
- Every stock write goes through one Postgres function. It locks the rows and checks that the stock has not changed
  since the screen read it. If it has, the write is refused and worked out again. So two open tabs can't both pack
  the same order.
- About 140 tests cover the stock logic.

![Stock screen with made-up numbers: one item out of stock, two critical, one at risk, each with an order-by date](images/admin-stock.png)

![A received purchase order: ordered, unit price, landed cost and received, with freight and insurance below](images/admin-purchase-order.png)

### Catalogue

A product editor in Finnish, Estonian and English. DeepL translates, and every machine translation waits in a review
queue until a person has read it. The catalogue also has price ladders, sale events and multi-buy deals.

![Product editor: title, copy per language with ET and EN waiting for review, and the translate button](images/admin-product-editor.png)

<img src="images/admin-copy-review.png" alt="Copy review queue: each machine translation next to its Finnish original" width="600">

### Demo mode

Demo mode hides names, addresses, emails and money at the data layer and refuses writes, so the admin can be
screen-recorded safely.

## Decisions

I write an ADR when a decision is made, with the options we turned down. Some of them:

**The storefront reads tier prices directly.** Prices come from the price tier and market when a product loads. They
are not copied onto every variant, so a missed copy can never charge the wrong market's price.

**A recovered checkout keeps its original prices.** Recovery copies the expired session instead of pricing it again,
so the shopper pays what the email showed. The cost: a recovered order can charge a sale price that has ended, or
sell a piece that has since run out. We revisit this if oversold recovered orders appear.
*Turned down:* pricing it again from a saved cart. It always charges today's price, but it repeats the checkout's
pricing logic and fails when no saved cart exists.

**Discount codes are applied by our server, not Stripe.** Every cart line is its own Stripe product, so a Stripe
coupon can't skip the sale lines. Our server checks the code and prices the lines again. Because Stripe no longer
applies codes, we count code uses ourselves.
*Turned down:* one fixed Stripe product per catalogue item. Every line would lose its own name, images and details,
and every coupon would have to be made again whenever a sale starts.

**Email templates live in git.** The email provider keeps no history of a template. In git every copy fix is a diff
that can be reviewed, and a script pushes the file to the provider.
*Turned down:* editing in the provider's own editor. No history, and its look did not match our newsletters.

**Stock leaves at packing, not at payment.** A paid order only promises its stock. The count drops when the order is
packed, so the number on screen matches the shelf and can be checked by counting.
*Turned down:* one counter that drops at payment. Simpler, but the reorder signals need to know what is promised
separately from what is on the shelf.

**Piece cost comes from landed average cost.** Each stock item keeps a moving average of what was really paid,
freight and other costs included. That makes the margin per product real, not a hand-typed figure.
*Turned down:* keeping the hand-typed cost. It drifts away from what suppliers charge without anyone noticing.

**The forecast is last year's coming 90 days times shop growth.** Most items sell a few times a month, so a 30-day
rate often showed nothing and could not see a season coming.
*Turned down:* growth per item. At our volumes an item that sells 2 and then 3 would read as +50%. One growth figure
for the whole shop avoids that.

**A watchdog reads the database's own logs.** A refused stock write once kept retrying inside the database for two
days, about 180,000 errors, and Sentry saw none of it, because no error ever reached the app. The cause was the error
code: PostgREST retries that code forever. I changed the code, and added a cron that reads the Postgres logs every 15
minutes. It emails on a new error, a flood of a known one, or a query hung for over a minute.
*Turned down:* Supabase log drains. They are a paid add-on for what one cron route can do.

## How I work

I use Claude Code as an assistant and keep what the project knows in the repo:

- `CLAUDE.md` with working rules: state assumptions, make the smallest change, and turn each task into something that
  can be checked, such as a test that reproduces a bug.
- `CONTEXT.md`, a glossary of the shop's own terms (Market, Price Tier, Line Price, Multi-buy deal) that the agent
  reads before touching code.
- ADRs, as above.
- GitHub Issues as plans. A map issue holds the problem, the facts found in the code and the decisions. Each child
  ticket has its scope and how to check it.

The agent questions the plan before anything is built, and I review the tests it writes before I trust them.

## About the screenshots

The storefront screenshots come from its Storybook, with test data. The admin screenshots come from a local copy of
the database: the real public catalogue, with made-up customers, orders, stock, suppliers and costs. A script builds
that copy, so the screenshots can be taken again at any time.
