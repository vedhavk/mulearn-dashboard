# Role Verification

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/role-verification` (`?tab=mentor\|enabler\|college\|company`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/role-verification/page.tsx) · [role-verification-client.tsx](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx) · [tabs.ts](../../src/features/role-verification/lib/tabs.ts) · Enabler tab: [role-verification-table.tsx](../../src/features/role-verification/components/role-verification-table.tsx), [role-verification-actions.tsx](../../src/features/role-verification/components/role-verification-actions.tsx) · Company tab: [manage-companies-table.tsx](../../src/features/manage-companies/components/manage-companies-table.tsx), [verification-action-dialog.tsx](../../src/features/manage-companies/components/verification-action-dialog.tsx) |
| Purpose | One page with four queues for role/organisation requests: Mentor applications, Enabler role requests, organisation ("College") requests and Company profiles. Replaced four separate pages (2026-09-25). |
| Roles with access | Admins ([route-access.ts:127-128](../../src/lib/auth/route-access.ts); `requireRole(ADMIN_ROLES)` in `page.tsx:13`). Linked from Verification Portal ([management-sections.ts:99-108](../../src/lib/management-sections.ts)) and User Management hub (`?tab=enabler`, `:89-95`). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Page header, top-level tablist/tabpanel, Enabler tab (toolbar, table, row actions, details dialog, approve/reject confirms), Company tab (status tabs, IG-sponsorship strip, table, sheet, action dialog) at component level. Mentor tab → [page-management-mentor-verification.md](page-management-mentor-verification.md); College tab → [page-management-organizations-verify.md](page-management-organizations-verify.md). |

## 2. Current UI analysis

- **Overall:** Good consolidation: the URL is the only tab state, so hub cards and legacy routes deep-link to a queue (`role-verification-client.tsx:20-26`), only the active queue mounts, and three of four tabs share `RowActionButton`. But each tab still has its own filter model and decision dialog, and the Enabler tab is the weakest (reject = delete with no reason).
- **Layout & hierarchy:** `h1` + description → underline tablist → active panel. No pending counts on the tabs.
- **Typography & spacing:** `text-2xl md:text-3xl` h1 (not `PageHeader`, DS-03); tab text `text-sm`.
- **Navigation:** No back link to the Verification Portal (the hub has one back to Management, the leaf doesn't).
- **Component consistency:** Top tablist is a hand-built underline tab row copied from the Organizations page with partial ARIA; Mentor and Company tabs use shadcn `Tabs` inside it; College uses a `Select`; Enabler has no sub-filter.
- **Usability:** Reviewers can't see at a glance which queue has work.

## 3. UI/UX issues (Category A)

### MGT-RVER-01 · Top-level tablist is only partly accessible and hides overflow
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Buttons have `role="tab"` + `aria-selected` (`role-verification-client.tsx:46-51`) but no `id`/`aria-controls`, no roving `tabIndex`, no Arrow/Home/End handling; the single `role="tabpanel"` has no `aria-labelledby` (`:65`). The strip uses `overflow-x-auto … no-scrollbar` (`:43`, DS-01).
- **Evidence:** Code above.
- **User impact:** Keyboard users tab through every tab instead of arrowing; screen readers can't associate panel and tab; on narrow screens off-screen tabs give no scroll cue.
- **Why this priority:** Partial ARIA on the page's main navigation.
- **Suggested improvement:** Use shadcn `Tabs` (Radix handles roving focus + ARIA) styled as underline tabs, with `value` bound to `?tab=`; drop `no-scrollbar` or add edge fade.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-02 · No pending counts on tabs; header not shared; no back link
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Tab labels are static "Mentor / Enabler / College / Company" (`tabs.ts:19-24`); header is an ad-hoc `h1` (`role-verification-client.tsx:30-37`); no "← Verification Portal" link.
- **Evidence:** Code above. Pending counts are already fetched inside tabs (e.g. Mentor `pending.totalItems`, College `totalCount`).
- **User impact:** Admins must open each tab to discover work; no route back up.
- **Why this priority:** Workflow friction for the primary review task.
- **Suggested improvement:** `PageHeader` + breadcrumb "Management › Verification › Role verification"; labels `Mentor (12)`, `Enabler (3)`… from a lightweight counts endpoint or the existing list `count`s.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-03 · Enabler "Reject" deletes the request with no reason; icons disagree
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Reject opens a `ConfirmDialog` "Reject & Delete" (`role-verification-actions.tsx:453-461`) that calls `deleteRole` — no reason field. Row uses `XCircle` (`:156-161`), the details dialog uses `Trash2` "Reject Request" (`:421-429`).
- **Evidence:** Code above. Mentor and Company rejections require a note the applicant sees (`mentor-verify-dialog.tsx:33`, `verification-action-dialog.tsx:114-137`).
- **User impact:** Enablers get no explanation; admins get mixed signals (reject vs delete).
- **Why this priority:** Inconsistent decision pattern on a user-facing outcome.
- **Suggested improvement:** Use the same decision dialog as Mentor/Company (required "Reason the user will see" with `FormMessage`), label "Reject", icon `XCircle` everywhere.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-04 · "Reject" stays enabled on already verified Enabler rows
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Approve is `disabled={item.verified}` but Reject is always enabled (`role-verification-actions.tsx:149-161`), and the details dialog offers "Reject Request" for verified items (`:421-429`).
- **Evidence:** Code above; the Status column shows "Verified" for such rows (`role-verification-table.tsx:110-119`).
- **User impact:** "Rejecting" a verified role actually removes it; the label hides that consequence.
- **Why this priority:** Misleading destructive action.
- **Suggested improvement:** For verified rows, replace Reject with "Revoke role" (destructive confirm naming the user and role), or hide verified rows from this queue entirely.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-05 · "College" tab is really all organisation requests, next to an unrelated "Company" tab
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The "College" tab (`tabs.ts:22`) renders `VerifyOrgsView`, which has an org-type select College/Company/Community ([verify-orgs-view.tsx:148-165](../../src/features/organizations/components/verify/verify-orgs-view.tsx)). The adjacent "Company" tab is company *profile* verification. The Organization hub calls the same destination "Organization Verification" ([management-sections.ts:257-263](../../src/lib/management-sections.ts)).
- **Evidence:** Code above.
- **User impact:** Admins looking for a company's organisation request may open the Company tab and not find it.
- **Why this priority:** Naming/IA confusion.
- **Suggested improvement:** Rename tabs to "Organization requests" and "Company profiles"; see MGT-ORG-VER-01.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-06 · Enabler approve: row asks for confirmation, details dialog doesn't; labels differ
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Row Approve → `ConfirmDialog` "Approve" (`:442-451`); details dialog "Verify Role" acts immediately (`:117-118` comment, `:430-437`) with a raw `bg-brand-blue text-white` style.
- **Evidence:** Code above.
- **User impact:** Two names and two behaviours for the same decision.
- **Why this priority:** Minor inconsistency.
- **Suggested improvement:** One label ("Approve"), default `Button` variant; the details view's button can skip confirmation (the user has just read the details), which is fine — but name it the same.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-RVER-07 · Enabler table shows contact columns but not the decision data; details use `h4` per field
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Columns are Full Name, MuID, Email, Mobile, Requested, Status (`role-verification-table.tsx:24-31`) — organisation/IG context only appears in the dialog. The details dialog renders every field label as an `h4` (≈ 15 headings, `role-verification-actions.tsx:179-330`). "MuID" vs "MUID" elsewhere.
- **Evidence:** Code above.
- **User impact:** Reviewers must open every request to decide; screen-reader heading navigation is flooded.
- **Why this priority:** Minor efficiency/a11y.
- **Suggested improvement:** Replace Mobile with "Organization" in the table; use a `<dl>` (`dt`/`dd`) grid in the dialog; standardise on "MUID".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-RVER-B1 · Enabler list API errors render as "No data to display"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useRoleVerifications` fail.
- **Expected:** Error state.
- **Actual:** Only `data`/`isLoading` are read (`role-verification-table.tsx:49-55`); `Table` shows its empty message (DS-11).

### MGT-RVER-B2 · Client-side role filter can desync rows from pagination
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Against a backend that ignores `?role=`, open the Enabler tab.
- **Expected:** Page shows `perPage` enabler requests and a matching count.
- **Actual:** `keepRequestsForRole` drops non-Enabler rows after pagination (`role-verification-table.tsx:57`, [role-rows.ts](../../src/features/role-verification/lib/role-rows.ts)), while "Showing x to y out of N" uses the unfiltered server count (`:131-141`). Pages can be short or empty. Only affects older backends (comment in `role-rows.ts`).

_Backend observations_ (not investigated, not fixed): `UserVerificationAPI` `?role=` filter was added 2026-09-25; older deployments ignore it.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Four tabs + panel fit; Enabler 6 columns + 3 icons fit. |
| Tablet 768×1024 | Tablist fits; Enabler table near overflow; Mentor/Company inner `TabsList` may overflow (see Mentor doc). |
| Mobile 390×844 | Top tabs scroll horizontally with no scrollbar (DS-01); tables horizontal-scroll only (DS-14); details dialog `max-h-[90vh]` with inner scroll — OK. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-RVER-01 | Partial tab ARIA, no arrow keys | `role-verification-client.tsx:40-72` | Medium | shadcn `Tabs` |
| MGT-RVER-07 | Field labels as `h4` | `role-verification-actions.tsx:179-330` | Low | `<dl>` |
| — | Sort icon buttons unlabeled | [Thead.tsx:44-51](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label` |
| — | `RowActionButton` success tone uses raw `emerald-600` | [row-action-button.tsx:22-23](../../src/components/dashboard/table/row-action-button.tsx) | Low | `text-success` token meeting AA (DS-08) |

## 7. Redesign recommendations

Not a redesign — a convergence. All four tabs (plus Session Verification and the intern Leave/Timesheet reviews) should use one review kit:

```text
Role verification                          Management › Verification
[ Mentor (12) | Enabler (3) | Organization requests (5) | Company profiles (1) ]
[Pending | All]  ┌ Search… ┐                          rows [10▾]
│ Applicant / MUID │ Request summary │ Submitted │ Status │ 👁 ✓ ✕ │
Sheet (View):  details … [Reject] [Approve]
Reject dialog: "Reason the applicant will see" * (FormMessage)
```

Components: shadcn `Tabs` (URL-bound), `TableTop`, `RowActionButton`, one `ReviewSheet` and one `DecisionDialog` (approve with optional note, reject with required reason). See cross-page comparison in the agent report.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — strong consolidation and URL-based tabs; Enabler decisions and tab semantics lag behind the Mentor/Company tabs.
- **Most important problems:** MGT-RVER-03, MGT-RVER-04, MGT-RVER-01, MGT-RVER-05, MGT-RVER-02.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes per queue, behaviour of API errors, Company sheet internals beyond cited lines — not browser-tested.
