---
type: decision
status: living
updated: 2026-12-25
---

# Open questions and loose ends

Everything waiting on a person or still unproven, gathered from across the notes. Remove a line when it is settled, and record the decision in [[Decision Log]].

## Needs Ugochukwu

- [ ] Is the PRD approved? It is a v1.0 draft "for shareholder review" ([[PRD V1]]). Nothing below the PRD is final until it is.
- [ ] Build approach: hosted platform (Shopify, WooCommerce) or custom build? `flael-x` is a custom Next.js app, so this decides whether it is the real frontend ([[PRD V1]], [[Frontend]])
- [ ] Frontend to backend: the frontend repo has no `.env.example`, so which variable holds the API address? The backend allows `http://localhost:3000` by CORS in development ([[Frontend]], [[Backend]])
- [ ] Is MySQL the right database for FLAEX? Chosen because the reference project uses it, never confirmed ([[Backend]])
- [ ] Identity provider for customer and admin login (the PRD needs admin 2FA and roles Owner, Admin, Operations, Content editor). Until chosen, no real login works against the API ([[Backend]])
- [ ] Where does the backend run? It is on GitHub as `Hydorgen-Technologies/FLAEL-X-BACKEND` but not deployed ([[Backend]])
- [ ] The kit has no success, warning or error colours, and no guidance for dense admin screens. The dashboard uses muted colours chosen while building. Confirm them with the designer ([[Brand Kit]])
- [ ] The design canvas with the pieces that carry customer details (business card back, letterhead, envelope, label, thank-you card back, email signature) is not in `FLAEL X brand kit/`. Add it, or the blanks cannot be filled ([[Brand Kit]])
- [ ] Where does the 50 mm seal sticker go? If it carries the logo and is used on the outside of a parcel, that breaks PRD US-06. Confirm it is for inside only ([[Brand Kit]], [[PRD V1]])
- [ ] The committed `undefined/` folder in `flael-x` holds two screenshots (`checkout-filled-390.png`, `order-confirmed-390.png`) and looks accidental. Delete it? ([[Frontend]])
- [ ] Where is the frontend deployed, and from which branch? Not in the PRD

## From the PRD (all unanswered)

- [ ] Has OPay confirmed in writing that it accepts the category, and on what fees and settlement terms? This gates build ([[PRD V1]])
- [ ] What neutral name appears on bank statements and labels? Not "FLAEL X" if that reveals the category
- [ ] Which logistics partner(s) (GIG Logistics, Kwik, Sendbox), and what delivery fees per state?
- [ ] How many products at launch, and who supplies them?
- [ ] Is pay-on-delivery ever allowed, for example in Lagos only? The PRD assumes online payment up front
- [ ] Launch date and budget agreed with the shareholders?
- [ ] Success metric targets (conversion, checkout completion, payment success, order value, repeat rate, on-time delivery) are all TBD
- [ ] Email, SMS/WhatsApp and analytics providers are still candidates, not chosen
- [ ] Legal review by a Nigerian lawyer before launch: product legality, NAFDAC and customs, advertising limits
- [ ] Name: the PRD says "FLAEL X"; the folder is `FLAEX`; the repo is `flael-x`. Settle the spelling used on the site
