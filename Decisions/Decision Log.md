---
type: decision
status: living
updated: 2026-12-25
---

# Decision log

Decisions that shape more than one feature. Feature-level choices stay in the feature's note. Newest last; never rewrite an old row, add a new one that supersedes it.

| Date | Decision | By | Details |
|---|---|---|---|
| 2026-12-25 | `Context/` is the single home for project memory and decisions | Ugochukwu | [[MEMORY]] |
| 2026-12-25 | The frontend lives in `flael-x/`, its own repo (`Hydorgen-Technologies/flael-x`) | Ugochukwu | [[Frontend]] |
| 2026-12-25 | The backend is .NET (C#) in `Backend/`, built in the same architecture as the Mukuru Loans service | Ugochukwu | [[Backend]] |
| 2026-12-25 | The backend uses MySQL, because the reference does. Not confirmed for FLAEX | Chosen while building | [[Backend]], [[Open Questions]] |
| 2026-12-25 | The admin and back office is a React dashboard in `Dashboard/`, runs on sample data until the API grows | Ugochukwu | [[Dashboard]] |
| 2026-12-25 | The brand kit in `Context/FLAEL X brand kit/` is the brand. All new UI, copy, emails, packaging and social use its colours, fonts, logo files and voice. Never redraw the logo | Ugochukwu (added the kit, asked that it shape later decisions) | [[Brand Kit]] |
| 2026-12-25 | Voice rule extends to every message others could see (SMS, WhatsApp, email subjects, push, order status): never name a product, say "your order". The pattern and logo stay off the outside of deliveries | Derived from the kit and PRD US-06, open to change | [[Brand Kit]], [[PRD V1]] |
| 2026-12-25 | Each of `Backend/`, `Dashboard/` and `Context/` has its own GitHub repo: `Hydorgen-Technologies/FLAEL-X-BACKEND`, `Hydorgen-Technologies/FLAEL-X-DASHBOARD`, and `Ugochukwu07/FLAEL-X_Context`. All on branch `main` | Ugochukwu | [[MEMORY]] |
| 2026-12-25 | The dashboard moves onto the brand kit: kit colours and fonts, official logo files, and its own muted success, warning and danger colours because the kit has none | Ugochukwu asked; status colours chosen while building | [[Brand Kit]], [[Dashboard]] |
| 2026-12-20 | Proposed in the draft PRD, pending shareholder review: naira only; OPay as the payment gateway; installable PWA instead of native apps; Nigeria only; guest checkout; logo Direction A ("Two Curves") | Ugochukwu (PRD author) | [[PRD V1]] |
