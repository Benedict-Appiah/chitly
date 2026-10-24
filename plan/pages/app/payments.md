# Page plan — Payments

**Route:** `/payments` (read + void only; payments are *created* from the invoice detail's Record-payment dialog). **Frames:** kit §4 → Payments list (desktop, mobile).
**Purpose:** one ledger of everything collected — reconciliation view for "did that MoMo payment land?".
**Entry:** sidebar, dashboard "Paid this month" card, invoice detail. **Exit:** → source invoice.

## Sections

1. **Header:** `Payments` — no create button (creation lives on invoices; a ghost link `Record against an invoice →` can point to `/invoices?status=sent`) · **[Export CSV]** (ghost, respects filters)
2. **Filter bar:** search (invoice # / reference) · method chips (`All · Cash · Mobile money · Bank · Card · Cheque · Other`) · date range (default: this month)
3. **Summary strip (single line):** `GH₵ 8,200.00 collected · 14 payments` — respects current filters (helps the "is my month up?" glance)
4. **Table:** `Date` · `Invoice` (number link) · `Customer` · `Method` (icon + label) · `Reference` (muted, truncated; `—` when empty) · `Amount` (right, tabular) · dropdown (View invoice, Void payment)
5. **Footer:** count + pagination
6. **Empty state:** `No payments recorded` + body `Payments are recorded from an invoice's detail page.` + **[Find an invoice]**

## States

| State | Behaviour |
|---|---|
| Skeletons | 5 rows while loading |
| Search-empty | `No payments match "…"` + Clear filters |
| Voided payment | Row muted, amount struck; excluded from summary sums and balances (PLAN §4.3) |
| Void action | Red confirm dialog: `Void this GH₵ 200.00 payment?` body `The invoice's balance and status will be recalculated. If a receipt was issued from it, the receipt is voided too.` |

**Data rules:** sums over non-voided payments only; method labels match the `PaymentMethod` enum (PLAN §6); amounts formatted via `colors.md` money rules.

**Responsive:** summary strip stays one line (wraps to two); table → cards (invoice + amount line one; customer, method, date line two); filters collapse into a `Filters` sheet button with active-count badge.
**Frames:** kit §4 → Payments list desktop, mobile.
