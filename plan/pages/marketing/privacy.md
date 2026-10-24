# Page plan — Privacy policy

**Route:** `/privacy` (apex). **Frames:** kit §4 → Legal (same template frame as terms).
**Purpose:** explain data handling honestly; Ghana Data Protection Act, 2012 (Act 843) posture; linked from signup checkbox, landing footer, app footer.
**Entry:** footer links, signup checkbox. **Exit:** back to `/` or `app./register`.

## Sections (draft skeleton — legal review before launch)

1. **Header:** "Privacy Policy" · `Effective date: [launch date]`
2. **What we collect** — account (name, email, password hash/2FA), business profile (name, logo, address, TIN), documents you create (customers, invoices, payments, receipts), technical (logs, device/session info).
3. **Why** — to provide the service (create/send/store invoices), secure your account (2FA, session handling), and communicate operationally (verification, receipts, service notices). **No selling of data; no advertising trackers in v1.**
4. **Email** — we send transactional email only (verification, password reset, invoices you send). Invoice emails go from our sending subdomain (`mail.chitly.com`).
5. **Who can see it** — your data is isolated per business (only your business's users); subprocessors limited to hosting/email providers (name them at launch).
6. **Where it's stored** — database backups; state regions/provider at launch.
7. **Retention** — for the life of your account + 30 days after deletion (then purged); invoice records you delete... — note: documents are voided not deleted; user-triggered account deletion removes them.
8. **Your rights** — access, correction, deletion, portability (CSV export) per Act 843; how to exercise (email).
9. **Cookies & sessions** — one session cookie (host-only, `app` subdomain); no third-party cookies.
10. **Security** — encryption in transit (HTTPS), hashed passwords, optional 2FA, access isolation, backups. Honest wording — no unverifiable claims.
11. **Children** — 18+ / business use.
12. **Changes & contact** — email.

**Notes:** same template and rules as terms.md (indigo links, `#111827` body, reading column). Subprocessor and storage details are **fill-ins at Phase 8** — leave `[ ]` placeholders.
**Responsive:** identical to terms.
**Frames:** kit §4 → Legal.
