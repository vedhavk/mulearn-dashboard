# Zonal Dashboard

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/zonal` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/zonal/page.tsx) · [zonal-view.tsx](../../src/features/zonal/components/zonal-view.tsx) · [zonal.hooks.ts](../../src/features/zonal/hooks/zonal.hooks.ts) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) |
| Purpose | A Zonal Campus Lead's overview of their zone: KPIs, top districts, the level distribution, and searchable, exportable student and college lists. |
| Roles with access | `ZONAL_ROLES` = Admins, Zonal Campus Lead ([route-access.ts:74-76](../../src/lib/auth/route-access.ts), [roles.ts:170](../../src/lib/auth/roles.ts)). Sidebar item "Zonal" ([nav-config.ts:518-524](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Zone Overview (4 StatCards + 3 info cards), Top Districts chart, Student Level Distribution chart, Zone Lists tabs (Students and Colleges tables with search, per-page, CSV and pagination). |

## 2. Current UI analysis

- **Overall:** A reasonable dashboard layout: KPIs, then charts, then tables. It is almost identical to the District dashboard (see section 7). The main weaknesses are repeated metrics, no error states, and the whole table being swapped for a spinner on every refetch.
- **Layout & hierarchy:** One ad-hoc `h1` "Zonal Dashboard" (zonal-view.tsx:226) in `text-primary`. Section titles are `h3` (zonal-view.tsx:66), so the page jumps from h1 to h3 with no h2. Chart titles use `CardTitle`.
- **Typography & spacing:** `space-y-8` sections. Info-card labels are `text-xs uppercase tracking-widest` (zonal-view.tsx:285). The header is ad-hoc instead of `PageHeader` (DS-03).
- **Navigation:** Single page with tabs, so no extra navigation is needed.
- **Component consistency:** The 4 `StatCard`s use `gradient` (zonal-view.tsx:254, 261, 268, 275, DS-13). The 3 info cards below are hand-built with inline `style` colour-mix backgrounds (zonal-view.tsx:292-299, 314-321, 336-343). That gives two different KPI card designs in one section.
- **Usability:** The tables are useful (search, sort, per-page, CSV). The KPIs repeat themselves (ZONAL-01).

## 3. UI/UX issues (Category A)

### ZONAL-01 · Two KPI rows show the same numbers in different card styles
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** The StatCard "Active This Month" (zonal-view.tsx:270-276) and the info card "Active Members" (zonal-view.tsx:329-334) both render `details.active_members`. "Total Karma" (zonal-view.tsx:308-311) is the only extra metric in the second row. "Zone" as a KPI (zonal-view.tsx:249-255) is a name, not a number.
- **Evidence:** Same field, two labels, two card designs (StatCard with gradient vs. a hand-rolled Card with inline colour-mix).
- **User impact:** Leads see the same number twice under different names and may assume they measure different things. Seven cards also push the charts below the fold.
- **Why this priority:** Poor information organisation in the page's primary summary.
- **Suggested improvement:** Use one row of 4 `StatCard`s (no gradient): Rank, Total Members, Active This Month, Total Karma. Move "Zone: X · Lead: Y" into the page header's description line.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-02 · Failed loads look like empty data
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** No query reads `isError`/`error` (zonal-view.tsx:91-117). If a request fails, the KPIs show "-" and 0 (zonal-view.tsx:251-272), the charts show "No district data available yet." / "No student level data available." (zonal-view.tsx:404-406, 462-464), and the tables show "No data to display" (Table.tsx:305-309). There is no `ErrorBoundary`, `SectionErrorFallback` or `StateDisplay`.
- **Evidence:** See the lines above (DS-11).
- **User impact:** A lead reports a "zone with no students" when the API is actually down. There is no retry.
- **Why this priority:** A misleading state on the main data views.
- **Suggested improvement:** Wrap each section in `ErrorBoundary FallbackComponent={SectionErrorFallback}`, or render `InlineErrorFallback` with `refetch` when `isError` is true. Keep the empty copy for real empty results only.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-03 · The whole table becomes a spinner on every page, sort or search change
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** `isLoading={isStudentDetailsLoading || isStudentDetailsFetching}` (zonal-view.tsx:507, and :577 for colleges). The shared `Table` replaces the whole table and pagination with a `Loader` while `isLoading` is true (Table.tsx:138-142, 145).
- **Evidence:** Each keystroke that changes `search`, each sort click and each "Next" triggers a refetch, and the table collapses to a 10-row-tall spinner box and back.
- **User impact:** The layout jumps, the user loses their place, and the pagination buttons vanish under the cursor while they click through pages.
- **Why this priority:** Workflow friction in the main data task.
- **Suggested improvement:** Pass only `isLoading` for the first load. While fetching, keep the rows (`placeholderData: keepPreviousData` in the hooks) and show a thin progress bar or `aria-busy` on the table.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-04 · Sort buttons are icon-only, unlabelled, and don't show the current sort
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** The shared `THead` renders a ghost `Button` with only `<ArrowUpDown className="size-3"/>`, no `aria-label`, and no indication of the active direction (Thead.tsx:43-51). The page sorts by toggling `col` ↔ `-col` (zonal-view.tsx:198-220).
- **Evidence:** No `aria-sort` on `<th>`, and the same icon whether the column is sorted ascending, descending or not at all.
- **User impact:** Screen-reader users hear "button" with no name. Sighted users can't tell what the table is sorted by.
- **Why this priority:** Unlabelled controls on the main table.
- **Suggested improvement:** Make the whole header label the button, with `aria-label="Sort by {Label}"`. Set `aria-sort="ascending|descending|none"` on `<th>` and swap the icon (`ArrowUp`/`ArrowDown`/`ArrowUpDown`). Fixing it in `Thead.tsx` fixes every page that uses it.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-05 · Heading levels skip h2, and the header is ad-hoc
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** h1 (zonal-view.tsx:226) is followed by `h3` section headers (zonal-view.tsx:66). The h1 has a double space in its className and is `text-primary` (blue), unlike most pages. There is no `PageHeader` and no description line.
- **Evidence:** DS-03.
- **User impact:** Screen-reader heading navigation is broken, and the header looks different from other dashboards.
- **Why this priority:** Mostly cosmetic and structural.
- **Suggested improvement:** Use `<PageHeader title="Zonal Dashboard" description="{zone} · Lead: {zonal_lead}" />` and change `SectionHeader` to `h2`.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-06 · Decorative gradients and a mix of hand-rolled cards
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Zonal Campus Lead |

- **Current problem:** `StatCard ... gradient` ×4 plus gradient bars (`seriesGradient`, zonal-view.tsx:396, 454) and inline `style` colour-mix icon chips (zonal-view.tsx:292-343).
- **Evidence:** DS-13 and DS-08 (inline style bypasses tokens).
- **User impact:** Visual noise with no meaning.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Drop `gradient` and use solid `var(--chart-n)` bar fills. Delete the hand-rolled cards (see ZONAL-01).

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

### ZONAL-07 · "Lead Number" column and the 5-column table on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · Zonal Campus Lead |

- **Current problem:** The Colleges table has 5 fixed-width columns (`w-64`, `w-36`, `w-24`, `w-44` + auto; zonal-view.tsx:163-169), plus the shared table's Sl.No column. That adds up to about 900px of minimum width. The only mobile handling is `overflow-x-auto` with hidden scrollbars (Table.tsx:150, DS-01, DS-14). Phone numbers are shown as plain text instead of `tel:` links.
- **Evidence:** See lines.
- **User impact:** On phones you have to scroll sideways with no scrollbar to see the lead's name or number, which is the main reason to open this table.
- **Why this priority:** Readability and workflow friction on mobile.
- **Suggested improvement:** Below `md`, render each college as a two-line row: "College (CODE) · Level n" on line 1 and "Lead name · <a href='tel:…'>number</a>" on line 2. On desktop, make the number a `tel:` link.

_No screenshot: page requires the Zonal Campus Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### ZONAL-B1 · "Active Members" repeats "Active This Month" (wrong field likely)
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Open `/dashboard/zonal` as a Zonal Campus Lead. 2. Compare "Active This Month" (row 1) with "Active Members" (row 2).
- **Expected:** Two different metrics, for example active this month and active overall, or one card only.
- **Actual:** Both read `details?.active_members` (zonal-view.tsx:272, 333). Either the second card is meant to show another field, or it is redundant (see ZONAL-01).

### ZONAL-B2 · The CSV filename differs from the one the toolbar advertises
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Click CSV on the Students tab.
- **Expected:** The file is named "Zone Student Details.csv", as passed to `TableTop` (zonal-view.tsx:494).
- **Actual:** The hook names it "Zonal Student Details.csv" (zonal.hooks.ts:96), and the same goes for colleges (zonal-view.tsx:565 vs zonal.hooks.ts:118). The `CSV` prop is dead when `onCsvDownload` is set. This is harmless but confusing to maintain.

_Backend observations_ (not investigated, not fixed): whether the student-list endpoint accepts `sortBy=level`/`-level` was not checked.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column StatCard grid, 3-column info row, two 350px charts side by side (`lg:grid-cols-2`, zonal-view.tsx:354). Fine apart from duplication. |
| Tablet 768×1024 | `md:grid-cols-4` starts at 768px, so 4 KPI cards about 160px wide. Long zone names in the "Zone" StatCard may wrap or overflow. Charts stack (below `lg`). |
| Mobile 390×844 | The KPI grid is 1 column, so 7 stacked cards (about 900px) come before the first chart. The tables rely on hidden-scrollbar horizontal scroll (ZONAL-07, DS-01). Chart X-axis district names at fixed 350px height may overlap; recharts doesn't rotate the ticks here (zonal-view.tsx:382). |

Recommended: 2-column KPI grid below `md` (`grid-cols-2 md:grid-cols-4`), a 4-card KPI row, mobile row layout for the tables, and `angle={-35}` / `interval={0}` or a horizontal bar chart for district names.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| ZONAL-04 | Unlabelled icon-only sort buttons, no `aria-sort` | Thead.tsx:43-51 | Medium | `aria-label`, `aria-sort` |
| ZONAL-05 | h1 → h3 skip | zonal-view.tsx:66, 226 | Low | h2 sections |
| ZONAL-A1 | Charts have no text alternative or data table; bar values only appear on hover | zonal-view.tsx:374-402, 428-460 | Medium | Add a visually-hidden `<table>` or a "View as table" toggle; `role="img" aria-label` summary |
| ZONAL-A2 | Loading spinner swap isn't announced | Table.tsx:138-142 | Low | `aria-busy` on table region |
| — | Search input unlabelled (shared SearchBar), touch targets (DS-09), hidden scrollbars (DS-01) | TableTop | Medium | See DS refs |

## 7. Redesign recommendations

**Zonal and District are near-duplicates. Recommend one shared regional template.**

Evidence: `zonal-view.tsx` (622 lines) and `district-dashboard.tsx` (578 lines) differ in only **172 diff lines once "zonal/district" is normalised**, and most of those are hook names and type annotations. The structure, classes, skeletons, charts, `TableTop` config, column definitions and pagination wiring are copied line for line. Real differences, each of which is an inconsistency rather than a deliberate choice:

| Aspect | Zonal | District |
|---|---|---|
| Page h1 | "Zonal Dashboard" (zonal-view.tsx:226) | **none** (district-dashboard.tsx:186-191 starts with an h3) |
| Rank value | `#12` (zonal-view.tsx:258) | `12` (district-dashboard.tsx:212) |
| Rank / Campus Lead sortable | no (zonal-view.tsx:159, 167) | yes (district-dashboard.tsx:137, 145) |
| Info card 1 icon | GraduationCap for Lead | BarChart3 for "Zone" (district-dashboard.tsx:255) |
| CSV hook API | custom `{download,isLoading}` (zonal.hooks.ts:89-131) | react-query `mutateAsync/isPending` |
| Chart 1 | Top Districts | Top Campuses |

Proposed: `src/features/regional/components/regional-dashboard.tsx` taking `{ level: "zone" | "district", useDetails, useTopUnits, useStudentLevels, useStudents, useColleges, useCsv }` plus labels. Both route files render it with their hooks. One fix (ZONAL-01 to 04) then lands on both pages.

```text
┌ PageHeader: Zonal Dashboard ─────────────────────────────┐
│ North Zone · Lead: A. Kumar                    [Export ▾]│
└──────────────────────────────────────────────────────────┘
┌ Rank #3 ┐ ┌ Members 12,400 ┐ ┌ Active (month) 2,100 ┐ ┌ Karma 1.2M ┐
┌ Top districts (bar) ────────┐ ┌ Students by level (bar) ─────┐
│ ...                [table]  │ │ ...                  [table] │
└─────────────────────────────┘ └──────────────────────────────┘
┌ Tabs: Students | Colleges ────────────── [Search] [20 ▾] [CSV]┐
│ Desktop: table with sticky header, aria-sort headers          │
│ Mobile : two-line rows (name + level chip / MUID · karma)     │
│ ← Prev   Page 2 of 14   Next →                                │
└───────────────────────────────────────────────────────────────┘
```

Components: `PageHeader`, `StatCard` (no gradient), `SectionErrorFallback`/`InlineErrorFallback`, and the shared `Table` with a fixed `Thead`.

## 8. Final page assessment

- **Overall quality:** 3/5. The structure is solid and the tables are capable, but metrics repeat, errors are invisible, tables flash on refetch, and the code is a copy-paste twin of District.
- **Most important problems:** ZONAL-01, ZONAL-02, ZONAL-03, ZONAL-04.
- **Redesign priority:** Medium (merge into a shared regional template; no visual overhaul needed).
- **Unverified areas:** rendered visuals; real data volumes (long district names on chart axes, page counts); how the page behaves when the API errors; whether the backend supports every sort key.
