# Chitly — Product & Technical Plan

Phase 0 spec. This file is the source of truth for every build decision. When a decision changes, update this file (see §13 Change log) — do not let decisions live only in chat history.

Companion file: `plan/figma/kit.md` — design tokens, component checklist, and Figma frame inventory. The sitemap (§7), the frame inventory (figma-kit §4), and the code must stay in cross-reference.

---

## 1. Product

**Chitly** — a web platform where Ghanaian small-business owners sign up, set up their business, and create invoices and receipts.

| | |
|---|---|
| Market | Ghana, English (`en-GH`) |
| Currency | GHS; stored in **pesewas** (1 GHS = 100 pesewas); displayed as `GH₵ 1,234.56` |
| Timezone | `Africa/Accra` (no DST) |
| Tax regime | VAT Act 2025 (Act 1151), effective 1 Jan 2026: VAT 15% + NHIL 2.5% + GETFund 2.5% on one base (20% effective); COVID-19 levy abolished; GRA requires separate NHIL / GETFund / VAT lines on tax invoices and sales receipts |
| Mode | Solo build; v1 first |

**v1 scope:** accounts (sign up, login, email verification, password reset, 2FA, passkeys), business profile, customers, optional items catalog, invoices (line items, line-level discounts, due dates, auto-numbering, statuses, duplicate, void), tax profiles, payments (full/partial), receipts (payment-derived + standalone cash), PDF export with 3 templates, email sending, public share links with viewed status, dashboard, search/filter, CSV export, mobile-friendly UI, terms and privacy pages.

**v1.1 (deferred):** overdue reminders, quotes/estimates, activity log, fixed-amount (non-percentage) line discounts, invoice-level discount, dark mode, teams UI, business switcher.

**Out of scope for now:** payment gateways, recurring invoices, teams and roles UI, multi-currency per invoice, inventory, advanced reports, global search, marketing pages beyond the landing page, GRA E-VAT / fiscal-device integration (re-check with beta users in Phase 8).

---

## 2. Locked decisions

| # | Decision | Choice |
|---|---|---|
| 1 | Country / currency | Ghana / GHS |
| 2 | Stack | Laravel 13 + Livewire 4 + Tailwind 4 + SQLite (dev and v1 prod); Vite (vite-plus) |
| 3 | Auth | Laravel Fortify (already installed: register, login, reset, 2FA, passkeys). Email verification must be **enabled** (see §4.10) |
| 4 | UI components | **No Flux.** Flux's free tier lacks inputs, tables, modals, navigation (those are Pro, $149+). Build a hand-rolled Blade component kit from Figma. Fallback if component-building drags: Aura UI (MIT, free). Livewire 4 + Alpine.js handle all interactivity |
| 5 | Tax model | Tax **profiles with components** (per line: apply profile or exempt). See §5 |
| 6 | Tax prices | Tax-exclusive only in v1 (prices entered net of tax) |
| 7 | PDF | Browsershot (Playwright, self-hosted, MIT) + Blade print views |
| 8 | Display name | "Chitly" |
| 9 | Domain | `chitly.com`; subdomains per §3 |
| 10 | UI design | Full Figma first, scoped by the frame inventory in `plan/figma/kit.md` |
| 11 | Payment methods | Record-only in v1 (cash, mobile money, bank transfer, card, cheque, other) |
| 12 | Plan limits | `businesses.plan` + config-driven limits + one Gate now; no billing in v1 |

Open (flagged, not guessed): email provider — Phase 6 (Resend free 3k/mo vs Brevo free 300/day); hosting — Phase 8; pricing numbers — before launch.

---
plan

**Session rule (architecture rule #6):** `SESSION_DOMAIN` stays **null/unset** → the session cookie is host-only for `app.chitly.com` and can never be sent to `share.` or `mail.`.

**Config:** `config/chitly.php` holds `domains.app`, `domains.share`, `domains.www`, `domains.mail`, currency/locale defaults, sequence defaults, and `plans`. Application code reads `config('chitly.*')` only — never hardcoded domains, never `env()` outside config files.

**Local dev:** use `*.chitly.localhost` (modern browsers resolve `*.localhost` to loopback for free):
- `APP_URL=http://app.chitly.localhost:8000`
- share links: `http://share.chitly.localhost:8000`
- landing: `http://chitly.localhost:8000`

**Queue:** `QUEUE_CONNECTION=database` today. Mail goes queued (§ mail rules in §10) → a queue worker is required in production (supervisor or platform-managed). Until Phase 6, nothing depends on it.

---

## 4. Architecture contract

Fixed rules. Every phase is built and tested against these.

### 4.1 Tenant isolation
- Every tenant table carries `business_id`, **including `invoice_lines`**.
- Membership via `business_user` pivot (`business_id`, `user_id`, `role` default `owner`). Schema supports multiple businesses per user from day one; v1 UI assumes one (user is redirected to create one at `/setup` if none).
- Business context bound per request: `EnsureBusinessContext` middleware resolves the current business (from session `business_id`, validated against membership on every request) and publishes it via `Context::add('business_id', …)` so it propagates to queued jobs automatically.
- A **global `BusinessScope`** is applied to all tenant models: with context present → `where business_id = X`; **without context → no rows (deny by default)**. Removing the scope (`withoutGlobalScope`) is reserved for share-link token lookup (tokens are globally unique) and seeders/console. A route that forgets business middleware fails closed, not open.
- Cross-tenant access = **404** (route-model binding runs inside the scope, so other tenants' IDs simply don't resolve). Never 403 — don't confirm existence.
- Every phase ships an isolation test: two tenants, user B cannot read/write user A's records (pattern in §10).

### 4.2 Session
Host-only cookie (§3). `share.` routes never depend on session.

### 4.3 Money
- All money is `bigint` **minor units** (pesewas), columns named `*_minor`. Never floats, never `decimal` for money, never `money` PHP lib assumptions — a single `App\Support\Money` helper owns formatting and percentage math.
- Quantities are `decimal(12,3)` (fractional hours allowed). Percentages/rates are **basis points** integers (`rate_bp`: 1500 = 15.00%).
- Rounding: **half-up, per line, per tax component** (`intdiv($amount * $bp + 5000, 10000)`). The invoice's tax figure is the **sum of rounded line components** — never `round(Σnet × rate)`.
- Invoice totals (`subtotal_minor`, `tax_total_minor`, `total_minor`, `tax_summary`) are recomputed and stored on every draft save, **frozen on send**.
- Balance due is always **derived**: `total_minor − Σ(non-voided payments)`. Never stored.
- All formatting happens at the view edge (`Money::format()` → `GH₵ 1,234.56`, tabular numerals).

### 4.4 Discounts
Line-level percentage only in v1 (`discount_rate_bp`, nullable). Discount reduces the line net **before** tax. Invoice-level and fixed-amount discounts → v1.1.

### 4.5 Tax
- Businesses define **tax profiles** (`name` + `components[] = {label, rate_bp}`). The business selects one **active** profile or none (`businesses.active_tax_profile_id`, default null = tax off). New businesses are tax-off; Settings → Taxes offers a one-click **Ghana standard preset** (VAT 1500 / NHIL 250 / GETFund 250 bp) for VAT-registered businesses.
- On invoice creation the profile is **snapshotted** onto the invoice (`tax_profile_name`, `tax_components`). Later profile edits never touch existing invoices.
- Each line: `tax_applies` (bool) — apply the invoice's snapshot or exempt. Computed per line: net after discount → per-component amount (rounded half-up) in `tax_breakdown` → line `tax_minor`.
- `invoice.tax_summary` = Σ of line breakdowns per component → drives the PDF's separate NHIL / GETFund / VAT rows (GRA requirement).
- Exempt/zero-rated: `tax_applies = false` on the line. All lines exempt → tax block omitted from PDF.
- Tax-exclusive prices only (v1).

### 4.6 Numbering
- Table `business_sequences` (`business_id`, `name`, `next_value`), one row per sequence (`invoice`, `receipt` — receipts share one sequence for payment-derived and standalone).
- Allocation on **first draft save**, inside a DB transaction with `lockForUpdate()` on the sequence row; `unique(business_id, number)` is the backstop.
- Format: `{prefix}{zero-padded value}` — `invoice_prefix` (default `INV-`), `receipt_prefix` (default `RCP-`), `number_padding` (default 5) → `INV-00001`. Settings screen editable.
- **Voided invoices keep their number**; documents are never deleted (no gaps, no history loss).
- A business must never see another's sequence; allocation runs under the business context.

### 4.7 Status state machine
Stored statuses only: `draft`, `sent`, `paid`, `void` (backed enum `App\Enums\InvoiceStatus`).

Derived display statuses (computed in one helper, never stored):
- **Partially paid** = `status ∈ {sent}` ∧ `0 < paid < total`
- **Overdue** = `status ∈ {sent}` ∧ `due_date < today` ∧ `balance > 0`

Transitions:

| From | To | Trigger |
|---|---|---|
| (new) | draft | First save; number allocated here |
| draft | sent | **Send action**: guard passes → freeze totals → render PDF → create share link → queue email → set `sent_at` |
| sent / partially paid | paid | Automatic when balance hits 0 (recording a payment) |
| draft / sent / partially paid | void | **Void action** — precondition: **no active payments** (void the payments first). Stores `voided_at` (+ optional reason) |
| paid | void | **Not allowed in v1** (credit notes → v1.1) |
| any | — | **Duplicate** → new draft: copies customer, lines, tax snapshot, terms; new number; `issue_date` = today, `due_date` = today + default terms; no payments/status |

Edge: invoice with `total_minor = 0` is marked paid at send time.

### 4.8 Sent-lock
Sent invoices are immutable: update routes/actions guard `status === draft` and redirect to the show page otherwise. Changing a sent invoice = void + duplicate. Tested explicitly (Phase 3).

### 4.9 Plan limits
`businesses.plan` (default `free`), limits in `config('chitly.plans')`, enforced by one `CheckPlanLimit` action called from create actions (customer, item, invoice). Placeholder limits are generous for beta; numbers change without code changes. No billing code in v1.

### 4.10 Auth
- Fortify handles register / login / password reset / 2FA / passkeys (already installed and tested).
- **Enable email verification in Phase 1:** add `Features::emailVerification()` to `config/fortify.php` and make `User` implement `MustVerifyEmail`.
- All auth emails target the app domain (they use `APP_URL`).
- Rate limiting: Fortify's built-in login/throttle defaults; share routes get `throttle:share` (60/min by token + IP).

---

## 5. Money & tax worked example

**Scenario:** 2 × GH₵150.00 line, 10% line discount, active profile = Ghana standard (VAT 1500bp, NHIL 250bp, GETFund 250bp).

| Step | Math | Result (pesewas) |
|---|---|---|
| 1. Line gross | 15000 × 2 | 30000 |
| 2. Discount 10% | round_half_up(30000 × 1000 / 10000) | −3000 |
| 3. **Net** | 30000 − 3000 | **27000** |
| 4. NHIL 2.5% | intdiv(27000 × 250 + 5000, 10000) | 675 |
| 5. GETFund 2.5% | same | 675 |
| 6. VAT 15% | intdiv(27000 × 1500 + 5000, 10000) | 4050 |
| 7. Line tax | 675 + 675 + 4050 | 5400 |
| 8. **Line total** | 27000 + 5400 | **32400** → `GH₵ 324.00` |

Invoice: `subtotal_minor = 27000`, `tax_total_minor = 5400`, `total_minor = 32400`, `tax_summary = [{NHIL,250,675},{GETFund,250,675},{VAT,1500,4050}]`.

Payment of `GH₵ 200.00` (20000) → balance `12400` → status stored `sent`, displayed **Partially paid**.

Tax profile JSON (stored in `tax_profiles.components` and snapshotted on invoices):

```json
[
  {"label": "NHIL", "rate_bp": 250},
  {"label": "GETFund", "rate_bp": 250},
  {"label": "VAT", "rate_bp": 1500}
]
```

Component order is preserved everywhere (PDF renders rows in this order).

---

## 6. Data model

Conventions: `id` bigIncrements PK; money `*_minor` bigint; `timestamps` everywhere; soft deletes on reusable catalogs (`customers`, `items`); FKs `constrained()` with deliberate delete behavior; string columns + PHP backed enums (no DB enum types); indexes declared for real query patterns. **Existing tables** (starter kit, unchanged): `users` (adds `MustVerifyEmail` in Phase 1), `passkeys`, two-factor columns, `sessions`, `cache`, `jobs`, `password_reset_tokens`.

| Table | Columns (beyond id/timestamps) | Key indexes / FKs |
|---|---|---|
| **businesses** | `name`, `email`, `phone`, `address_line1`, `address_line2` (null), `city`, `region` (null), `country` (default `GH`), `postal_code` (null), `currency` (default `GHS`), `timezone` (default `Africa/Accra`), `tax_id` (null, TIN), `logo_path` (null), `default_notes` (text, null), `default_payment_terms` (text, null), `active_tax_profile_id` (null FK), `invoice_prefix` (`INV-`), `receipt_prefix` (`RCP-`), `number_padding` (tinyint, 5), `invoice_template` (`classic`), `plan` (`free`) | FK `active_tax_profile_id` → tax_profiles (nullOnDelete) |
| **business_user** | `business_id`, `user_id`, `role` (default `owner`) | PK (business_id, user_id); FKs cascade |
| **customers** | `business_id`, `name`, `email` (null), `phone` (null), `address` (text, null), `notes` (text, null), `deleted_at` | idx (business_id, name); FK business_id cascade |
| **items** | `business_id`, `name`, `description` (null), `unit` (null, e.g. "hour"), `unit_price_minor`, `active` (bool, true), `deleted_at` | idx (business_id, name) |
| **tax_profiles** | `business_id`, `name`, `components` (json) | idx (business_id); hard-delete allowed only when not active |
| **invoices** | `business_id`, `customer_id`, `number`, `status` (default `draft`), `issue_date`, `due_date` (null), `currency`, `notes` (null), `payment_terms` (null), `tax_profile_name` (null, snapshot), `tax_components` (json, null, snapshot), `subtotal_minor` (0), `tax_total_minor` (0), `total_minor` (0), `tax_summary` (json, null), `template` (snapshot of business template), `sent_at`, `paid_at`, `voided_at`, `void_reason` (null) | **unique (business_id, number)**; idx (business_id, status), (business_id, issue_date), (business_id, due_date); FK customer restrictOnDelete (soft-deleted customers still resolve) |
| **invoice_lines** | `business_id`, `invoice_id`, `position`, `description`, `quantity` (decimal 12,3), `unit_price_minor`, `discount_rate_bp` (null), `tax_applies` (bool, false), `tax_breakdown` (json, null), `net_minor`, `tax_minor`, `total_minor` | FK invoice cascadeOnDelete (lines only exist pre-send deletion); idx (invoice_id, position) |
| **business_sequences** | `business_id`, `name`, `next_value` (default 1) | unique (business_id, name); no updated_at |
| **payments** | `business_id`, `invoice_id`, `amount_minor`, `paid_on`, `method` (`PaymentMethod` enum), `reference` (null, e.g. MoMo txid), `notes` (null), `voided_at` (null) | idx (business_id, paid_on), (invoice_id); voided payments excluded from balance math |
| **receipts** | `business_id`, `customer_id` (null), `invoice_id` (null), `payment_id` (null), `number`, `issued_on`, `amount_minor`, `method` (null), `customer_name` (snapshot; required — from customer or typed), `description` (text, null), `voided_at` (null) | unique (business_id, number); FK payment nullOnDelete |
| **share_links** | `business_id`, `shareable_type`, `shareable_id`, `token` (char 40, unique), `viewed_at` (null), `views_count` (0), `revoked_at` (null) | idx (shareable_type, shareable_id); one active link per document (revoked + regenerate allowed) |

**Enums** (`app/Enums`): `InvoiceStatus { Draft, Sent, Paid, Void }`, `PaymentMethod { Cash, MobileMoney, BankTransfer, Card, Cheque, Other }`, `Role { Owner }`.

**Relationships:** User ↔ Business (belongsToMany via pivot); Business hasMany all tenant models; Invoice belongsTo Customer, hasMany Lines/Payments/ShareLinks; Receipt belongsTo Invoice/Payment/Customer (nullable); TaxProfile belongsTo Business.

**Derived rules recap:** balance = total − Σ active payments; display status from §4.7; totals recomputed on draft save by `app/Actions/RecomputeInvoiceTotals` (the only place tax math runs).

---

## 7. Sitemap & routes

> Page-level specs (sections, draft copy, states): [`plan/pages/README.md`](pages/README.md).

Middleware groups:
- **`www`**: plain web → `/`, `/terms`, `/privacy`
- **auth**: Fortify routes on the app domain (`/register`, `/login`, `/forgot-password`, `/reset-password/{token}`, `/verify-email`, `/two-factor-challenge`, `/confirm-password`)
- **`app`**: `['auth', 'verified', 'business']` (business = EnsureBusinessContext) → everything below
- **`share`**: `web` + `throttle:share`, no session reads → `/i/{token}`, `/r/{token}`

```
app.chitly.com
├── /setup                         create business (forced when user has none)
├── /dashboard                     outstanding vs paid, recent documents, quick actions
├── /customers                     list + search        [customers.create/edit → pages]
├── /items                         catalog list + search
├── /invoices                      list + filters (status, customer, date range)
│   ├── /invoices/create
│   ├── /invoices/{invoice}         detail: totals, tax rows, payments, actions
│   ├── /invoices/{invoice}/edit    draft only
│   ├── /invoices/{invoice}/pdf     GET → download
│   └── POST: send, duplicate, void (Livewire actions on the detail component)
├── /receipts                      list
├── /receipts/create               standalone cash receipt
├── /receipts/{receipt}            detail (+ PDF download)
├── /payments                      all payments across invoices
├── /invoices/export               CSV (same: /customers/export, /payments/export)
└── /settings
    ├── /settings/profile          name, email, password, 2FA, passkeys
    ├── /settings/business         logo, address, currency, TIN, notes, terms, template
    ├── /settings/taxes            tax profiles (Ghana preset, component rows)
    ├── /settings/numbering        prefixes + padding
    └── /settings/plan             current plan + usage vs limits

share.chitly.com
├── /i/{token}                     invoice view → viewed_at (first), views_count++
└── /r/{token}                     receipt view (same tracking)

chitly.com (apex, www → 301 apex)
├── /                              landing (hero, how-it-works, features, CTA → app register)
├── /terms
└── /privacy
```

**Routing conventions:** screens are Livewire components (actions inside components handle CSRF). Classic routes exist only for: auth (Fortify), static views, PDF download (GET), CSV export (GET, streamed), and share pages (GET). All links use named routes (`route()`).

Share pages are **view-only in v1** (no auth'd PDF download from the share page — customers use the PDF attachment or browser print).

---

## 8. Application structure conventions

- `app/Livewire/…` + `resources/views/livewire/…` — one component per screen (starter-kit convention). Follow the starter kit's existing component/view layout.
- `app/Http/Controllers/…` — only share pages, PDF, CSV endpoints.
- `app/Actions/…` — discrete operations with constructor injection: `CreateBusiness`, `AllocateSequenceNumber`, `RecomputeInvoiceTotals`, `SendInvoice`, `RecordPayment`, `VoidInvoice`, `DuplicateInvoice`, `CheckPlanLimit`.
- `app/Http/Requests/…` — validation + authorization for controller endpoints; Livewire components use `validate()` with rule arrays.
- `app/Policies/…` — minimal policies for authorization checks (membership/role), `Gate::authorize()` in form requests/controllers.
- `app/Support/Money.php` — formatting + half-up integer percentage math (unit-tested, used everywhere).
- `app/Services/PdfService.php` — Browsershot wrapper; print views in `resources/views/pdf/` (3 templates, plain Blade + print CSS — **not** Flux/app layout).
- Blade components: anonymous components in `resources/views/components/` (the hand-rolled kit from `plan/figma/kit.md`).
- Models use the starter kit's attribute style (`#[Fillable]`, `casts()` method). Factories for every new model (two-tenant-friendly: factories accept a `Business`).
- Migrations via `php artisan make:migration … --no-interaction`; deployed migrations are immutable; every phase's schema lives in its own focused migrations.

---

## 9. Build phases & acceptance criteria

| Phase | Tasks | Tests (minimum) | Done when |
|---|---|---|---|
| **0** | This spec + `plan/figma/kit.md`; user builds Figma frames; frames reviewed against figma-kit §6 checklist | — | All frames designed; spec unchanged or Change-logged |
| **1** | Remove Flux; rebuild auth screens + app shell from Figma; enable email verification; `/setup` business creation (logo upload, currency, TIN, notes/terms); `EnsureBusinessContext` + `BusinessScope` + `Context`; `config/chitly.php` + local subdomains; isolation test suite; pint + phpstan green | signup→verify→login→setup; **isolation (read + write + 404)**; logo upload validation; session host-only | A user can sign up, set up a business, land on the dashboard; cross-tenant access impossible |
| **2** | Customers + items CRUD from Figma, search, soft deletes, plan-limit gate wired | CRUD + search + isolation + plan limit | Reusable customers/items with search |
| **3** | Invoice builder (line grid, discounts, tax apply/exempt, due dates), numbering (`AllocateSequenceNumber`), totals recompute action, statuses, duplicate, void (+payment precondition), sent-lock | **Money unit tests** (§5 example is a test); numbering no-gap + concurrency; sent-lock refusal; derived statuses; isolation | Full draft invoice computes Ghana tax correctly and saves |
| **4** | Browsershot service, 3 print templates per Figma, template setting, PDF download route | PDF generation succeeds; HTML render contains tax rows + `GH₵` formatting | Clean PDFs with logo, accent, separate tax lines |
| **5** | Record payment (full/partial, method, reference), derived balance/status, payment void, receipts (from payments + standalone), receipt PDFs | Partial payment → status/balance; overpayment blocked; void precondition; receipt numbering; isolation | Partial payments update status; receipts generate |
| **6** | Send flow (queued mailable + PDF attachment + share link creation), share pages + viewed tracking, email provider chosen + configured, queue worker running | `Mail::fake` assertions (queued, afterCommit); share view sets `viewed_at` once, `views_count++`; throttle; revoked/missing token → 404 | A customer can receive and open an invoice |
| **7** | Dashboard widgets, list filters, CSV exports, mobile polish pass, terms/privacy pages, empty/loading states | Export column correctness; dashboard sums | Usable end to end on a phone |
| **8** | Security review (authorization, rate limits, `composer audit`, upload hardening, HTTPS), backups (DB + storage, restore test), DNS/SPF/DKIM, deploy, beta with real Ghanaian businesses, GRA E-VAT check with beta users | Backup/restore drill; smoke tests in prod | Real invoices created by real users |

Phase discipline: keep each phase finishable in one focused stretch; anything new → v1.1 list in §1, not the current phase.

---

## 10. Testing strategy

- **Pest** feature tests as the default; `php artisan make:test --pest {Name}Test` (no suite prefix in the name).
- Every new model gets a factory; factories take a `Business` so two-tenant tests are one-liners.
- **Isolation pattern (run every phase):** create businesses A + B with data; acting as B's user, assert `GET` A's show route → 404; assert A's records are absent from B's lists; assert a write against A's ID fails.
- **Money unit tests** in `tests/Unit` — the §5 worked example, plus rounding edges (discount pennies, exempt lines, all-exempt invoice, zero total).
- Narrowest first: `php artisan test --compact --filter=…`; after PHP changes run `vendor/bin/pint --dirty --format agent`; phase completion runs `composer test` (pint check + larastan + suite). Ask the user to run the complete suite at each phase end.
- Read the `testing-best-practices` skill before writing tests (project rule).
- Mail: `Mail::fake()` + `assertQueued` (mail is queued) and content assertions via `assertSeeInHtml` / `assertSeeInText`.

---

## 11. Risks

| Risk | Mitigation |
|---|---|
| Scope creep | Deferred lists in §1; new ideas go to v1.1, never into an open phase |
| Tax/legal variation | Tax profiles make the model portable; Ghana preset covers Act 1151; GRA E-VAT/FED checked with beta users in Phase 8 (seam = snapshot design) |
| Figma drift (designed ≠ buildable) | Frame inventory is closed; review against `plan/figma/kit.md` §6 **before** Phase 1 code; any layout change during build is logged, not silently invented |
| Flux removal cost | Component kit kept deliberately small (`plan/figma/kit.md` §3); Aura UI (MIT) is the free fallback if it drags |
| Solo time + coursework | Phases sized for single stretches; acceptance criteria are test-based, not feel-based |
| Data trust | Backups + restore drill + security review are Phase 8 gates, not optional |

---

## 12. Deferred decisions & v1.1

- **Email provider** — decide in Phase 6: Resend (free 3k/mo, strong DX) vs Brevo (free 300/day). Config-driven either way.
- **Hosting** — decide in Phase 8. Lean: cheap VPS + nginx + supervisor (no monthly SaaS) vs paid platform for convenience. SQLite works on either.
- **Pricing / free-tier numbers** — before launch; only the `plans` config changes.
- **GRA E-VAT / fiscal devices** — post-v1 if beta users are required to comply.
- **v1.1 list:** reminders, quotes, activity log, fixed-amount + invoice-level discounts, dark mode, teams UI + business switcher, payment gateways, recurring invoices.

---

## 13. Change log

| Date | Decision | Changed from → to | Why |
|---|---|---|---|
| 2026-10-24 | Baseline | — | Phase 0 approved |
