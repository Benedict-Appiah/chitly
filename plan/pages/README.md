# Chitly — Page plans

One spec per page/module, written to be sketched from directly. Styling authority: **[colors.md](colors.md)**. Routes and schema live in `plan/PLAN.md` (§6, §7); Figma frame groups in `plan/figma/kit.md` (§4) — these files link to them, never duplicate them.

**Template used in every file:** Purpose & route → Entry/exit points → Sections in sketch order (with draft copy) → Components & states → Responsive notes → Frame refs.

| Page | File | Route(s) |
|---|---|---|
| Homepage | [marketing/landing.md](marketing/landing.md) | `/` (apex) |
| Terms | [marketing/terms.md](marketing/terms.md) | `/terms` |
| Privacy | [marketing/privacy.md](marketing/privacy.md) | `/privacy` |
| Log in | [auth/login.md](auth/login.md) | `/login` |
| Sign up | [auth/signup.md](auth/signup.md) | `/register` |
| Password reset | [auth/password-reset.md](auth/password-reset.md) | `/forgot-password`, `/reset-password/{token}` |
| Verify email | [auth/verify-email.md](auth/verify-email.md) | `/verify-email` |
| Two-factor challenge | [auth/two-factor.md](auth/two-factor.md) | `/two-factor-challenge` |
| Confirm password | [auth/confirm-password.md](auth/confirm-password.md) | `/confirm-password` |
| Business setup | [onboarding/setup.md](onboarding/setup.md) | `/setup` |
| Dashboard | [app/dashboard.md](app/dashboard.md) | `/dashboard` |
| Invoices (list/builder/detail/dialogs) | [app/invoices.md](app/invoices.md) | `/invoices`, `/invoices/create`, `/invoices/{id}`, `/invoices/{id}/edit`, `/invoices/{id}/pdf`, `/invoices/export` |
| Customers | [app/customers.md](app/customers.md) | `/customers` (+ create/edit, `/customers/export`) |
| Items | [app/items.md](app/items.md) | `/items` (+ create/edit) |
| Receipts | [app/receipts.md](app/receipts.md) | `/receipts`, `/receipts/create`, `/receipts/{id}` |
| Payments | [app/payments.md](app/payments.md) | `/payments`, `/payments/export` |
| Settings (5 subpages) | [app/settings.md](app/settings.md) | `/settings/profile`, `/settings/business`, `/settings/taxes`, `/settings/numbering`, `/settings/plan` |
| Public invoice view | [share/invoice-view.md](share/invoice-view.md) | `share./i/{token}` |
| Public receipt view | [share/receipt-view.md](share/receipt-view.md) | `share./r/{token}` |
| Invoice email | [email/invoice-email.md](email/invoice-email.md) | sent from `/invoices/{id}` |

**Coverage rule:** every route in `plan/PLAN.md` §7 appears above; nothing is designed that has no route.
