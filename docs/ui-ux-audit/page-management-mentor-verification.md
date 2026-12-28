# Mentor Verification (redirect → Role Verification › Mentor tab)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/mentor-verification` (redirects to `/dashboard/management/role-verification?tab=mentor`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/mentor-verification/page.tsx) · [tabs.ts](../../src/features/role-verification/lib/tabs.ts) · destination content [mentor-verification-page.tsx](../../src/features/mentor/admin/components/mentor-verification-page.tsx) (`MentorVerificationPanel`) · [mentor-verify-dialog.tsx](../../src/features/mentor/admin/components/mentor-verify-dialog.tsx) · [mentor-application-sheet.tsx](../../src/features/mentor/admin/components/mentor-application-sheet.tsx) |
| Purpose | Legacy URL kept alive after mentor verification was merged into the unified Role Verification page (comment `page.tsx:4`). The audit covers the redirect and the Mentor tab it lands on; page chrome (title, top-level tabs) is in [page-management-role-verification.md](page-management-role-verification.md). |
| Roles with access | Admins ([route-access.ts:130-131](../../src/lib/auth/route-access.ts)); destination enforces `requireRole(ADMIN_ROLES)` (`role-verification/page.tsx:13`). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Redirect, Mentor tab: search/rows toolbar, "Assign mentors", sub-tabs (Pending, All Applications, Change Requests, Roster, Deactivated), application table + row actions, verify dialog, application sheet, revoke-tier confirm. |

## 2. Current UI analysis

- **Overall:** The redirect itself is correct (`redirect(verificationTabHref("mentor"))`, `page.tsx:5-7`). The destination Mentor tab is the most mature review UI in Management (shared `RowActionButton`, required rejection note with `FormMessage`, sheet for details), but it is a full sub-application with its own five tabs nested inside the page's four tabs.
- **Layout & hierarchy:** Page h1 "Role Verification" → top tabs → toolbar + "Assign mentors" → sub-tabs → table.
- **Typography & spacing:** Standard shadcn sizes; no micro type.
- **Navigation:** No breadcrumb/back link to the Verification Portal; mentor verification is not named anywhere in the page title.
- **Component consistency:** Good — `TableTop`, `THead`, `RowActionButton`, `ConfirmDialog`, shadcn `Tabs`, `Sheet`, RHF form.
- **Usability:** The single search box and rows-per-page control above the sub-tabs only affect three of the five sub-tabs.

## 3. UI/UX issues (Category A)

### MGT-MVER-01 · Entry points don't say "Mentor"; two "Role Verification" cards land on different tabs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Mentor verification is now reachable only as the default tab of a page titled "Role Verification". The User Management hub's "Role Verification" card links to `?tab=enabler` ([management-sections.ts:89-95](../../src/lib/management-sections.ts)) while the Verification Portal's "Role Verification" card links to the bare page (default `mentor`, `:103-105`; [tabs.ts:26](../../src/features/role-verification/lib/tabs.ts)). Descriptions also differ ("Verify and assign roles to users." vs "Review mentor, enabler, organization and company requests.").
- **Evidence:** Code above.
- **User impact:** Admins looking for "mentor applications" must know they live under "Role Verification"; the same card name opens different queues.
- **Why this priority:** Navigation/IA inconsistency.
- **Suggested improvement:** Rename the page "Verification requests" (or keep "Role verification" but show the pending count per tab in the tab labels: `Mentor (12) | Enabler (3) | Organization (5) | Company (1)`); make both hub cards link to the same default and use the same description.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-MVER-02 · Two levels of tabs (page tabs → five mentor sub-tabs)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Under the page tablist (`role-verification-client.tsx:40-62`) the Mentor panel renders its own `Tabs`: Pending, All Applications, Change Requests, Roster, Deactivated (`mentor-verification-page.tsx:306-336`). Roster/Deactivated are mentor *management*, not verification.
- **Evidence:** Code above.
- **User impact:** Deep, easily-lost navigation; the sub-tab state is not in the URL, so links from the hub always land on "Pending".
- **Why this priority:** IA friction on the main admin review page.
- **Suggested improvement:** Keep verification sub-tabs (Pending, Change requests, All) here; move Roster and Deactivated to a "Mentors" management page (or the User Management hub). Persist the sub-tab in `?tab=mentor&view=pending`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-MVER-03 · Shared search / rows-per-page silently ignored on Roster and Deactivated
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The `TableTop` search and rows control sits above all sub-tabs (`mentor-verification-page.tsx:279-298`) but only feeds the Pending/All/Change-request queries (`:253-272`). `MentorRosterTab` and `DeactivatedMentorsTab` keep their own page/filter state and never read the search ([mentor-roster-tab.tsx:292-300](../../src/features/mentor/admin/components/mentor-roster-tab.tsx), [deactivated-mentors-tab.tsx:27](../../src/features/mentor/admin/components/deactivated-mentors-tab.tsx)).
- **Evidence:** Code above.
- **User impact:** Typing a name on Roster does nothing, which looks like "no results" or a broken search.
- **Why this priority:** Control that appears to work but doesn't.
- **Suggested improvement:** Move the toolbar inside each `TabsContent` (one per table), or pass `search` into the Roster/Deactivated hooks.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-MVER-04 · Up to five icon actions per row; the details sheet can't approve or reject
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Rows show View, Approve, Reject, Scopes, Revoke tier as icon-only buttons (`:165-198`). The View sheet (`MentorApplicationSheet`) is read-only, whereas the Organization and Company tabs' sheets include Approve/Reject (`onApprove`/`onReject` props, see [page-management-organizations-verify.md](page-management-organizations-verify.md)).
- **Evidence:** Code above. Buttons are accessible (`RowActionButton` sets `aria-label` + tooltip).
- **User impact:** Dense icon strip; reviewers read the application in the sheet, then must close it and find the right icon on the row.
- **Why this priority:** Minor workflow friction.
- **Suggested improvement:** Add Approve/Reject buttons to the sheet footer (as on the Company/Org sheets); collapse Scopes + Revoke tier into a ⋯ `DropdownMenu`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-MVER-05 · Empty state uses a success icon and the same text on every sub-tab
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Any empty list (including a search with no matches, and Change Requests) shows `<CheckCircle/> No applications found.` (`:139-146`) — not `StateDisplay` (DS-11).
- **Evidence:** Code above.
- **User impact:** A green-tick-like icon for "no search results"; no hint to clear the search.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `StateDisplay` with context: "No pending applications — you're all caught up" vs "No results for “anu”. Clear search".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-MVER-06 · "Assign mentors" competes with the review queue
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** A solid primary "Assign mentors" button sits beside the search, above the review queue (`:300-303`); it is a different task (direct assignment) from reviewing applications.
- **Evidence:** Code above.
- **User impact:** Visual priority goes to the secondary task.
- **Why this priority:** Cosmetic hierarchy.
- **Suggested improvement:** `variant="outline"`, or move it to the Roster view proposed in MGT-MVER-02.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-MVER-B1 · Rejection note carries over to the next applicant
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Click Reject on applicant A, type a note, Cancel (or submit successfully). 2. Click Reject on applicant B.
- **Expected:** Empty note field.
- **Actual:** `MentorVerifyDialog` is always mounted (`mentor-verification-page.tsx:425-430`) and its `useForm` default is set once (`mentor-verify-dialog.tsx:77-80`); nothing calls `rejectForm.reset()` on open, mentor change or success. Applicant A's note is pre-filled for B and can be sent to the wrong person (the applicant sees this note, `:304-306`).
- Fix: `useEffect(() => { if (open) rejectForm.reset({ verification_note: "" }) }, [open, mentor?.id])`.

_Backend observations_ (not investigated, not fixed): the Mentor panel fires three list requests (Pending, All, Change Requests) on mount and on every search change regardless of the visible sub-tab (`mentor-verification-page.tsx:253-272`), contrary to the parent's comment that "only one list request runs at a time" (`role-verification-client.tsx:64`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Toolbar + button on one row; 5 columns + up to 5 action icons fit. |
| Tablet 768×1024 | Sub-tab `TabsList` (5 triggers with icons + count badges) may overflow its container — shadcn `TabsList` does not scroll by default. Needs verification. |
| Mobile 390×844 | Toolbar stacks; sub-tabs very likely overflow/clip at 390 px; table horizontal scroll only (DS-14); action icons `h-8 w-8` (DS-09). |

Recommended: make the sub-tab list `overflow-x-auto` or replace with a `Select` under `md` (as Session Verification does).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-MVER-03 | Search control has no effect on 2 of 5 views (misleading control) | `mentor-verification-page.tsx:279-298` | Medium | Per-tab toolbar |
| MGT-MVER-B1 | Stale note pre-filled | `mentor-verify-dialog.tsx:77-80` | Medium | Reset on open |
| — | Sort buttons in `THead` are icon-only `Button`s with no label | [Thead.tsx:44-51](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label="Sort by {label}"` |
| — | Positive: `RowActionButton` names, `FormLabel` + `FormMessage` on rejection note | `:165-198`; `mentor-verify-dialog.tsx:290-308` | — | Keep as reference pattern |

## 7. Redesign recommendations

No redesign of the Mentor tab content. The redirect should stay until all inbound links are updated.

## 8. Final page assessment

- **Overall quality:** 4/5 — the best verification pattern in the app; IA depth and the stale-note bug are the main gaps.
- **Most important problems:** MGT-MVER-B1, MGT-MVER-02, MGT-MVER-03, MGT-MVER-01.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals (tab overflow on mobile), real data volumes, behaviour of API errors, contents of the Roster/Deactivated/Assign/Scopes sub-components beyond what is cited — not browser-tested.
