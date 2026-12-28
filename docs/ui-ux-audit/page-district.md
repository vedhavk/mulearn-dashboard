# District Dashboard

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/district` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/district/page.tsx) · [district-dashboard.tsx](../../src/features/district/components/district-dashboard.tsx) · [use-district.ts](../../src/features/district/hooks/use-district.ts) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx) |
| Purpose | A District Campus Lead's overview of their district: KPIs, top campuses, the level distribution, and student and college lists with CSV export. |
| Roles with access | `DISTRICT_ROLES` = Admins, District Campus Lead ([route-access.ts:79-81](../../src/lib/auth/route-access.ts), [roles.ts:173-176](../../src/lib/auth/roles.ts)). Sidebar item "District" ([nav-config.ts:527-533](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | District Overview (4 StatCards + 3 info cards), Top Campuses chart, Student Level Distribution chart, District Lists tabs (Students and Colleges tables). |

## 2. Current UI analysis

- **Overall:** A near-copy of the [Zonal Dashboard](page-zonal.md). After normalising "zonal/district", the two files differ in 172 diff lines, mostly hook names. It inherits every Zonal issue (ZONAL-02 no error states, ZONAL-03 spinner swap, ZONAL-04 unlabelled sort, ZONAL-06 gradients, ZONAL-07 mobile table) and adds a missing h1.
- **Layout & hierarchy:** **No `h1`**. The page opens with an `h3` "District Overview" (district-dashboard.tsx:60, :187-191). This is the only structural difference from Zonal, which does have an h1 (zonal-view.tsx:226).
- **Typography & spacing:** Same as Zonal: `space-y-8`, `text-xs uppercase tracking-widest` labels.
- **Navigation:** Single tabbed page.
- **Component consistency:** Same mix of gradient `StatCard`s and hand-rolled inline-style info cards (district-dashboard.tsx:203-301, DS-13, DS-08). The icon mapping is wrong: "Zone" uses `BarChart3` (:255), and `Trophy` is used for both Rank (:213) and District Karma (:299).
- **Usability:** Same as Zonal. The CSV hooks show a success toast here (use-district.ts:86) but not on Zonal.

## 3. UI/UX issues (Category A)

### DIST-01 · Page has no h1 and no page header
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · District Campus Lead |

- **Current problem:** The root `div.space-y-8` begins directly with `SectionHeader` (an `h3`, district-dashboard.tsx:60, :187-191). No element says "District Dashboard", although the tab title does (page.tsx:5).
- **Evidence:** Compare zonal-view.tsx:225-229 (h1 present). DS-03.
- **User impact:** Screen-reader users have no page heading. Sighted users land on "District Overview" with no page title, unlike the sibling Zonal page.
- **Why this priority:** A missing page structure is a visible inconsistency with the sibling page.
- **Suggested improvement:** `<PageHeader title="District Dashboard" description="{district} · {zone} · Lead: {district_lead}" />`, and make section headers `h2`.

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

### DIST-02 · KPI section repeats facts and puts names in number cards
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · District Campus Lead |

- **Current problem:** Row 1 has "District" (a name) as a KPI (district-dashboard.tsx:204-209). Row 2 has "Zone" (a name, :241-244), "District Lead" (a name) and "District Karma" (the only extra number). These are two different card designs for seven items.
- **Evidence:** Same pattern as ZONAL-01.
- **User impact:** Names and numbers mixed in KPI tiles slow scanning. The numbers worth comparing are split across two rows.
- **Why this priority:** Poor information organisation in the main summary.
- **Suggested improvement:** Put the names (district, zone, lead) in the header description. Use one 4-tile row: Rank, Total Members, Active This Month, District Karma.

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

### DIST-03 · Inherited: failed loads look empty, and the table becomes a spinner on refetch
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · District Campus Lead |

- **Current problem:** No `isError` handling (district-dashboard.tsx:78-104). `isLoading={… || isFetching}` (district-dashboard.tsx:463, :533) swaps the whole table for a `Loader` on every page, sort or search change (Table.tsx:138-142).
- **Evidence:** Identical to ZONAL-02 and ZONAL-03. DS-11.
- **User impact:** API failures look like "no data". The pagination disappears under the cursor.
- **Why this priority:** Misleading state and friction in the core task.
- **Suggested improvement:** As in ZONAL-02 and ZONAL-03: `SectionErrorFallback`/`InlineErrorFallback` with retry, and `keepPreviousData` plus `aria-busy`.

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

### DIST-04 · Sorting differs from Zonal, and the sort buttons have no labels
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · District Campus Lead |

- **Current problem:** "Rank" and "Campus Lead" are sortable here (district-dashboard.tsx:137, :145) but not on Zonal (zonal-view.tsx:159, :167). The sort buttons are icon-only with no `aria-label` or `aria-sort` (Thead.tsx:43-51).
- **Evidence:** Column arrays above.
- **User impact:** Leads who use both pages (Admins) get different table behaviour. Screen-reader users can't use the sort buttons.
- **Why this priority:** A visible inconsistency plus unlabelled controls.
- **Suggested improvement:** Define the columns once in the shared regional template (see Zonal §7) and fix `Thead` as in ZONAL-04.

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

### DIST-05 · Rank shown without "#", and the icons are mismatched
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · District Campus Lead |

- **Current problem:** Rank renders as the raw `details?.rank` (district-dashboard.tsx:212), but Zonal shows `#rank`. "Zone" uses a bar-chart icon (:255), and Trophy appears twice (:213, :299).
- **Evidence:** See lines.
- **User impact:** "12" in a tile is ambiguous. Icons that don't match their meaning add noise.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Format as `#12`. Use MapPin for zone and Star or Zap for karma. Better, drop the icons from name tiles entirely (DIST-02).

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

### DIST-06 · Inherited: 5-column college table on mobile, gradients
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · District Campus Lead |

- **Current problem:** Same college columns and widths as ZONAL-07 (district-dashboard.tsx:141-147). Sideways scrolling has no visible scrollbar (DS-01, DS-14). Gradient StatCards and bars (DS-13).
- **Evidence:** See ZONAL-07.
- **User impact:** Lead contact details are hard to reach on phones.
- **Why this priority:** Readability on mobile.
- **Suggested improvement:** Mobile two-line rows and `tel:` links, as in ZONAL-07.

_No screenshot: page requires the District Campus Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### DIST-B1 · A failed CSV download can raise an unhandled rejection
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Click CSV while the export endpoint fails.
- **Expected:** An error toast only.
- **Actual:** `onCsvDownload={async () => { await downloadStudentsCsv.mutateAsync(); }}` (district-dashboard.tsx:454-456, and the colleges equivalent at :525-527). `onError` shows the toast (use-district.ts:88-94), but `mutateAsync` still rejects. Whether `TableTop` catches it wasn't checked. If it doesn't, an uncaught promise error is logged. Zonal avoids this with its own try/catch hook (zonal.hooks.ts:92-106).

_Backend observations_ (not investigated, not fixed): whether `sortBy=rank` / `sortBy=lead` are supported by the district endpoints (they are not offered on Zonal).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Same as Zonal: 4-column KPIs, 3-column info, 2 charts. |
| Tablet 768×1024 | 4 KPI tiles about 160px wide at `md`. A long district name in the first tile may wrap or clip. |
| Mobile 390×844 | 7 stacked tiles before the charts. Campus-code X-axis labels (district-dashboard.tsx:336) will crowd at a 350px height. Tables need sideways scrolling with no visible scrollbar. |

Recommended: same as Zonal §5.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| DIST-01 | No h1; page starts at h3 | district-dashboard.tsx:60, 187 | Medium | `PageHeader` + h2 sections |
| DIST-04 | Unlabelled sort buttons, no `aria-sort` | Thead.tsx:43-51 | Medium | See ZONAL-04 |
| DIST-A1 | Charts have no text alternative | district-dashboard.tsx:328-356 | Medium | Hidden data table / summary |
| — | Search input unlabelled, DS-01, DS-09 | TableTop | Medium | See DS refs |

## 7. Redesign recommendations

Don't redesign District on its own. **Merge it with Zonal into one shared regional dashboard template.** The evidence, the comparison table and the wireframe are in [page-zonal.md › 7](page-zonal.md). The differences listed there (h1 present or missing, `#` rank prefix, sortable columns, CSV hook API, success toast) are all accidental divergence from copy-paste. A single component parameterised by `level` and the hook set fixes DIST-01 to 06 and ZONAL-01 to 07 together.

## 8. Final page assessment

- **Overall quality:** 2.5/5. It has the same capable tables as Zonal, but no page heading and more divergence.
- **Most important problems:** DIST-01, DIST-03, DIST-02, DIST-04.
- **Redesign priority:** Medium (merge into a shared regional template).
- **Unverified areas:** rendered visuals; real data volumes; how the page behaves when the API errors; whether `TableTop` catches CSV rejections; backend sort support.
