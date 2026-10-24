# Page plan — Log in

**Route:** `/login` (app subdomain, Fortify). **Frames:** kit §4 → Auth (login).
**Purpose:** get a returning user into the app with minimal friction; no marketing chrome.
**Entry:** landing "Log in", `app./register` cross-link, expired session redirect. **Exit:** `/dashboard` (or `/setup` if the user has no business yet — server decides).

## Layout

- No navbar (auth decision: logo centered above card, nothing else). White page, card centered max-w `440px`, border + subtle shadow, padding 32px.
- Logo → links to landing. Colors per `colors.md`.

## Sections, in sketch order

1. **Title:** `Welcome back`
2. **Email field** — label above, placeholder `you@business.com`
3. **Password field** — show/hide eye toggle; `Forgot password?` link right-aligned under label
4. **Remember me** — checkbox (small, under password)
5. **Primary button:** `Log in` (black) — loading state = spinner + disabled
6. **Divider** OR secondary button: `Use a passkey` — only rendered when the user has a passkey registered (hide otherwise; may show after email known — keep simple: always visible, shows info message if none)
7. **Footer line:** `Don't have an account?` **Sign up** (accent link)
8. Micro footer: Terms · Privacy (grey, small)

## States

| State | Behaviour |
|---|---|
| Wrong credentials | Inline error under password: `These credentials don't match our records.` (generic — never reveals if email exists) |
| Unverified email | Replace primary area with amber banner: `Verify your email first.` + **Resend verification email** button (rate-limited, success toast `Verification email sent.`) |
| Throttled (too many attempts) | Inline red text: `Too many attempts. Try again in N minutes.` (Fortify throttle message) |
| Field validation | Empty email/password → red inline `Required` |
| Loading | Button spinner, inputs disabled |
| Session expired | Land here with notice: `Your session expired — please log in again.` |

## Flow notes

- Success → `/dashboard`, or `/setup` when the user has no business (server redirect, not this screen's concern).
- If the account has **2FA enabled**, redirect → `/two-factor-challenge` (separate page plan).
- Errors live inline under fields, not as toasts.

**Responsive:** card full-width with 16px margins on mobile; keep `16px` inputs (prevent iOS zoom); logo shrinks to 32px.
**Frames:** kit §4 → Auth (login), plus error/banner variants.
