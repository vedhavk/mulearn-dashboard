# Reset password

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/reset-password?token=…` |
| Source | [reset-password/page.tsx](../../src/app/(auth)/reset-password/page.tsx) · [reset-password-form.tsx](../../src/features/auth/components/reset-password-form.tsx) |
| Purpose | Set a new password from an emailed link. |
| Roles with access | Signed-out visitors with a token |
| Roles tested in browser | Signed-out visitor without a token (the "Invalid Link" state) at 1440×900, 768×1024, 390×844 |
| Sections inspected | Invalid-link state |

## 2. Current UI analysis

- **Overall:** the invalid-link state is clear: a red alert icon, the title "Invalid Link", one sentence, and a "Request new link" button.
- **Layout & hierarchy:** a centred card in the form column. The card style differs from Login (FP-02).
- **Usability:** good recovery path. Upstream issue #710 reports that signed-out visitors with an expired reset link are sent to `/login`. That needs a real expired token to verify, and isn't reproduced here.

## 3. UI/UX issues (Category A)

### RP-01 · No heading on tablet and mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024, 390×844 |

- **Current problem:** same mechanism as [FP-01](page-auth-forgot-password.md#fp-01--the-form-title-isnt-a-heading-and-theres-no-h1-on-mobile): "Invalid Link" is not a heading. With the brand panel hidden, the page has `h1=0`.
- **Suggested improvement:** make the card title an `h1`.

![Invalid reset link](assets/auth-reset-password/anon-desktop.png)

### RP-02 · The error state doesn't distinguish expired from malformed links
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | — |

- **Current problem:** one message ("invalid or missing a token") covers missing, malformed and expired tokens.
- **Suggested improvement:** "This link has expired. Reset links last 30 minutes." vs "This link is incomplete. Copy the full link from the email." Pre-fill the email on "Request new link" when known.

## 4. Functional bugs (Category B)

- **RP-B1 · Page title repeats the brand:** "Reset Password | μLearn | μLearn" (DS-22). Confirmed, Low.
- **Upstream #710** (expired link redirects to /login): Needs further verification, requires a real expired token. The issue was not modified.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine |
| Tablet 768×1024 | Fine ([anon-tablet.png](assets/auth-reset-password/anon-tablet.png)) |
| Mobile 390×844 | Fine ([anon-mobile.png](assets/auth-reset-password/anon-mobile.png)) |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| RP-A1 | No headings on tablet and mobile | Automated check | Medium | RP-01 |
| RP-A2 | The new-password form (with a valid token) likely shares the unnamed visibility-toggle pattern | Source pattern shared with login/register | Medium | Same fix as LOGIN-A1 (Needs further verification) |

## 7. Redesign recommendations

None needed.

## 8. Final page assessment

- **Overall quality:** 3.5/5 (invalid state only).
- **Most important problems:** RP-01.
- **Redesign priority:** None.
- **Unverified areas:** the actual new-password form (no valid token), password-rule feedback, success redirect, #710.
