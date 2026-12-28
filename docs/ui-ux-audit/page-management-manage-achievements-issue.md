# Issue / Revoke Achievement

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/issue` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/issue/page.tsx) · [issue-revoke-panel.tsx](../../src/features/achievements/components/issue-revoke-panel.tsx) |
| Purpose | Find one user, see every achievement with whether they hold it, and manually issue or revoke individual achievements. |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-achievements/issue/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, "Select User" search + selected-user chip, empty state, achievement filters (text, type, status), achievement rows with Issue/Revoke, Issue/Revoke confirmation dialog with optional revocation reason. |

## 2. Current UI analysis

- **Overall:** A sensible "pick a user → act per achievement" flow with a good empty state, a confirmation with an optional reason for revokes, and mobile-aware rows. Held back by the inaccessible user picker, button-only status, and a nested scroll box.
- **Layout & hierarchy:** `h2` + instructions ([issue-revoke-panel.tsx:371-377](../../src/features/achievements/components/issue-revoke-panel.tsx)); "Select User" block `max-w-md` (380-477); dashed empty state (480-494) or separator + "Achievements List" header with "x of y" count (501-509), filters (512-548) and a scroll list (551-577).
- **Typography & spacing:** No `h1` (DS-03); "Achievements List" sub-heading is a `<span>` (503-505), not a heading.
- **Navigation:** No back link (MGT-ACH-02).
- **Component consistency:** Same hand-rolled user dropdown as Simulate and Logs. Issue button and dialog icon use raw `emerald-*` palette colours ([lines 130, 251](../../src/features/achievements/components/issue-revoke-panel.tsx)) while everything else uses `success` tokens (DS-08). Revoke confirm uses `variant="destructive"` (DS-06).
- **Usability:** Filters reset when the user changes (319-324) — good. Rows stack on mobile with full-width action buttons (214, 246) — good.

## 3. UI/UX issues (Category A)

### MGT-ACH-ISSUE-01 · No page `h1`, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Title is `<h2>` ([issue-revoke-panel.tsx:372](../../src/features/achievements/components/issue-revoke-panel.tsx)); no back link ([page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/issue/page.tsx)).
- **Evidence:** cited lines; MGT-ACH-01/02.
- **User impact:** Lost place; no page heading.
- **Why this priority:** Navigation friction.
- **Suggested improvement:** Module tab shell (MGT-ACH-01).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-02 · "Select User" picker is not keyboard/screen-reader operable
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** `<Label>Select User</Label>` has no `htmlFor` and the `Input` no `id` ([issue-revoke-panel.tsx:381-398](../../src/features/achievements/components/issue-revoke-panel.tsx)), so the field is unnamed. Results are plain `button`s in a `div` (399-447) with no combobox/listbox roles, no `aria-expanded`, no arrow keys; a 150ms `onBlur` timer (395) closes the list when the user tabs toward it.
- **Evidence:** cited lines.
- **User impact:** Keyboard-only and screen-reader admins cannot select a user, which blocks the whole page.
- **Why this priority:** Un-operable primary control.
- **Suggested improvement:** Shared `UserSearchCombobox` (shadcn `Command` + `Popover`) with `<Label htmlFor="issue-user">User</Label>`; same component on Simulate and Logs.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-03 · Held/not-held status is shown only by which button appears
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** A row shows "Issue" (green outline) if the user lacks the achievement and "Revoke" (red outline) if they hold it ([issue-revoke-panel.tsx:247-267](../../src/features/achievements/components/issue-revoke-panel.tsx)). There is no "Held"/"Not held" label or issued date, so status must be inferred from a verb and its colour.
- **Evidence:** cited lines.
- **User impact:** Scanning 50 rows to see what a user has is slow and error-prone; a misclick on a same-position button does the opposite action (mitigated by the confirm dialog).
- **Why this priority:** Readability of the page's main list.
- **Suggested improvement:** Add a status chip before the action: `✓ Held · 12 Mar 2026` (neutral text + icon) or `Not held`. Optionally sort Held first, matching the "Already issued" filter.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-04 · Nested 60vh scroll box inside the page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · Admin |

- **Current problem:** The list is `max-h-[60vh] overflow-y-auto` ([issue-revoke-panel.tsx:551](../../src/features/achievements/components/issue-revoke-panel.tsx)) inside an already scrolling page, with scrollbars hidden app-wide (DS-01).
- **Evidence:** cited line.
- **User impact:** On mobile two scroll areas compete — swipes either scroll the list or the page unpredictably — and nothing shows that the list continues.
- **Why this priority:** Mobile navigation friction on the main list.
- **Suggested improvement:** Remove `max-h-[60vh] overflow-y-auto`; let the page scroll and make the filter row `sticky top-0 bg-background z-10`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-05 · Filter controls unlabelled; misleading empty message
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Text filter, Type and Status selects have no labels/`aria-label` ([issue-revoke-panel.tsx:514-547](../../src/features/achievements/components/issue-revoke-panel.tsx)); placeholder "Filter achievements by name..." while it also matches description and type (341-344).
- **Evidence:** cited lines (DS-15).
- **User impact:** Screen readers announce "combobox, All Types" with no field name.
- **Why this priority:** Minor a11y/copy.
- **Suggested improvement:** `aria-label="Filter achievements"`, `aria-label="Type"`, `aria-label="Status"`; placeholder "Filter by name, type or description".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-06 · Failed load shows "No achievements found."
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Only `data`/`isLoading` read from `useAllAchievementsForUser` ([issue-revoke-panel.tsx:295-296](../../src/features/achievements/components/issue-revoke-panel.tsx)); errors render "No achievements found." (559-564) (DS-11).
- **Evidence:** cited lines.
- **User impact:** Admin may think the system has no achievements for this user.
- **Why this priority:** Misleading state.
- **Suggested improvement:** `InlineErrorFallback` with Retry.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-ISSUE-07 · Raw emerald colours break the token system and dark mode
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** `text-emerald-600 border-emerald-200 hover:bg-emerald-50 hover:text-emerald-700` on the Issue button ([issue-revoke-panel.tsx:251](../../src/features/achievements/components/issue-revoke-panel.tsx)) and `text-emerald-500` on the dialog icon (130). No `dark:` variants, so hover becomes a near-white flash in dark mode (DS-08).
- **Evidence:** cited lines.
- **User impact:** Visual inconsistency; harsh hover in dark theme.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `Button variant="outline"` with `text-success border-success/30 hover:bg-success/10`, or simply `variant="default" size="sm"` for Issue.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-ISSUE-B1 · Empty-list message ignores the Type/Status filters
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Select a user who holds no achievements. 2. Set Status = "Already Issued" (leave the text filter empty).
- **Expected:** "No achievements match your filter."
- **Actual:** "No achievements found." — the condition checks only `search` ([issue-revoke-panel.tsx:561-563](../../src/features/achievements/components/issue-revoke-panel.tsx)), so the admin may think the catalogue is empty.
- **Fix direction:** Use `search || selectedType !== "all" || selectedStatus !== "all"` and add a "Clear filters" button.

_Backend observations_ (not investigated): none from source.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Picker limited to `max-w-md`, filters `max-w-2xl`, rows full width; fine. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | Rows stack: info then a top-bordered full-width action button (good, [lines 214, 246](../../src/features/achievements/components/issue-revoke-panel.tsx)). Filters stack to full width (good). Nested 60vh scroll (ISSUE-04). Clear-selection button is `size-8` (32px, DS-09). Dialog `sm:max-w-md` fits. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| ISSUE-02 | Unnamed search input; dropdown lacks combobox semantics/keyboard | [issue-revoke-panel.tsx:381-447](../../src/features/achievements/components/issue-revoke-panel.tsx) | High | `Command` combobox + `Label htmlFor` |
| ISSUE-03 | Status conveyed by button verb/colour only | [issue-revoke-panel.tsx:247-267](../../src/features/achievements/components/issue-revoke-panel.tsx) | Medium | Status chip with text |
| ISSUE-05 | Filters unlabelled | [issue-revoke-panel.tsx:514-547](../../src/features/achievements/components/issue-revoke-panel.tsx) | Low | `aria-label`s |
| — | Issue/Revoke buttons don't name the achievement | [issue-revoke-panel.tsx:255, 265](../../src/features/achievements/components/issue-revoke-panel.tsx) | Low | `aria-label="Issue {name}"` / `"Revoke {name}"` |
| — | Revoke reason textarea correctly labelled | [issue-revoke-panel.tsx:153-163](../../src/features/achievements/components/issue-revoke-panel.tsx) | — | Good |

## 7. Redesign recommendations

Not needed beyond the shared user picker (SIM/ISSUE-02), status chips and removing the nested scroll.

## 8. Final page assessment

- **Overall quality:** 3/5 — clear flow and good mobile rows, but the entry control is inaccessible and status is implicit.
- **Most important problems:** MGT-ACH-ISSUE-02, MGT-ACH-ISSUE-03, MGT-ACH-ISSUE-04, MGT-ACH-ISSUE-06.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; achievements per user; whether issuing notifies the user (affects whether the Issue confirmation is warranted); behaviour of API errors; since not browser-tested.
