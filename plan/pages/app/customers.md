# Page plan — Customers

**Routes:** `/customers`, `/customers/create`, `/customers/{id}/edit`. **Frames:** kit §4 → Customers (list, form).
**Purpose:** reusable customer records so invoices take seconds; the list doubles as a mini-CRM (who owes what).
**Entry:** sidebar, dashboard quick action, invoice builder inline-create. **Exit:** → invoice list filtered by customer; back to list.

## A. List — `/customers`

1. **Header:** `Customers` + right: **[Export CSV]** (ghost, respects search) · **[+ Add customer]** (black)
2. **Search** (name/email/phone, 300ms debounce)
3. **Table:** `Name` (with avatar-initial circle) · `Email` · `Phone` · `Invoices` (count, link) · `Balance owed` (right, tabular, muted when 0) · row dropdown (New invoice, Edit, Delete)
4. **Footer:** count + pagination
5. **Empty state:** `No customers yet` + body `Add the people and businesses you invoice.` + **[Add customer]**

**States:** loading skeletons; search-empty (`No customers match "…"` + Clear); balance shows `GH₵ 0.00` muted for settled customers.

## B. Form — `/customers/create`, `/customers/{id}/edit`

Single column card (max-w `640px`):

1. **Title:** `Add customer` / `Edit {name}`
2. **Name*** — required
3. **Email** — validated when present; hint `Used to prefill the send dialog.`
4. **Phone**
5. **Address** — textarea (one block is enough for v1; prints on the invoice)
6. **Notes** — textarea (internal, never printed)
7. Buttons: **Save customer** (black) · Cancel (ghost)

**States:** validation inline (name required, email format); edit title shows customer name; success → back to list with toast (`Customer saved`).

## C. Delete

- Row overflow → **Delete** → confirm dialog (red): `Delete {name}?` body `Existing invoices keep this customer's details. New invoices won't show them.` Confirm → toast + row removed.
- Soft delete (PLAN §6): no hard rows lost; deleted customers disappear from pickers but resolve on old documents.

**Responsive:** table → stacked cards (name+balance line one; email/phone line two); form single column, 16px inputs.
**Frames:** kit §4 → Customers list, form.
