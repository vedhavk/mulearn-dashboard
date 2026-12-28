# Intern Leaderboard

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/leaderboard` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/leaderboard/page.tsx) · [intern-leaderboard-client.tsx](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx), [SearchBar.tsx](../../src/components/dashboard/table/SearchBar.tsx), [pagination.tsx](../../src/components/dashboard/table/pagination.tsx) |
| Purpose | Shows the intern karma ranking: a top-3 podium, the viewer's own rank, and a searchable, paginated table of everyone else. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached only via "Full Board" on the intern home ([leaderboard.tsx:149](../../src/features/intern/components/leaderboard.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, podium, "You are ranked" banner, rankings toolbar (search + rows per page), table, pagination. |

## 2. Current UI analysis

- **Overall:** A gamified page with a heavy decorative podium. The data table underneath has real functional defects: the full-page spinner on every query change, a pagination mismatch and a fake sort button.
- **Layout & hierarchy:** `InternPageHeader` (`h1` "Reward Leaderboard", [intern-leaderboard-client.tsx:366-372](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)) → podium card → a pulsing rank pill → "Rankings" `h3` → toolbar → table. One `h1`, good.
- **Typography & spacing:** Podium names are `h3` at `text-xs`/`text-sm` (332-337). The section title "Rankings" is `h3 text-xl` (458), larger than the podium names, which share the same heading level.
- **Navigation:** No back link or breadcrumb. The sidebar shows nothing active (see INT-HOME-01).
- **Component consistency:** Uses the legacy `components/dashboard/table` set, while sibling intern pages use shadcn `Table` directly (Leave, Activity Log). An inline `<style>` block patches the shared table (453-457).
- **Usability:** Search works server-side with a 300ms debounce ([SearchBar.tsx:29-38](../../src/components/dashboard/table/SearchBar.tsx)), but each result swaps the whole page for a spinner (INT-LB-01 / INT-LB-B1).

## 3. UI/UX issues (Category A)

### INT-LB-01 · Whole page is replaced by a spinner on every search, page or page-size change
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Intern |

- **Current problem:** `if (isPodiumLoading || isBoardLoading) return <Spinner …h-[80vh]>` ([intern-leaderboard-client.tsx:194-200](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)). `useLeaderboard` has no `placeholderData: keepPreviousData` ([use-intern.ts:406-411](../../src/features/intern/hooks/use-intern.ts)), so each new `page`/`search`/`page_size` key is "loading" again.
- **Evidence:** The board query key includes `page`, `perPage` and `searchText` (157-161).
- **User impact:** Clicking Next or typing a name blanks the podium, toolbar and table, then redraws them. The page jumps to an 80vh spinner, the scroll position is lost, and the search box is reset (INT-LB-B1).
- **Why this priority:** It breaks the primary table workflow (search and paging).
- **Suggested improvement:** Add `placeholderData: keepPreviousData` to `useLeaderboard`. Gate the full-page spinner on the **first** load only (`isPodiumLoading`). Show a small inline spinner (or `Table isLoading`) while `isFetching`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-02 · Perpetually pulsing "You are ranked" banner
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The rank banner has `animate-pulse` permanently ([intern-leaderboard-client.tsx:440](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)), plus `mb-12` and a `rounded-full` pill.
- **Evidence:** Line 440. No reduced-motion guard (see DS-02).
- **User impact:** Endless motion in the middle of the page reads as "still loading" and distracts users with attention or vestibular sensitivities.
- **Why this priority:** A visible, always-on distraction and a motion-a11y concern.
- **Suggested improvement:** Remove `animate-pulse`. Show the viewer's rank as a highlighted sticky row at the top of the table, or as a static `Card` with rank, karma and "x karma to next rank".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-03 · One leaderboard, four names
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** `h1` "Reward Leaderboard" with "Compete with others and earn rewards" ([intern-leaderboard-client.tsx:370-371](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)). The tab title is "Intern Leaderboard" ([page.tsx:5](../../src/app/(dashboard)/dashboard/intern/leaderboard/page.tsx)). The home card says "Top Interns · All-time Hall of Fame" with a "Full Board" button, and the KPI says "Global Rank".
- **Evidence:** No rewards are listed or explained anywhere on the page.
- **User impact:** It is unclear whether this ranking differs from the global μLearn leaderboard (`/dashboard/leaderboard`) and what "rewards" means.
- **Why this priority:** Inconsistent naming across nav entry points and title.
- **Suggested improvement:** Use "Intern leaderboard" for the `h1`, tab, home card and button ("View full leaderboard"). Change the description to "Ranking of active interns by intern karma." Only mention rewards if they are listed.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-04 · Heading levels do not reflect structure
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · screen reader |

- **Current problem:** h1 → podium names as `h3` (332) → "Rankings" `h3` (458). No `h2` anywhere.
- **Evidence:** Lines cited. See also DS-03.
- **User impact:** Heading navigation lists three people's names at the same level as the table section.
- **Why this priority:** Minor outline issue.
- **Suggested improvement:** Add `h2` "Top 3" (replacing the green "Top 3 Interns" chip, line 420) and `h2` "Rankings". Make podium names `p` with `font-semibold`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-05 · Decorative podium outweighs the data
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Gradient card, two 384px topographic SVG backgrounds, blurred glows behind avatars, ribbon medals with drop shadow, avatars up to 128px, `-translate-y-6` for first place ([intern-leaderboard-client.tsx:288-330, 376-417](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)). The "Top 3 Interns" chip is success-green text on a 15% tint (420).
- **Evidence:** See DS-13 (decorative gradients) and DS-05 (tinted chip contrast).
- **User impact:** The podium takes ~400px of height on desktop before the table. On mobile it pushes the viewer's own rank off the first screen.
- **Why this priority:** Cosmetic, though it adds scrolling.
- **Suggested improvement:** Keep the podium, but drop the topo SVGs and glows, cap avatars at 80px (center) and 64px (sides), and use the neutral `Badge` for the label.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-06 · Inline CSS hack targets markup that does not exist
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Mobile · Intern |

- **Current problem:** A `<style>` block hides `.leaderboard-table [class*="md:hidden"] div.mb-3 > div > p:first-child` ([intern-leaderboard-client.tsx:453-457](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)). The shared `Table.tsx` has no `md:hidden` element (0 matches), so the rule is dead. It also shows the table has no mobile card layout (see DS-14).
- **Evidence:** `grep -c "md:hidden" src/components/dashboard/table/Table.tsx` → 0.
- **User impact:** None today. It is maintenance debt that will misfire if a mobile layout is added.
- **Why this priority:** Code hygiene with UI consequences later.
- **Suggested improvement:** Delete the `<style>` block. With 3 columns (Rank, Name, Karma) the table fits at 390px, so no card layout is needed.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-07 · Table rows not linked to profiles, unlike the podium; column mislabelled
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Podium cards link to `/profile/{muid}` ([intern-leaderboard-client.tsx:186, 354-358](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)). Table rows do not. The column is labelled "Username" (243) but shows `full_name` (210).
- **Evidence:** Lines cited.
- **User impact:** Users can open profiles for the top 3 only. The column header misdescribes its content.
- **Why this priority:** A small inconsistency.
- **Suggested improvement:** Rename the column "Intern". Wrap the name in `Link href={/profile/${muid}}`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LB-08 · No error state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** No `isError` branch. If the leaderboard request fails, the podium renders nothing (`if (!user) return null`, 284), the banner says "You are ranked #- with 0 karma" (226-227, 443-445), and the table shows "No data to display" ([Table.tsx:305-309](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** See DS-11.
- **User impact:** A failed load looks like an empty leaderboard and a zero score.
- **Why this priority:** Misleading data; the page still renders.
- **Suggested improvement:** On error, render `SectionErrorFallback`/`InlineErrorFallback` with a retry in place of podium + table, and hide the rank banner.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-LB-B1 · Search box clears itself after every search
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Type "anu" in "Search users…". 2. After 300ms `SearchBar` calls `onSearch` ([SearchBar.tsx:32-38](../../src/components/dashboard/table/SearchBar.tsx)) → `setSearchText` → the new query key is loading → the page returns the spinner ([intern-leaderboard-client.tsx:194-200](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)), unmounting `TableTop`/`SearchBar`. 3. When data arrives, a fresh `SearchBar` mounts with `useState("")`.
- **Expected:** The input keeps "anu" and the filtered results show beneath it.
- **Actual:** The results are filtered by "anu" but the input is empty, and the clear (×) button is gone, so the user cannot see or clear the active filter. Typing more starts a new search from scratch, and focus is lost mid-typing.

### INT-LB-B2 · Page 1 shows fewer rows than requested and the counter is wrong
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open the page with no search and 10 rows per page. 2. The board request returns ranks 1–10. 3. `others = listRows.filter(row => row.rank > 3)` ([intern-leaderboard-client.tsx:276](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)) drops ranks 1–3. INACTIVE rows are also dropped client-side (202-203).
- **Expected:** 10 rows per page and an accurate "Showing x to y of z".
- **Actual:** Page 1 shows 7 rows (or fewer), while the footer says "Showing 1 to 10 out of N−3" (`totalCount = count − 3`, 515-523). `totalPages` still comes from the server's unadjusted count (514), so the counter, row count and page count disagree.

### INT-LB-B3 · Karma "sort" button does nothing
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Click the ⇅ icon next to "Karma" ([intern-leaderboard-client.tsx:496-505](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)).
- **Expected:** The table re-sorts, or no control is shown.
- **Actual:** `onClick={() => {}}`, so nothing happens. The button is also icon-only with no `aria-label`.

_Backend observations_ (not investigated, not fixed): The podium and the board are two separate requests for overlapping data (page 1 size 3, and page N). INACTIVE interns are returned by the API and filtered on the client, which skews pagination (B2). A server-side `status != INACTIVE` filter would fix it.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Podium ~400px tall before the table (INT-LB-05). Banner pulses (INT-LB-02). |
| Tablet 768×1024 | Podium avatars switch to `md:` sizes (96/128px); three columns with `gap-12` fit. TableTop puts search and rows-per-page in one row only at `lg` ([TableTop.tsx:87](../../src/components/dashboard/table/TableTop.tsx)). |
| Mobile 390×844 | Podium shrinks (64/80px avatars, `gap-4`) and names truncate at 100–120px (335-336). The banner `px-8` pill may wrap to two lines inside `rounded-full`. The 3-column table fits. Pagination stacks ([pagination.tsx:38](../../src/components/dashboard/table/pagination.tsx)). The user's own row may be several pages away, with no "jump to me". |

Recommended: drop the banner pill on mobile and pin the viewer's row as the first table row with a "You" badge.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-LB-B3 | Icon-only sort button, no accessible name, no action | intern-leaderboard-client.tsx:496-505 | Medium | Remove it, or implement sorting with `aria-label="Sort by karma"` + `aria-sort` on the `th` |
| A11Y-a | Search input has no label (placeholder only); clear × button has no `aria-label` | SearchBar.tsx:76-95 | Medium | `aria-label="Search interns"`; `aria-label="Clear search"` (see DS-15) |
| INT-LB-02 | Infinite `animate-pulse` | intern-leaderboard-client.tsx:440 | Medium | Remove; respect `prefers-reduced-motion` (DS-02) |
| A11Y-b | Table avatar images have no `alt` (`AvatarImage` without alt) | intern-leaderboard-client.tsx:252 | Low | `alt=""` (decorative, name is adjacent) |
| INT-LB-04 | No `h2`s; podium names are headings | 332, 458 | Low | See issue |
| A11Y-c | Rank 1 karma in `text-warning`; "Top 3" chip success on tint | 344, 420 | Medium | See DS-05 |

## 7. Redesign recommendations

No full redesign. Fix the data table first (INT-LB-01, B1–B3), then simplify the podium. Target structure:

```text
h1 Intern leaderboard            (Ranking of active interns by intern karma)
┌ h2 Top 3 ───────────────────────────────────────────┐
│   (2) Avatar 64      (1) Avatar 80      (3) Avatar 64│
│   Name · 1,240       Name · 1,560       Name · 1,100 │
└──────────────────────────────────────────────────────┘
h2 Rankings     [Search interns____]   Rows [10▾]
┌ # ─┬ Intern ─────────────────────┬ Karma ┐
│ 12 │ ● You (Priya S.)   [You]    │  820  │  ← pinned, highlighted
├────┼─────────────────────────────┼───────┤
│  4 │ Name (link)                 │ 1,020 │
…
Showing 1–10 of 213            [Prev] Page 1 of 22 [Next]
```

## 8. Final page assessment

- **Overall quality:** 2/5. The table workflow breaks on search (B1) and paging (INT-LB-01, B2), and is dressed in heavy decoration.
- **Most important problems:** INT-LB-B1, INT-LB-01, INT-LB-B2, INT-LB-B3, INT-LB-02.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals and medal contrast; real data volumes (hundreds of interns, long names); behaviour on API errors; whether the backend already excludes INACTIVE rows. Not browser-tested.
