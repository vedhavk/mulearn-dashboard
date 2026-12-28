# College Levels

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/college-levels` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/college-levels/page.tsx) · [CollegeLevelsPage.tsx](../../src/features/college-levels/components/CollegeLevelsPage.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx) |
| Purpose | Read-only report of colleges with their μLearn level, member count, learning-circle count, karma and alumni, with period-over-period gains. |
| Roles with access | `FELLOW_MANAGEMENT_ROLES` = Admin, Fellow ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/college-levels/page.tsx), [route-access.ts:172-174](../../src/lib/auth/route-access.ts), [roles.ts:113](../../src/lib/auth/roles.ts)). Reached from the Community Settings card "College Levels" ([management-sections.ts:276-283](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, toolbar (search, rows per page), 9-column table, pagination. |

## 2. Current UI analysis

- **Overall:** A wide analytics table presented as a "manage" page. Four of its nine data columns can never show data because of a key mismatch (B1).
- **Layout & hierarchy:** A transparent `Card` with the `CardTitle` "Community: College Levels" ([CollegeLevelsPage.tsx:86-91](../../src/features/college-levels/components/CollegeLevelsPage.tsx)), then `TableTop` and the table. No `h1`, no description, no back link.
- **Typography & spacing:** `text-2xl font-bold` title (DS-03). Column labels mix styles: "No of Members", "Number of LCs", "Number of Alumni", "Member Gain" ([CollegeLevelsPage.tsx:29-43](../../src/features/college-levels/components/CollegeLevelsPage.tsx)).
- **Navigation:** No path back to Community Settings. The title prefix "Community:" is the only hint of where the page lives.
- **Component consistency:** Uses the shared table family like the other management lists.
- **Usability:** There is no filter by level, no explanation of what a level means, and no action (it is a report).

## 3. UI/UX issues (Category A)

### MGT-CLVL-01 · Labelled "Manage", but the page is read-only
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The hub card and metadata say "Manage educational levels and institutions." ([management-sections.ts:278](../../src/lib/management-sections.ts), [page.tsx:8](../../src/app/(dashboard)/dashboard/management/college-levels/page.tsx)). The page has no create, edit or level-override action ([CollegeLevelsPage.tsx:111-140](../../src/features/college-levels/components/CollegeLevelsPage.tsx), no `id` or action column).
- **Evidence:** `THead … action={false}` ([CollegeLevelsPage.tsx:118-122](../../src/features/college-levels/components/CollegeLevelsPage.tsx)).
- **User impact:** Admins open it expecting to change a college's level and find only a report.
- **Why this priority:** Misleading labelling in the navigation.
- **Suggested improvement:** Rename the card to "College levels report" with the description "Member, LC and karma growth per college, by level". Move it to the Organization Hub next to the other college data (see MGT-COMM-03).

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLVL-02 · No `h1`, unclear title, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The title "Community: College Levels" is a `div` ([CollegeLevelsPage.tsx:88-90](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). It doesn't match the card label "College Levels" and has no subtitle explaining the period used for "Gain".
- **Evidence:** See the cited lines (DS-03).
- **User impact:** No page heading for assistive technology. Users can't tell what period the gains cover.
- **Why this priority:** Navigation and readability friction.
- **Suggested improvement:** `<PageHeader title="College levels" description="Gains are compared with the previous {period}." />` plus a breadcrumb `Management › Community › College levels`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLVL-03 · 10-column table with no mobile pattern
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Tablet/Mobile · Admin, Fellow |

- **Current problem:** Sl.no + 9 data columns, all always visible ([CollegeLevelsPage.tsx:29-43](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). There are no `hidden lg:table-cell` classes and no card layout.
- **Evidence:** See the cited lines (DS-14). The scrollbar is hidden (DS-01).
- **User impact:** On tablet and mobile only the college name and level are visible without sideways scrolling.
- **Why this priority:** Readability friction on smaller screens; the table remains reachable.
- **Suggested improvement:** Merge each value with its gain into one cell ("1,240 ▲ 36"), which reduces the table to College, Level, Members, LCs, Karma, Alumni. Below `md`, render a card per college: name + level chip, then a 2×2 stat grid.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLVL-04 · Gains shown as plain strings with no direction cue
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Fellow |

- **Current problem:** Karma gain is built as the string `"120 (15%)"` ([CollegeLevelsPage.tsx:67-71](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). Values have no sign, no ▲/▼ and no thousands separators.
- **Evidence:** See the cited lines.
- **User impact:** Admins can't spot growing or declining colleges at a glance.
- **Why this priority:** Cosmetic and readability.
- **Suggested improvement:** Render `+120 (+15%)` with `tabular-nums`, an arrow icon and `text-success`/`text-destructive` plus the sign, so the meaning doesn't rely on colour alone.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLVL-05 · No level filter or explanation of levels
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The only control is "Search college…" ([CollegeLevelsPage.tsx:94-109](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). Level is a raw value and the page never says what each level requires.
- **Evidence:** See the cited lines.
- **User impact:** The obvious question, "which colleges are at level 3?", needs sorting and paging through the list.
- **Why this priority:** Workflow friction on the page's only purpose.
- **Suggested improvement:** Add a level `Select` (All / 1 / 2 / 3 / 4) next to the search, and an info `Tooltip` on the Level header that lists the criteria for each level.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLVL-06 · API errors look like "No data"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** Only `data` and `isLoading` are used ([CollegeLevelsPage.tsx:18-23](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). Errors fall through to "No data to display" ([Table.tsx:303-307](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** DS-11.
- **User impact:** A backend failure reads as "no colleges".
- **Why this priority:** Misleading state.
- **Suggested improvement:** Use `QueryErrorState` with retry when `isError`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-CLVL-B1 · Member Gain, LC Gain, Total Karma and Karma Gain columns always show "-"
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Open College Levels. 2. Look at the four gain/karma columns.
- **Expected:** The columns show the mapped values.
- **Actual:** The column keys are `no_of_members_increased`, `no_of_lc_increased`, `total_karma_gained` and `total_karma_increased` ([CollegeLevelsPage.tsx:33-41](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). The row objects are built with `member_gain`, `lc_gain`, `total_karma` and `karma_gain` ([CollegeLevelsPage.tsx:58-73](../../src/features/college-levels/components/CollegeLevelsPage.tsx)). `Table` reads `rowData[column.column]` and renders `"-"` for `undefined` ([Table.tsx:50-53](../../src/components/dashboard/table/Table.tsx), [193-199](../../src/components/dashboard/table/Table.tsx)). Sorting those columns sends the API keys, which may or may not be valid sort fields.
- **Fix:** Make the row keys match the column keys, or the other way round, e.g. `{ column: "member_gain", … }`, and confirm the sort fields the backend accepts.

_Backend observations_ (not investigated, not fixed): `total_karma` can arrive either as a number or as an object (handled at [CollegeLevelsPage.tsx:53-56](../../src/features/college-levels/components/CollegeLevelsPage.tsx)); the inconsistent API shape is worth confirming.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 10 columns fit only just alongside the sidebar. The headers wrap ("Number of Alumni"). |
| Tablet 768×1024 | Horizontal scroll with a hidden scrollbar (DS-01) and only the custom indicator bar. |
| Mobile 390×844 | About 2 columns visible. Reading a row means scrolling sideways. The toolbar stacks fine. |

Recommended: see MGT-CLVL-03 (merge value + gain cells; card layout below `md`).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-CLVL-02 | No `h1` | [CollegeLevelsPage.tsx:88](../../src/features/college-levels/components/CollegeLevelsPage.tsx) | Medium | `PageHeader` |
| — | Sort buttons have no accessible name or state | [Thead.tsx:44-52](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label`, `aria-sort` |
| — | Search placeholder-only | [SearchBar.tsx:76-86](../../src/components/dashboard/table/SearchBar.tsx) | Medium | `aria-label` |
| MGT-CLVL-04 | Gains would need colour to show direction | [CollegeLevelsPage.tsx:67-71](../../src/features/college-levels/components/CollegeLevelsPage.tsx) | Low | Sign + arrow + colour |

## 7. Redesign recommendations

A light rework is enough. Fix B1, merge each value with its gain, add a level filter and turn the page into a report with a summary strip:

```text
College levels report                           Period: [Last 30 days ▾]
Level 1: 412   Level 2: 128   Level 3: 37   Level 4: 6      (click to filter)
[Search college…]                         [Level: All ▾]   Rows [20 ▾]
College               Level  Members      LCs        Karma           Alumni
CET Trivandrum          3    1,240 ▲36    18 ▲2      84,120 ▲3,1k   210
```

## 8. Final page assessment

- **Overall quality:** 2/5 — almost half the columns are broken, and the page is mislabelled as a management tool.
- **Most important problems:** MGT-CLVL-B1, MGT-CLVL-01, MGT-CLVL-03, MGT-CLVL-05.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real data volumes (number of colleges), which sort keys the backend accepts, and the behaviour of API errors. Nothing was browser-tested.
