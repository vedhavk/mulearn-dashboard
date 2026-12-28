# Intern Dashboard (home)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/page.tsx) · [intern-client.tsx](../../src/app/(dashboard)/dashboard/intern/intern-client.tsx) · [intern-header.tsx](../../src/features/intern/components/intern-header.tsx) · [intern-stats-cards.tsx](../../src/features/intern/components/intern-stats-cards.tsx) · [active-quests.tsx](../../src/features/intern/components/active-quests.tsx) · [leaderboard.tsx](../../src/features/intern/components/leaderboard.tsx) (`EliteLeaders`) · [activity-log.tsx](../../src/features/intern/components/activity-log.tsx) (`QuestLog`) |
| Purpose | Landing page for interns: status, karma/rank/tasks KPIs, quick links to every intern tool, top-interns preview and recent activity. |
| Roles with access | Admin, Intern, Intern Lead (`/dashboard/intern` in [route-access.ts:84-86](../../src/lib/auth/route-access.ts); longest-prefix match also covers every `/dashboard/intern/*` sub-page). Sidebar entry "Intern" shown only to Intern and Intern Lead ([nav-config.ts:370-377](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Welcome header + status badge, KPI cards, quick-action tiles ("Active Quests"), Top Interns table, Activity Log widget + detail dialog, unused `LeaveFormDialog`; intern sub-navigation as a whole. |

## 2. Current UI analysis

- **Overall:** A reasonably organised hub, with one `h1` (the intern's name, [intern-header.tsx:189-191](../../src/features/intern/components/intern-header.tsx)) and each section wrapped in `ErrorBoundary` + `SectionErrorFallback` ([intern-client.tsx:22-59](../../src/app/(dashboard)/dashboard/intern/intern-client.tsx)). The page leans hard on gamified styling: emoji rank messages, glow blobs, hover-lift cards and six different tile colours.
- **Layout & hierarchy:** Header → 3 KPI cards → a 7-column grid with quick-action tiles and Top Interns on the left (4–5/7) and Activity Log on the right (2–3/7). The six large centred tiles fill most of the first screen and push the leaderboard and activity below the fold.
- **Typography & spacing:** Mostly `text-xs` metadata and `text-3xl font-mono` numbers. The tile titles are `h4`s straight under the `h1` (see DS-03).
- **Navigation:** This page is the only navigation hub for the intern area (see INT-HOME-01). The sidebar has one "Intern" item. No sub-page has a sidebar entry, tabs or breadcrumbs.
- **Component consistency:** Uses shared `Card`, `Table`, `Badge`, `Skeleton`. Sub-pages use a dedicated `InternPageHeader` ([intern-page-header.tsx:18-65](../../src/features/intern/components/intern-page-header.tsx)) instead of the shared `PageHeader`. Home uses its own `InternHeader`.
- **Usability:** The widgets load 100 tasks plus 20 timesheets plus 20 reviews just to show 6 rows ([activity-log.tsx:38-45](../../src/features/intern/components/activity-log.tsx)). API errors fall through to "empty" copy.

### Intern sub-navigation (assessed for the whole intern section)

There is **no sub-navigation component**. Sub-pages are reached only through:

| Destination | How to reach it | Tile / link label | `metadata.title` | On-page `h1` |
|---|---|---|---|---|
| `/intern` | Sidebar "Intern" | n/a | Intern Dashboard | *(intern's name)* |
| `/intern/timesheet` | Home tile | Daily Timesheet | Timesheet | Daily Timesheet |
| `/intern/tasks` | Home tile | Task Tracker | Intern Tasks | Task Tracker |
| `/intern/monthly-review` | Home tile, notification | Monthly Review | Monthly Review | Monthly Review |
| `/intern/leave` | Home tile | Leave Desk | Leave Management | Leave Management (eyebrow "Leave Desk") |
| `/intern/team` | Home tile | My Team | My Team | *(team name)* |
| `/intern/leaderboard` | "Full Board" button in Top Interns | Full Board / Top Interns | Intern Leaderboard | Reward Leaderboard |
| `/intern/quest-log` | "View History" button in Activity Log | View History / Activity Log | Activity Log | *(none, `h2` "Activity Log")* |

Sidebar highlighting uses exact match (`pathname === href`, [app-sidebar.tsx:93-97](../../src/components/dashboard/app-sidebar.tsx)), so on any sub-page **no sidebar item is active**. Only My Team has a Back button ([my-team-client.tsx:34-38](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)). This is inconsistent with the rest of the dashboard, where every destination has a sidebar row.

## 3. UI/UX issues (Category A)

### INT-HOME-01 · Intern section has no persistent sub-navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Eight intern pages are reachable only from this page's tiles and two in-card buttons. The sidebar has a single "Intern" item ([nav-config.ts:370-377](../../src/lib/nav-config.ts)) that is not highlighted on sub-pages ([app-sidebar.tsx:93-97](../../src/components/dashboard/app-sidebar.tsx)). Leaderboard and Activity Log are not among the tiles ([active-quests.tsx:12-74](../../src/features/intern/components/active-quests.tsx)).
- **Evidence:** See the sub-navigation table above. Labels differ between tile, tab title and `h1` for 5 of the 8 pages.
- **User impact:** From Tasks to Timesheet, an intern has to go back to Home every time. On a sub-page they lose their location in the sidebar. Leaderboard and history are hard to discover.
- **Why this priority:** This is navigation friction on every intern visit, not a blocker.
- **Suggested improvement:** Make "Intern" a collapsible sidebar group, like the management groups, with children Overview · Timesheet · Tasks · Monthly Review · Leave · Team · Leaderboard · Activity Log. Use `isPathWithin` for the parent highlight. Pick one label per page and use it everywhere: sidebar, tile, `metadata.title` and `h1` (e.g. "Tasks", not Task Tracker / Intern Tasks).

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-02 · Quick-action tiles dominate the page and skip heading levels
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Intern |

- **Current problem:** Six tiles with `p-6`, 32px icons in 64px tinted tiles, `border-2` and `shadow-lg` ([active-quests.tsx:90-97](../../src/features/intern/components/active-quests.tsx)), each with its own colour (brand-blue, success, purple, warning, chart-3, chart-5, lines 18-72). There is no section heading, and the tile titles are `h4` directly under the page `h1` (line 100).
- **Evidence:** The component is called `ActiveQuests`, but nothing on screen says "Quick actions". Colours carry no meaning.
- **User impact:** Over half the first screen goes to launchers, and KPIs and recent activity sink. Screen-reader users get a broken outline (h1 → h4).
- **Why this priority:** A visible hierarchy and information-organisation problem on the landing page.
- **Suggested improvement:** Add an `h2` "Quick actions". Render the tiles as a compact row of `Button variant="outline"` links, or as 2-line list items with a 20px icon on the left, one neutral colour, at `grid-cols-2 md:grid-cols-3 xl:grid-cols-6`. Mark the external Playbook link with an `ExternalLink` icon and the sr-only text "(opens in new tab)".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-03 · Stat cards look interactive but are not
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Desktop · Intern |

- **Current problem:** Each KPI card has `hover:shadow-xl hover:-translate-y-1` plus a blurred colour blob ([intern-stats-cards.tsx:105-106, 124-125, 143-144](../../src/features/intern/components/intern-stats-cards.tsx)), but none is a link.
- **Evidence:** No `Link`/`onClick` wraps the cards. "Global Rank" does not go to the leaderboard and "Completed Tasks" does not go to Tasks.
- **User impact:** Users hover and click and nothing happens. Decorative glows add to the generic look (see DS-13).
- **Why this priority:** A false affordance on the primary KPI row.
- **Suggested improvement:** Either remove the hover lift and the blobs, or make the cards real links (Rank → `/dashboard/intern/leaderboard`, Completed Tasks → `/dashboard/intern/tasks`) with a visible focus ring.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-04 · Loading skeleton does not match the loaded layout
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 768–1440 · Intern |

- **Current problem:** The skeleton renders **4** cards in `md:grid-cols-2 lg:grid-cols-4` ([intern-stats-cards.tsx:76-77](../../src/features/intern/components/intern-stats-cards.tsx)). Loaded content is **3** cards in `md:grid-cols-1 lg:grid-cols-3` (line 103).
- **Evidence:** Lines 76 vs 103.
- **User impact:** Layout jumps on load. At tablet width the three cards stack into a tall single column although they would fit side by side.
- **Why this priority:** Cosmetic, but visible on every load.
- **Suggested improvement:** Render 3 skeletons with the same grid. Use `sm:grid-cols-3` for both states.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-05 · Emoji rank messages and inconsistent rank naming
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Rank captions are emoji-prefixed strings ("👑 King of the hill!", "🚀 …", [intern-stats-cards.tsx:6-30](../../src/features/intern/components/intern-stats-cards.tsx)), shown in `text-chart-2` (line 136). The same ranking is called "Global Rank" (line 128), "Top Interns · All-time Hall of Fame" ([leaderboard.tsx:142-147](../../src/features/intern/components/leaderboard.tsx)) and "Reward Leaderboard" on the leaderboard page.
- **Evidence:** See DS-12 (emoji as icons). With no rank the card shows `#—` and the caption "Actively competing in leaderboard" (line 35).
- **User impact:** The tone is inconsistent and one ranking goes by three names. Screen readers read the emoji names aloud.
- **Why this priority:** Copy and tone only.
- **Suggested improvement:** Drop the emoji. Use plain captions ("3 places from Top 10"). Name it "Intern rank" / "Intern leaderboard" everywhere. When rank is null, show "Not ranked yet".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-06 · API errors are shown as "nothing here yet"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** `EliteLeaders` and `QuestLog` read only `isLoading`. When a query fails they render the empty copy "No top interns yet" ([leaderboard.tsx:221-230](../../src/features/intern/components/leaderboard.tsx)) and "No recent activity" ([activity-log.tsx:198-207](../../src/features/intern/components/activity-log.tsx)). The KPI cards show `0` karma and `#—` ([intern-stats-cards.tsx:96-100](../../src/features/intern/components/intern-stats-cards.tsx)).
- **Evidence:** No `isError` handling in any of the four widgets. The `ErrorBoundary` only catches render errors, not query errors (see DS-11).
- **User impact:** After a backend hiccup an intern thinks their karma or activity has been wiped.
- **Why this priority:** Misleading data on the landing page, though the page still works.
- **Suggested improvement:** Pass `isError` to each widget and render `InlineErrorFallback` with a retry (`refetch`) in place of the table or number.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-07 · Clickable table rows and links wrapped around buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern (keyboard / screen reader) |

- **Current problem:** Activity rows are `<tr role="button" tabIndex={0}>` ([activity-log.tsx:148-158](../../src/features/intern/components/activity-log.tsx)), which removes their table semantics. "View History" and "Full Board" are `<Link><Button/></Link>` ([activity-log.tsx:212-220](../../src/features/intern/components/activity-log.tsx), [leaderboard.tsx:149-157](../../src/features/intern/components/leaderboard.tsx)), a button inside a link.
- **Evidence:** Lines cited.
- **User impact:** Screen readers announce a "button" with all cell text merged. A link wrapping a button creates two tab stops and invalid HTML.
- **Why this priority:** An a11y defect on secondary widgets. Both still work by keyboard.
- **Suggested improvement:** Keep `<tr>` plain and make the activity title a `<button>` (or the whole row a list item). Use `<Button asChild><Link …/></Button>`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-HOME-08 · Cramped two-column split at tablet width
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 768×1024 · Intern |

- **Current problem:** `md:grid-cols-7` with `md:col-span-4` / `md:col-span-3` ([intern-client.tsx:34-54](../../src/app/(dashboard)/dashboard/intern/intern-client.tsx)) starts at 768px, before the sidebar is subtracted. The tiles inside are `sm:grid-cols-2` ([active-quests.tsx:79](../../src/features/intern/components/active-quests.tsx)).
- **Evidence:** Grid classes cited.
- **User impact:** On tablets each tile and the Activity Log column are very narrow, and titles wrap.
- **Why this priority:** A layout squeeze, not a break.
- **Suggested improvement:** Switch the split to `lg:grid-cols-7` and stack below `lg`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-HOME-B1 · Leave dialog is mounted but can never open
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Read [intern-client.tsx:16, 63](../../src/app/(dashboard)/dashboard/intern/intern-client.tsx). 2. Search for `setIsLeaveOpen(true)`. There is none.
- **Expected:** Either a "Request leave" action opens `LeaveFormDialog`, or the dialog is not mounted.
- **Actual:** The dialog is dead UI on every page load, and a second leave form implementation is maintained beside the inline form on `/intern/leave` (see INT-LEAVE-09).

_Backend observations_ (not investigated, not fixed): The Activity Log widget requests `tasks/mine` with `perPage: 100` and two 20-row histories to show 6 rows ([activity-log.tsx:38-45](../../src/features/intern/components/activity-log.tsx)). A combined "recent activity" endpoint would be cheaper.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Tiles take most of the first screen (INT-HOME-02). KPI hover lift (INT-HOME-03). |
| Tablet 768×1024 | 4/7 + 3/7 split too early (INT-HOME-08). KPI cards stack in one column (INT-HOME-04). |
| Mobile 390×844 | Everything stacks: header, 3 KPI cards, 6 full-width tiles (~180px each), Top Interns, Activity Log. The intern scrolls ~1,100px of launchers before seeing data. Activity Log hides the "Submitted" column with container queries (`@md:table-cell`, [activity-log.tsx:137](../../src/features/intern/components/activity-log.tsx)), which works. Names truncate at 120px ([leaderboard.tsx:197](../../src/features/intern/components/leaderboard.tsx)). |

Recommended: compact tile list on mobile (2 columns, 64px high), and show Activity first.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-HOME-07 | `tr role="button"`; `Link` wrapping `Button` | activity-log.tsx:148-158, 212-220; leaderboard.tsx:149-157 | Medium | Button inside a cell; `Button asChild` |
| INT-HOME-02 | Heading skip h1 → h4 | active-quests.tsx:100 | Medium | Add `h2` "Quick actions", tiles as `h3` |
| A11Y-a | Status shown in avatar corner badge with `title` only | intern-header.tsx:168-182 | Low | Already duplicated by the text badge; hide the corner badge from AT (`aria-hidden`) |
| A11Y-b | Playbook opens a new tab without warning | active-quests.tsx:64-68, 85-88 | Low | Add icon + sr-only "(opens in new tab)" |
| A11Y-c | Success/warning text on tints | intern-header.tsx:38-47; intern-stats-cards.tsx:118 | Medium | See DS-05 |
| A11Y-d | Decorative motion (hover lift, scale-110) with no reduced-motion handling | intern-stats-cards.tsx:105; active-quests.tsx:95 | Low | See DS-02 |

## 7. Redesign recommendations

A full redesign is not needed. The main structural fix is the sub-navigation (INT-HOME-01). Proposed Overview IA:

```text
┌ Sidebar ───────────┐ ┌──────────────────────────────────────────────┐
│ Intern ▾           │ │ Welcome · Priya S.           [● Active]      │
│   Overview  ●      │ │ Level 4 · Web team · since Mar 2026          │
│   Timesheet        │ ├──────────┬──────────┬────────────────────────┤
│   Tasks            │ │ Karma    │ Rank #12 │ Tasks done 8           │
│   Monthly review   │ ├──────────┴──────────┴────────────────────────┤
│   Leave            │ │ Today: [Log timesheet]  Review window: closed│
│   Team             │ ├────────────────────────────┬─────────────────┤
│   Leaderboard      │ │ Recent activity (table)    │ Top interns (4) │
│   Activity log     │ │ …                [View all]│ …     [Full]    │
└────────────────────┘ └────────────────────────────┴─────────────────┘
```

Replace the six tiles with a "Today" action strip that shows only what is due (timesheet not logged, review window open, pending leave), since the sidebar group now handles navigation.

## 8. Final page assessment

- **Overall quality:** 3/5. A solid structure with error boundaries, let down by missing sub-navigation, decorative noise and silent API failures.
- **Most important problems:** INT-HOME-01, INT-HOME-06, INT-HOME-02, INT-HOME-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals and real contrast; real data volumes (long names, many activities); behaviour on API errors; what an Admin (who has route access but no sidebar entry and no intern record) sees. Not browser-tested.
