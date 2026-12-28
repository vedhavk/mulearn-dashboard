# Forgot password

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/forgot-password` |
| Source | [forgot-password/page.tsx](../../src/app/(auth)/forgot-password/page.tsx) · [forgot-password-form.tsx](../../src/features/auth/components/forgot-password-form.tsx) |
| Purpose | Request a password-reset link by email or μID. |
| Roles with access | Signed-out visitors |
| Roles tested in browser | Signed-out visitor at 1440×900, 768×1024, 390×844 (form not submitted) |
| Sections inspected | Back link, title, field, submit button |

## 2. Current UI analysis

- **Overall:** simple and clear. One field, one button, a "Back to login" link.
- **Layout & hierarchy:** the form sits inside a bordered, rounded card. Login and Register have no card, so the auth screens look like two families (DS-08).
- **Typography & spacing:** consistent with Login.
- **Usability:** fine. The "Email or MuID" spelling matches Login (see LOGIN-02).

## 3. UI/UX issues (Category A)

### FP-01 · The form title isn't a heading, and there's no h1 on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024 and 390×844 |

- **Current problem:** "Forgot password?" is styled text, not a heading. On desktop the only `h1` is the decorative brand panel. On tablet and mobile, where that panel is hidden, the page has **zero headings** (automated check: `h1=0`, no headings).
- **User impact:** screen-reader users can't jump to the form and don't hear the page purpose.
- **Why this priority:** violates the project's own baseline ("one h1 per page") on a recovery flow.
- **Suggested improvement:** render the title as `h1` and demote the brand headline (LOGIN-04).

![Forgot password, mobile](assets/auth-forgot-password/anon-mobile.png)

### FP-02 · Card style differs from Login and Register
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all |

- **Suggested improvement:** pick one auth form container (recommended: no card, like Login) and use it on all five auth routes.

### FP-03 · "Back to login" is a small text link above the title
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 |

- **Current problem:** 110×20px target placed before the heading.
- **Suggested improvement:** move it under the submit button as "Remembered it? Sign in", with ≥ 36px height.

## 4. Functional bugs (Category B)

- **FP-B1 · Page title repeats the brand:** "Forgot Password | μLearn | μLearn" (DS-22). Confirmed, Low.
- The submit, success and error states were not exercised (no email delivery available), so: Needs further verification.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Split layout, card on the right. Fine. |
| Tablet 768×1024 | Centred card. Fine. |
| Mobile 390×844 | Card with 24px margins, vertically centred. Fine. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| FP-A1 | No headings on tablet and mobile | Automated check | Medium | FP-01 |
| FP-A2 | White on #2e85fe on the submit button (3.88:1) | Token | Medium | DS-18 |

## 7. Redesign recommendations

None needed.

## 8. Final page assessment

- **Overall quality:** 3.5/5.
- **Most important problems:** FP-01.
- **Redesign priority:** None.
- **Unverified areas:** the success message ("check your email"), error copy for unknown accounts (also an account-enumeration consideration), and rate-limit messaging.
