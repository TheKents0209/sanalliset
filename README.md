# Sanalliset: how the platform is built

[Sanalliset](https://sanalliset.fi) sells personalised engraved jewellery: custom text, handwriting, children's
drawings, paw prints and fingerprints. I co-founded it in 2023 and built the whole platform myself. It has handled
4,100+ orders since then.

The source code is private. This page shows what is in it and why it is built the way it is.

## Why custom, not Shopify

Every order is personal. Customers type their own engraving text, choose a font or upload their own file, and the
price depends on the engraving, gift bags and discounts. A hosted store would have needed paid add-ons for all of
that, which we could not afford as students, and still would not have handled our pricing rules.

The first version was React, Redux and Firebase (2023). As the shop grew I rewrote it on Next.js App Router, then
moved from Firebase to Supabase to get an enforced database schema.

## Architecture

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

## Screenshots

Rendered from the storefront's Storybook with test data.

**Live engraving preview.** The same typed text drawn on a cuff in three fonts by the canvas renderer.

![Engraving preview of the text Dog Mom on a gold cuff in three fonts](images/engraving-preview.png)

**Checkout summary.** A discount code applied by the server to a personalised piece (see the decisions below).

<img src="images/checkout-summary.png" alt="Checkout summary with a discount code applied" width="400">

## The storefront

- **Personalisation.** 11 engraving types and 7 fonts. Validation, text fitting and upload rules live in pure,
  tested functions. Customer photos are shrunk in the browser and uploaded straight to Supabase Storage through a
  signed URL, which gets around Vercel's 4.5 MB request limit.
- **Live engraving preview.** A canvas renderer bends the typed text along a cuff bracelet on photos of 6 blanks,
  calibrated per width. The admin uses the same renderer to generate shop images.
- **Checkout.** Embedded Stripe Checkout with Apple Pay, Google Pay and PayPal, and the 5 closest parcel pickup
  points from two carriers. The server re-prices the whole cart and checks stock before payment. An idempotent
  Stripe webhook creates the order.
- **Stock you can order before it arrives.** Once a purchase order exists, the product page allows preorders and
  shows an estimated ship date.
- **Abandoned checkout recovery.** An expired checkout triggers a reminder email, and an hourly cron sends a second
  one with a single-use code. One-click unsubscribe.
- **Reviews.** Token review pages linked from email, photo upload, machine translation with DeepL, JSON-LD ratings.
- **SEO.** A sitemap per domain, hreflang, localised slugs, structured data and a live Google Merchant feed.
- **Cache.** Supabase database webhooks tell the storefront which pages a changed row affects, so only those are
  revalidated.
- **Speed and accessibility.** Stripe.js, the Supabase client and Sentry are kept out of first-load JavaScript.
  Lighthouse accessibility scores 100 across its listing, product and info pages.

## The admin panel

It is built around the problems we hit running the shop.

- **Orders.** Six tabs from unfulfilled to shipped, live updates across devices with Supabase Realtime, editing an
  order's lines in place, and recording a failed engraving so the ruined piece leaves stock.
- **Shipping labels.** Created through the carriers' APIs and sent straight to the label printer, singly or in a
  batch. Warnings flag phone numbers and email domains that look mistyped, so we can ask the customer before the
  parcel ships. Live parcel tracking.
- **Stock and purchasing.** Stock levels, stocktakes, suppliers, purchase orders with freight and duty costs, and
  reorder signals from a forecast. All writes go through Postgres functions that lock rows and refuse stale writes,
  with about 140 tests on the stock logic. It replaced a stock spreadsheet that nobody kept up to date and that
  left us running out.
- **Catalogue.** A product editor in three languages with DeepL translation and a human review queue, pricing
  ladders, sale events and multi-buy deals.
- **Demo mode.** Hides names, addresses, emails and money at the data layer and refuses writes, so the admin can be
  screen-recorded safely.

## Decisions

I write an ADR when a decision is made, with the options we turned down. A few of them:

- **The storefront reads tier prices directly.** Prices are resolved from the price tier and market at load time
  instead of being copied onto every variant, so a missed copy can never charge the wrong market's price.
- **A recovered checkout keeps its original prices.** Recovery copies the expired session instead of re-pricing it,
  so the shopper pays what the email showed. The cost: a recovered order can charge a sale price that has ended, or sell a
  piece that has since run out. Revisit if oversold recovered orders appear.
- **Discount codes are applied by our server, not Stripe.** Stripe coupons can't skip sale lines when every cart
  line is its own product, so the server checks the code and re-prices the lines. We now count code uses ourselves.
- **Email templates live in git.** The email provider keeps no history of a template. In git every copy fix is a
  diff that can be reviewed, and a script pushes the file to the provider.
- **Stock leaves at packing, not at payment.** A paid order only commits stock. The count drops when the order is
  packed, so the number on screen matches the shelf and can be checked by counting.
- **Piece cost comes from landed average cost.** Each stock item carries a moving average of what was really
  paid, including freight and duty, so margins per product are real instead of a hand-typed figure.
- **Forecast is last year's coming 90 days times shop growth.** Most items sell a few times a month, so a 30-day
  rate often showed nothing and could not see a season coming. One growth figure for the whole shop avoids reading
  2 sales then 3 as +50%.

## How I work

I use Claude Code as an assistant and keep the project's knowledge in the repo:

- `CLAUDE.md` with working rules: state assumptions, make the smallest change, turn each task into something that
  can be verified, such as a test that reproduces a bug.
- `CONTEXT.md`, a glossary of the shop's own terms (Market, Price Tier, Line Price, Multi-buy deal) that the agent
  reads before touching code.
- ADRs, as above.
- GitHub Issues as plans: a map issue holds the problem, the facts found in the code and the decisions, and each
  child ticket has its scope and how to verify it.

The agent questions the plan before anything is built, and I review the tests it writes before I trust them.
