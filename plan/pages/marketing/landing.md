# Page plan — Homepage (landing)

**Route:** `/` on the apex domain (`chitly.com`), `www` → 301 apex. **Frames:** kit §4 → Landing (desktop + mobile).
**Purpose:** turn a visitor into a signup in under a minute: show the product, prove it handles Ghana's tax rules, and get out of the way.
**Entry:** direct/ads/search. **Exit:** → `app./register` (primary), `app./login`, anchor links within the page.

---

## 1. Top bar

`[Logo]` · How it works · Features — right: **Log in** (ghost) · **Sign up free** (black primary button)

- Sticky, white, 1px bottom border (`colors.md`), accent only on link hover/focus.
- **Mobile:** logo + **Sign up** only — drop the two anchor links (reachable by scroll). No hamburger for two links.

## 2. Hero

- **Eyebrow:** `Invoicing for Ghanaian businesses`
- **H1 (pick one):**
  1. *Send professional invoices in minutes* ← default
  2. *Invoices that get you paid*
  3. *Professional invoices, without the paperwork*
- **Sub:** `Create VAT-ready invoices, track payments, and issue receipts — in GH₵, from your phone or laptop.`
- **CTAs:** [Create your free account] (black) · [See how it works ↓] (ghost, anchor)
- **Hero visual:** one large, real **Chitly invoice mock** (a rendered PDF): Acme Foods Ltd → Kofi's Cold Store, `INV-00001`, GH₵ amounts, the NHIL/GETFund/VAT rows visible. The product is its own screenshot — no abstract illustrations.
- **Trust strip (3 honest claims, small icons):** `VAT, NHIL & GETFund handled` · `Works on your phone` · `Private — your data stays yours`

## 3. How it works — 3 steps

Each step: step number, icon, title, 1–2 line body, small product crop (builder / send dialog / payment dialog).

| # | Title | Body |
|---|---|---|
| 1 | **Set up your business** | Add your logo, TIN, and VAT details once — your invoice template is ready in about two minutes. |
| 2 | **Send your first invoice** | Add your lines; tax rows fill in automatically. Email it or share a link and see when it's opened. |
| 3 | **Record payment, issue receipts** | Cash, MoMo, or bank transfer — partial payments and balances track themselves. |

## 4. Features — 6 cards

Strictly v1 capabilities — **never advertise quotes, reminders, or recurring invoices** (v1.1).

| # | Title | Body |
|---|---|---|
| 1 | **Beautiful PDF invoices** | Three clean templates with your logo and colours — ready to print or attach. |
| 2 | **Ghana tax, done right** | VAT 15%, NHIL and GETFund on separate lines, up to date with the 2025 Act. ← differentiator, give it the accent treatment |
| 3 | **Know who's paid** | Outstanding vs paid at a glance, partial payments included, every balance up to date. |
| 4 | **Know it was seen** | Every invoice gets a share link — you'll know the moment your customer opens it. |
| 5 | **Receipts in seconds** | Issue a receipt from any payment, or straight from a cash sale. |
| 6 | **Built for your phone** | Send an invoice from a trotro, record a payment from the shop floor. |

## 5. CTA band

`Send your first invoice today.` · sub: `Free to start. No card needed.` · [Create your free account] (black button)
- Muted surface (`#FAFAFA`), not accent-coloured.

## 6. Footer

- **Col 1:** logo + one-liner (`Invoicing for Ghanaian businesses.`)
- **Col 2 Product:** How it works, Features
- **Col 3 Legal:** Terms, Privacy
- **Col 4 Account:** Log in, Sign up
- Bottom: `© 2026 Chitly` · optional `A Fhirms product` ← **open decision, default off until told otherwise** · contact email

---

**Components:** Button (black primary / ghost), icons, cards (border, `#FAFAFA`), status badge demo (show the Paid badge in the hero mock). All colours per `colors.md`.
**States:** none beyond hover/focus (marketing is static). No fake testimonials or client logos — social-proof slot reserved for real beta quotes; interim line: `Built in Ghana, for Ghanaian businesses.`
**Responsive:** hero stacks (copy before visual); steps stack vertically with number+icon inline; features 1-col mobile / 2-col tablet / 3-col desktop; footer 2-col mobile.
**Frames:** kit §4 → Landing desktop, Landing mobile.
