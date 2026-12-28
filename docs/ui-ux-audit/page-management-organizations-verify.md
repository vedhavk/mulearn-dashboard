# Organization Verification (redirect → Role Verification › College tab)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations/verify` (redirects to `/dashboard/management/role-verification?tab=college`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/verify/page.tsx) · destination content [verify-orgs-view.tsx](../../src/features/organizations/components/verify/verify-orgs-view.tsx) · [verify-action-dialog.tsx](../../src/features/organizations/components/verify/verify-action-dialog.tsx) · [org-request-sheet.tsx](../../src/features/organizations/components/verify/org-request-sheet.tsx) |
| Purpose | Legacy URL for reviewing organizations that users typed in during registration (not in the master list): approve by mapping to an existing organization, or reject. Page chrome is covered in [page-management-role-verification.md](page-management-role-verification.md). |
| Roles with access | Admins ([route-access.ts:154-155](../../src/lib/auth/route-access.ts)); destination `requireRole(ADMIN_ROLES)`. Linked from Organization Hub card "Organization Verification" ([management-sections.ts:257-263](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Redirect; College tab: org-type select, pending badge, `TableTop`, request table + row actions, request sheet, approve/reject dialog. |

## 2. Current UI analysis

- **Overall:** Redirect is correct (`page.tsx:5-7`). The destination queue follows the shared verification look (`RowActionButton` View/Approve/Reject, details `Sheet` with decision buttons, `{n} pending` badge). The decision dialog is clear about consequences, but approval can only map to an existing org picked from a capped list, and rejection carries no reason.
- **Layout & hierarchy:** Type select + pending badge → toolbar → table.
- **Typography & spacing:** Standard; no micro type.
- **Navigation:** Arrives on a page titled "Role Verification", tab "College", after clicking "Organization Verification" in the Organization Hub.
- **Component consistency:** Good use of shared kit; filter model differs from Mentor/Company (type `Select` instead of status tabs).
- **Usability:** Columns are college-centric even when Company/Community requests are shown.

## 3. UI/UX issues (Category A)

### MGT-ORG-VER-01 · Name changes three times between click and content
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Hub card "Organization Verification" → page "Role Verification" → tab "College" ([tabs.ts:22](../../src/features/role-verification/lib/tabs.ts)) → content with a College/Company/Community type select (`verify-orgs-view.tsx:148-165`). The neighbouring tab "Company" verifies company *profiles*, a different thing.
- **Evidence:** Code above.
- **User impact:** Admins can't tell whether they're in the right place; company-type organization requests are hidden under "College".
- **Why this priority:** Navigation/IA confusion.
- **Suggested improvement:** Tab label "Organization requests"; keep the type select but default it from the URL (`?tab=org&type=College`); rename the other tab "Company profiles".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-VER-02 · Approve can only map to an existing organization — no "create new" path
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Approval requires choosing a destination from the existing list (`verify-action-dialog.tsx:32-36`, `:154-172`). If the submitted college genuinely isn't in the list, the admin must leave, create it on Organizations List, and come back. The shared `Combobox` already supports `onCreateNew` ([combobox.tsx:30](../../src/components/ui/combobox.tsx)) but it isn't used.
- **Evidence:** Code above.
- **User impact:** Multi-page detour for a common case; requests pile up.
- **Why this priority:** Workflow friction in the primary task.
- **Suggested improvement:** Add "Create “{submitted title}” as a new organization" as the combobox's create option, opening the org form pre-filled with title/type, then approve into it.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-VER-03 · Reject sends no reason to the submitter
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Reject mode shows the request summary and a "Reject" button only (`verify-action-dialog.tsx:37-41`, `:186-197`) — "Closes the request without linking the submitter to any organization."
- **Evidence:** Code above. Mentor/Company rejections require a note.
- **User impact:** The learner is left unaffiliated without knowing why or what to do (e.g. "choose X from the list instead").
- **Why this priority:** Inconsistent decision pattern with user-facing impact.
- **Suggested improvement:** Required reason with suggested templates ("Duplicate of an existing college — please select it from the list").

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-VER-04 · Destination picker label not associated
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `<Label htmlFor="verify-org-id">Destination Organization *</Label>` (`verify-action-dialog.tsx:156-159`) points at no element: `Combobox` takes no `id` for its trigger ([combobox.tsx:17-32](../../src/components/ui/combobox.tsx) — `id` there is the option id). A redundant toast fires if somehow submitted empty (`:83-85`) while the button is already disabled (`:202`).
- **Evidence:** Code above.
- **User impact:** Screen readers announce an unlabeled combobox for the required field.
- **Why this priority:** Missing label on the decision's primary input.
- **Suggested improvement:** Add an `id`/`aria-labelledby` prop to `Combobox` and wire it; drop the toast.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-VER-05 · College-only columns shown for every org type
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Columns include Department and Grad. Year (`verify-orgs-view.tsx:34-41`) regardless of the selected type; for Company/Community they'll be "—" (`:103-104`). The type select resets to College on every visit (`:52`).
- **Evidence:** Code above.
- **User impact:** Wasted width; repeated re-selection.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Per-type columns (as Organizations List does with `getColumnOrder`); persist type in the URL.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ORG-VER-B1 · Destination list capped at the first 1,000 organizations of the type
- **Status:** Needs further verification · **Priority:** Medium
- **Steps to reproduce:** 1. Approve a College request whose real college sorts after the first 1,000 titles.
- **Expected:** Search finds any organization.
- **Actual:** Options come from `useOrgsList({ pageIndex: 1, perPage: 1000, search: "", sortBy: "title" })` (`verify-action-dialog.tsx:61-68`) and are filtered client-side by `Combobox`; anything beyond 1,000 cannot be selected. Kerala alone has several hundred colleges; total across states may exceed the cap.
- Fix: server-side search via `Combobox`'s `onSearchChange` (`combobox.tsx:32`).

_Backend observations_ (not investigated, not fixed): list endpoint is used as a lookup with `perPage=1000`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 6 columns + 3 icons fit. |
| Tablet 768×1024 | Table ≈ 900 px → horizontal scroll inside `overflow-x-auto` wrapper and `Table`'s own scroller (`:188`) (DS-01, DS-14). |
| Mobile 390×844 | Type select full width, badge below; table scroll only; dialog `sm:max-w-[500px]` with footer `flex-col-reverse` — good. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-VER-04 | Orphan label on required combobox | `verify-action-dialog.tsx:156-172` | Medium | Wire `id` |
| — | Positive: type select has `aria-label` | `verify-orgs-view.tsx:152-155` | — | Keep |
| — | Sort icon buttons unlabeled | [Thead.tsx:44-51](../../src/components/dashboard/table/Thead.tsx) | Low | `aria-label` |

## 7. Redesign recommendations

None beyond the shared verification kit in [page-management-role-verification.md](page-management-role-verification.md) §7, plus the "create new organization" option (MGT-ORG-VER-02).

## 8. Final page assessment

- **Overall quality:** 3.5/5 — consistent with the shared kit and clear copy; capped lookup, no create path and no rejection reason limit it.
- **Most important problems:** MGT-ORG-VER-B1, MGT-ORG-VER-02, MGT-ORG-VER-01, MGT-ORG-VER-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes (organization counts per type), behaviour of API errors, `OrgRequestSheet` contents beyond its props — not browser-tested.
