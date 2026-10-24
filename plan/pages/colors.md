# Chitly — Colour palette

Single styling authority for all page plans in `plan/pages/`. White + black are the foundation; one indigo accent; status colours are the only meaning-bearing colour. Contrast: every text/background pair below passes WCAG AA.

## Base

| Role | Value | Usage |
|---|---|---|
| Page / surface | `#FFFFFF` | Cards, forms, invoice document |
| Surface (alt) | `#FAFAFA` | Alt table rows, subtle panels |
| Surface (muted) | `#F3F4F6` | Disabled, void badges, code-ish blocks |
| Border | `#E5E7EB` | Inputs, cards, dividers |
| Text primary (ink) | `#111827` | Headings, body — softer than pure black at invoice length |
| Text secondary | `#6B7280` | Labels, hints, meta |
| Text inverse | `#FFFFFF` | On black buttons / indigo |
| True black `#000000` | Wordmark, **PDF text**, **primary buttons** (`#111827` shade) |

## Brand accent — Indigo

| Token | Value | Usage |
|---|---|---|
| accent | `#4F46E5` (indigo-600) | Links, focus rings, active nav, selected states |
| accent hover | `#4338CA` (indigo-700) | Hover on accent elements only |

Rules: the accent is for **interactive details only** — never large backgrounds, never the primary button, never status meaning. PDFs use it as thin rules/headers (ink-safe when printed).

**Primary button = black** (`#111827` bg, white text, hover `#000000`). With white/black as the foundation, black CTAs stay premium, never fight status colours, and print perfectly. Indigo stays in the interactive layer.

## Status colours

700-level text on soft backgrounds; every badge always carries its text label (grayscale-safe).

| Status | Text | Soft background | Badge style |
|---|---|---|---|
| Draft | `#6B7280` | `#F3F4F6` | neutral outline |
| Sent | `#0369A1` | `#E0F2FE` | soft fill |
| Partially paid | `#B45309` | `#FEF3C7` | soft fill |
| Paid | `#15803D` | `#DCFCE7` | soft fill |
| Overdue | `#B91C1C` | `#FEE2E2` | soft fill (overrides Sent colour) |
| Void | `#9CA3AF` | `#F3F4F6` | muted, struck-through number |

Also: focus ring = `2px #4F46E5` at 2px offset on all interactive elements; errors in forms use the Overdue red text (`#B91C1C`) on white.

## Print / PDF rules

- PDFs are black-on-white; the accent appears only as thin rules and small headers.
- Never encode meaning in colour alone — badges, labels, and icons carry the meaning (PDFs get printed in grayscale).
- Money always `GH₵ 1,234.56` with tabular numerals.

## Do not use

- **Ghana flag colours** (red/gold/green) as brand — red and green *are* the status semantics; gold collides with partially-paid amber. Ghanaianness comes through copy, content, and `GH₵`, not chrome.
- **Green as brand** — clashes with "Paid".
- Pure `#000000` for body text on screen (too harsh at invoice length) — reserve true black for wordmark, PDFs, and button fills.
- More than one accent hue.
