# Manage Achievements (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/page.tsx) · [achievement-hub.tsx](../../src/features/achievements/components/achievement-hub.tsx) · search entries in [management-sections.ts](../../src/lib/management-sections.ts) (`ACHIEVEMENT_ITEMS`) |
| Purpose | Landing grid linking to the six achievement-admin pages (List, Rules, Simulate, Issue/Revoke, Bulk Issue, Logs & Analytics). |
| Roles with access | Admin only: `ADMIN_ROLES` in [route-access.ts:133-135](../../src/lib/auth/route-access.ts) (prefix-matched by all sub-routes) and `requireRole(ADMIN_ROLES)` in [page.tsx:11](../../src/app/(dashboard)/dashboard/management/manage-achievements/page.tsx). Reached from the "Manage Achievements" card on `/dashboard/management` ([management-items.ts:64-71](../../src/lib/management-items.ts)); no sidebar entry. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, card grid, `IssueVCDialogListener`; hub-vs-tabs structure of the whole module; way back from each sub-page. |

## 2. Current UI analysis

- **Overall:** A clean 6-card grid, but it holds no information (no counts, no recent activity), so it is a pure click-through. None of the six sub-pages links back to it.
- **Layout & hierarchy:** `h1` "Manage Achievements" + subtitle, then a 1/2/3-column grid of `Link` cards ([achievement-hub.tsx:69-116](../../src/features/achievements/components/achievement-hub.tsx)). Six cards fill two rows of three neatly.
- **Typography & spacing:** Ad-hoc `text-3xl font-bold tracking-tight` `h1` ([achievement-hub.tsx:70](../../src/features/achievements/components/achievement-hub.tsx)) rather than `PageHeader`; sub-pages drop to an `h2` at `text-2xl`, so the module has one `h1` on the hub and none on any sub-page (DS-03).
- **Navigation:** Unlike the sibling Task and System hubs, this hub has **no** "Back to Management" link. The sub-pages have no back link or breadcrumb either (MGT-ACH-02).
- **Component consistency:** Card markup is a copy of the System/Task hub cards (`system/page.tsx:47-79`, `tasks/page.tsx:41-79`) instead of a shared component. Card titles disagree with the search entries for the same routes in `ACHIEVEMENT_ITEMS` (MGT-ACH-04).
- **Usability:** Card copy promises "Bulk issue via CSV upload", but the bulk page accepts Excel only (MGT-ACH-05).

## 3. UI/UX issues (Category A)

### MGT-ACH-01 · Hub + six separate pages add a needless click; the module wants a tab bar
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The hub renders only six link cards ([achievement-hub.tsx:17-61](../../src/features/achievements/components/achievement-hub.tsx)). Every task (edit an achievement, tweak a rule, then simulate it) is Management → Manage Achievements → sub-page, then back to the hub (browser back), then another sub-page. Moving between Rules and Simulate — the most natural pair — costs 2 extra navigations each time. The code comment that describes this module says it "opens straight into a tabbed hub, so it has no landing grid" ([management-sections.ts:171-172](../../src/lib/management-sections.ts)), which is not what ships: it is a landing grid with no tabs.
- **Evidence:** No `layout.tsx` under `manage-achievements/`; each sub-page is a standalone `container py-8` wrapper around one panel (e.g. [rules/page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/rules/page.tsx)). Only the Logs page uses `Tabs`, internally.
- **User impact:** Admins configuring achievements bounce through a page with no content on every switch; mobile users (no sidebar entry) depend on the browser back button.
- **Why this priority:** Navigation/workflow friction across seven pages, not a blocker.
- **Suggested improvement:** Add `manage-achievements/layout.tsx` with a `PageHeader` ("Achievements") and a route-backed tab bar (`<nav aria-label="Achievements sections">` of `Link`s styled as `TabsList`, `aria-current="page"` on the active one): `Achievements | Rules | Simulate | Issue / Revoke | Bulk issue | Logs`. Make `/manage-achievements` redirect to `/manage-achievements/list`. Under 640px let the tab bar scroll horizontally with a visible fade edge (DS-01). See section 7. Fix the stale comment either way.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-02 · No way back: neither the hub nor any sub-page has a back link or breadcrumb
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The hub has no "Back to Management" link (compare [tasks/page.tsx:22-29](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)). The six sub-pages render only their panel ([list/page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/list/page.tsx) and siblings). The only in-page route back is the "Cancel" link at the foot of Bulk Issue ([bulk-issue-panel.tsx:292](../../src/features/achievements/components/bulk-issue-panel.tsx)).
- **Evidence:** No `Breadcrumb`/`ChevronLeft` usage in `src/features/achievements/components`; module not in the sidebar ([nav-config.ts](../../src/lib/nav-config.ts) has no achievements item).
- **User impact:** Admins three levels deep lose their place; on mobile the collapsed sidebar doesn't help because the module isn't in it.
- **Why this priority:** Navigation friction on every page of the module.
- **Suggested improvement:** If MGT-ACH-01 is not done, add the same `ChevronLeft` "Back to Manage Achievements" link used on the System sub-pages above every sub-page title, and "Back to Management" on the hub.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-03 · Hub shows no data
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Cards carry static descriptions only ([achievement-hub.tsx:18-60](../../src/features/achievements/components/achievement-hub.tsx)); nothing tells the admin how many achievements/rules exist or how many inactive rules there are, although `useAchievements`/`useRules` are already available.
- **Evidence:** No query hooks in `achievement-hub.tsx`.
- **User impact:** The page costs a click and gives nothing back.
- **Why this priority:** Missed value, not friction.
- **Suggested improvement:** If the hub is kept, add a one-line count to each card ("42 achievements", "37 rules · 3 inactive"). Otherwise remove it per MGT-ACH-01.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-04 · Inconsistent names for the same pages
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The hub card, the hub-search entry, the browser `<title>` and the on-page heading each name the pages differently: "Achievement List" / "Achievements List" / "Achievement List \| Management" / "Achievements"; "Rules" / "Achievement Rules"; "Issue / Revoke" / "Issue Achievement"; "Logs & Analytics" / "Achievement Logs" (and the tab inside is "Audit", heading "Audit Logs", table "Recent Issued Achievements"). "Simulate" is described as "Test achievement eligibility for any user" on the card but "Dry-run a rule before it goes live" in search, which are two different features.
- **Evidence:** [achievement-hub.tsx:19-56](../../src/features/achievements/components/achievement-hub.tsx) vs [management-sections.ts:173-222](../../src/lib/management-sections.ts) vs each sub-page's `metadata` and panel `h2`.
- **User impact:** Searching "Issue Achievement" lands on a page titled "Issue / Revoke"; the "dry-run a rule" promise is false (simulation tests a user, not a draft rule).
- **Why this priority:** Copy inconsistency.
- **Suggested improvement:** Pick one name per page and use it in all four places: "Achievements", "Rules", "Simulate", "Issue / revoke", "Bulk issue", "Logs". Change the Simulate search description to "Check which achievements a user is eligible for."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-05 · Card copy says CSV, page accepts Excel only
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** "Issue achievements in bulk via CSV upload." ([achievement-hub.tsx:48](../../src/features/achievements/components/achievement-hub.tsx)), but the upload accepts `.xlsx,.xls` and asks for an Excel file ([bulk-issue-panel.tsx:247,276](../../src/features/achievements/components/bulk-issue-panel.tsx)).
- **Evidence:** cited lines.
- **User impact:** Admins prepare a CSV and the file picker greys it out.
- **Why this priority:** Copy error with a clear recovery.
- **Suggested improvement:** "Issue achievements to many users from an Excel sheet."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-06 · Hub cards have no visible keyboard-focus style; hover lift ignores reduced motion
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The card `Link` class list has hover states (`hover:-translate-y-0.5 hover:shadow-md hover:ring-1`) but no `focus-visible:` ring ([achievement-hub.tsx:85](../../src/features/achievements/components/achievement-hub.tsx)); the icon also scales on hover (line 91). No `motion-reduce:` variants (DS-02).
- **Evidence:** cited lines.
- **User impact:** Keyboard users rely on the browser default outline, which `rounded-xl overflow-hidden` may clip.
- **Why this priority:** Cosmetic/a11y polish; a default outline likely still shows (Needs verification in a browser).
- **Suggested improvement:** Add `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2` and `motion-reduce:transform-none motion-reduce:transition-none`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

Note: the hub mounts `IssueVCDialogListener` ([achievement-hub.tsx:67](../../src/features/achievements/components/achievement-hub.tsx)), which only reacts to the learner-side `achievement:vc-pending` claim event (also mounted on the profile page, `features/profile/components/achievements.tsx:198`). On an admin landing page it is dead weight but harmless.

_Backend observations_: none (page makes no API calls).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column grid, two full rows. Fine. |
| Tablet 768×1024 | 2 columns, three rows. Fine. |
| Mobile 390×844 | 1 column, six tall cards (icon + text + lone chevron row) ≈ 6×150px; the chevron footer row wastes ~24px per card. No back link (MGT-ACH-02). |

Recommendation: on mobile, render cards as compact list rows (icon · title/description · chevron in one line, `p-4`).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ACH-06 | No `focus-visible` style on card links | [achievement-hub.tsx:85](../../src/features/achievements/components/achievement-hub.tsx) | Low | Add focus ring classes |
| — | Card title is a `<p>`, so the grid has no heading structure for screen-reader navigation | [achievement-hub.tsx:98](../../src/features/achievements/components/achievement-hub.tsx) | Low | Use `<h2 className="text-sm font-semibold">` |
| — | Hover motion without `prefers-reduced-motion` handling (DS-02) | [achievement-hub.tsx:85,91](../../src/features/achievements/components/achievement-hub.tsx) | Low | `motion-reduce:` variants |

## 7. Redesign recommendations

The module's structure (not this page's styling) is the weak point. Replace hub + six orphan pages with one shell:

```text
┌──────────────────────────────────────────────────────────────┐
│ ‹ Management                                                 │
│ Achievements                               [+ Create …]      │  ← PageHeader; action changes per tab
│ Configure achievements, unlock rules and manual issuance.    │
│ ┌──────────┬───────┬──────────┬───────────────┬──────┬─────┐ │
│ │Achievem. │ Rules │ Simulate │ Issue/revoke  │ Bulk │ Logs│ │  ← route-backed tabs (Links), scroll on mobile
│ └──────────┴───────┴──────────┴───────────────┴──────┴─────┘ │
│                                                              │
│  <active sub-page content, no own h1/h2 title>               │
└──────────────────────────────────────────────────────────────┘
```

- `manage-achievements/layout.tsx`: `PageHeader` (the single `h1`), back link, tab `nav`.
- `/manage-achievements` → `redirect("./list")`.
- Sub-panels drop their own `h2` page titles (they become section content) and keep only toolbars.
- Fixes MGT-ACH-01/02/03 and the "no h1" problem on all six sub-pages.

## 8. Final page assessment

- **Overall quality:** 3/5 — visually tidy, but an empty click-through with no way back from its children.
- **Most important problems:** MGT-ACH-01, MGT-ACH-02, MGT-ACH-04.
- **Redesign priority:** Medium (module navigation shell, not a visual redesign).
- **Unverified areas:** rendered visuals and focus outline; real data volumes; behaviour of API errors (none on this page); since not browser-tested.
