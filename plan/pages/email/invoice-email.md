# Page plan — Invoice email

**Sent from:** `/invoices/{id}` send dialog → queued mailable (PLAN §9 Phase 6). **Frames:** kit §4 → Email (invoice email template).
**Purpose:** deliver the invoice so a customer pays it — the email must be legible in Gmail/Outlook/mobile, from `mail.chitly.com`, plain-HTML, no images required.

## Envelope

- **From:** `{Business Name} <invoices@chitly.com>` (config-driven; aligned domain for SPF/DKIM — PLAN §3)
- **Reply-To:** the business's contact email (replies reach the owner, not us)
- **Subject:** `{Business} — invoice {INV-00001} for GH₵ 324.00`
- **Attachment:** the PDF (same bytes as the download), filename `INV-00001.pdf`
- Queued (`ShouldQueue`, `afterCommit`) — PLAN §10 mail rules; BCC to the business owner's email so they keep a copy.

## Body (single-column HTML, max width 600px, system-safe fonts)

1. **Header row:** business logo (alt-text fallback: business name) — no Chitly branding above it; the sender is the *business*.
2. **Greeting:** `Hello {Customer name},`
3. **Lead line:** `Please find invoice INV-00001 from {Business} for GH₵ 324.00, due 7 November 2026.`
4. **Primary CTA button (black per colors.md):** **View invoice** → share link (`share./i/{token}`). Button must survive dark-mode clients: black bg + white text with border fallback.
5. **Mini summary block (bordered, no images):** Amount due `GH₵ 324.00` (tabular) · Due date · Status (text, not colored chips — email clients strip styles inconsistently)
6. **Fallback links (text, under button):** `Open in browser: {share URL}` · `The PDF is attached to this email.`
7. **Payment terms line** from the invoice (`Payment due within 14 days.`)
8. **Footer:** `{Business} · {address} · {phone}` · thin divider · `Sent with Chitly` (muted, one line) · unsubscribe-free (transactional only)

**Plain-text part (required):** mirrored text version with the share URL inline.

## States & rules

| Concern | Rule |
|---|---|
| No customer email | Send dialog blocks submit; offer "copy share link instead" |
| Share link unchecked at send | Email still sent with PDF; body drops the CTA and shows only the attachment line (variant) |
| Send failure | Job retries (queued); failure surfaces in activity... **no activity log in v1** → log + toast on the send dialog `Email couldn't be sent — try again.` |
| Already-sent invoice | Resend allowed (no status change) from overflow menu — same email |
| Deliverability (Phase 6) | New sending domain: warm-up + SPF/DKIM/DMARC for `mail.chitly.com` before beta |

**Responsive:** single column; CTA button full-width under 480px; no dark-mode version (rely on client rendering; black/white CTA survives).

**Frames:** kit §4 → Email template frame (design in Figma as one desktop frame + one mobile-width frame).
