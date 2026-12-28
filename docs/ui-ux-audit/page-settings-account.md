# Change Password (Settings → Account)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/settings/account` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/settings/account/page.tsx) · [change-password-form.tsx](../../src/app/(dashboard)/dashboard/settings/account/change-password-form.tsx) · [use-change-password.ts](../../src/features/settings/hooks/use-change-password.ts) · [settings.schema.ts:3-16](../../src/features/settings/schemas/settings.schema.ts) |
| Purpose | Change the signed-in user's password. |
| Roles with access | Every signed-in user (no own entry in route-access; falls under `/dashboard/settings` `roles: []`). Reached only from the "Account" card on `/dashboard/settings`. |
| Roles tested in browser | Learner (desktop, tablet, mobile), Mentor, Enabler, Company (desktop). The form was **not submitted** (audit rule). |
| Sections inspected | Header, three password fields with visibility toggles, submit button, validation and success/error handling (source). |

## 2. Current UI analysis

- **Overall:** A small centred card, visually simple. The basics are mostly there (sr-only labels, show/hide toggles, client validation), but the toggles are unnamed, the password rules are hidden until you fail them, and the page layout fights the dashboard shell.
- **Layout & hierarchy:** One `h1` "Change Password" (page.tsx:10). The card sits inside `section.min-h-screen items-center` (page.tsx:7), so it is vertically centred in a 100vh box placed below the 68px top bar: the document becomes 1020px tall on a 900px screen and the sidebar's white background stops at 900px, leaving a grey patch bottom-left.
- **Typography & spacing:** `text-3xl` centred title plus a centred two-line instruction — a marketing/auth-screen style that differs from other dashboard forms. Inputs are 36px tall.
- **Navigation:** No Back / breadcrumb to Settings. On success the user is pushed to `/dashboard/profile` (use-change-password.ts:19), not back to Settings.
- **Component consistency:** Gradient pill submit button with glow (DS-13), 36px inputs; the sibling Organization form uses 48px `h-12` comboboxes.
- **Usability:** Visible text is placeholder-only; the minimum length (8) and "must differ from current" rules only appear as errors after submit.

## 3. UI/UX issues (Category A)

### SET-ACC-01 · Show/hide password buttons have no accessible name or state
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · all four roles |

- **Current problem:** Each eye button is `Button size="icon" variant="ghost"` containing only an `Eye`/`EyeOff` icon (change-password-form.tsx:65-77, 97-109, 127-139). No `aria-label`, no `aria-pressed`.
- **Evidence:** Automated results list 3 unnamed buttons on every viewport and role (`button .inline-flex items-center…`).
- **User impact:** Screen-reader users hear "button" three times with no idea what it does or whether the password is currently visible.
- **Why this priority:** Un-named controls inside the only form on the page (critical a11y).
- **Suggested improvement:** `aria-label={show.current ? "Hide current password" : "Show current password"}` and `aria-pressed={show.current}`; same for the other two. Extract a shared `PasswordInput` (the login/register pages likely have the same pattern).

![Change password form at 1440×900](assets/settings-account/student-desktop.png)

### SET-ACC-02 · Labels are visually hidden; placeholders do the labelling
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Labels exist but are `sr-only` (form.tsx:54, 86, 116); sighted users only see placeholders, which vanish when typing (DS-15).
- **Evidence:** Screenshot shows only "Current Password / New Password / Confirm New Password" placeholder text.
- **User impact:** Once a field is filled (and masked), sighted users can't tell which of three identical-looking dots fields is which — a real risk of typing the new password into "Current".
- **Why this priority:** Readability/workflow friction on a security form; screen readers are covered.
- **Suggested improvement:** Make the labels visible above each input (`FormLabel`), keep placeholders empty or as hints.

### SET-ACC-03 · Password rules are revealed only after failing them
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Rules live only in the zod schema: min 8 chars, new ≠ current, confirm must match (settings.schema.ts:3-16). Nothing on screen states them before submit.
- **Evidence:** Source; screenshot shows no hint text.
- **User impact:** Trial-and-error, and users don't learn whether the backend has stricter rules.
- **Why this priority:** Workflow friction.
- **Suggested improvement:** Add a hint under "New password" ("At least 8 characters, different from your current password"), ideally with live check marks.

### SET-ACC-04 · Error messages are not connected to their inputs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Errors render as `<p className="text-sm text-destructive">` (form.tsx:79-83, 111-113, 141-145) with no `id`, no `aria-describedby` on the input and no `aria-invalid`, so the `Input`'s built-in `aria-invalid:` styles (input.tsx:7) never fire either.
- **Evidence:** Source.
- **User impact:** Screen-reader users are not told which field failed; sighted users don't get the red border the design system already supports.
- **Why this priority:** Form a11y gap; DS-15.
- **Suggested improvement:** Use `FormField`/`FormControl`/`FormMessage`, which wire `aria-invalid` and `aria-describedby` automatically.

### SET-ACC-05 · No `autocomplete` hints for password managers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Inputs have no `autoComplete` (form.tsx:58-64, 90-96, 120-126).
- **Evidence:** Source.
- **User impact:** Browsers and password managers can't autofill the current password or offer to generate/save the new one, which pushes users to weak, memorable passwords.
- **Why this priority:** Security-relevant usability gap.
- **Suggested improvement:** `autoComplete="current-password"` on the first field and `"new-password"` on the other two; add a hidden `username` field with the user's email/µID for managers that need it.

### SET-ACC-06 · Full-height centring breaks the dashboard layout
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** `section.flex min-h-screen items-center justify-center` (page.tsx:7) inside a shell that already has a 68px top bar and padding.
- **Evidence:** `scrollHeight` 1020 at 900px viewport (results JSON). Screenshot: sidebar background ends at y≈900 leaving a grey block bottom-left; ~220px empty above the card.
- **User impact:** The page scrolls for no reason; on short laptops the submit button can fall below the fold; looks broken.
- **Why this priority:** Visible layout defect on desktop.
- **Suggested improvement:** Drop `min-h-screen`/centring; left-align a `max-w-md` form under a `PageHeader` with a "← Settings" back link, like other settings pages.

### SET-ACC-07 · Success sends the user to Profile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** `onSuccess` shows a toast and `router.push("/dashboard/profile")` (use-change-password.ts:15-20).
- **Evidence:** Source (form not submitted).
- **User impact:** Unexpected context switch; the toast is the only confirmation and disappears quickly. Nothing tells users whether other sessions were signed out.
- **Why this priority:** Minor flow oddity.
- **Suggested improvement:** Stay on the page, reset the form and show an inline success `Alert` ("Password updated. You're still signed in on this device.").

### SET-ACC-08 · Decorative submit button and contrast
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Full-width gradient pill with glow; white on `#2e85fe` measured 3.88:1 by the probe (DS-18, DS-13).
- **Evidence:** `probe.js` low-contrast list: "Change Password 14px cr 3.88".
- **User impact:** Slightly low legibility; style differs from other forms.
- **Why this priority:** Shared issue, cosmetic here.
- **Suggested improvement:** Follow DS-18 fix; use the standard primary button width (auto) aligned left.

## 4. Functional bugs (Category B)

No functional bugs found. (Submission, server errors and the success redirect were not exercised, per audit rules.)

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` for non-company roles (DS-23); Mentor `400 mentor/status/`, `403 mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Card centred in an over-tall box; page scrolls to 1020px; sidebar background ends early (SET-ACC-06). |
| Tablet 768×1024 | Same pattern, scrollHeight 1144px on a 1024px screen. |
| Mobile 390×844 | Card fits width; ~200px blank above it because of vertical centring; scrollHeight 956px. Eye buttons are 36px (DS-09). |

![Change password at 390px](assets/settings-account/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SET-ACC-A1 | 3 unnamed icon buttons, no `aria-pressed` | Automated results, form.tsx:65-139 | High | `aria-label` + `aria-pressed` |
| SET-ACC-A2 | Errors not linked (`aria-describedby`/`aria-invalid` missing) | form.tsx:79-145 | Medium | `FormMessage` pattern |
| SET-ACC-A3 | Labels `sr-only`; placeholder as visible label | form.tsx:54,86,116 | Medium | Visible labels |
| SET-ACC-A4 | No `autocomplete` tokens (WCAG 1.3.5 Identify Input Purpose) | form.tsx:58-126 | Medium | `current-password`/`new-password` |
| SET-ACC-A5 | Primary button contrast 3.88:1 | probe.js | Medium | DS-18 |

## 7. Redesign recommendations

Not needed as a standalone page. Fold the form into the single Settings page proposed in [page-settings.md §7](page-settings.md#7-redesign-recommendations): left-aligned, visible labels, live rule checklist, inline success alert.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the form works, but unnamed toggles, hidden rules, missing autocomplete and an over-tall centred layout make it feel unfinished.
- **Most important problems:** SET-ACC-01, SET-ACC-05, SET-ACC-03, SET-ACC-06.
- **Redesign priority:** Low (fixes are local; merge into Settings page).
- **Unverified areas:** Submitting (validation messages, server errors, redirect) not exercised; dark mode not checked.
