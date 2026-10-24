# Page plan — Confirm password

**Route:** `/confirm-password` (Fortify). **Frames:** kit §4 → Auth (confirm password).
**Purpose:** re-prove identity before sensitive actions (enabling/disabling 2FA, regenerating recovery codes, changing password) — Fortify's `password.confirm` flow.

## Sections (auth shell)

1. **Title:** `Confirm your password`
2. **Body:** `This is a sensitive action — please confirm your password to continue.`
3. **Password field** with show/hide
4. **Button:** `Confirm` (black) + loading
5. **Footer link:** `Forgot password?` → `/forgot-password`

## States

| State | Behaviour |
|---|---|
| Correct | redirect back to the intended action (`intended()` — e.g. 2FA setup page) |
| Wrong password | Red inline: `The password is incorrect.` |
| Timeout (10800s default) while sitting | Acts like expired session → after failed attempt, send to `/login` with banner |
| Loading | Button spinner |

**Notes:** smallest screen in the system — reuse the login card exactly. Most testers never see it; it exists so Settings → Profile security actions behave correctly.
**Responsive:** same as login. **Frames:** kit §4 → Auth (confirm password).
