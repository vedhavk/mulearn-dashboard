# Manage Problem Statements (company / admin list)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/manage-problem-statements` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/manage-problem-statements/page.tsx) · [manage-problem-statements-dashboard.tsx](../../src/features/problem-statements/components/manage-problem-statements-dashboard.tsx) · grid/table/pagination/view-toggle/form dialog in the same folder · [problem-statement.constants.ts](../../src/features/problem-statements/constants/problem-statement.constants.ts) |
| Purpose | Companies create, publish and track their problem statements. Admins see every statement (company-posted and μLearn-authored). |
| Roles with access | `ROLES.ADMIN`, `ROLES.COMPANY` ([route-access.ts:265-267](../../src/lib/auth/route-access.ts)). Nav: "Problem Statements" under Company › Operations (`company-problem-statements`, Company role, locked while the company is unverified) and under Management for admins ([nav-config.ts:426-435, 564-572](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified) at desktop and tablet; Mentor, Learner, Enabler were redirected to `/dashboard` (DS-24). |
| Sections inspected | PageHeader + CTA, status tabs, search, sort, board/list toggle, 403 state; empty, error, grid, table and pagination states (source). |

## 2. Current UI analysis

- **Overall:** A well-built list page: shared `PageHeader`, tabs, search, sort, a view toggle and distinct copy for empty, filtered-empty, error and 403 states. For an unverified company, though, the whole toolbar and the primary CTA stay live above a "You can't manage problem statements" panel.
- **Layout & hierarchy:** h1 + description + "New Problem Statement" → tabs (All · Draft · Published · Unpublished) on the left, search · sort · view toggle on the right → content.
- **Typography & spacing:** Consistent with `PageHeader` pages. The 403 illustration is the large 404 "broken moon" art.
- **Navigation:** Two sidebar rows named "Problem Statements" (the learner board in the main section and this page under Company › Operations, DS-10). The active row is under the fold on desktop and clipped behind the footer on tablet.
- **Component consistency:** Good: `StateDisplay` with overridden copy, shadcn Tabs and Select, a `ProblemStatementsViewToggle` shared with the learner board.
- **Usability:** The blocked state explains *who* may manage statements but not that *your* company is the problem, or how to fix it.

![Manage Problem Statements, unverified company, 1440px](assets/manage-problem-statements/company-desktop.png)

## 3. UI/UX issues (Category A)

### MPS-01 · Blocked company still gets a live toolbar and an active "New Problem Statement"
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024 · Company (unverified) |

- **Current problem:** The 403 is handled only in the content slot ([manage-problem-statements-dashboard.tsx:192-197](../../src/features/problem-statements/components/manage-problem-statements-dashboard.tsx)). The header CTA (`:131-136`) and the tabs, search, sort and view toggle (`:139-188`) render and respond regardless. The CTA opens the create form (`:241-249`), which an unverified company can't save.
- **Evidence:** [company-desktop.png](assets/manage-problem-statements/company-desktop.png), [company-tablet.png](assets/manage-problem-statements/company-tablet.png).
- **User impact:** The page invites the company to do the one thing it says they can't. Filtering a forbidden list does nothing.
- **Why this priority:** Confusing primary workflow, with a dead-end CTA.
- **Suggested improvement:** On 403, render only the header (no CTA) plus a blocked panel. Or disable the CTA with a reason tooltip and hide the toolbar. Better still, have `CompanyStatusGuard` show its standard locked screen before the query runs, like the other company pages.

### MPS-02 · Blocked state doesn't say *why you* or *what next*, and uses the 404 art
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company (unverified) |

- **Current problem:** "You can't manage problem statements. Only verified company owners and admins can create and manage problem statements." is rendered with `variant="not-found"` (the 404 illustration). There is no mention that this company is pending verification and no link to the company profile or verification status.
- **Evidence:** Screenshot above. The sidebar shows Talent Pool, Job Management and Task Management locked, but nothing on the page connects to that.
- **User impact:** Company owners don't know whether they're missing a role, waiting for review, or need to upload a document.
- **Why this priority:** Weak permission communication; not a blocker in itself.
- **Suggested improvement:** Copy like "Your company is awaiting verification. Problem statements unlock once a μLearn admin verifies {Company}. [View verification status]". Use a lock or permission illustration (add a `permission-denied` entry to `STATE_ILLUSTRATIONS`, as the registry comment suggests).

### MPS-03 · Duplicate "Problem Statements" rows; active row hidden or clipped
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024 · Company |

- **Current problem:** Main-section "Problem Statements" (learner board) and Company › Operations "Problem Statements" (this page) share the BookOpen icon and the same label (DS-10). On this page, no highlighted row is visible at 1440×900 (the Company group is collapsed under the fold). At 768×1024 the active pill is half-hidden behind the sidebar footer.
- **Evidence:** [company-desktop.png](assets/manage-problem-statements/company-desktop.png) (no active item), [company-tablet.png](assets/manage-problem-statements/company-tablet.png) (clipped active pill).
- **User impact:** Companies can't tell which "Problem Statements" they are in, and may manage the wrong list or look for their posts on the public board.
- **Why this priority:** Navigation inconsistency.
- **Suggested improvement:** Rename this row "Manage problem statements" (or "My problem statements") and give it a different icon. Scroll the active item into view on load.

### MPS-04 · Tablet: toolbar breaks into three rows; view toggle stranded
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 768×1024 · Company |

- **Current problem:** The toolbar only becomes a row at `lg` (`:139`). At 768px (with the 240px sidebar, DS-16) the tabs, then search + sort, then the view toggle each take a row, and the toggle sits alone on the left.
- **Evidence:** [company-tablet.png](assets/manage-problem-statements/company-tablet.png).
- **User impact:** About 120px of vertical chrome before content, and a disconnected control.
- **Why this priority:** Cosmetic and density issue.
- **Suggested improvement:** Keep search + sort + toggle on one `flex-wrap` row with search `flex-1`, or move the toggle next to the tabs.

### MPS-05 · Company co-admins and company mentors are locked out by the route rule
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Company co-admin / company mentor |

- **Current problem:** Other company pages are open to any signed-in user and gated client-side because "owners, accepted co-admins and company mentors all act for a company" ([route-access.ts:285-292](../../src/lib/auth/route-access.ts)). This route is `roles: [ADMIN, COMPANY]`, and only the owner holds `COMPANY`. The component also only queries when `isCompany` (`:68-70`).
- **Evidence:** Code above.
- **User impact:** Co-admins can manage jobs and tasks but are silently redirected from problem statements (DS-24).
- **Why this priority:** Inconsistent access model inside one workspace.
- **Suggested improvement:** Align with the company pages: `roles: []` + `useCompanyAccess` capability check. If co-admins genuinely shouldn't manage statements, at least hide the row and explain.

### MPS-06 · Learner XP bar on a company management page
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** The topbar shows "lvl1 0/20" to the company account (see MENT-03 in [page-mentor.md](page-mentor.md)).
- **Evidence:** Screenshot above.
- **User impact:** Off-brand for a recruiter or company audience.
- **Why this priority:** Cosmetic, role-appropriateness.
- **Suggested improvement:** Hide `GameProgressBar` for company actors. Show the company verification status chip instead.

## 4. Functional bugs (Category B)

No functional bugs found. (Submitting the create form was out of scope. Whether the backend also rejects it for unverified companies is _Needs further verification_.)

_Backend observations_ (not investigated, not fixed): Company: `403 /problem-statements/company/?pageIndex=1&perPage=12&sortBy=-updated_at` (handled by the 403 state). Mentor (redirected): `400 /mentor/status/`, `400 /mentor/overview/`, `403 /mentor/session/list/…`, `403 /mentor/availability/`, `400 /company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Clean; toolbar on one row. |
| Tablet 768×1024 | Description wraps to 3 lines beside the CTA; toolbar in 3 rows (MPS-04). ![Company at 768px](assets/manage-problem-statements/company-tablet.png) |
| Mobile 390×844 | Not captured for this route. Source: the toolbar stacks and the search is `w-full`; the table view needs a card fallback (grid view is the default, good). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MPS-A1 | Search placeholder-only (DS-21) | Results JSON `unlabeled: Search problem statements…` | Medium | Label |
| MPS-A2 | Sort select has `aria-label="Sort by"` (good); view toggle naming not verified | :171 | — | Verify the toggle has `aria-pressed` + names |
| MPS-A3 | Dead controls on 403 are still focusable | MPS-01 | Medium | Remove or disable |
| MPS-A4 | 403 conveyed only by illustration + heading; no `role="alert"`/status | :192-197 | Low | Add `role="status"` to the blocked panel |

## 7. Redesign recommendations

Not needed. Fix the blocked-state handling (MPS-01/02) and the nav naming (MPS-03). Target blocked state:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Manage problem statements                                              (h1)  │
│ Create problem statements, publish them to learners, and review submissions. │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ 🔒 Your company is awaiting verification                                  │ │
│ │ A μLearn admin reviews new companies (usually 2–3 days). Problem           │ │
│ │ statements, jobs and the talent pool unlock after approval.                │ │
│ │ [View verification status]   [Edit company profile]                        │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3.5/5. Solid structure and state handling; the blocked state is the weak point.
- **Most important problems:** MPS-01, MPS-02, MPS-03.
- **Redesign priority:** Low.
- **Unverified areas:** Populated grid/table, pagination, create dialog validation, admin view (Admin and verified-company roles not tested), mobile viewport.
