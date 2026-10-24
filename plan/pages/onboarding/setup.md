# Page plan — Business setup (onboarding)

**Route:** `/setup` (auth + verified middleware). **Frames:** kit §4 → Onboarding.
**Purpose:** first-run business creation — the moment the product starts feeling real. Forced when a user has no business; reachable later from Settings → Business.
**Entry:** post-login redirect (no business), signup funnel. **Exit:** `/dashboard` with success toast `Business created — now send your first invoice.`

## Layout

Single centered column (max-w `640px`), white card, step-free (one page — don't split a short form into wizards). Logo on top. No sidebar yet (no business context exists).

## Sections, in sketch order

1. **Title:** `Set up your business` · sub: `This is what your customers will see on invoices.`
2. **Logo upload** — drop zone (128×128 preview), `PNG, JPG or WEBP · max 2 MB`; states: empty (icon + `Add your logo`), drag-over (indigo border), uploading (spinner), error (`Image must be under 2 MB`), preview + `Remove`
3. **Business name*** — required
4. **Contact email*** + **Phone**
5. **Address:** line 1*, line 2, City, Region (dropdown of Ghana regions), Postal code (optional), Country fixed `Ghana` (disabled input)
6. **Currency** — fixed `GHS — Ghana Cedi (GH₵)` (disabled select; multi-currency is out of scope, show it as settled not as a choice)
7. **Tax ID (TIN)** — optional, hint `Shows on invoices if your business is VAT registered.`
8. **Default payment terms** — textarea prefilled: `Payment due within 14 days.`
9. **Default notes** — textarea prefilled: `Thank you for your business!`
10. **Tax hint box (info, not a field):** `VAT-registered? You can add VAT, NHIL and GETFund in Settings → Taxes after setup.`
11. **Button:** `Create business` (black) + loading

## States

| State | Behaviour |
|---|---|
| Validation | Per-field red messages; page doesn't lose entered values |
| Logo invalid | Inline red under drop zone |
| Submitting | All fields disabled, button spinner |
| Success | → `/dashboard`, toast |
| User already has a business opening `/setup` | Redirect to `/dashboard` |

**Responsive:** single column throughout; logo uploader full-width; region/currency rows stack.
**Frame refs:** kit §4 → Onboarding (business setup).
