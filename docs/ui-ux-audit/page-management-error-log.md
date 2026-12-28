# System Error Log

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/error-log` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/error-log/page.tsx) · [error-log-page.tsx](../../src/features/error-log/components/error-log-page.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Modal.tsx](../../src/components/dashboard/table/Modal.tsx) |
| Purpose | Lets the tech team view backend log entries, download or clear the three log files (Error, Root, Request), and dismiss single entries. |
| Roles with access | `TECH_ROLES` = Admin, Tech Team ([page.tsx:19](../../src/app/(dashboard)/dashboard/management/error-log/page.tsx), [route-access.ts:199-201](../../src/lib/auth/route-access.ts), [roles.ts:187](../../src/lib/auth/roles.ts)). Reached from System & Configurations → "Error Log" ([management-sections.ts:327-334](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, log-file toolbar (Download / Clear × 3), search + rows per page, log table, dismiss confirmation. |

## 2. Current UI analysis

- **Overall:** A functional log viewer. Its safety is inverted: clearing a whole log file takes one click, while dismissing one entry needs a confirmation. The table is also too wide for its content.
- **Layout & hierarchy:** `h1` with a red warning icon + description ([error-log-page.tsx:101-110](../../src/features/error-log/components/error-log-page.tsx)), then a bordered toolbar of three log groups ([113-155](../../src/features/error-log/components/error-log-page.tsx)), `TableTop`, then the table.
- **Typography & spacing:** Ad-hoc `text-2xl` `h1` (DS-03). The log messages are plain table text with no monospace.
- **Navigation:** No back link to System & Configurations.
- **Component consistency:** Uses the shared table family and `Modal`. The toolbar buttons use a `xs:` breakpoint that the project doesn't define (see MGT-ERR-03).
- **Usability:** The only filter is free-text search. There is no sort, no type filter and no date range, which are the basic tools for working with logs.

## 3. UI/UX issues (Category A)

### MGT-ERR-01 · "Clear" wipes an entire log file with no confirmation
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin, Tech Team |

- **Current problem:** `onClick={() => clearLog(type)}` fires immediately ([error-log-page.tsx:140-151](../../src/features/error-log/components/error-log-page.tsx)). Dismissing a single row asks for confirmation through the table modal ([183-186](../../src/features/error-log/components/error-log-page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** One mis-tap next to "Download" (the two buttons sit side by side) permanently deletes a whole log file, which may hold the evidence for a live incident.
- **Why this priority:** An irreversible, high-impact destructive action without protection.
- **Suggested improvement:** Wrap Clear in `ConfirmDialog` (`title="Clear the Error log?"`, `description="All {n} entries will be permanently deleted. Download it first if you need a copy."`, `confirmLabel="Clear log"`, `isPending`). Put a "Download first" secondary button inside the dialog.

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

### MGT-ERR-02 · Fixed column widths make a ~1,500 px table with no detail view
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Desktop/Tablet · Admin, Tech Team |

- **Current problem:** The column widths are `w-32`, `w-[500px]`, `w-24`, `w-80`, `w-48` and `w-64`, plus Sl.no and Action ([error-log-page.tsx:48-60](../../src/features/error-log/components/error-log-page.tsx)). Long messages and stack traces wrap with `break-words` ([Table.tsx:184](../../src/components/dashboard/table/Table.tsx)), so rows grow very tall. There is no expand or detail view.
- **Evidence:** See the cited lines.
- **User impact:** The table scrolls sideways even at 1440 px with the sidebar open. One stack trace can push every other row off screen, and engineers can't copy the full message easily.
- **Why this priority:** A readability and workflow problem on the page's core table.
- **Suggested improvement:** Show Timestamp, Type chip, Method + Path (mono, truncated) and the first line of Message (`line-clamp-1 font-mono text-xs`). Clicking a row opens a `Sheet` with the full message in a `<pre>`, MUID, a Copy button and Dismiss.

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

### MGT-ERR-03 · Six high-emphasis buttons, and an undefined `xs:` breakpoint
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Tech Team |

- **Current problem:** Each of the three groups has a filled "Download" (`variant="default"`) and a red "Clear" ([error-log-page.tsx:127-151](../../src/features/error-log/components/error-log-page.tsx)), so the page opens with six strong buttons. `isDownloading` / `isClearing` disable all three buttons of a kind at once with no spinner ([132](../../src/features/error-log/components/error-log-page.tsx), [145](../../src/features/error-log/components/error-log-page.tsx)). The classes `xs:w-auto` / `xs:flex-none` ([125](../../src/features/error-log/components/error-log-page.tsx), [131](../../src/features/error-log/components/error-log-page.tsx), [144](../../src/features/error-log/components/error-log-page.tsx)) do nothing, because no `xs` breakpoint is defined in `globals.css`, and this is the only file that uses it.
- **Evidence:** See the cited lines.
- **User impact:** There is no clear primary action, and users can't tell which download is running. On mobile the buttons stretch as intended only by accident.
- **Why this priority:** Visible hierarchy problem and workflow friction.
- **Suggested improvement:** Use one compact row per log file: name, size/updated time, an outline "Download" with a spinner while its own request is pending (track `variables` of the mutation), and a `⋯` menu containing "Clear log…". Remove the `xs:` classes.

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

### MGT-ERR-04 · No sort, type filter or time range for logs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Tech Team |

- **Current problem:** Every column is `isSortable: false` and `onIconClick={() => {}}` ([error-log-page.tsx:48-60](../../src/features/error-log/components/error-log-page.tsx), [188](../../src/features/error-log/components/error-log-page.tsx)). The only filter is search across five fields ([78-89](../../src/features/error-log/components/error-log-page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Engineers can't answer "what failed in the last hour?" or "show only 500s on /api/v1/auth".
- **Why this priority:** Workflow friction on the page's purpose.
- **Suggested improvement:** Sort newest first by default, with a clickable Timestamp header. Add a type `Select` (All / Error / Root / Request), a method filter, and a "Last 1h / 24h / 7d" range. All can be client-side, because the API already returns everything.

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

### MGT-ERR-05 · "Dismiss" vs "Delete" wording mismatch
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Tech Team |

- **Current problem:** The modal title is "Dismiss Log Entry" ([error-log-page.tsx:184](../../src/features/error-log/components/error-log-page.tsx)), but the row button is a trash icon labelled "Delete" ([Table.tsx:264-276](../../src/components/dashboard/table/Table.tsx)) and the confirm button also says "Delete" ([Modal.tsx:55](../../src/components/dashboard/table/Modal.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Users can't tell whether "dismiss" hides an entry or deletes it.
- **Why this priority:** Cosmetic, plus copy clarity.
- **Suggested improvement:** Pick one verb. If the entry is deleted, title it "Delete log entry?". If it is only hidden, use an `EyeOff` icon and a "Dismiss" button.

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

### MGT-ERR-06 · Fetch errors show as "No data to display"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Tech Team |

- **Current problem:** `const { data: rows = [], isLoading } = useErrorLog()` ([error-log-page.tsx:67](../../src/features/error-log/components/error-log-page.tsx)). Errors are ignored (DS-11).
- **Evidence:** See the cited line.
- **User impact:** On an error-log page, a failure to load the log reads as "no errors", which is the worst possible false signal.
- **Why this priority:** A misleading state.
- **Suggested improvement:** Render `QueryErrorState` with retry. For a real empty state, use `StateDisplay` with a check icon and the text "No log entries".

_No screenshot: page requires the Admin or Tech Team role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ERR-B1 · Dismissing the last entry on the last page strands the user on an empty page
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Go to the last page when it holds one entry. 2. Dismiss it.
- **Expected:** The view moves to the new last page.
- **Actual:** `page` isn't clamped after `filtered` shrinks ([error-log-page.tsx:91-92](../../src/features/error-log/components/error-log-page.tsx)). The empty slice renders "No data to display", and the shared table hides the pagination when there are no rows ([Table.tsx:303-309](../../src/components/dashboard/table/Table.tsx)), so there is no Previous button. The same happens after "Clear" while on page > 1.
- **Fix:** Clamp `page` to `Math.max(1, totalPages)` in an effect, or compute `const safePage = Math.min(page, Math.max(1, totalPages))`.

_Backend observations_ (not investigated, not fixed): the API returns all entries at once (comment at [error-log-page.tsx:77](../../src/features/error-log/components/error-log-page.tsx)); large logs could make the page slow.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The table (~1,500 px of fixed widths) overflows next to the sidebar. Horizontal scroll with a hidden scrollbar (DS-01). |
| Tablet 768×1024 | The toolbar groups wrap. Each group's buttons take `flex-1` (the `xs:` classes never apply). |
| Mobile 390×844 | The groups stack full width, so 3 × (label + 2 buttons) is about 200 px of toolbar before the table. The table is unusable without the detail-sheet pattern (MGT-ERR-02). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| — | Download/Clear buttons have specific `aria-label`s | [error-log-page.tsx:134](../../src/features/error-log/components/error-log-page.tsx), [147](../../src/features/error-log/components/error-log-page.tsx) | — | No change needed |
| — | Row delete button labelled only "Delete" (not row-specific) | [Table.tsx:264-276](../../src/components/dashboard/table/Table.tsx) | Low | `aria-label="Delete log entry {timestamp}"` |
| — | Shared search/sort controls unlabelled | [SearchBar.tsx:76-86](../../src/components/dashboard/table/SearchBar.tsx) | Medium | `aria-label` |
| MGT-ERR-02 | Long unformatted messages hard to read | [error-log-page.tsx:50-55](../../src/features/error-log/components/error-log-page.tsx) | Medium | Mono + detail sheet |

## 7. Redesign recommendations

Rework the page into a log viewer:

```text
System error log                                        Management › System
Log files   Error  2.1 MB · 3 min ago  [Download]  ⋯ (Clear log…)
            Root   …                   [Download]  ⋯
            Request…                   [Download]  ⋯
[Search…]  Type [All ▾]  Method [All ▾]  Range [Last 24h ▾]
Time ▼        Type     Request                    Message
12:04:11      ERROR    POST /api/v1/auth/login    KeyError: 'muid'            ›
```

Clicking a row opens a right `Sheet` with the full trace in `<pre>`, Copy, and Dismiss. This addresses MGT-ERR-01 to -04.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — it works, but one click destroys a whole log, and the table is hard to read.
- **Most important problems:** MGT-ERR-01, MGT-ERR-02, MGT-ERR-04, MGT-ERR-B1.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real log volumes, download file format and size, and the behaviour of API errors on clear/download. Nothing was browser-tested.
