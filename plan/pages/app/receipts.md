# Page plan — Receipts

**Routes:** `/receipts`, `/receipts/create`, `/receipts/{id}` (+ PDF download). **Frames:** kit §4 → Receipts (list, standalone create, detail).
**Purpose:** proof of payment — issued from a recorded payment (common case) or standalone for cash sales (quick counter receipts).
**Entry:** sidebar, payment dialog success (`Issue receipt` option), dashboard. **Exit:** PDF download; link to source invoice when present.

## A. List — `/receipts`

1. **Header:** `Receipts` + **[+ New receipt]** (black, → standalone create)
2. **Search** (number/customer) + date range filter
3. **Table:** `Number` (`RCP-00001`) · `Customer` · `Date` · `Method` · `Amount` (right, tabular) · `Source` (chip: `INV-00001` link, or `Standalone`) · dropdown (View, PDF, Void receipt)
4. **Footer:** count + pagination
5. **Empty state:** `No receipts yet` + body `Receipts are issued automatically when you record a payment — or create one for a cash sale.` + **[New receipt]**

**States:** skeletons; voided rows muted with struck number; search-empty.

## B. Standalone create — `/receipts/create`

Single column card (max-w `640px`) — designed for speed (cash counter):

1. **Title:** `New receipt`
2. **Customer name*** — combobox: pick an existing customer (auto-fills) **or** free text (standalone receipts don't require a saved customer)
3. **Amount (GH₵)*** — money input
4. **Date** — default today
5. **Method*** — Cash / Mobile money / Bank transfer / Card / Cheque / Other (default Cash)
6. **Description** — `What it's for` (e.g. `2 crates of bottled water`)
7. **Number preview** (muted): `Will be issued as RCP-00004`
8. **Issue receipt** (black) · Cancel

**States:** validation (name/amount/method; amount > 0); success → detail page + toast. **Note (in-page hint):** `For invoices, record a payment instead — it keeps balances in sync.`

## C. Detail — `/receipts/{id}`

Document-style card (mirrors the invoice detail layout, simpler):

1. Header: `RCP-00001` + badge (`Issued` / muted `Voided`) + **[PDF]** (black) + overflow (Void receipt)
2. Receipt body: business block (logo, address, TIN) · customer name · date · method · description · **Amount** (large, tabular) · "Received with thanks" line
3. **Source strip** when linked: `Issued from payment on INV-00001` → link to invoice
4. Voided: grey banner `Voided on {date}` + actions limited to PDF

**Payment link (from payment dialog):** after recording a payment, success toast carries a ghost action **`Issue receipt`** → creates a receipt from that payment automatically (number allocated on the spot).

**Responsive:** list → cards (number+amount line one, customer+date line two); create form single column; detail document full-width.
**Frames:** kit §4 → Receipts list, standalone create, detail.
