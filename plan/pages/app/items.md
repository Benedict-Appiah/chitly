# Page plan — Items (catalog)

**Routes:** `/items`, `/items/create`, `/items/{id}/edit`. **Frames:** kit §4 → Items (list, form).
**Purpose:** optional time-saver catalog — prefill description/price while building invoices. Not inventory (out of scope).
**Entry:** sidebar, invoice builder `Add from items`. **Exit:** back to list / populates builder row.

## A. List — `/items`

1. **Header:** `Items & services` + **[+ New item]** (black)
2. **Search** (name, debounce)
3. **Table:** `Name` · `Description` (muted, truncated) · `Unit` (`each`/`hour`/empty) · `Price` (right, tabular, `GH₵ …`) · `Active` toggle (inline switch) · dropdown (Edit, Delete)
4. **Footer:** count + pagination
5. **Empty state:** `No items yet` + body `Save what you sell — descriptions and prices will fill in as you invoice.` + **[New item]**

**States:** skeletons; archived items hidden by default (filter chip `Show archived`); search-empty state.

## B. Form — `/items/create`, `/items/{id}/edit`

Single column card (max-w `640px`):

1. **Title:** `New item` / `Edit {name}`
2. **Name*** — required
3. **Description** — textarea (defaults into the invoice line)
4. **Unit** — select: `—` · `each` · `hour` · `day` · `kg` · custom short text allowed
5. **Price (GH₵)*** — money input (`colors.md` money style: prefix, right-aligned tabular); hint `Tax is applied per invoice line, not stored here.`
6. **Active** toggle (default on) — archived items can't be picked in the builder but existing lines are untouched
7. **Save item** (black) · Cancel

**States:** validation (name/price required, price ≥ 0); success → list + toast.

## C. Delete

Row overflow → **Delete** → red confirm: `Delete {name}?` body `Lines on existing invoices are unaffected.` Soft delete per PLAN §6.

**Responsive:** table → cards (name+price line one, description muted line two); form single column.
**Frames:** kit §4 → Items list, form.
