# Page plan — Sign up

**Route:** `/register` (app subdomain, Fortify). **Frames:** kit §4 → Auth (register).
**Purpose:** create the account, collect terms acceptance, hand off to email verification. Business details are **not** collected here — that's `/setup`.
**Entry:** landing CTAs, login cross-link. **Exit:** success screen → verify email → `/login` → `/setup`.

## Layout

Same shell as login (logo, centered card, max-w `440px`, no navbar).

## Sections, in sketch order

1. **Title:** `Create your account` · sub: `Free to start — set up your business next.`
2. **Name field**
3. **Email field** — placeholder `you@business.com`
4. **Password field** — show/hide; hint under field: `At least 8 characters.`
5. **Confirm password field**
6. **Terms checkbox (required):** `I agree to the Terms of Service and Privacy Policy.` — both links open in a new tab (accent colour). Checkbox unchecked by default; submit disabled until checked **or** show validation error `You must accept the terms.` (choose validation error — simpler, less JS).
7. **Primary button:** `Create account` (black) + loading state
8. **Footer line:** `Already have an account?` **Log in** (accent link)
9. Micro footer: Terms · Privacy

## States

| State | Behaviour |
|---|---|
| Email already registered | Inline under email: `An account with this email already exists.` + link `Log in instead` — (if Fortify returns generic, prefer the direct message for UX; if backend forces generic "email taken", use it) |
| Validation | Per-field red `Required` / password mismatch `Passwords don't match.` / weak `Password must be at least 8 characters.` |
| Terms unchecked | Red inline `You must accept the terms.` |
| Loading | Spinner in button |
| Rate limited | `Too many attempts. Try again in N minutes.` |

## Success handoff

Submit → **"Check your email" screen** (same card shell): title `Verify your email`, body `We sent a verification link to {email}. Click it to activate your account.`, **Resend email** button (success toast `Verification email sent.`), link `Wrong email? Start over` → back to `/register`.
After clicking the mailed link → `/login` (auto-login if Fortify allows) → **`/setup`** (forced — no business yet).

**Responsive:** identical to login (full-width card, 16px inputs).
**Frames:** kit §4 → Auth (register), verify notice, error variants.
