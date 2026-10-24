# Page plan — Password reset (forgot + reset)

**Route:** `/forgot-password` and `/reset-password/{token}` (Fortify). **Frames:** kit §4 → Auth (forgot, reset).
**Purpose:** let a user regain access without support intervention; never reveal account existence.

## A. Forgot password (`/forgot-password`)

Same auth shell (logo, centered card).

1. **Title:** `Reset your password` · sub: `Enter your email and we'll send you a reset link.`
2. **Email field**
3. **Button:** `Send reset link` (black) + loading
4. **Footer:** `Remember it now?` **Log in**

**Success screen (replaces form):** `Check your email` · `If an account exists for {email}, a reset link is on its way.` · hint `The link expires in 60 minutes. Check spam if you don't see it.` · **Back to log in**.

> Generic-by-design: same success screen whether or not the account exists (Fortify behaviour).

**States:** required validation; throttle message; offline/error toast.

## B. Reset password (`/reset-password/{token}`)

1. **Title:** `Choose a new password`
2. **Email field** (prefilled from token, read-only if Fortify supplies it)
3. **New password** + hint `At least 8 characters.`
4. **Confirm new password**
5. **Button:** `Reset password` (black)
6. **Footer:** `Back to log in`

**States:**

| State | Behaviour |
|---|---|
| Token expired / invalid | Card content replaced: `This reset link has expired or is invalid.` + button **Request a new link** → `/forgot-password` |
| Validation | mismatch / weak → red inline |
| Success | redirect to `/login` with success banner: `Password updated — log in with your new password.` (Fortify does this) |
| Password recently changed elsewhere | N/A v1 |

**Responsive:** identical to login. **Frames:** kit §4 → Auth (forgot, reset, expired-token variant).
