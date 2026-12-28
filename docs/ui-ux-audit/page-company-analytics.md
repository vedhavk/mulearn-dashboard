# Company analytics & insights

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/analytics` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/analytics/page.tsx) · [company-analytics-client.tsx](../../src/app/(dashboard)/dashboard/company/analytics/company-analytics-client.tsx) (1,314 lines, 6 tab implementations in one file) |
| Purpose | Company metrics in 6 tabs: Dashboard Summary, Gig Performance, Job Engagement, Task Analytics, Campus Insights, Talent Pool Insights. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "Analytics & Insights" under *Insights & partners* ([nav-config.ts:454-460](../../src/lib/nav-config.ts)). Others get the DS-24 lock screen. |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. Only the default tab (Dashboard Summary) was captured. |
| Sections inspected | PageHeader, tab strip, "Dashboard Summary Filters" card, error state. Other tabs by source only. |

## 2. Current UI analysis

- **Overall:** The structure is reasonable (`PageHeader`, Radix `Tabs`, period `Select`, a retryable error block). For an unverified company the summary request returns 400 and the page shows a generic failure that tells the user to contact an administrator. Six tabs for a company that can't post anything yet is a lot of empty scaffolding.
- **Layout & hierarchy:** h1 → tab strip → a filters card → content. The filters card has its own `CardTitle` ("Dashboard Summary Filters") and description for one select and one refresh button.
- **Typography & spacing:** Consistent with `PageHeader`. On mobile the filters card heading wraps to 3 lines and its description to 5 lines next to the select.
- **Navigation:** The tabs are not reflected in the URL (`useState`, :174), so a tab can't be deep-linked or restored on refresh.
- **Component consistency:** Each tab handles errors its own way. Summary and Job Engagement use `isError ? <ErrorState>` inline (:304-307, :556-559). Gig, Tasks and Campus return early with `if (error)` (:396-400, :632-636, :825-829), which also drops their filters.
- **Usability:** "Gig" is used for the second tab while the rest of the workspace says "Jobs". "Talent Pool Insights" overlaps with the separate Talent Pool page.

## 3. UI/UX issues (Category A)

### CO-AN-01 · Pending verification shows as "Failed to load … contact an administrator"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** `GET company/home-summary/?period=30d` returns 400. The page shows "Failed to load summary analytics. Please try again. Contact an administrator if this persists." with "Try again" (:304-307, :83-96).
- **Evidence:** [company-desktop.png](assets/company-analytics/company-desktop.png).
- **User impact:** The owner is told to retry and then escalate a failure that is really an expected state, which adds support load and anxiety. Every tab will do the same.
- **Why this priority:** Workflow friction. Analytics is empty for a new company anyway, so no task is lost.
- **Suggested improvement:** Show the shared `VerificationBanner` and a single locked state for the whole page ("Analytics appear once your company is verified and has its first job or task"), instead of 6 tab-level errors.

![Analytics at 1440px: filter card plus a generic failure block](assets/company-analytics/company-desktop.png)

### CO-AN-02 · The tab strip is clipped at tablet and mobile, with no scroll affordance
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024, 390×844 · Company |

- **Current problem:** The 6 tabs sit in `scrollbar-none overflow-x-auto` (:188). At 768 px "Task Ana…" is cut off. At 390 px only "Dashboard Summary", "Gig Performance" and "Job Enga…" are visible. There is no fade, arrow or scrollbar (DS-01, DS-16).
- **Evidence:** [company-tablet.png](assets/company-analytics/company-tablet.png) and [company-mobile.png](assets/company-analytics/company-mobile.png).
- **User impact:** Campus Insights and Talent Pool Insights can't be discovered on touch devices unless the user happens to swipe the strip.
- **Why this priority:** A clipped primary navigation control on tablet and mobile.
- **Suggested improvement:** Below `md`, replace the strip with a `Select` ("View: Dashboard summary ▾"). At tablet, wrap the tabs onto 2 lines or add edge fades with scroll buttons. Also cut the tabs to 4 (merge Gig Performance into Job Engagement, and move Talent Pool Insights to the Talent Pool page).

![Analytics at 768px: tab strip cut off at "Task Ana…"](assets/company-analytics/company-tablet.png)

### CO-AN-03 · A whole card for a single period filter
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Company |

- **Current problem:** "Dashboard Summary Filters / Adjust the period to view delta comparison statistics" is a full `Card` (about 105 px desktop, 230 px mobile) around one `Select` and an icon-only refresh button (:270-298). "Delta comparison statistics" is jargon.
- **Evidence:** Screenshots. On mobile the title wraps to 3 lines and the description to 5.
- **User impact:** Wasted space, and the most important content (numbers) is pushed down.
- **Why this priority:** Density and cosmetic.
- **Suggested improvement:** Put the period `Select` on the right of the tab row (or in the PageHeader actions) with a visible label "Period". Drop the refresh button, because react-query refetches on focus, or show "Updated 2 min ago".

### CO-AN-04 · Tab state not in the URL, and terminology drift
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all · Company |

- **Current problem:** `activeTab` is local state, so a refresh or a shared link always opens "Dashboard Summary". "Gig Performance" vs "Jobs" elsewhere. "Campus Insights" and "Talent Pool Insights" duplicate other areas.
- **Evidence:** company-analytics-client.tsx:174-202.
- **User impact:** Analysts can't bookmark or share a view, and the extra terms add confusion.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Sync the tab with `?tab=` via `useSearchParams` and use "Jobs" consistently.

### CO-AN-05 · Inconsistent error handling across the 6 tabs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all · Company |

- **Current problem:** Some tabs keep their filter bar and show an inline error, while others replace the whole tab (see §2). Users see a different layout depending on which tab failed.
- **Evidence:** Line references in §2.
- **User impact:** An inconsistent experience (DS-11).
- **Why this priority:** Low visibility.
- **Suggested improvement:** One `AnalyticsTab` wrapper that owns loading, error and locked states. Split the 1,314-line file per tab.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/home-summary/?period=30d` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. All 6 tabs fit. |
| Tablet 768×1024 | Tab strip clipped (CO-AN-02, DS-16). The filter card title wraps to 2 lines. |
| Mobile 390×844 | Tab strip clipped. The filter card is cramped, with the title on 3 lines and the description on 5 (CO-AN-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-AN-A1 | The period `SelectTrigger` has no label. Its accessible name is only the current value ("Last 30 Days"). | :282-285 | Medium | Add `aria-label="Period"` or a visible `Label`. |
| CO-AN-A2 | Hidden overflow on the tablist (DS-01): keyboard users can reach the clipped tabs with the arrow keys, but sighted users can't see them. | :188 | Medium | See CO-AN-02. |
| CO-AN-A3 | The refresh icon button is named ("Refresh summary"). OK. | :292 | — | — |

## 7. Redesign recommendations

No standalone redesign is needed. Use a 4-tab structure (Summary · Jobs · Tasks · Campuses) with a page-level locked state and a period control in the header. Talent pool statistics move to the Talent Pool page (see [company.md §7](page-company.md)).

## 8. Final page assessment

- **Overall quality:** 3/5. A solid component base, but too many tabs, clipped on small screens, and misleading failure copy in the pending state.
- **Most important problems:** CO-AN-02, CO-AN-01.
- **Redesign priority:** Low.
- **Unverified areas:** Tabs 2–6 with data, chart rendering and contrast, the verified state.
