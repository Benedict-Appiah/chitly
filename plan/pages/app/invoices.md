# Page plan — Invoices (list · builder · detail · dialogs)

**Routes:** `/invoices`, `/invoices/create`, `/invoices/{id}`, `/invoices/{id}/edit` (draft only). **Frames:** kit §4 → Invoices list ×2, Builder (desktop + mobile annotation), Detail, Send dialog, Payment dialog, Void dialog.
**Purpose:** the product's core — find invoices fast, build one without friction, and act on it (send/pay/void) from one place.

---

## A. List — `/invoices`

1. **Header:** `Invoices` + right: **[Export CSV]** (ghost, current filters) · **[+ New invoice]** (black)
2. **Filter bar:** search (number/customer) · status chips: `All · Draft · Sent · Partially paid · Paid · Overdue · Void` · customer select · date range. Filters write to the query string (shareable/back-button friendly).
3. **Table:** `Number` · `Customer` · `Issue date` · `Due date` (red if overdue) · `Status` badge · `Total` (right, tabular) · `Balance` (right, muted, `—` when 0) · row-actions dropdown (View, PDF, Duplicate, Send, Void)
4. **Footer:** count `1–25 of 63` + pagination
5. **Empty state:** `No invoices yet` + `Create your first invoice` (black). Filtered-empty differs: `No invoices match these filters` + `Clear filters`.

**States:** loading skeletons (5 rows); search debounce 300ms; zero-balance rows show `Paid` badge + muted balance.

## B. Builder — `/invoices/create`, `/invoices/{id}/edit`

Two-column desktop (form left ≈ 2/3, sticky totals right ≈ 1/3); single column mobile with totals pinned at bottom.

1. **Header:** `New invoice` / `Edit INV-00001` (draft badge) + `[Save draft]` (secondary) + `[Save & send]` (black)
2. **Row:** **Customer*** picker (searchable combobox; `+ New customer` inline — opens customer form in a modal without leaving) · **Issue date** (default today) · **Due date** (default today + business terms; quick chips `7d · 14d · 30d`)
3. **Payment terms** (text, prefilled from business) — collapsible under advanced
4. **Line grid** — desktop table rows:
   `Description*` · `Qty` (decimal) · `Unit price` · `Discount %` · `Tax` toggle (on when business has an active profile; label = profile name) · `Amount` (right, tabular, read-only)
   - `+ Add line` (ghost row) · `Add from items` (picker dropdown inserting a catalog line)
   - Mobile: each line = stacked card (description + amount visible; tap → edit sheet with all five fields); `+ Add line` full-width button
   - Row delete: icon button with no confirm (draft-stage, recoverable by not saving)
5. **Totals block (sticky panel / bottom bar):**
   - Subtotal · **tax summary rows** — one row per component (`NHIL 2.5% GH₵ 6.75` …) or `Tax: profile off` when none · `Total` (ink, bold) · **`Balance due`** (same as total before payments)
   - Recalc shows a thin indigo progress bar in the panel header (never blank the numbers)
6. **Bottom:** **Notes** textarea (prefilled from business) · collapsible `Terms`

**Validation:** customer required; ≥1 line with description and non-zero amount; due ≥ issue; discount 0–100. Errors inline, values preserved.
**Tax behaviour:** line toggles apply the invoice's snapshotted profile (PLAN §4.5) — toggling never re-reads an edited business profile mid-draft.
**Save behaviour:** `[Save draft]` → redirect to detail; leaving dirty form → browser warning. Sent invoices cannot land here (server redirects to detail).

## C. Detail — `/invoices/{id}`

1. **Header:** `INV-00001` + status badge + right action bar:
   - draft: **Edit** (black) · **Send** · overflow (Duplicate, Delete?? no — **Void**, PDF)
   - sent/partial: **Record payment** (black) · **PDF** · **Copy share link** · overflow (Duplicate, Void)
   - paid: **PDF** · Duplicate · (no void — v1 rule)
   - void: actions disabled; banner shown
2. **Meta grid:** customer card (name, address, email) · business card w/ logo + TIN · issue date, due date (red + `Overdue` chip when derived), terms, payment terms
3. **Lines table** (read-only mirror of builder) + totals block **with tax summary rows** (GRA: NHIL/GETFund/VAT separate)
4. **Payments section:** table `Date · Method · Reference · Amount` (+ per-row overflow: Void payment) + `Record payment` button; empty: muted `No payments yet.`
5. **Balance callout:** `Balance due GH₵ 124.00` (or `Paid in full` green badge)
6. **Share/views strip:** if share link exists → `Viewed 3× · first opened 24 Oct 2026, 14:02` (eye icon); never opened → `Not viewed yet`
7. **Void state:** grey banner `This invoice was voided on 24 Oct 2026. Reason: duplicate` + only **Duplicate** remains active; number struck through in muted grey.

## D. Dialogs

| Dialog | Fields | Notes |
|---|---|---|
| **Send** | To (prefilled customer email, editable) · optional message · checkbox `Create a share link and include it` (default on) | Body copy explains: sends PDF + link from `mail.chitly.com`; success → toast `Invoice sent to {email}` + badge flips to Sent + views strip appears |
| **Record payment** | Amount (default = balance, max = balance) · Date (default today) · Method* (Cash / Mobile money / Bank transfer / Card / Cheque / Other) · Reference (hint: `MoMo transaction ID`) · Notes | Success → payment row appears, balance/status badge update live, toast `Payment recorded`; if balance hits 0 → badge animates to **Paid** |
| **Void** | Optional reason · red confirm `Void invoice` | Consequence copy: `INV-00001 will be kept but marked void. Its number stays used and it can't be edited. This can't be undone.` Blocked if active payments exist: `Void the 2 recorded payments first.` |

All dialogs: indigo focus ring, black primary (red for void confirm), ESC/backdrop close (except while submitting).

**Responsive:** builder stacks (totals become a sticky bottom summary bar with `Total` + chevron to expand tax rows); detail meta grid → stacked cards; action bar → icon row.
**Frames:** kit §4 → Invoices list (desktop/mobile), Builder (+ mobile annotation), Detail, Send/Payment/Void dialogs.
