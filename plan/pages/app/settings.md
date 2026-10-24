# Page plan — Settings (5 subpages)

**Routes:** `/settings/profile`, `/settings/business`, `/settings/taxes`, `/settings/numbering`, `/settings/plan`. **Frames:** kit §4 → Settings (shell + subnav, profile, business, taxes, numbering, plan).
**Purpose:** everything config-shaped lives behind one nav item; each subpage is a self-contained form card with its own save button.

## Shell (all subpages)

- Left subnav (desktop): **Profile · Business · Taxes · Numbering · Plan** — active item ink + indigo left-rule; horizontal scroll tabs on mobile.
- Content = single column of cards (max-w `720px`), each card: title + description, fields, footer with **Save changes** (black) + Cancel.
- Success → toast `Settings saved.`; per-card saving (never one giant form).

## 1. Profile — `/settings/profile`

**Card A — Your details:** Name* · Email* (changing it triggers re-verification: amber inline note `We'll send a confirmation link to the new address.`) · **Save**
**Card B — Password:** Current password · New password (+hint) · Confirm · Save (redirects to confirm-password if Fortify requires)
**Card C — Two-factor authentication:** status line (`On` green badge / `Off` grey) + toggle action:
- Enabling → show QR + secret + **recovery codes panel** (list, `Copy` / `Download .txt`, one-time warning: `Save these codes — we can't show them again.`) → confirm step via `/confirm-password`
- Disabling → password confirm → toast
- Link: `Use a passkey instead` + passkey list (name, added date, Remove) + **[Add passkey]** (browser WebAuthn flow, existing starter-kit components)

## 2. Business — `/settings/business`

Same fields as `/setup`, edit mode (PLAN §6 businesses table):
- Logo (upload/replace/remove, 2 MB rules) · Business name* · Contact email* · Phone
- Address line 1*, line 2, City, Region, Postal code, Country (fixed Ghana)
- Currency: read-only `GHS — GH₵` (v1 single-currency; note `Multi-currency is coming later.`)
- **TIN** · **Default payment terms** · **Default notes**
- **Invoice template:** 3 thumbnail radio cards (Classic / Minimal / Bold — mini A4 previews) — applies to **new** invoices; note `Existing invoices keep their template.`
- **Save changes**

## 3. Taxes — `/settings/taxes`

The Ghana-critical screen (Act 1151):

1. **Top toggle row:** `Charge tax on invoices` (switch) — off = `active_tax_profile_id` null; on → requires an active profile.
2. **Active profile card:** name + component rows preview (`NHIL 2.5% · GETFund 2.5% · VAT 15%` → `Total 20%`) + `Edit` / `Make inactive`.
3. **Preset button (prominent when no profiles exist):** **[Use Ghana standard (VAT 15% + NHIL 2.5% + GETFund 2.5%)]** — creates the profile in one click.
4. **Profiles list:** name · components summary · `Set active` · Delete (blocked if active: `This profile is in use on new invoices.`).
5. **Profile editor (modal or inline card):** Profile name* · **component rows**: Label* + Rate % (decimal input stored as bp) · `+ Add component` · Remove per row · live `Total: 20%` · Save.
6. **Persistent info note:** `Tax settings apply to new invoices only — invoices you've already sent keep the tax details recorded at the time.` (PLAN §4.5 snapshot rule.)
7. Default state for new businesses: toggle **off** (below-threshold businesses charge no tax).

## 4. Numbering — `/settings/numbering`

1. **Invoices:** prefix text (`INV-`) · padding select (`3–8 digits`) · **live preview box:** `INV-00001` (updates as you type)
2. **Receipts:** prefix (`RCP-`) · same padding (shared setting) · preview `RCP-00001`
3. **Info note:** `Numbers are sequential and never reused — voided invoices keep their number.` (PLAN §4.6)
4. Validation: prefix 1–8 chars, letters/dash/dot/underscore only.
5. **Save changes**

## 5. Plan — `/settings/plan`

Honest, billing-free screen:

1. **Current plan card:** big `Free` badge + line `Chitly is free while in beta.`
2. **Usage rows:** `Customers 12 / 100`, `Invoices this month 34 / 50` — thin progress bars (indigo fill; amber ≥80%, red ≥100%); over-limit is enforced by `CheckPlanLimit` (PLAN §4.9) — when blocked: inline red `Free plan limit reached` + `Contact us to raise it`.
3. **Footer note:** `Paid plans are coming — you'll get notice before anything changes.` (no fake pricing)

**Responsive:** subnav → top tabs; logo uploader, template thumbnails stack; usage bars full-width.
**Frames:** kit §4 → Settings shell, profile, business, taxes, numbering, plan.
