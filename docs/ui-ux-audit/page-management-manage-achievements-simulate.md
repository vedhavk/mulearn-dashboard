# Simulate Achievements

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/simulate` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/simulate/page.tsx) · [simulation-panel.tsx](../../src/features/achievements/components/simulation-panel.tsx) |
| Purpose | Pick a user and see, for every achievement, whether they are eligible / claimed / in progress / not eligible, with optional per-achievement debug data. |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-achievements/simulate/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, user search combobox + Simulate button, selected-user chip, empty state, result cards (status chip, progress bar, current/required), Debug Info expansion (IG karma, streaks, skill progress tables). |

## 2. Current UI analysis

- **Overall:** Useful diagnostic tool with a clear empty state and progress bars, but the search control is inaccessible, the "Simulate" button is a dead control, and results are an unsorted wall of cards with no summary.
- **Layout & hierarchy:** `h2` + subtitle ([simulation-panel.tsx:399-406](../../src/features/achievements/components/simulation-panel.tsx)), search row `max-w-md` (408-519), dashed empty state (521-532) or separator + result cards (534-564).
- **Typography & spacing:** Debug section headings are `text-[10px] uppercase` (lines 221, 267, 313) (DS-04). No `h1` (DS-03).
- **Navigation:** No back link (MGT-ACH-02). Nothing links from a result to the rule or achievement that produced it.
- **Component consistency:** The user-search dropdown is a hand-rolled copy that also appears in Issue/Revoke and Logs ([issue-revoke-panel.tsx:383-447](../../src/features/achievements/components/issue-revoke-panel.tsx), [audit-logs-table.tsx:153-217](../../src/features/achievements/components/audit-logs-table.tsx)); `getInitials` is copy-pasted three times. Status chips use tinted-text colours (DS-05).
- **Usability:** Selecting a user runs the simulation immediately (good), but there's no way to re-run it after editing a rule except clearing and re-selecting the user.

## 3. UI/UX issues (Category A)

### MGT-ACH-SIM-01 · No page `h1`, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Title is `<h2>` ([simulation-panel.tsx:400](../../src/features/achievements/components/simulation-panel.tsx)); page has no back link ([page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/simulate/page.tsx)).
- **Evidence:** cited lines; MGT-ACH-01/02.
- **User impact:** The Rules ⇄ Simulate loop costs two hub round-trips each time.
- **Why this priority:** Navigation friction on the core test loop.
- **Suggested improvement:** Module tab shell (MGT-ACH-01).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-SIM-02 · User search has no label and no combobox semantics
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** The only primary input has no visible or programmatic label — just `placeholder="Search user by MuID"` ([simulation-panel.tsx:413-426](../../src/features/achievements/components/simulation-panel.tsx)). The results popup is a plain `div` of `button`s (427-475): no `role="combobox"`/`listbox`, no `aria-expanded`/`aria-controls`, no arrow-key navigation, and results aren't announced. The popup closes on a 150ms `onBlur` timer (line 423), so tabbing from the input to the first result closes the list before focus lands.
- **Evidence:** cited lines.
- **User impact:** Keyboard and screen-reader admins cannot reliably pick a user, so they can't use the page at all.
- **Why this priority:** Un-operable primary control for keyboard users; unlabelled primary input.
- **Suggested improvement:** Build one shared `UserSearchCombobox` on shadcn `Command` inside a `Popover` (cmdk supplies listbox semantics and arrow keys), with `<Label htmlFor>` "User". Reuse it on Issue/Revoke and Logs.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-SIM-03 · Results are an unsorted wall of cards with no summary or filter
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Every achievement renders as a 20px-padded card in API order ([simulation-panel.tsx:552-561](../../src/features/achievements/components/simulation-panel.tsx), card at 130-134). No counts ("5 eligible, 12 in progress"), no filter by status, no search, no grouping. Eligible items — the ones an admin usually came to check — can be anywhere in the list.
- **Evidence:** cited lines.
- **User impact:** With dozens of achievements, admins scroll and scan colour chips to answer "why didn't X unlock?".
- **Why this priority:** Poor information organisation in the page's only output.
- **Suggested improvement:** Add a summary bar of four count buttons acting as filters (`Eligible 5 · Claimed 3 · In progress 12 · Not eligible 20`, `aria-pressed`), a name search, and sort Eligible → In progress (by % desc) → Claimed → Not eligible. Use compact rows (`p-3`) instead of `p-5 rounded-2xl` cards.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-SIM-04 · Errors look like "no results"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `useSimulation` errors are ignored ([simulation-panel.tsx:387-391](../../src/features/achievements/components/simulation-panel.tsx)); a failure shows "No results for this user." (545-551). Debug-info failures are toast-only (111-116) (DS-11).
- **Evidence:** cited lines.
- **User impact:** Admins conclude the user has no achievement data when the request failed.
- **Why this priority:** Misleading state in a diagnostic tool.
- **Suggested improvement:** `InlineErrorFallback` ("Couldn't run the simulation" + Retry) on `isError`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-SIM-05 · Debug Info: 10px headings and raw UUIDs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Debug tables list "IG ID" and "Skill ID" as truncated UUIDs ([simulation-panel.tsx:233, 248-250, 325, 340-342](../../src/features/achievements/components/simulation-panel.tsx)) with `text-[10px]` section headings (221, 267, 313). All three tables (IG karma, streaks, skills) show regardless of which rule type the achievement uses.
- **Evidence:** cited lines (DS-04).
- **User impact:** The debug data can't be matched to an interest group or skill by eye; irrelevant tables add noise.
- **Why this priority:** Readability of an expert-only panel.
- **Suggested improvement:** Show IG/skill names; headings `text-xs font-semibold`; show only the table relevant to the achievement's rule type, with others behind "Show all data".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-SIM-06 · Confusing "completed" progress line and no re-run
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** When `current >= required`, the card shows "**required** / required (Completed)" and separately "Current: 1,234" ([simulation-panel.tsx:159-175](../../src/features/achievements/components/simulation-panel.tsx)) — the left figure is not the user's value. Once a user is selected the Simulate button is hidden (line 509) and there's no Refresh, so re-checking after a rule change means clearing and re-searching the user.
- **Evidence:** cited lines.
- **User impact:** Misread progress; extra steps in the rule-testing loop.
- **Why this priority:** Minor confusion/friction.
- **Suggested improvement:** Show "1,234 / 1,000 · Completed". Keep a "Re-run" button (`RotateCcw` + text) next to the selected-user chip that calls `refetch()`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-SIM-B1 · "Simulate" button can never be used
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Type a full MuID into the search box. 2. Press the "Simulate" button (or Enter).
- **Expected:** Simulation runs for the typed MuID (the empty state says "Enter a MuID above…", [simulation-panel.tsx:527-530](../../src/features/achievements/components/simulation-panel.tsx)).
- **Actual:** `muid` comes only from `selectedUser` (line 377), so with nothing picked it's `""` and the button is `disabled` (line 512); once a user is picked the button is not rendered (line 509). Enter does nothing (no `<form>`/`onKeyDown`). The only path is clicking a dropdown result — the button is dead UI.
- **Fix direction:** Either remove the button and change the copy to "Search and pick a user…", or let it (and Enter) run `setActiveMuid(query.trim())` for a typed MuID.

### MGT-ACH-SIM-B2 · Results disappear into skeletons on every background refetch
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Run a simulation. 2. Switch browser tab and return (or let any refetch occur).
- **Expected:** Existing results stay visible while refreshing.
- **Actual:** Rendering gates on `isLoading || isFetching` ([simulation-panel.tsx:538-555](../../src/features/achievements/components/simulation-panel.tsx)), so any background `isFetching` replaces the list (and collapses any open Debug Info) with three skeletons. Depends on the project's TanStack `refetchOnWindowFocus` default.
- **Fix direction:** Gate skeletons on `isLoading` only; show a small spinner for `isFetching`.

_Backend observations_ (not investigated): none from source.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Search limited to `max-w-md`; result cards span the full container width, so short names sit far from their status chip on wide screens. Consider `max-w-3xl` for results. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | Search + button row is `flex items-end` without wrap (line 408): the 44px-tall "Simulate" button squeezes the input. Debug tables are inside `overflow-hidden` rounded wrappers ([lines 229, 275, 321](../../src/features/achievements/components/simulation-panel.tsx)); shadcn `Table` has its own `overflow-auto`, so they scroll, but with no visible scrollbar (DS-01). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SIM-02 | Unlabelled search, custom dropdown without ARIA/keyboard, blur timer closes on Tab | [simulation-panel.tsx:413-475](../../src/features/achievements/components/simulation-panel.tsx) | High | `Command`-based combobox + `Label` |
| — | Progress bar is a bare `div` with no `role="progressbar"`/`aria-valuenow` | [simulation-panel.tsx:69-80](../../src/features/achievements/components/simulation-panel.tsx) | Medium | Use shadcn `Progress` with `aria-label="{name} progress"` |
| — | Debug toggle has no `aria-expanded` | [simulation-panel.tsx:196-212](../../src/features/achievements/components/simulation-panel.tsx) | Low | `aria-expanded={expanded}` + `aria-controls` |
| — | Status chips tinted-text (DS-05); progress `transition-all duration-500` without reduced-motion (DS-02) | [simulation-panel.tsx:47-66, 74](../../src/features/achievements/components/simulation-panel.tsx) | Low | Token fix; `motion-reduce:transition-none` |
| SIM-05 | `text-[10px]` headings | [simulation-panel.tsx:221](../../src/features/achievements/components/simulation-panel.tsx) | Low | `text-xs` |

## 7. Redesign recommendations

A light restructure of the results area (not the whole page):

```text
User  [ 🔍 Search name or MuID ▾ ]        [Ada Lovelace · ADA@mulearn ✕] [↻ Re-run]
──────────────────────────────────────────────────────────────────────────────
[Eligible 5] [In progress 12] [Claimed 3] [Not eligible 20]     [Filter by name…]
──────────────────────────────────────────────────────────────────────────────
● Eligible     Web Dev Explorer        IG karma ≥ 500        1,240 / 500  ✓   [Debug ▾]
◐ In progress  30-day streak           ███████░░░ 21 / 30 days               [Debug ▾]
✓ Claimed      First Task                                                     [Debug ▾]
```

Components: shared `UserSearchCombobox` (Command + Popover), `ToggleGroup` filters with counts, compact rows with shadcn `Progress`, `Collapsible` for debug data. Fixes SIM-02/03/06 and B1.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the data is there, but the entry control is inaccessible and the output is hard to scan.
- **Most important problems:** MGT-ACH-SIM-02, MGT-ACH-SIM-03, MGT-ACH-SIM-B1, MGT-ACH-SIM-04.
- **Redesign priority:** Medium (results area).
- **Unverified areas:** rendered visuals; number of achievements per simulation; the exact `reason` strings the backend returns (status detection relies on "already claimed" text, [line 37](../../src/features/achievements/components/simulation-panel.tsx)); refetch-on-focus behaviour (B2); behaviour of API errors; since not browser-tested.
