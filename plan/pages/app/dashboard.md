# Page plan — Dashboard

**Route:** `/dashboard` (app shell: sidebar + topbar). **Frames:** kit §4 → Dashboard (populated, first-run empty).
**Purpose:** answer three questions in five seconds — *who owes me, what came in, what's next* — and get to "New invoice" instantly.
**Entry:** default landing after login. **Exit:** every module (stat cards and rows link through).

## Sections, in sketch order

1. **Page header:** `Dashboard` + right-aligned **[+ New invoice]** (black primary) — the only primary button on the page.
2. **Stat cards row (2 cards, not 3 — keep it honest and simple):**

   | Card | Value | Sublabel |
   |---|---|---|
   | **Outstanding** | `GH₵ 12,450.00` | `across 7 unpaid invoices` (count + link → `/invoices?status=unpaid`) |
   | **Paid this month** | `GH₵ 8,200.00` | `in October` (link → `/payments`) |

   - Money in `colors.md` ink, tabular numerals, large (`text/2xl`).
   - Zero state of each card: `GH₵ 0.00` with a quieter sublabel — never "no data" placeholders.
3. **Recent documents** — single list (invoices + receipts interleaved, newest first, limit 10):
   columns: `Number` · `Customer` · `Status badge` · `Total` (right, tabular) · `Balance` (right, muted) · `Date`
   - Row click → invoice/receipt detail. Header link: `View all →` (`/invoices`).
   - Mobile: each row becomes a two-line card (number + badge / customer + balance).
4. **Recent payments** — compact list (limit 5): `Date` · `Invoice #` · `Method icon` · `Amount` · link `View all →` (`/payments`). Omit section entirely when empty (don't show empty shells).
5. **Quick actions strip (bottom, subtle):** `New invoice` · `Add customer` · `New receipt` — ghost buttons.

## States

| State | Behaviour |
|---|---|
| **First run (no invoices)** | Replace 2–4 with one empty-state block: icon + `No invoices yet` + body `Your first invoice takes about a minute.` + **[Create your invoice]** (black) + secondary `Add a customer first` |
| No payments | Sections 4 hidden |
| Overdue present | Outstanding card shows a red dot + `2 overdue` chip linking to `/invoices?status=overdue` |
| Loading | Skeleton rows (3) for lists, skeleton blocks for stat cards |

## Data rules (see plan/PLAN.md §4.3/§4.7)

- Outstanding = Σ `total_minor − paid` over non-voided, non-draft invoices (derived, never stored).
- Paid this month = Σ active payments where `paid_on` in current month (business timezone).
- Status badges use the derived display logic (partially paid / overdue).

**Responsive:** stat cards 2-up → stacked; tables → cards; New invoice button stays top-right (icon-only < 400px).
**Frames:** kit §4 → Dashboard populated, first-run empty.
