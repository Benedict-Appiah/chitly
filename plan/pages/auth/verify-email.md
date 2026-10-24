# Page plan — Verify email

**Route:** `/verify-email` (Fortify `Features::emailVerification()` — enabled in Phase 1). **Frames:** kit §4 → Auth (verify notice).
**Purpose:** hold the user after signup (and on unverified access attempts) until they click the mailed link.

## Layout

Auth shell (logo, centered card) — visually the same as the signup success screen (they are effectively one flow).

## Sections

1. **Title:** `Verify your email`
2. **Body:** `We sent a verification link to {email}. Click it to activate your account.`
3. **Button (primary, black):** `Resend verification email` — success state: toast `Verification email sent.` (rate-limited: disable 60s with countdown `Resend in 42s`)
4. **Links:** `Wrong email? Start over` → `/register` (re-register with corrected address — v1 shortcut) · `Back to log in`

## States

| State | Behaviour |
|---|---|
| Link clicked (success) | Verify → redirect `/login` (banner: `Email verified — log in to continue.`) then forced `/setup` |
| Link expired | Card: `This verification link has expired.` + **Resend** button (same as above) |
| Already verified, opening page | Redirect straight to `/dashboard` or `/setup` |
| Resend throttled | Button disabled + red hint: `Too many requests — try again shortly.` |
| Unverified user hits an app route | Server redirects here (this screen is the funnel) |

## Flow notes

- Verification emails link to the **app domain** (host-only session must exist for the signed URL to authenticate).
- Copy must say "check spam" once — Ghanaian inboxes + new sending domain deliverability (Phase 6).

**Responsive:** full-width card mobile. **Frames:** kit §4 → Auth (verify notice, expired variant).
