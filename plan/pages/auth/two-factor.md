# Page plan — Two-factor challenge

**Route:** `/two-factor-challenge` (Fortify, already installed). **Frames:** kit §4 → Auth (2FA challenge).
**Purpose:** second step at login when 2FA is enabled (TOTP app or recovery code).

## Sections (auth shell)

1. **Title:** `Two-factor authentication`
2. **Body:** `Enter the 6-digit code from your authenticator app.`
3. **Code input** — 6 digits, numeric-only, auto-advance per box or single field with `inputmode="numeric"` (prefer single field + letter-spacing for simplicity; design shows segmented boxes, implement as one field styled)
4. **Primary button:** `Verify` (black) + loading
5. **Toggle link:** `Use a recovery code instead` → switches the field to a single text input, body: `Enter one of the recovery codes you saved when you enabled 2FA.` Each code works once
6. **Footer:** `Lost access? Use a recovery code, or contact support — we can't bypass 2FA.` (honest dead-end; support path = email)

## States

| State | Behaviour |
|---|---|
| Invalid code | Red inline: `The provided two-factor authentication code is invalid.` |
| Valid | → `/dashboard` (or `/setup`) |
| Recovery code used/invalid | Red inline: `This recovery code is invalid or has already been used.` |
| Too many attempts | Fortify lockout message with wait time |
| Non-numeric input | Ignored/filtered, no error spam |

**Notes:** no "trust this device" checkbox in v1 (Fortify session covers it). Screen appears **only** when 2FA is enabled — most users never see it.
**Responsive:** full-width card; code input centered.
**Frames:** kit §4 → Auth (2FA challenge, recovery-code variant).
