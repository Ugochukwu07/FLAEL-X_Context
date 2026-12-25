---
type: product
status: plan
updated: 2026-12-25
---

# PRD V1

Summary of `Product/FLAEL X Website PRD.pdf`: version 1.0 **draft**, dated 2026-12-20, prepared by Ugochukwu Ekwueme, status "for shareholder review". It is not yet approved, so everything below is the proposal, not a final decision. The PDF is the source; if they differ, the PDF wins until this note is updated. Open items: [[Open Questions]].

The PDF writes the name as "FLAEL X". The repo is `flael-x` ([[Frontend]]).

## What it is

A premium, discreet e-commerce site and installable Progressive Web App (PWA) for adults in Nigeria to buy sexual wellness and lifestyle products. Naira pricing, OPay payment, plain-package delivery.

- **Vision:** the most trusted place in Nigeria to shop for sexual wellness: premium, private, free of shame.
- **Problem:** buyers today use informal sellers, social media vendors and open-front shops (no quality guarantee, fakes, no privacy, stigma). Most international stores do not ship to Nigeria or price in naira.
- **Solution:** a branded store that feels like a lifestyle brand, with curated authentic products, local payment, plain packaging, neutral billing names and educational content.
- **Brand:** logo Direction A, the "Two Curves" mark, is chosen. Tagline on the cover: "Closer, on your terms".

## Goals and non-goals

Goals: a working naira store with online payment and nationwide delivery; privacy visible at every step; a premium, stigma-free brand; simple tools for the team to manage products, orders, stock and customers.

Non-goals for the first release: selling outside Nigeria; a native mobile app (the PWA replaces it); a third-party marketplace; subscriptions and loyalty.

Success metrics, all targets still **TBD** except the last: conversion rate, checkout completion, payment success rate, average order value (₦), repeat purchase rate (2+ orders in 90 days), on-time delivery, and privacy complaints (target 0).

## Users

Nigerian adults, 18 and over, mostly on mobile, who value quality and privacy over lowest price.

| Persona | Main worry |
|---|---|
| Discreet professional (25-40, urban: Lagos, Abuja, Port Harcourt) | Someone seeing the package or bank alert |
| The couple | Choosing wrong; embarrassment asking |
| Curious first-timer (18-30) | Shame; not knowing where to start |
| Gift buyer | Package contents obvious to the recipient's household |

## Experience principles

1. Discreet by default: neutral page titles and tab names, no explicit imagery above the fold, plain packaging, neutral name on bank statements and labels.
2. Premium, not provocative: whitespace, lifestyle or still-life photography.
3. Stigma-free language: wellness and pleasure vocabulary, speaks to adults as equals.
4. Educate, then sell: guides and how-to-choose content.
5. Mobile-first and fast on 3G/4G.
6. Trust signals everywhere: authenticity guarantee, clear returns and hygiene policy, secure payment badges, real support.

## Scope (MoSCoW)

**Must have (the launch release)**
- 18+ age gate on first visit, remembered for the session
- Home page: brand story, featured collections, trust signals
- Catalogue: categories, filters (price, category, material, use), search, sorting
- Product page: photos, ₦ price, description, materials, size, care, stock status, reviews
- Cart and one-page checkout; guest checkout allowed
- OPay payment: cards, bank transfer, USSD, OPay wallet
- Delivery options by state, with fee and estimated time shown before payment
- Order confirmation by email and SMS/WhatsApp in neutral language; order tracking page
- Customer accounts: order history, saved addresses, password reset
- Discreet packaging and neutral billing name, stated on site
- Policy pages: privacy, terms, shipping, returns and hygiene, age policy
- Admin dashboard: products, stock, orders, customers, discounts, offline sales records
- Contact and support: form, email, WhatsApp
- PWA: installable, full-screen, fast repeat loads, offline fallback page

**Should have:** discount codes and launch promotions; reviews with moderation; blog and wellness guides; wishlist; newsletter sign-up with consent; abandoned-cart email (neutral subject); a "quick exit" button to a neutral page.

**Could have:** gift wrap and messages, delivery to another address; bundles and gift sets; recommendation quiz; pickup points; live chat.

**Won't have (this release):** international shipping and foreign currencies; native iOS or Android apps; subscriptions, loyalty, affiliates; third-party sellers.

## User stories (US-01 to US-10)

Key acceptance rules:

- **US-01 Age gate:** shown before any product content on a first visit. "I am under 18" goes to a neutral exit page and nothing else loads. Remembered for the session; no personal data stored.
- **US-02 Browse and search:** results within 1 second on a normal connection; filters combine and clear; result count updates; out-of-stock items labelled and can be hidden.
- **US-03 Product detail:** ₦ price, at least 3 photos, materials, dimensions, care, stock status; body-safe and authenticity information where available.
- **US-04 Guest checkout:** asks only name, phone, email and delivery address. Fee and estimated date show before payment. An account can be made after payment in one click.
- **US-05 Pay online:** payment on the gateway's secure page or embedded widget; the site never stores card details. An order is marked paid only after the gateway's server-side webhook is verified. A failed or abandoned payment leaves the order unpaid and can be retried. The statement shows the neutral billing name.
- **US-06 Discreet delivery:** no logo, product names or descriptions on packaging; neutral sender name on the label. Couriers get only name, phone, address and package reference.
- **US-07 Track order:** Paid, Processing, Shipped, Delivered (or Cancelled / Refunded). Each change sends a neutral notification with a tracking link.
- **US-08 Manage orders (admin):** filter by status, date and state; print packing slip; update status; every change logged with user and time.
- **US-09 Offline sale (admin):** record sales made in person, on WhatsApp, Instagram or phone: items, quantities, price charged, date, channel, payment method, optional customer. Saving deducts stock and appears in reports tagged offline. Editable or voidable with a reason; all changes audit-logged.
- **US-10 Install (PWA):** "Add to home screen" with a neutral icon and name; cached repeat visits; branded offline page. Cart and checkout always fetch live prices and stock; no payment step runs offline.

## Site map

One age gate in front of six areas. Every product page is at most two taps from Home.

- Home
- Shop: Categories, Search, Product page
- Guides: Blog posts, How to choose
- About: Brand story, Privacy promise
- Cart: Checkout, OPay payment, Confirmation
- Account: Orders, Tracking, Addresses
- Support: Contact, FAQ, Policies

Header on every page: Shop, Guides, search, account, cart. Footer: policies, support, privacy promise.

## Payments, delivery and packaging

**Payments**
- ₦ only; prices include VAT where applicable.
- Gateway: OPay merchant. **OPay must accept the merchant category; confirm in writing before build** ([[Open Questions]]).
- Payment confirmed by verified webhook; daily reconciliation of settlements against orders.
- Refunds go back to the original method, from the admin dashboard.
- Billing descriptor is a neutral company name agreed with the gateway, not "FLAEL X" if that reveals the category.

**Delivery**
- All 36 states and the FCT; Lagos first. Standard and express (express in Lagos, possibly Abuja, at launch).
- Fee table by state and option, managed in admin.
- One or two logistics partners with API tracking (candidates GIG Logistics, Kwik, Sendbox; not selected).
- Failed delivery: two attempts, then return to warehouse and contact the customer.

**Packaging:** plain opaque box or mailer; neutral sender name matching the billing descriptor; invoice emailed, not in the box, unless asked; gift orders show no price on any paper in the box.

## Admin and operations

A small team must run the store without a developer.

| Area | Capabilities |
|---|---|
| Products | Create/edit, variants (size, colour), photos, categories, tags, SEO fields, draft and publish |
| Inventory | Stock per variant, low-stock alerts, manual adjustments with reasons |
| Orders | List, filter, view, update status, packing slips, cancel, refund |
| Customers | Profiles and order history; export and delete on request |
| Promotions | Codes (percentage, fixed, free delivery), dates, usage limits |
| Content | Home banners, collections, blog posts, policy pages |
| Delivery | Fee table; partner assignment |
| Reports | Daily sales, orders by status, top products, revenue by state, payment success rate |
| Users and roles | Owner, Admin, Operations, Content editor; least privilege |
| Audit log | Who changed what and when, for orders, refunds, prices, roles |
| Offline sales | Filterable as online, offline or both |

## Non-functional requirements

- **Privacy:** minimum data; no third-party trackers without consent; neutral email subjects and SMS text; anonymised analytics.
- **Security:** HTTPS everywhere; hashed passwords; admin 2FA; OWASP Top 10; rate limiting on login and checkout; no card data stored (PCI DSS left to the gateway).
- **Data protection:** Nigeria Data Protection Act 2023; consent records; export and deletion within 30 days of request.
- **Performance:** Largest Contentful Paint under 2.5 s on a mid-range phone over 4G; compressed, lazy-loaded images; CDN for static assets.
- **Availability:** 99.5% monthly uptime target; daily database backups kept 30 days; tested restore.
- **Scalability:** 10x normal traffic during promotions without checkout failures.
- **Accessibility:** WCAG 2.1 AA on core pages.
- **SEO:** server-rendered product and category pages, clean URLs, sitemap, structured data, neutral meta titles.
- **Browsers:** last two versions of Chrome, Safari, Firefox, Edge; basic Opera Mini.
- **Observability:** error tracking, uptime alerts, payment-webhook failure alerts.
- **PWA:** manifest with neutral name and icon; service worker caching static assets and recently viewed pages; offline fallback; HTTPS only; cart, checkout and payment always online; push notifications out of scope for launch.

## Legal and compliance

A Nigerian lawyer must review range, marketing and policies before launch. The PRD's starting list, not legal advice:

- Which product categories can be imported, stocked and advertised; customs and NAFDAC requirements for lubricants and body-contact products.
- 18+ only: self-declaration age gate plus an age-confirmation tick at checkout. Stronger verification (ID or BVN) is a later decision.
- No explicit imagery; follow Meta, Google and TikTok ad policies, which restrict this category.
- Clear prices, delivery terms and refund rules under the Federal Competition and Consumer Protection Act.
- Privacy policy, cookie consent and processing records under the Nigeria Data Protection Act 2023.
- Opened intimate products are not returnable unless faulty; faulty items replaced or refunded within a stated window.
- Registered company with CAC; neutral trading name for billing and packaging.

## Integrations and data

| Integration | Purpose | Candidates |
|---|---|---|
| Payment gateway | Card, transfer, USSD; refunds; webhooks | OPay merchant (chosen) |
| Logistics | Booking, tracking, fees | GIG Logistics, Kwik, Sendbox |
| Email | Order emails, password reset, newsletter | Postmark, Brevo, Amazon SES |
| SMS / WhatsApp | Order and delivery notifications | Termii, WhatsApp Business API |
| Analytics | Traffic and conversion, consent-based | Plausible, GA4 with consent mode |

Data held: customer (name, email, phone, addresses, consent flags; no date of birth or ID at launch); order (items, prices, delivery option and fee, payment reference, status history); product (details, variants, stock, images, categories); payment (gateway reference and status only, never card numbers).

## Phases

MVP is every Must-have, released first to invited customers in Lagos, then nationwide. No phase starts until its gate is met. Durations and launch date are not set; they wait on budget and build approach.

1. **Prepare:** legal review, OPay approval, courier and suppliers, photos and content. Gate: OPay approved.
2. **Build MVP:** Must-have features, admin dashboard, integrations, security testing. Gate: testing passed.
3. **Soft launch:** Lagos only, invited customers, fix issues fast, baseline metrics. Gate: operations stable.
4. **Public launch:** all states and FCT, marketing push, add Should-haves, review targets.

## Risks and assumptions

| Risk | Mitigation |
|---|---|
| Gateway declines or later freezes the account over category (store cannot take money; the biggest risk) | Confirm in writing up front; keep a second gateway ready |
| Ad platforms reject ads | SEO, content, influencer and WhatsApp channels; non-explicit creatives |
| Packaging or courier reveals contents | Packaging spec, courier briefing, spot checks |
| Data breach | Minimal data, security testing before launch, admin 2FA |
| Counterfeit or unsafe stock | Approved suppliers only, batch records, authenticity guarantee |
| Regulatory change or legal challenge | Legal review before launch and yearly |

Assumptions: customers pay online up front, not on delivery; customers are mainly mobile users in major cities; stock is held in one Lagos warehouse at launch.
