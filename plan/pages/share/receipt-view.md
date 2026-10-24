# Page plan — Public receipt view (share link)

**Route:** `share.chitly.com/r/{token}` (same mechanics as invoice-view: GET, throttled, stateless, tracked). **Frames:** kit §4 → Share (receipt uses the same frames — render in the invoice-view layout with receipt content).
**Purpose:** a customer can open a receipt link and the business can see it was seen.
**Entry:** share link issued for a receipt (same `Copy share link` pattern as invoices). **Exit:** none.

## Sections

1. **Top bar:** identical to invoice-view (Chitly wordmark · business logo/name).
2. **Receipt document** (narrower, max-w `640px` — receipts are simple):
   - Business block (logo, name, address, TIN)
   - `RECEIPT` + number `RCP-00001`
   - Customer name · date · method
   - Description (`2 crates of bottled water`)
   - **Amount received** (large, tabular, ink): `GH₵ 500.00`
   - Source line when linked: `Against invoice INV-00001` (plain text — no cross-link into the app)
   - `Received with thanks` line
3. **Bottom bar:** `Sent via Chitly` + business contact + **[Print / Save as PDF]** ghost button.

## States

| State | Behaviour |
|---|---|
| Valid token | Renders receipt |
| Unknown/revoked | Identical not-found page as invoice-view (`This link is no longer available.`) |
| Voided receipt | Renders with grey `Voided` banner |
| Tracked | Same `viewed_at` / `views_count` fields on the share_links row |

**Responsive:** single column always; amount never wraps.
**Frames:** kit §4 → Share (receipt content within the share frames).
