# Login

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/login` (the root `/` redirects here for signed-out visitors) |
| Source | [(auth)/layout.tsx](../../src/app/(auth)/layout.tsx) · [login/page.tsx](../../src/app/(auth)/login/page.tsx) · [login-form.tsx](../../src/features/auth/components/login-form.tsx) · [otp-login-form.tsx](../../src/features/auth/components/otp-login-form.tsx) |
| Purpose | Sign in with email or μID plus password, an emailed OTP, or Google. |
| Roles with access | Signed-out visitors (signed-in users are sent to `/dashboard` by `src/proxy.ts`). |
| Roles tested in browser | Signed-out visitor at 1440×900, 768×1024 and 390×844. Successful sign-in with the Company test account. |
| Sections inspected | Brand panel, form, password visibility toggle, Forgot password, Login with OTP, Google button, Sign up link |

## 2. Current UI analysis

- **Overall:** one of the cleanest screens in the product: a split layout with a blue brand panel and a short form, and good spacing. This is the reference for what the rest of the app could feel like.
- **Layout & hierarchy:** the "Welcome back" title, two labelled fields, a full-width primary button, then "OR" and Google. On mobile the brand panel is hidden and the logo sits above the form.
- **Typography & spacing:** consistent. The brand headline uses Title Case ("We Grow As A Community"), while the rest of the product uses sentence case.
- **Component consistency:** the primary button here is a blue gradient pill with an inset shadow (skeuomorphic). Inside the dashboard the primary button is flat black (`--primary: #000`). Forgot password wraps its form in a bordered card; Login doesn't (DS-08).
- **Usability:** the "Email or MuID" label uses "MuID", while the product elsewhere writes "μID" and "muid". The Forgot password and OTP links are 20px-tall text links (DS-09).

## 3. UI/UX issues (Category A)

### LOGIN-01 · The primary button style differs from the dashboard
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | all · signed out |

- **Current problem:** the auth pages use a brand-blue gradient pill with an inset highlight (`shadow-[inset…]`). The dashboard's `Button` default is flat black. Users meet two different "primary" styles in their first minute.
- **User impact:** the product feels assembled from different kits, and the blue fails contrast (DS-18).
- **Why this priority:** a visible inconsistency on the first screen.
- **Suggested improvement:** pick one brand primary (recommended: the μLearn blue, darkened to about #1d6fe0 for 4.5:1) and use it for `Button` `default` everywhere. Drop the inset gradient.

![Login, desktop](assets/auth-login/anon-desktop.png)

### LOGIN-02 · Inconsistent spelling of the member ID
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all |

- **Current problem:** "Email or MuID" (label), "email@example.com or muid" (placeholder). Profiles say "μID" and the lock screen says "muLearn".
- **Suggested improvement:** write "μID" in text (with a tooltip: "Your μLearn ID, e.g. asha@mulearn"). Placeholder: "you@example.com or asha@mulearn".

### LOGIN-03 · Small text-link targets for Forgot password and OTP
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 |

- **Current problem:** "Forgot password?" is 121×20 px, "Login with OTP" 99×20 and "Sign up" 50×18 (automated check).
- **Suggested improvement:** give the links `py-2` (≥ 36px tall) on mobile, and present OTP as a secondary button ("Email me a code instead") under the primary.

### LOGIN-04 · Two `h1`s on desktop
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 |

- **Current problem:** the brand panel headline "We Grow As A Community" is an `h1` (`(auth)/layout.tsx:26`), and so is "Welcome back".
- **Suggested improvement:** make the brand headline a `p` with display styling. It's decorative and also hidden on mobile.

## 4. Functional bugs (Category B)

### LOGIN-B1 · The page title repeats the brand
- **Status:** Confirmed · **Priority:** Low
- **Actual:** the browser tab reads "Sign In | μLearn | μLearn". See DS-22. Same on Register, Forgot password and Reset password.

No other functional bugs found. Sign-in with valid credentials redirected to `/dashboard` as expected.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Split 50/50. The form column has generous white space. Good. |
| Tablet 768×1024 | The brand panel is hidden (it shows only at `lg`). Single column, good. |
| Mobile 390×844 | Good. The full-width button is reachable, nothing overflows ([anon-mobile.png](assets/auth-login/anon-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LOGIN-A1 | The password visibility toggle has no accessible name | Automated check: 1 unnamed button | High | `aria-label={show ? "Hide password" : "Show password"}` with `aria-pressed` |
| LOGIN-A2 | The password input isn't associated with its label | Automated check: `input[password]` unlabeled | High | Make `FormLabel htmlFor` point at the input id; the input-group wrapper breaks `FormControl` |
| LOGIN-A3 | White on #2e85fe for "Sign in" (3.88:1) | Probe on the same token | Medium | DS-18 |
| LOGIN-A4 | Copyright text at 60% white on blue is about 2.6:1 | Visual, token `text-secondary` | Low | Use solid white at 14px |

## 7. Redesign recommendations

No redesign needed. Apply LOGIN-01 and the a11y fixes. Consider making this page's restraint (one card, one primary, one secondary, lots of space) the reference for dashboard forms.

## 8. Final page assessment

- **Overall quality:** 4/5.
- **Most important problems:** LOGIN-A1, LOGIN-A2, LOGIN-01.
- **Redesign priority:** None.
- **Unverified areas:** the OTP flow (requires email delivery), Google OAuth (needs real Google accounts) and error-state copy for wrong credentials (not attempted, to avoid lockouts on the shared backend).
