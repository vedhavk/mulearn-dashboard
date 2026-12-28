# Organization Settings (Change Organization)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/settings/organization` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/settings/organization/page.tsx) · [organization-settings-client.tsx](../../src/app/(dashboard)/dashboard/settings/organization/organization-settings-client.tsx) · [combobox.tsx](../../src/components/ui/combobox.tsx) · [use-change-organization.ts](../../src/features/settings/hooks/use-change-organization.ts) · [settings.schema.ts](../../src/features/settings/schemas/settings.schema.ts) |
| Purpose | Lets a user change their college, department and graduation year. |
| Roles with access | `CAMPUS_SETTINGS_ROLES` ([route-access.ts:60](../../src/lib/auth/route-access.ts), [roles.ts:193-215](../../src/lib/auth/roles.ts)): every role except Company, so it includes Student (Learner), Mentor, Suspended and Pre Member. The server page also calls `requireRole(CAMPUS_SETTINGS_ROLES)` (page.tsx:12). The only way in is the "Campus" card on `/dashboard/settings` (settings/page.tsx:48-69); there is no sidebar entry. |
| Roles tested in browser | Learner (Student), screenshot at 1440×900. A Mentor screenshot (`assets/settings-organization/mentor-desktop.png`) exists but was not reviewed for this doc. All other findings come from source only. |
| Sections inspected | Header, college combobox, department combobox, graduation year input, submit button, success and error handling. |

## 2. Current UI analysis

- **Overall:** One small centred form card on a mostly empty page. It is simple and works, but it has no labels, doesn't show the user's current organization, and the wording doesn't match how the user got here.
- **Layout & hierarchy:** One `h1` ("Change Organization", client.tsx:53), which matches the automated check (h1=1). The card is centred with `min-h-screen items-center` (client.tsx:50) inside the dashboard content card. The screenshot shows about 240px of empty space above the form and below it.
- **Typography & spacing:** `text-3xl` h1 with an ad-hoc header instead of `PageHeader` (DS-03). Spacing is consistent (`space-y-6`).
- **Navigation:** No breadcrumb or Back link to `/dashboard/settings`. The tab title, the link that leads here and the h1 all use different names (see SET-ORG-03).
- **Component consistency:** Two `Combobox` fields are `h-12 rounded-xl bg-muted/50` (combobox.tsx:128-129), but the year field is the default `Input`, which is shorter, has no fill and has smaller corners. You can see this mismatch in the screenshot. The submit button is a full-width blue pill with a glow.
- **Usability:** Every field is placeholder-only. The current college, department and year aren't shown, so the user can't tell what they are changing.

## 3. UI/UX issues (Category A)

### SET-ORG-01 · All three fields have no visible or accessible label
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** The college and department comboboxes are labelled only by `placeholder` (client.tsx:70, :91), and so is graduation year (client.tsx:108). No `<Label>`, `aria-label` or `FormLabel` is used anywhere. The shared `Combobox` renders a bare `<Input>` with no label prop (combobox.tsx:112-131).
- **Evidence:** The automated check found 3 unlabeled inputs. In the screenshot the only text on the fields is placeholder text. When a field has a value, the placeholder disappears and nothing says what the field is.
- **User impact:** Screen-reader users hear "edit text" three times. Sighted users lose the field's meaning once it is filled in, and Graduation Year looks like any other number box.
- **Why this priority:** The primary inputs on the page have no label, which is a critical a11y failure under the rubric (DS-15).
- **Suggested improvement:** Use the project's `Form`/`FormField`/`FormLabel`/`FormMessage` pattern. Add visible labels "College", "Department" and "Graduation year (optional)". Add a `label`/`aria-labelledby` pass-through prop to `Combobox` so every caller benefits.

![Change Organization form as a Learner at 1440×900](assets/settings-organization/student-desktop.png)

### SET-ORG-02 · The current organization isn't shown
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Default values are empty strings (client.tsx:32-36). The page never reads the user's current college, department or year.
- **Evidence:** The screenshot shows three empty fields.
- **User impact:** Users can't see what they are about to replace. To change only the graduation year, they have to search for and pick their college and department again.
- **Why this priority:** Friction in the page's only workflow.
- **Suggested improvement:** Add a "Current: <College> · <Department> · <Year>" summary line under the h1. Prefill the form from profile/user-info and pass `selectedLabel` to `Combobox` (it already supports this, combobox.tsx:33, :64-66).

### SET-ORG-03 · Four different names for one page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The settings hub card calls it "Campus" with the text "Change your campus details." (settings/page.tsx:56-58). The tab title is "Organization Settings" (page.tsx:7). The h1 is "Change Organization" (client.tsx:53) and the subtitle says "college details" (client.tsx:55). The button repeats "Change Organization" (client.tsx:128).
- **Evidence:** The h1, subtitle and button are visible in the screenshot. The other names are in source.
- **User impact:** "Organization" sounds like a company or club, while users clicked "Campus". Mentors may not have a "college" at all.
- **Why this priority:** A visible naming mismatch between the entry point and the page.
- **Suggested improvement:** Use one name. Set the h1 and tab title to "Campus details" and the subtitle to "Update the college, department and graduation year shown on your profile." Rename the button to "Save campus details".

### SET-ORG-04 · Ad-hoc vertically centred layout leaves the page mostly empty, with no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** `section` uses `flex min-h-screen items-center justify-center` (client.tsx:50) inside the dashboard content card. The header is ad-hoc instead of `PageHeader`, and there is no Back link to Settings.
- **Evidence:** In the screenshot the form starts about 320px down, with a large blank area above and below it. The only way back is the sidebar "Settings" item, which isn't highlighted on this sub-route.
- **User impact:** The form looks like a standalone login-style screen instead of a settings sub-page. Users on short screens must scroll past blank space.
- **Why this priority:** Visible inconsistency and navigation friction (DS-03).
- **Suggested improvement:** Drop `min-h-screen items-center`. Use `PageHeader` with a "← Settings" back link and place the form in a top-aligned `max-w-xl` card, the same as `/dashboard/settings/account`.

### SET-ORG-05 · Graduation year field looks different from the other two fields
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** The comboboxes are `h-12 rounded-xl bg-muted/50` (combobox.tsx:128-129). The year field is a plain `Input` with a stray `pr-10` (client.tsx:109).
- **Evidence:** In the screenshot the year box is visibly shorter, white instead of tinted, and has a smaller radius.
- **User impact:** It looks like a different kind of control, or a disabled one. This is cosmetic.
- **Why this priority:** Cosmetic only.
- **Suggested improvement:** Give the year field the same `h-12 rounded-xl bg-muted/50` classes, or better, a `Select` of plausible years (current year −10 … +6) so users don't have to type.

### SET-ORG-06 · Decorative gradient and glow on the submit button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** The full-width pill button has a blue gradient and a coloured glow shadow (from the default Button styling).
- **Evidence:** Visible in the screenshot.
- **User impact:** Adds no meaning (DS-13), and it differs from the flat buttons on the settings hub.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the flat primary button. Right-align it at its natural width on desktop and make it full width only below `sm`.

### SET-ORG-07 · Errors from the server appear only as toasts
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Learner |

- **Current problem:** Validation errors render inline (client.tsx:74-78), but backend errors such as an invalid department for the chosen college show only `toast.error(msg)` (use-change-organization.ts:20, :29-33).
- **Evidence:** No `setError` call. The error text disappears with the toast.
- **User impact:** Users may miss why the change failed. This breaks the project's own form a11y baseline (DS-15).
- **Why this priority:** Workflow friction on the only action.
- **Suggested improvement:** Map `res.message` field errors to `setError(field, …)`. Show a general failure in an inline `Alert` above the button as well as the toast.

## 4. Functional bugs (Category B)

### SET-ORG-B1 · Graduation year is optional in the schema but required in the HTML
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open the page as a Mentor or anyone without a graduation year. 2. Pick a college and department and leave Graduation Year empty. 3. Submit.
- **Expected:** The form submits, because the schema marks `graduation_year` as `.optional()` (settings.schema.ts:80-85).
- **Actual:** The input has a native `required` attribute (client.tsx:116), so the browser blocks submission with its own tooltip and the zod rules never run. Users who don't have a graduation year can't save.

### SET-ORG-B2 · A rejected mutation becomes an unhandled promise rejection
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Submit while the API returns a network or 5xx error.
- **Expected:** The error toast appears and nothing else happens.
- **Actual:** `onSubmit` awaits `mutateAsync` without try/catch (client.tsx:39-42). `onError` shows the toast, but `mutateAsync` still rejects, and react-hook-form re-throws it as an uncaught error in the console. The UI recovers because `isPending` resets. Use `mutate(values, { onSuccess })` or wrap it in try/catch.

### Not a bug: Learner and Mentor access is intended
The browser run reached this page as a Learner and a Mentor, and that was first suspected to be a missing route guard. The source shows the guard works as designed. `CAMPUS_SETTINGS_ROLES` explicitly lists `ROLES.STUDENT` and `ROLES.MENTOR` (roles.ts:193-215; its doc comment says "Excludes Company accounts"), and `requireRole` (server.ts:126-136) redirects only roles outside that list. If Learners and Mentors *should not* change their organization, that is a product decision to make in `roles.ts`. It is not a frontend guard failure. Only a Company account would be redirected, and that was not tested.

_Backend observations_ (not investigated, not fixed): none observed. The contents of the college and department search responses weren't checked.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Confirmed: the form works but sits in a mostly blank, vertically centred area (SET-ORG-04). |
| Tablet 768×1024 | From source: `max-w-xl w-full px-4` (client.tsx:50-51), so the layout holds. `min-h-screen` adds even more blank space on tall screens. |
| Mobile 390×844 | From source: `px-6 py-12` inside `px-4` leaves about 310px for the fields, which is fine. The combobox dropdown is `absolute` with `max-h-75` (combobox.tsx:143-144) and may run past the bottom of the viewport when the on-screen keyboard is open. Not verified. |

Recommended: top-align the form, remove `min-h-screen`, and keep full-width buttons only below `sm`.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SET-ORG-01 | 3 inputs without labels | Automated check, client.tsx:70/91/108 | High | `FormLabel` + `Combobox` label prop |
| SET-ORG-A1 | `Combobox` has no combobox ARIA: no `role="combobox"`, `aria-expanded`, `aria-controls` or `role="listbox"/"option"`, no arrow-key navigation, and no Escape to close (it closes only on outside mousedown) | combobox.tsx:89-107, :112-131, :172-191 | High | Rebuild on the shadcn `Command` + `Popover` pattern (cmdk gives listbox semantics and arrow-key handling) |
| SET-ORG-A2 | Loading state "Searching..." isn't announced | combobox.tsx:145-148 | Low | `role="status" aria-live="polite"` |
| SET-ORG-07 | Server errors appear only in toasts | use-change-organization.ts:20 | Medium | Inline `FormMessage` / `Alert` |
| — | Button touch target `h-9` (DS-09), glow (DS-13) | screenshot | Low | See DS refs |

## 7. Redesign recommendations

Not a major redesign. A small restructure fixes SET-ORG-01 to 05:

```text
┌ PageHeader ───────────────────────────────────────────┐
│ ← Settings                                             │
│ Campus details                                         │
│ Update the college, department and graduation year     │
│ shown on your profile.                                 │
└────────────────────────────────────────────────────────┘
┌ Card (max-w-xl, top-aligned) ─────────────────────────┐
│ Current: Govt. Engg. College · CSE · 2027              │
│                                                        │
│ College *                                              │
│ [ Govt. Engg. College, Thrissur            ▾ ]         │
│ Department *                                           │
│ [ Computer Science                         ▾ ]         │
│ Graduation year (optional)                             │
│ [ 2027 ▾ ]                                             │
│                                   [ Cancel ] [ Save ]  │
└────────────────────────────────────────────────────────┘
```

Components: `PageHeader`, `Form`/`FormField`/`FormLabel`/`FormMessage`, a `Combobox` rebuilt on `Command`+`Popover`, and `Select` for the year.

## 8. Final page assessment

- **Overall quality:** 2.5/5. It works and has few moving parts, but the form has no labels, the combobox isn't accessible, the page doesn't show current values, and the year field blocks submission.
- **Most important problems:** SET-ORG-01, SET-ORG-A1, SET-ORG-B1, SET-ORG-02.
- **Redesign priority:** Low.
- **Unverified areas:** tablet and mobile rendering (only a desktop Learner screenshot was reviewed); the Mentor screenshot; how real data looks (long college names in the combobox); how the page behaves when the API errors; the Company redirect.
