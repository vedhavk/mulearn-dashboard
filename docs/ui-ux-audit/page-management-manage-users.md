# Manage Users

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-users` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-users/page.tsx) · [manage-user-page.tsx](../../src/features/manage-users/components/manage-user-page.tsx) · [user-form.tsx](../../src/features/manage-users/components/user-form.tsx) · [basic-info-section.tsx](../../src/features/manage-users/components/basic-info-section.tsx) · [college-section.tsx](../../src/features/manage-users/components/college-section.tsx) · [multi-select-dropdown.tsx](../../src/features/manage-users/components/multi-select-dropdown.tsx) |
| Purpose | Search all user accounts, edit a user's profile/affiliation/roles/interests, delete accounts, and export CSV. |
| Roles with access | `ADMIN_ROLES` = Admin ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-users/page.tsx), [route-access.ts:124-126](../../src/lib/auth/route-access.ts)). Reached from User Management → "Manage Users" ([management-sections.ts:65-72](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, toolbar (search, rows, Export CSV), 8-column table with edit/delete, delete modal, edit dialog (form header, basic info, college section, multi-selects, footer). |

## 2. Current UI analysis

- **Overall:** It is the most sensitive admin table (PII and account deletion), yet it has the weakest delete confirmation. The edit dialog is heavy and visually inconsistent.
- **Layout & hierarchy:** An eyebrow chip "User Management" + `CardTitle` "Manage Users" ([manage-user-page.tsx:94-105](../../src/features/manage-users/components/manage-user-page.tsx)). No header actions. Then the toolbar and table, and an edit `Dialog` ([175-210](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Typography & spacing:** The title is `text-2xl sm:text-3xl` in a `div` (DS-03). Inside the dialog the form renders an `h2` "Edit User" at `text-4xl sm:text-5xl` ([user-form.tsx:359-361](../../src/features/manage-users/components/user-form.tsx)), larger than any page title in the app. The footer buttons are `text-2xl` on mobile ([manage-user-page.tsx:195](../../src/features/manage-users/components/manage-user-page.tsx), [203](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Navigation:** No back link to User Management.
- **Component consistency:** Delete uses the shared `Modal` with generic copy. The multi-selects are custom comboboxes. The form uses `Form`/`FormField`.
- **Usability:** There is no "Add user", despite the card copy. Search covers name, email and MUID.

## 3. UI/UX issues (Category A)

### MGT-USERS-01 · Account deletion confirmed by a generic one-liner
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** The heading is "Delete" and the body is "Are you sure you want to delete this user?" ([manage-user-page.tsx:140-142](../../src/features/manage-users/components/manage-user-page.tsx)). There is no name, MUID, consequence or pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)). The delete is fire-and-forget ([manage-user-page.tsx:82-85](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** An admin can permanently delete the wrong person's account, with their karma history and roles, after a single generic prompt.
- **Why this priority:** An irreversible, high-impact destructive action with inadequate confirmation.
- **Suggested improvement:** `ConfirmDialog title={`Delete ${full_name}'s account?`} description={`${muid} · ${karma} karma. This permanently removes the account and cannot be undone.`}`. Require typing the MUID to enable "Delete account", and add `isPending`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-USERS-02 · Multi-select chips: unlabelled remove buttons nested in a nameless combobox
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin (keyboard / screen-reader users) |

- **Current problem:** The trigger is a `div role="combobox" tabIndex={0}` with no `aria-label` or `aria-labelledby` ([multi-select-dropdown.tsx:73-90](../../src/features/manage-users/components/multi-select-dropdown.tsx)). Each chip's ✕ `<button>` and the clear-all ✕ have no accessible name, and they are nested inside the combobox ([97-121](../../src/features/manage-users/components/multi-select-dropdown.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Screen readers announce "combobox" and then several "button"s. Admins can't tell which role or interest they are removing. Nested interactive elements also behave unpredictably.
- **Why this priority:** Unlabelled controls in the role/interest assignment fields.
- **Suggested improvement:** `aria-labelledby` pointing to the field label. `aria-label={`Remove ${option.label}`}` on each chip button and `aria-label="Clear all"` on the clear button. Move the chips outside the trigger element, or use shadcn `Command` + `Badge` chips.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-USERS-03 · Edit dialog typography is oversized and inconsistent
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The dialog hides its real `DialogHeader` (`sr-only`, [manage-user-page.tsx:177-182](../../src/features/manage-users/components/manage-user-page.tsx)) and the form draws its own centred header: a decorative check-in-circle icon and an `h2` at `text-4xl sm:text-5xl` ([user-form.tsx:353-365](../../src/features/manage-users/components/user-form.tsx)). The footer buttons are `h-12 text-2xl` on mobile, and the save button says "Done" ([manage-user-page.tsx:190-207](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** The 48 px header pushes the form down. The success-style check icon suggests the edit has already finished. "Done" doesn't say it saves.
- **Why this priority:** A visible inconsistency on the main edit flow.
- **Suggested improvement:** Use the standard `DialogHeader` (visible): `DialogTitle` "Edit {full_name}" with `DialogDescription` "{muid}". Remove the icon. Footer: "Cancel" and "Save changes" at the default button size.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-USERS-04 · Card copy promises "Add" but there is no add action; no `h1`
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The hub card and metadata say "Add, edit, and delete user accounts." ([management-sections.ts:67](../../src/lib/management-sections.ts), [page.tsx:8](../../src/app/(dashboard)/dashboard/management/manage-users/page.tsx)). The page has no create button. The title is a `CardTitle` `div` ([manage-user-page.tsx:101-103](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Evidence:** See the cited lines (DS-03).
- **User impact:** Admins look for an "Add user" that doesn't exist, and there is no page heading.
- **Why this priority:** Misleading copy on an entry point.
- **Suggested improvement:** Change the copy to "Find, edit and delete user accounts." Use `PageHeader title="Users"`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-USERS-05 · PII-heavy 8-column table with no mobile pattern
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Tablet/Mobile · Admin |

- **Current problem:** Full Name, Karma, MUID, Email, Mobile, Discord ID, Level and Created On are all always visible ([manage-user-page.tsx:127-136](../../src/features/manage-users/components/manage-user-page.tsx)), plus Sl.no and Actions. The column list is also duplicated ([145-154](../../src/features/manage-users/components/manage-user-page.tsx)).
- **Evidence:** See the cited lines (DS-14).
- **User impact:** On a tablet the email and phone of every user are shown in a scrolling grid, so the identifying columns (name, MUID) and the actions are never on screen together.
- **Why this priority:** Readability and privacy exposure.
- **Suggested improvement:** Show Name (with MUID under it), Email, Level and Karma. Hide Mobile, Discord ID and Created below `xl`, or reveal them in the edit dialog only.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-USERS-06 · Validation failures reported through a toast
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Invalid submits call `toast.error("Please fix form errors before saving")` ([user-form.tsx:306](../../src/features/manage-users/components/user-form.tsx), [329](../../src/features/manage-users/components/user-form.tsx)). In a long, scrolling dialog the invalid field may be off-screen. The interest-group limit is also toast-only ([user-form.tsx:290](../../src/features/manage-users/components/user-form.tsx)).
- **Evidence:** See the cited lines (DS-15).
- **User impact:** Admins have to hunt for the field that failed.
- **Why this priority:** Form friction.
- **Suggested improvement:** On invalid submit, call `form.setFocus(firstErrorField)` and scroll it into view. Show the IG limit as helper text under the field ("3 of 3 selected").

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-USERS-B1 · "Done" (save) button stays enabled while saving
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Edit a user. 2. Click Done twice quickly on a slow connection.
- **Expected:** The button is disabled with "Saving…".
- **Actual:** The footer submit button has no `disabled` prop ([manage-user-page.tsx:200-207](../../src/features/manage-users/components/manage-user-page.tsx)). The pending state (`updateUserMutation.isPending`, [user-form.tsx:146-153](../../src/features/manage-users/components/user-form.tsx)) lives inside `UserForm` and isn't passed up, so a second click submits again.
- **Fix:** Lift `isPending` through an `onPendingChange` prop, or move the footer inside `UserForm`, and disable it while saving.

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 10 columns fit only just. |
| Tablet 768×1024 | Horizontal scroll with the hidden scrollbar (DS-01). |
| Mobile 390×844 | The table is unusable. The edit dialog fills the screen (`max-w-[calc(100%-2rem)]`, base `max-h`), the form header uses about 150 px, and the footer buttons are `h-12 text-2xl`. The form sections switch to 2 columns from `sm` ([basic-info-section.tsx:253](../../src/features/manage-users/components/basic-info-section.tsx)), which is good. |

Recommended: a card list below `md` (name + MUID, email muted, level chip, `⋯`), and a compact dialog header.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-USERS-02 | Nameless combobox; unlabelled chip buttons | [multi-select-dropdown.tsx:73-121](../../src/features/manage-users/components/multi-select-dropdown.tsx) | High | `aria-labelledby`, button labels |
| MGT-USERS-01 | Destructive confirm without context | [manage-user-page.tsx:140-142](../../src/features/manage-users/components/manage-user-page.tsx) | High | Named `ConfirmDialog` |
| — | Edit/Delete icons labelled only "Edit"/"Delete" | [Table.tsx:238-276](../../src/components/dashboard/table/Table.tsx) | Medium | `Edit ${full_name}` |
| MGT-USERS-06 | Errors summarised in toast | [user-form.tsx:306](../../src/features/manage-users/components/user-form.tsx) | Medium | Focus first error |

## 7. Redesign recommendations

Not a full redesign. Fix the confirmation, the dialog header and the column priorities. Consider moving the edit flow from a dialog to a dedicated `/manage-users/[id]` page, because the form has many sections and a dialog is cramped on mobile.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — it works, but deletion is unsafe, there are accessibility gaps in the multi-selects, and the edit dialog is oversized.
- **Most important problems:** MGT-USERS-01, MGT-USERS-02, MGT-USERS-03, MGT-USERS-05.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real user volumes, the full behaviour of the edit form (location/college cascading was skimmed), and the behaviour of API errors (the list ignores `isError`, DS-11). Nothing was browser-tested.
