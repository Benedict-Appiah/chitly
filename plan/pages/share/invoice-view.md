# Page plan — Public invoice view (share link)

**Route:** `share.chitly.com/i/{token}` (GET, throttled, no auth, no session use). **Frames:** kit §4 → Share (invoice desktop, mobile, not-found).
**Purpose:** let a customer open an invoice from a WhatsApp/email link and track the first view (PLAN §4.1).
**Entry:** "View online" link in the invoice email, `Copy share link` on the invoice detail. **Exit:** none needed (their own print/PDF).

## Layout

Distraction-free document page: white, centered invoice document (max-w `800px`) with slim top and bottom bars — **no app sidebar, no auth chrome, no marketing nav**.

## Sections

1. **Top bar:** Chitly wordmark (left, muted small) · business name + logo (right) — no CTAs, no login link.
2. **The invoice document** — same visual structure as the PDF (kit §4 PDF frames are the reference):
   - Business block (logo, name, address, contact, TIN)
   - `INVOICE` + number (e.g. `INV-00001`) + status badge (only if Void/Paid — Sent renders plain)
   - Customer block · issue date · due date (red when overdue)
   - Lines table · totals block **with separate NHIL / GETFund / VAT rows** + Total
   - Balance due emphasized (`GH₵ 124.00`) or `Paid in full` badge
   - Payment terms + notes (bottom)
3. **Payments received strip** (if any): date · method · amount rows — reassures the customer what's been settled.
4. **Bottom bar:** `Sent via Chitly` (muted) + business contact email + **[Print / Save as PDF]** ghost button (uses browser print — no authenticated PDF route; PLAN §7).

## Tracking (backend, not visible UI)

- First successful GET sets `viewed_at`; every GET increments `views_count` (PLAN §6 share_links). Invoice detail shows `Viewed 3× · first opened 24 Oct 2026, 14:02`.
- Throttled 60/min per token+IP; token is 40 chars, unguessable; revoked/missing tokens → not-found page.

## States

| State | Behaviour |
|---|---|
| Valid token | Renders document |
| Unknown / revoked / expired token | **Not-found page:** Chitly wordmark + `This link is no longer available.` body `Ask the sender for an updated copy.` — same page for all failure reasons (never distinguish revoked vs missing) |
| Invoice voided after link issued | Document renders with the grey void banner (customers should see why it vanished) |
| Slow load | Skeleton of the document (white page, grey blocks) |

**Responsive:** document reflows like the PDF (line table scrolls horizontally below ~480px rather than crushing); top bar compresses; Print button full-width on mobile.
**Frames:** kit §4 → Share desktop, mobile, not-found.
