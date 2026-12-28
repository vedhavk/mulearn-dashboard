# Discord Moderation

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/discord-moderation` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/discord-moderation/page.tsx) · [discord-moderation-page.tsx](../../src/features/discord-moderation/components/discord-moderation-page.tsx) · [moderator-leaderboard.tsx](../../src/features/discord-moderation/components/moderator-leaderboard.tsx) · [pending-counts-card.tsx](../../src/features/discord-moderation/components/pending-counts-card.tsx) · [task-list-table.tsx](../../src/features/discord-moderation/components/task-list-table.tsx) |
| Purpose | Shows the moderator leaderboard (peer / appraiser approvals), pending approval counts, and a log of Discord karma tasks with their status. |
| Roles with access | `DISCORD_MODERATION_ROLES` = Admin, Discord Moderator ([page.tsx:9](../../src/app/(dashboard)/dashboard/management/discord-moderation/page.tsx), [route-access.ts:196-198](../../src/lib/auth/route-access.ts), [roles.ts:148-151](../../src/lib/auth/roles.ts)). Reached from Community Settings → "Discord Moderation" ([management-sections.ts:300-307](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Peer/Appraiser select, Leaderboard/Tasks toggle, leaderboard table, date filter + pending stat cards, task log table with search. |

## 2. Current UI analysis

- **Overall:** A reporting page that calls itself "moderation". It is readable, but the tabs are home-made, the search is misleading, and nothing on the page lets a moderator act on what they see.
- **Layout & hierarchy:** The eyebrow says "System Management", then a `CardTitle` "Discord Moderation" ([discord-moderation-page.tsx:47-57](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). Below it, one control row holds a select and two toggle buttons ([61-107](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). The Tasks tab stacks a date filter, two large stat cards and a table.
- **Typography & spacing:** The stat values are `text-5xl font-extrabold` in chart colours with an 11px "pending" badge ([pending-counts-card.tsx:190-201](../../src/features/discord-moderation/components/pending-counts-card.tsx)). The task table headers are forced to `text-xl` ([task-list-table.tsx:169](../../src/features/discord-moderation/components/task-list-table.tsx)), while the leaderboard headers are `text-sm`.
- **Navigation:** No back link to Community Settings. The eyebrow names the wrong section.
- **Component consistency:** The tabs are `Button`s instead of the shadcn `Tabs`. The leaderboard has a custom `thead` ([moderator-leaderboard.tsx:28-41](../../src/features/discord-moderation/components/moderator-leaderboard.tsx)). The stat-card colours use inline `style` objects with `color-mix` ([pending-counts-card.tsx:110-145](../../src/features/discord-moderation/components/pending-counts-card.tsx)).
- **Usability:** The pending counts don't link to anything, the task log has no filters except a page-local search, and "Peer/Appraiser" is jargon with no explanation.

## 3. UI/UX issues (Category A)

### MGT-DISC-01 · Wrong section eyebrow, no `h1`, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Discord Moderator |

- **Current problem:** The eyebrow reads "System Management" ([discord-moderation-page.tsx:49-52](../../src/features/discord-moderation/components/discord-moderation-page.tsx)), but the page lives under Community Settings. The title is a `CardTitle` `div` ([53-55](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). There is no breadcrumb or back link.
- **Evidence:** See the cited lines (DS-03).
- **User impact:** Users are told they are in a section that doesn't exist in the navigation. There is no page heading for assistive technology.
- **Why this priority:** Visible inconsistency and navigation friction.
- **Suggested improvement:** Remove the eyebrow and use `PageHeader title="Discord moderation" description="Moderator activity and the karma-approval queue."`. Add a breadcrumb `Management › Community › Discord moderation`.

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-DISC-02 · Leaderboard / Tasks "tabs" are unlabelled toggle buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** Two `Button`s with `aria-label="Leaderboard tab"` / `"Tasks tab"` ([discord-moderation-page.tsx:89-106](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). There is no `role="tablist"`/`tab`, no `aria-selected` and no `aria-pressed`. The selected state is shown only by the filled vs outline variant.
- **Evidence:** See the cited lines.
- **User impact:** Screen readers announce two buttons with no selected state. The visual difference relies on colour/fill only.
- **Why this priority:** Accessibility friction on the page's main navigation.
- **Suggested improvement:** Use `<Tabs value={activeTab} onValueChange={…}>` with `TabsList` / `TabsTrigger value="leaderboard">Leaderboard</TabsTrigger>`. Put the Peer/Appraiser select inside the Leaderboard `TabsContent`.

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-DISC-03 · Peer/Appraiser select has no label and shifts the toggle row
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Discord Moderator |

- **Current problem:** The `SelectTrigger` has no label or `aria-label` ([discord-moderation-page.tsx:64-85](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). It renders only on the Leaderboard tab, so the tab buttons jump left when switching to Tasks ([63](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). The page never explains "Peer" and "Appraiser".
- **Evidence:** See the cited lines.
- **User impact:** Screen readers announce just "Peer". The layout jumps. New moderators don't know what the two leaderboards mean.
- **Why this priority:** Accessibility and readability friction.
- **Suggested improvement:** Put the tabs first and the select second, inside the Leaderboard panel, with a visible `Label` "Leaderboard type". Add helper text: "Peer = first-level approvals, Appraiser = final approvals."

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-DISC-04 · Status chips use white text on light brand colours
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Discord Moderator |

- **Current problem:** "Pending" is `bg-warning text-primary-foreground`, and "Karma Awarded" is `bg-success text-primary-foreground` ([task-list-table.tsx:26-32](../../src/features/discord-moderation/components/task-list-table.tsx)). White on `#ff8d0c` / `#4caf50` is about 2.3–2.8:1.
- **Evidence:** This is the solid-fill variant of DS-05.
- **User impact:** The status text is hard to read, and the most important statuses are the least legible.
- **Why this priority:** A visible contrast failure on the key data column.
- **Suggested improvement:** Use dark text on solid fills (`text-foreground`), or a tinted chip with darker text tokens, and add a leading icon (Clock / Check / Award) so status doesn't rely on colour.

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-DISC-05 · "Moderation" page has no moderation actions
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Discord Moderator |

- **Current problem:** The pending stat cards are static ([pending-counts-card.tsx:86-103](../../src/features/discord-moderation/components/pending-counts-card.tsx)). The task log rows have no action column (`id={[]}`, [task-list-table.tsx:163](../../src/features/discord-moderation/components/task-list-table.tsx)). The only interaction is a generic "View" link to Discord ([task-list-table.tsx:51-59](../../src/features/discord-moderation/components/task-list-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Moderators see "42 pending" but can't open that queue or filter the log to it. They have to leave for Discord with no context.
- **Why this priority:** Workflow friction on the page's purpose.
- **Suggested improvement:** Make each stat card a button that sets a status filter on the log (`Status: Pending`). Add a status `Select` to the log toolbar. Rename the link "Open in Discord" with `aria-label="Open {task} by {user} in Discord"`.

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-DISC-06 · Inconsistent table typography and labels
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Discord Moderator |

- **Current problem:** The task table headers are `text-xl` and the Sl.no column is `w-1/5` ([task-list-table.tsx:169-170](../../src/features/discord-moderation/components/task-list-table.tsx)), so a serial number takes 20% of the width. The leaderboard uses "Muid" ([moderator-leaderboard.tsx:24](../../src/features/discord-moderation/components/moderator-leaderboard.tsx), [37](../../src/features/discord-moderation/components/moderator-leaderboard.tsx)) where the rest of the app uses "MUID". The "pending" badge is `text-[11px]` ([pending-counts-card.tsx:197](../../src/features/discord-moderation/components/pending-counts-card.tsx), DS-04).
- **Evidence:** See the cited lines.
- **User impact:** The two tables on one page look like they belong to different products.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Drop `thClassName="text-xl"` and `slNoClassName="w-1/5"`, rename the column to "MUID", and use `text-xs` for the badge.

_No screenshot: page requires the Admin or Discord Moderator role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-DISC-B1 · Task log search filters only the current page, but pagination shows server totals
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open the Tasks tab. 2. Type a user name that appears on page 3. 3. Look at the table and the pagination.
- **Expected:** Search covers all tasks, or the UI makes clear that it filters only the visible page.
- **Actual:** The search is applied client-side to the rows of the current page ([task-list-table.tsx:109-126](../../src/features/discord-moderation/components/task-list-table.tsx)) and doesn't reset the page. Pagination still says "Showing 1 to 10 out of {server total}" ([task-list-table.tsx:172-186](../../src/features/discord-moderation/components/task-list-table.tsx)). A match on another page shows "No data to display", and the shared table then hides the pagination ([Table.tsx:309](../../src/components/dashboard/table/Table.tsx)).
- **Fix:** Add server-side search to the endpoint. Until then, label the box "Filter this page…" and hide the total count while a filter is active.

_Backend observations_ (not investigated, not fixed): the code comment says the task-log endpoint has no search parameter ([task-list-table.tsx:109](../../src/features/discord-moderation/components/task-list-table.tsx)).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. The leaderboard columns are fixed at 10/30/30/30%. |
| Tablet 768×1024 | The stat cards sit 2-up. The task table's 5 columns fit. |
| Mobile 390×844 | The control row `flex items-center gap-3` doesn't wrap ([discord-moderation-page.tsx:61](../../src/features/discord-moderation/components/discord-moderation-page.tsx)): a `w-44` select plus two buttons is about 330 px, which only just fits. The `text-xl` headers and the `w-1/5` Sl.no force horizontal scroll in the task table (DS-01). The stat cards stack. |

Recommended: add `flex-wrap` to the control row, drop the oversized header classes, and use a two-line row on mobile (user + status chip; task + Discord link).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-DISC-02 | Tab buttons without tab semantics/state | [discord-moderation-page.tsx:89-106](../../src/features/discord-moderation/components/discord-moderation-page.tsx) | Medium | shadcn `Tabs` |
| MGT-DISC-03 | Unlabelled select | [discord-moderation-page.tsx:64-70](../../src/features/discord-moderation/components/discord-moderation-page.tsx) | Medium | `Label` / `aria-label` |
| MGT-DISC-04 | Low-contrast status chips, colour-only | [task-list-table.tsx:26-32](../../src/features/discord-moderation/components/task-list-table.tsx) | Medium | Dark text + icon |
| MGT-DISC-05 | "View" link text not descriptive | [task-list-table.tsx:51-59](../../src/features/discord-moderation/components/task-list-table.tsx) | Low | Descriptive `aria-label` |
| — | Date filter is properly labelled | [pending-counts-card.tsx:41-55](../../src/features/discord-moderation/components/pending-counts-card.tsx) | — | No change needed |

## 7. Redesign recommendations

A moderate rework, so the page answers "what needs my attention?":

```text
Discord moderation                                   Management › Community
[ Queue ]  [ Leaderboard ]
┌ Peer pending 42 ▸ ┐ ┌ Appraiser pending 7 ▸ ┐   Date [__/__/____] [Apply]
Status [Pending ▾]  [Search all tasks…]                         Rows [10 ▾]
User          Task                 Status          Discord
Anu R.        #python-basics       ⏱ Pending       Open in Discord ↗
```

- Make the queue the default tab, since it is the actionable view.
- Stat cards act as filters. The leaderboard moves to the second tab, with its type select inside.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the data is there, but the page has accessibility gaps, misleading search and no route to action.
- **Most important problems:** MGT-DISC-B1, MGT-DISC-02, MGT-DISC-04, MGT-DISC-05.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real data volumes (log size, number of moderators), date-filter semantics, and the behaviour of API errors (the leaderboard and log ignore `isError`). Nothing was browser-tested.
