# Logs & Analytics (Achievements)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/logs` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/logs/page.tsx) · [achievement-analytics.tsx](../../src/features/achievements/components/achievement-analytics.tsx) · [audit-logs-table.tsx](../../src/features/achievements/components/audit-logs-table.tsx) |
| Purpose | Two tabs: "Analytics" (achievement counts + catalogue table) and "Audit" (global issued-achievement log, or one user's audit trail). |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:16](../../src/app/(dashboard)/dashboard/management/manage-achievements/logs/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Tabs; Analytics: 3 stat cards, search, catalogue table; Audit: user search, 3 stat cards, `TableTop` search/per-page, log table (Sl.no, Action, Achievement, Timestamp, Details), pagination. |

## 2. Current UI analysis

- **Overall:** The page opens on a tab that isn't a log and isn't really analytics (a second copy of the achievement list), and the real log view has a client-only search and a sort that gets overridden. Stats are labelled per-page, which is confusing.
- **Layout & hierarchy:** No page title at all — the first element is a 2-tab `TabsList` ([page.tsx:16-27](../../src/app/(dashboard)/dashboard/management/manage-achievements/logs/page.tsx)). Audit tab: `h2` "Audit Logs" (audit-logs-table.tsx:141), user search, stats grid, `h3` "Recent Issued Achievements", toolbar, table, pagination.
- **Typography & spacing:** No `h1` anywhere; the Analytics tab has no heading except `h3` "All Achievements" ([achievement-analytics.tsx:205](../../src/features/achievements/components/achievement-analytics.tsx)) (DS-03). Achievement names are rendered in `font-mono text-xs` ([audit-logs-table.tsx:458, 506](../../src/features/achievements/components/audit-logs-table.tsx)).
- **Navigation:** No back link (MGT-ACH-02). Tab state isn't in the URL, so "Audit" can't be linked or survive refresh.
- **Component consistency:** Analytics uses `ReusableTable`; Audit uses raw shadcn `Table` with its own clickable headers and arrow glyphs — two table systems on one page. Stat cards are `Card` on one tab and hand-made `div`s with `rounded-2xl` on the other (DS-08).
- **Usability:** Same hand-rolled user dropdown as Simulate/Issue (see MGT-ACH-SIM-02).

## 3. UI/UX issues (Category A)

### MGT-ACH-LOGS-01 · No page title; default tab is not the logs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The page renders `Tabs defaultValue="analytics"` with no heading above ([page.tsx:16-27](../../src/app/(dashboard)/dashboard/management/manage-achievements/logs/page.tsx)). Admins arrive from a card called "Logs & Analytics" / search entry "Achievement Logs — Audit trail of issued achievements" ([management-sections.ts:214-221](../../src/lib/management-sections.ts)) and land on a catalogue table. The tab is called "Audit", its heading "Audit Logs", and its table "Recent Issued Achievements".
- **Evidence:** cited lines.
- **User impact:** Every visit for logs costs an extra tab click; no page heading for assistive tech.
- **Why this priority:** Workflow friction + heading structure.
- **Suggested improvement:** `PageHeader` "Achievement logs"; default to the log view; drive tabs from `?tab=` so they're linkable. Name consistently: tab "Issued log" / "User audit trail" or a single view (see LOGS-02).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-02 · "Analytics" tab is a duplicate of the Achievement List
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The tab shows Total / VC Enabled / "Standard/Classic" counts and the same catalogue table as `/list` (icon, name, type, level based, VC, created) ([achievement-analytics.tsx:16-23, 143-235](../../src/features/achievements/components/achievement-analytics.tsx)), from the same `useAchievements()` call. There's no issuance data (issued per achievement, per week, top earners). "Standard/Classic" is simply "not VC".
- **Evidence:** cited lines; compare [achievements-table.tsx:25-31](../../src/features/achievements/components/achievements-table.tsx).
- **User impact:** Admins expecting analytics find a read-only copy of another page; maintenance doubles.
- **Why this priority:** Duplicated information and misleading naming.
- **Suggested improvement:** Move the three counts into the List page header as small stat chips and delete this tab. If analytics is wanted, base it on issued logs: "Issued this week", "Most-issued achievements" (bar list), "Revocations".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-03 · Stats mix whole-log and current-page figures
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** In the global view, "Total Issued Logs" is the server total, but "Page Unique Recipients" and "Page Unique Achievements" are computed from the 20 rows currently loaded ([audit-logs-table.tsx:106-123, 283, 304](../../src/features/achievements/components/audit-logs-table.tsx)), so they change when you page and are meaningless as KPIs. The same three cards relabel to Total Actions / Issued / Revoked when a user is selected — the red "Revoked" card also counts `vc_failed` (119-121).
- **Evidence:** cited lines.
- **User impact:** Admins read "Page Unique Recipients: 18" as a platform figure.
- **Why this priority:** Misleading information display.
- **Suggested improvement:** Global view: show only the server total (or get real distinct counts from the API). User view: Issued, Revoked, VC failed as three separate counts.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-04 · Sortable headers are clickable `th`s, not buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Achievement" and "Timestamp" `TableHead`s take `onClick` with `cursor-pointer` but have no button, `tabIndex`, key handler or `aria-sort` ([audit-logs-table.tsx:351-399](../../src/features/achievements/components/audit-logs-table.tsx)); sort direction is a bare ↑/↓ glyph.
- **Evidence:** cited lines.
- **User impact:** Keyboard users can't sort; screen readers don't announce sort state.
- **Why this priority:** Inoperable control for keyboard users (secondary feature, so Medium).
- **Suggested improvement:** Put a `<button type="button">` inside each `th` with `aria-label="Sort by timestamp"` and set `aria-sort="ascending|descending|none"` on the `th`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-05 · Raw action keys and truncated, unreadable details
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The action badge prints `issued` / `vc_issued` / `vc_failed` / `revoked` raw, coloured with tinted text ([audit-logs-table.tsx:438-455](../../src/features/achievements/components/audit-logs-table.tsx), DS-05). Details shows the first 3 metadata keys, each value cut at 30 chars, inside `max-w-xs truncate` (468-483) — e.g. a revocation reason is unreadable and there's no way to expand it. In the global view the Action column always says "Issued" (497-503), so it carries no information.
- **Evidence:** cited lines.
- **User impact:** Admins can't read why something was revoked or who did it.
- **Why this priority:** Readability of the page's core content.
- **Suggested improvement:** Map actions to labels ("Issued", "VC issued", "VC failed", "Revoked") with an icon each; drop the Action column in the global view; make each row expandable (`Collapsible`) or add a "View" button opening a `Sheet` with all metadata as a `dl`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-06 · User search unlabelled and not keyboard-operable
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `<Label>Search User</Label>` isn't tied to the input; dropdown is a plain list with a 150ms blur timer ([audit-logs-table.tsx:151-217](../../src/features/achievements/components/audit-logs-table.tsx)) — identical to MGT-ACH-SIM-02.
- **Evidence:** cited lines.
- **User impact:** Keyboard/screen-reader admins can't open a user's audit trail (the global log still works).
- **Why this priority:** Inoperable control for a secondary mode.
- **Suggested improvement:** Shared `UserSearchCombobox`; or add a `?muid=` filter to the global log search instead of a separate picker.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-07 · Failed loads show "No results." / zero stats
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `useAuditLogs`, `useIssuedLogs` ([audit-logs-table.tsx:72-82](../../src/features/achievements/components/audit-logs-table.tsx)) and `useAchievements` ([achievement-analytics.tsx:26](../../src/features/achievements/components/achievement-analytics.tsx)) errors are ignored; the UI shows 0 stats and "No results." (DS-11).
- **Evidence:** cited lines.
- **User impact:** An outage looks like "nothing has ever been issued".
- **Why this priority:** Misleading state on an audit page.
- **Suggested improvement:** `SectionErrorFallback`/`InlineErrorFallback` with Retry.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LOGS-08 · Whole section collapses to skeletons on every page change
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | All · Admin |

- **Current problem:** When `isLoading` is true the stats, toolbar, table and pagination are all replaced by five skeleton bars ([audit-logs-table.tsx:250-257](../../src/features/achievements/components/audit-logs-table.tsx)). Each new page/per-page/sort is a new query key, so unless the hook uses `placeholderData: keepPreviousData` the toolbar and pagination vanish on every click.
- **Evidence:** cited lines; hook options not checked.
- **User impact:** Layout jumps; the per-page selector loses focus mid-interaction.
- **Why this priority:** Cosmetic/jank.
- **Suggested improvement:** Keep toolbar and pagination mounted; show skeleton rows only inside the table body; use `keepPreviousData`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-LOGS-B1 · Log search only searches the 20 rows on screen
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Audit tab, no user selected. 2. Type a MuID that appears on page 3 into "Search logs by MuID, name, or achievement...".
- **Expected:** Matching logs from the whole history.
- **Actual:** The server is called with an empty search ("to avoid server-side search crash", [audit-logs-table.tsx:76-82](../../src/features/achievements/components/audit-logs-table.tsx)) and the text filters only the current page client-side (89-101). Pagination still shows the unfiltered totals, so "No results." appears while 40 pages remain.
- **Fix direction:** Fix the server search and pass `globalSearch` (debounced) to `useIssuedLogs`, resetting `page` to 1; until then, label the box "Filter this page".

### MGT-ACH-LOGS-B2 · Sorting by Achievement (or Timestamp ascending) is undone client-side
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Audit tab, global view. 2. Click "Achievement" header (arrow shows ↑).
- **Expected:** Rows ordered by achievement name.
- **Actual:** The server returns name-sorted rows, but the render re-sorts every page by `created_at` descending ([audit-logs-table.tsx:414-419](../../src/features/achievements/components/audit-logs-table.tsx)). The arrow says ↑ while the rows are newest-first; Timestamp ascending is likewise reversed back.
- **Fix direction:** Remove the client-side `.sort(...)` for the global view (server already sorts); keep it only for the unsorted per-user array.

_Backend observations_ (not investigated): the code comment at [audit-logs-table.tsx:79](../../src/features/achievements/components/audit-logs-table.tsx) states that server-side search on the issued-logs endpoint crashes.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine; Details column capped at `max-w-xs` leaves wide screens unused while truncating content. |
| Tablet 768×1024 | 5-column log table fits; Analytics table (6 columns) inside `ReusableTable`'s own scroll. |
| Mobile 390×844 | `TabsList` `w-full max-w-md grid-cols-2` fits. Log table wrapper is `rounded-2xl border overflow-hidden` ([line 345](../../src/features/achievements/components/audit-logs-table.tsx)); shadcn `Table` adds its own `overflow-auto`, so it scrolls sideways with no visible scrollbar (DS-01, DS-14). Timestamps "dd MMM yyyy, HH:mm:ss" wrap to 2–3 lines. Recommend row cards: achievement + action chip; "to Name (MuID) · by X" ; relative time. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LOGS-01 | No `h1`; Analytics tab has no heading above its stats | [page.tsx:16-27](../../src/app/(dashboard)/dashboard/management/manage-achievements/logs/page.tsx) | Medium | `PageHeader` |
| LOGS-04 | Click-only sortable `th`s, no `aria-sort` | [audit-logs-table.tsx:351-399](../../src/features/achievements/components/audit-logs-table.tsx) | Medium | Buttons + `aria-sort` |
| LOGS-06 | Unlabelled user search, no combobox semantics | [audit-logs-table.tsx:151-217](../../src/features/achievements/components/audit-logs-table.tsx) | Medium | Shared combobox |
| LOGS-05 | Action badge colour-coded tinted text (DS-05) | [audit-logs-table.tsx:438-455](../../src/features/achievements/components/audit-logs-table.tsx) | Medium | Labels + icons, AA colours |
| — | Analytics search unlabelled | [achievement-analytics.tsx:209-214](../../src/features/achievements/components/achievement-analytics.tsx) | Low | `aria-label` |

## 7. Redesign recommendations

Collapse the two tabs into one log view:

```text
Achievement logs                                            [Export CSV]
[ 🔍 Search MuID, name, achievement ]  [Action: All ▾]  [Last 30 days ▾]   Rows 20 ▾
────────────────────────────────────────────────────────────────────────────
Time ↓        Action        Achievement         User                 By
2h ago        ✓ Issued      Web Dev Explorer    Ada L. · ADA@mu      admin@mu   [▸]
yesterday     ✕ Revoked     30-day streak       Bo K. · BOK@mu       admin@mu   [▸]   ← ▸ expands metadata
────────────────────────────────────────────────────────────────────────────
                                                       ‹ 1 2 3 … 40 ›
```

- Clicking a user filters by that user (replaces the separate user picker and the mode switch).
- Server-side search/sort/filter; client re-sort removed (fixes B1/B2).
- Analytics counts move to the List page (LOGS-02).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the real log is buried behind a duplicate tab, and its search and sort don't do what they show.
- **Most important problems:** MGT-ACH-LOGS-B1, MGT-ACH-LOGS-B2, MGT-ACH-LOGS-01, MGT-ACH-LOGS-02, MGT-ACH-LOGS-05.
- **Redesign priority:** Medium.
- **Unverified areas:** rendered visuals; real log volume; whether `useIssuedLogs` keeps previous data (LOGS-08); metadata keys the backend sends; behaviour of API errors; since not browser-tested.
