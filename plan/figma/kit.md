# Chitly — Figma Kit

Design reference for the full Figma build (decision 10 in `plan/PLAN.md`). The sitemap in `plan/PLAN.md` §7, this frame inventory, and the code must stay in cross-reference — nothing gets designed that has no route, and no route ships without a frame.

## 1. Rules of engagement

1. **The frame inventory (§4) is closed.** Every frame maps to a route in `plan/PLAN.md` §7. Ideas outside it go to the v1.1 parking lot (§7), not into new v1 frames.
2. Design **light mode only** — dark mode is v1.1.
3. Use realistic **Ghanaian content**, not lorem: "Kofi's Cold Store", "Acme Foods Ltd", TIN numbers, `GH₵` amounts, MoMo references, real-looking addresses (Osu, Accra).
4. Build components first (states in §3), then screens assembled from them — this mirrors how the code kit will be built.
5. When done, run the review checklist (§6) **before any Phase 1 code starts**.

---

## 2. Design tokens → Tailwind 4

Figma styles must be named exactly like these tokens so the handoff is mechanical. In code they land in `resources/css/app.css` under Tailwind 4's `@theme { … }`.

### Color

| Token | Value | Usage |
|---|---|---|
| `brand/50…950` | **Your accent hue** — pick one ramp; `brand/600` must pass AA with white text | Primary buttons, links, active nav, focus rings, PDF accent (rules/headers) |
| `gray/50…950` | One neutral ramp (Tailwind `gray` or `slate` — pick one, use it everywhere) | All text, borders, surfaces |
| `success/…` | green ramp | Paid confirmations, success toasts |
| `warning/…` | amber ramp | Partially paid, overdue badges |
| `danger/…` | red ramp | Void, destructive actions, errors |

Accent guidance: it must look correct as a printed color on white A4 PDFs (invoice template accent) and support `text-white` on `brand/600`. One hue only.

### Status → color map (badges, used across lists/detail/PDF)

| Status | Stored? | Token | Badge style |
|---|---|---|---|
| Draft | stored | `gray` | neutral outline |
| Sent | stored | blue/sky | soft fill |
| Partially paid | derived | `warning` | soft fill |
| Paid | stored | `success` | soft fill |
| Overdue | derived | `danger` | soft fill, overrides Sent color |
| Void | stored | `gray` | muted, struck-through number |

### Typography

- Font: **Instrument Sans** (already bundled in this repo's Vite build) — weights 400 / 500 / 600; 700 only for hero/money displays.
- Scale: `text/xs` 12, `text/sm` 14 (default UI), `text/base` 16, `text/lg` 20, `text/xl` 24, `text/2xl` 30.
- **All money uses tabular numerals** (`.money` → `font-variant-numeric: tabular-nums`), right-aligned in tables.

### Formatting (non-negotiable, appears in every frame)

| Kind | Format | Example |
|---|---|---|
| Money | symbol + space, thousands, always 2 decimals | `GH₵ 1,234.56` |
| Date | `D MMM YYYY` | `24 Oct 2026` |
| Invoice number | prefix + padding | `INV-00001` |

### Shape / spacing / elevation

- Spacing: 4px grid (Tailwind defaults).
- Radius: `sm` 6 (inputs, badges), `md` 8 (buttons, cards), `lg` 12 (modals, panels), full (avatars).
- Elevation: `shadow-sm` cards, `shadow-lg` modals; borders `gray/200` first, shadows second.
- Focus: 2px `brand/500` ring, 2px offset — design it on inputs and buttons (not optional).

---

## 3. Component checklist

Build these in Figma (with states) before screens. The code kit in Phase 1 mirrors this list one-for-one.

| # | Component | Variants / states |
|---|---|---|
| 1 | Button | primary, secondary, ghost, danger × sm/md × default/hover/focus/disabled/loading × optional icon |
| 2 | Icon set | Heroicons (MIT) as inline SVG blade components — needed: plus, search, ellipsis, paper-airplane, document-arrow-down, credit-card, banknotes, check-circle, x-circle, ban, pencil, clipboard, chevrons, bars-3, photo, calendar, filter, envelope, link, eye |
| 3 | Text input | label, hint, error, disabled; icon-left variant |
| 4 | Money input | `GH₵` prefix, decimal input, right-aligned tabular |
| 5 | Select / combobox | customer picker (searchable), method picker, plain select |
| 6 | Textarea | notes/terms (with char feel of a growing box) |
| 7 | Checkbox + toggle | incl. the per-line **tax on/off** toggle |
| 8 | Form field wrapper | label + control + hint + error (used by 3–7) |
| 9 | File upload | logo: drop zone, preview, replace, remove, size/type hint |
| 10 | Date input | native date field, styled; overdue emphasis variant |
| 11 | Search input | icon + clear button (list headers) |
| 12 | Status badge | the 6 from §2 |
| 13 | Stat card | label, big tabular money value, sublabel (dashboard) |
| 14 | Data table | header, rows, money right-aligned, row-action dropdown; **mobile: stacked card list** |
| 15 | Pagination | prev/next + "Showing x–y of z" |
| 16 | Modal / dialog | sm/md, header/body/footer; destructive (danger footer) variant |
| 17 | Confirm dialog | void confirmation (title, consequence copy, optional reason field) |
| 18 | Dropdown menu | row actions: view, edit, duplicate, send, void, PDF… |
| 19 | Toast | success / error, top-right (mobile: bottom) |
| 20 | Sidebar nav | logo, nav items (active state), account footer; collapsed off (desktop only) |
| 21 | Mobile topbar + drawer | menu button, page title, primary action |
| 22 | Empty state | icon + title + body + CTA (every list screen uses it) |
| 23 | Skeleton / loading | row and card skeletons; buttons use loading state |
| 24 | Settings subnav | vertical desktop / horizontal-scroll mobile |
| 25 | **Invoice line grid** | the hardest one — see below |
| 26 | Logo mark | app logo (sidebar, landing, PDF header) |

**Invoice line grid (25) spec:** desktop = table rows: description, qty, unit price, discount %, tax toggle, line amount (tabular); footer = totals block with **tax summary rows (NHIL / GETFund / VAT)**, discount note, total, balance due; "Add line" row. Mobile = each line becomes a stacked card (tap to edit in a sheet/modal); totals block stays full-width below. Live-updating totals must be shown as a state (busy/spinner on recalc).

---

## 4. Frame inventory (closed)

~40 frames including mobile variants. Priority order is listed per group — build **A groups first** (they de-risk the build), C groups last.

| Pri | Group | Frames | Route(s) (`plan/PLAN.md` §7) | Notes |
|---|---|---|---|---|
| **A** | App shell | desktop shell; mobile shell (topbar + drawer) | all app routes | Sidebar: Dashboard, Invoices, Receipts, Customers, Items, Payments, Settings. Show active states |
| **A** | Invoice builder | desktop; **mobile line-editing annotation** | `/invoices/create`, `/invoices/{id}/edit` | Line grid (§3.25) + customer picker + dates + terms/notes + live totals. The riskiest screen — design it first after the shell |
| **A** | Invoice detail | desktop (+ mobile) with status variants | `/invoices/{id}` | Shows all 6 badge states, tax summary rows, payments list, balance, action bar (send, PDF, share, record payment, edit-if-draft, duplicate, void) |
| **A** | PDF templates | 3 × A4: classic, minimal, bold | business setting `invoice_template` | Logo, accent color, business block + TIN, customer block, line table, **separate NHIL/GETFund/VAT rows + total tax**, totals, payment terms, notes. Print CSS is rebuilt in Phase 4 — these frames are the spec |
| **B** | Dashboard | populated; first-run empty | `/dashboard` | Stat cards: outstanding, paid this month; recent documents table; quick actions (New invoice) |
| **B** | Invoices list | desktop; mobile | `/invoices` | Search, status filter, date/customer filters, rows with badge + balance |
| **B** | Send / payment / void dialogs | 3 | actions on `/invoices/{id}` | Send: email field + "mark sent" note + share-link explanation. Payment: amount, date, method, reference. Void: confirm + reason |
| **B** | Customers | list; form | `/customers`, create/edit | Search + empty state; form fields per schema |
| **B** | Items | list; form | `/items`, create/edit | Optional catalog; active toggle |
| **B** | Payments list | desktop; mobile | `/payments` | All payments: invoice #, customer, method, amount, date |
| **B** | Receipts | list; standalone create; detail (+ PDF link) | `/receipts`, `/receipts/create`, `/receipts/{id}` | Standalone: customer name, amount, method, description |
| **C** | Auth | register; login; forgot; reset; verify notice; 2FA challenge; confirm password | `/register`, `/login`, `/forgot-password`, `/reset-password/{token}`, `/verify-email`, `/two-factor-challenge`, `/confirm-password` | Restyled versions of the starter-kit screens; include error states (wrong password, invalid/expired token) |
| **C** | Onboarding | business setup (incl. logo upload) | `/setup` | Name, logo, address, contact, currency (GHS fixed v1), TIN, default notes, payment terms |
| **C** | Settings | shell + subnav; profile; business; taxes; numbering; plan | `/settings/profile`, `/settings/business`, `/settings/taxes`, `/settings/numbering`, `/settings/plan` | Taxes screen: profile list, component rows editor (label + rate), Ghana preset button, active toggle. Numbering: prefix/padding live preview. Plan: usage vs limits bars |
| **C** | Share pages | invoice desktop; mobile; not-found | `share./i/{token}`, `/r/{token}` | View-only, no auth chrome; branded header; "Download PDF" absent (attachment/print only) |
| **C** | Email | invoice email template | sent from `/invoices/{id}` | Simple branded HTML: amount due, due date, View online (share link) + PDF attachment note |
| **C** | Landing | desktop; mobile | `/` (apex) | Hero, how-it-works (3 steps), features (4), CTA → `app./register`, footer (terms, privacy). No pricing section (v1) |
| **C** | Legal | text page template | `/terms`, `/privacy` | One minimal long-form template frame, used twice |
| **C** | States reference | loading / empty / error board | — | Single reference frame collecting skeletons and edge copy |

---

## 5. Figma → code handoff rules

1. Color styles and text styles are named exactly per §2 tokens (`brand/600`, `text/sm`, …) so code maps 1:1 into `@theme`.
2. Design **default, hover, focus, disabled, error, loading** states for: buttons, inputs, nav items, table rows, line-grid rows. (Other components: default + error is enough.)
3. Annotate responsive behavior on every desktop frame: what stacks, what hides, what moves into the drawer — especially the invoice builder.
4. Money and dates in frames use the exact §2 formats; reviewers reject frames that don't.
5. One accent color, one neutral ramp — no per-screen improvisation.
6. No dark-mode variants, no screens outside §4.

---

## 6. Review checklist (gate for Phase 1)

- [ ] Every route in `plan/PLAN.md` §7 has ≥1 frame; every frame maps back to a route
- [ ] Invoice builder designed for desktop **and** mobile (line editing works on both)
- [ ] PDF frames show separate NHIL / GETFund / VAT rows, total tax, logo, accent, TIN, terms/notes
- [ ] All 6 statuses have badge styles and appear on invoice detail
- [ ] Settings covers all 5 subpages (profile, business, taxes, numbering, plan)
- [ ] Auth screens include error states and match the Fortify flows (register → verify → login)
- [ ] Every list screen has an empty state; forms have error states
- [ ] Money/date/number formats correct in **every** frame (spot-check with `GH₵ 1,234.56`, `24 Oct 2026`, `INV-00001`)
- [ ] Share page + invoice email + landing + legal frames exist
- [ ] Named styles match §2 tokens
- [ ] Clickable prototype walks the spine: register → setup → dashboard → new invoice → send → share link open

---

## 7. v1.1 parking lot

Anything designed but out of v1 goes here: pricing page, dark mode, reminders UI, quotes screens, activity log, business switcher, fixed/ invoice-level discount UI, payment gateway flows, teams/roles screens.
