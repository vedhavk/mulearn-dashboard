# Manage Interns

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interns` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/page.tsx) · [manage-interns-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/manage-interns-client.tsx) · [interns-stats.tsx](../../src/features/intern/components/interns-stats.tsx) · [onboard-dialog.tsx](../../src/features/intern/components/onboard-dialog.tsx) · [reason-dialog.tsx](../../src/features/intern/components/reason-dialog.tsx) · [Table.tsx](../../src/components/dashboard/table/Table.tsx) |
| Purpose | Directory of interns with status/team/role filters, onboarding, edit, reactivate, remove, bulk team reassignment and CSV export; also the entry point to the four intern sub-pages. |
| Roles with access | `INTERN_MANAGEMENT_ROLES` = Admins, Intern Lead ([route-access.ts:136-137](../../src/lib/auth/route-access.ts), [roles.ts:122-125](../../src/lib/auth/roles.ts)); also enforced server-side by `requireRole` in `page.tsx:10`. Linked from the User Management hub card "Manage Interns" ([management-sections.ts:81-88](../../src/lib/management-sections.ts)). Bulk-select/reassign is admin-only (`useIsInternAdmin`). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + sub-page buttons, stats row, toolbar (search, rows-per-page, status/team/role filters, Reassign, Export CSV), intern table + row actions, pagination, Onboard / Update / Detail / Reassign / Reason dialogs. |

## 2. Current UI analysis

- **Overall:** Feature-complete admin directory, but styled differently from every other management page (glass toolbar, italic tagline, 40 px header icon, game-like copy) and with several filter/selection behaviours that do not match what the UI implies.
- **Layout & hierarchy:** Header row carries five identical `size="lg"` primary buttons, so the one real action (Onboard Intern) has no priority. Stats → "Intern Directory" `h3` → toolbar → table is a sensible order.
- **Typography & spacing:** Page title is an `h2` at `text-2xl` with a `w-10 h-10` icon; section is `h3 text-xl`; buttons use `size="lg"` with `text-xs`, an odd mix of large hit area and tiny label.
- **Navigation:** Sub-pages (Timesheets, Leaves, Tasks, Teams) are reached only through header buttons here; none of the sub-pages link back (see their docs). No breadcrumb to User Management.
- **Component consistency:** Uses the legacy `Table` with a hand-written `<thead>` (custom sort header), its own toolbar instead of `TableTop`, and `title`-only icon buttons instead of the shared `RowActionButton`.
- **Usability:** Role filter and bulk selection behave in surprising ways (see B1, B2); the most important intern state reason is hidden in a hover tooltip.

## 3. UI/UX issues (Category A)

### MGT-INT-01 · Ad-hoc page header: `h2` instead of `h1`, oversized icon, whimsical copy
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** The page title is `<h2 className="text-2xl …"><Users className="w-10 h-10" />Manage Interns</h2>` with the italic tagline "Oversee the realm of active learners and contributors." (`manage-interns-client.tsx:310-316`). There is no `h1` on the page and the shared `PageHeader` is not used (DS-03).
- **Evidence:** Code above; search placeholder "Search heroes..." (`:394`) uses the same tone.
- **User impact:** Screen-reader users get no page-level heading; admins get decorative copy instead of a description of what the page does.
- **Why this priority:** Visible inconsistency + heading-structure a11y problem, not a blocker.
- **Suggested improvement:** Replace with `<PageHeader title="Manage Interns" description="Onboard interns, track status and reassign teams." action={<Button><Plus/>Onboard intern</Button>} />`; drop the 40 px icon; change placeholder to "Search by name or MUID".

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-02 · Five equal primary buttons; sub-page navigation disguised as actions
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Onboard Intern", "Timesheets", "Leaves", "Tasks", "Teams" are all `<Button size="lg" variant="default" className="… shadow-lg">` (`:319-367`). Four of them are navigation links rendered as `<Link><Button/></Link>`, i.e. a `<button>` nested in an `<a>` (invalid interactive nesting).
- **Evidence:** Code above.
- **User impact:** No visual priority for the primary task; keyboard/screen-reader users hit two focus stops / a confusing role per link; on mobile the five large buttons wrap into a tall block above the content.
- **Why this priority:** Workflow friction + inconsistent IA across a five-page feature.
- **Suggested improvement:** Keep only "Onboard intern" as a primary button. Add a shared intern sub-nav (underline tabs, same component as Role Verification's tablist) rendered on all five intern pages: `Directory · Timesheets · Leaves · Tasks · Teams`, each a plain `Link` styled as a tab with `aria-current="page"`. Use `<Button asChild><Link/></Button>` wherever a link must look like a button.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-03 · Row actions are icon-only with `title` only; "Remove" uses the same Shield icon as "Inactive"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** View / Edit / Set Active / Remove buttons (`:583-620`) have no `aria-label`, only `title`. The destructive "Remove from program" button uses `<Shield>` (`:619`), the same icon used for the "Inactive" status badge (`:102`) and the "Inactive" stat card (`interns-stats.tsx:93`).
- **Evidence:** Code above. The project already has `RowActionButton` (icon + tooltip + `aria-label`, [row-action-button.tsx](../../src/components/dashboard/table/row-action-button.tsx)) used on the verification tabs.
- **User impact:** `title` tooltips do not appear on touch or keyboard focus; a shield reads as "protect", not "remove", so admins can misclick a destructive action.
- **Why this priority:** Inconsistent, misleading control on a destructive action (mitigated by the reason dialog).
- **Suggested improvement:** Render all four with `RowActionButton` (`label="View {name}"`, etc.); use `UserMinus` (tone `destructive`) for Remove and `UserCheck` (tone `success`) for Set Active.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-04 · Sortable column headers are not keyboard-operable and expose no sort state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Sorting is an `onClick` on the `<th>` (`:631-638`) with no `button`, `tabIndex`, key handler or `aria-sort`. Direction is shown only by a 12 px arrow icon coloured `text-brand-blue` (`:646-651`).
- **Evidence:** Code above. The same header is copy-pasted into the Leave, Tasks and Timesheets pages.
- **User impact:** Keyboard and screen-reader users cannot sort and are not told the current order.
- **Why this priority:** Secondary control (data still reachable via search/pagination), so Medium rather than High.
- **Suggested improvement:** Put a `<button type="button">` inside the `th` containing the label + icon, set `aria-sort="ascending|descending|none"` on the `th`. Better: extract one `SortableTh` component and reuse it on the five intern pages.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-05 · Search is placeholder-only; clear button has no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** The search `Input` has no label or `aria-label` (`:393-401`); the "×" clear `<button>` contains only an icon and has no `aria-label` (`:403-412`). The three filter `Select`s also have no label (placeholder only) (`:452-455`, `:495`) (DS-15).
- **Evidence:** Code above.
- **User impact:** Screen readers announce "edit text" / "button" with no purpose.
- **Why this priority:** Missing labels on the primary search input.
- **Suggested improvement:** `aria-label="Search interns by name or MUID"` on the input, `aria-label="Clear search"` on the clear button, `aria-label="Filter by status|team|role"` on each `SelectTrigger`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-06 · Status reason is only available as a hover tooltip
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Why an intern is "At Risk" / "Inactive" is stored in `status_reason` but shown only via `<span title={row.status_reason}>` around the badge (`:279`).
- **Evidence:** Code above.
- **User impact:** Not reachable on touch devices or by keyboard; admins must open the detail dialog to learn why an intern is flagged.
- **Why this priority:** Hides decision-relevant information in the main list.
- **Suggested improvement:** Show the reason as a second line under the badge (`text-xs text-muted-foreground line-clamp-1`) for non-ACTIVE rows, or a `Tooltip` on a focusable info icon with `aria-label`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-07 · Onboard dialog's user search is a custom combobox that keyboard users cannot complete
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Select User" is a free `Input` + absolutely positioned result list (`onboard-dialog.tsx:300-366`). Results are selected via `onMouseDown` only; the popover closes 200 ms after the input blurs (`:306-308`), so tabbing towards a result closes the list. No `role="combobox"`/`listbox`, no arrow-key support; the `Label` is not associated with the input (`:265`). Required-field validation is toast-only (`:164-176`, DS-15).
- **Evidence:** Code above.
- **User impact:** Keyboard-only and screen-reader admins cannot onboard an intern — the primary action of the page.
- **Why this priority:** Un-operable primary input (rubric: critical a11y).
- **Suggested improvement:** Replace with the shadcn `Command`-in-`Popover` combobox already used elsewhere (`Combobox` in `src/components/ui`), with async search; associate the label (`htmlFor`/`id`) and show validation with inline `FormMessage` under each field.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-08 · Bespoke glass toolbar, colour-coded filter text and custom Export button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Toolbar uses `bg-card/40 backdrop-blur-md … rounded-2xl shadow-md` (`:388`) unlike the shared `TableTop`; the status `SelectTrigger` turns its own text `text-warning`/`text-success` (`:453`, `:110-116`) (DS-05); Export CSV has a one-off `border-2 border-brand-blue … hover:bg-linear-to-r` style (`:560`); "Intern Lead" badge uses raw `text-amber-500` (`:260`, `:510`) and the select item uses a ⭐ emoji (`:512`) (DS-08, DS-12, DS-13).
- **Evidence:** Code above.
- **User impact:** Visual noise and low-contrast filter text; the page looks unrelated to the rest of Management.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `TableTop` (or at least its classes), neutral `SelectTrigger` text, `Button variant="outline"` for Export, `Badge variant="warning"` + `Crown` icon for Intern Lead, remove the emoji.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-09 · Stats copy contradicts table semantics; 5-card grid leaves an orphan
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Tablet · Admin / Intern Lead |

- **Current problem:** The "Inactive" stat says "Deactivated accounts" (`interns-stats.tsx:88-94`) while the table code treats INACTIVE as "still a member, marked inactive" (`manage-interns-client.tsx:579`). Grid is `md:grid-cols-2 lg:grid-cols-5` (`interns-stats.tsx:59`), so 768–1023 px shows 2+2+1.
- **Evidence:** Code above.
- **User impact:** Admins may think inactive interns were removed; uneven layout on tablets.
- **Why this priority:** Copy/cosmetic.
- **Suggested improvement:** Description "Marked inactive, still enrolled"; grid `sm:grid-cols-3 lg:grid-cols-5` or make Total span 2 at `md`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-INT-B1 · Role filter only filters the current page and collapses pagination to one page
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Have >10 interns with leads spread over several pages. 2. Choose Role → "Intern Lead".
- **Expected:** All intern leads, paginated.
- **Actual:** Rows are filtered client-side from the current server page only (`manage-interns-client.tsx:193-200`); `displayedTotalPages` becomes `ceil(rows.length / perPage)` = 1 (`:205-209`), so Next is disabled and leads on other pages are unreachable while the footer claims "out of N entries" with N = rows on this page.
- Fix: send the role as a server filter, or hide the Role filter until the API supports it.

### MGT-INT-B2 · Bulk selection survives page, search and filter changes; Reassign acts on invisible rows
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. As Admin tick two interns on page 1. 2. Go to page 2 (or change a filter) and tick one more. 3. Click "Reassign (3)".
- **Expected:** Selection is scoped to visible rows or clearly listed.
- **Actual:** `selected` is never cleared on `setPage`/filter/search (`:143`, `:161-170`); `ReassignDialog` receives all ids (`:695-703`). There is no select-all checkbox in the header (`Label: ""`, `:217`) and no list of who is selected.
- Fix: clear `selected` whenever page/filters/search change, or show a "3 selected · Clear" chip bar listing names.

### MGT-INT-B3 · Export CSV ignores search, role and sort
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Search "anu" and filter Role = Intern Lead. 2. Click Export CSV.
- **Expected:** CSV of the visible result set.
- **Actual:** Only `{ status, team_id }` is passed (`:146-149`, `:557`).

### MGT-INT-B4 · List API errors render as "No data to display"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useManageInternsList` fail (network/5xx).
- **Expected:** Error state with retry (`InlineErrorFallback`).
- **Actual:** Only `data`/`isLoading` are read (`:152`); the hook neither throws nor toasts ([use-manage-interns.ts:39-44](../../src/features/intern/hooks/use-manage-interns.ts)), and the global `QueryClient` has no error handler ([providers.tsx:17-36](../../src/app/providers.tsx)), so the `ErrorBoundary` never triggers and `Table` shows its empty message ([Table.tsx:303-307](../../src/components/dashboard/table/Table.tsx)) (DS-11).

_Backend observations_ (not investigated, not fixed): `InternsStats` parses five different key spellings for each count (`interns-stats.tsx:45-56`), which suggests the stats response shape is not stable.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Toolbar fits on one row (`lg:flex-row`). 7 data columns + Sl.no + actions fit. |
| Tablet 768×1024 | Header buttons wrap to 2 rows; stats grid 2+2+1 (MGT-INT-09); filters go to a row of three 160 px selects + Export; table likely scrolls horizontally with hidden scrollbar (DS-01, DS-14) — `Table` adds a non-interactive fake scroll thumb ([Table.tsx:287-299](../../src/components/dashboard/table/Table.tsx)). |
| Mobile 390×844 | Five `size="lg"` buttons stack into ~3 rows before any content; filters become a 2-col grid with the third select alone; table is horizontal scroll only, no card layout (DS-14); row icon buttons are `icon-sm` (< 44 px, DS-09). |

Recommended: shared intern sub-nav as a horizontally scrollable tab row; below `md` render each intern as a two-line card (name + status chip / team · tenure) with a ⋯ `DropdownMenu` (`aria-label="Actions for {name}"`).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-INT-01 | No `h1` | `manage-interns-client.tsx:310` | Medium | `PageHeader` |
| MGT-INT-02 | `<button>` nested in `<a>` | `:328-367` | Medium | `Button asChild` / tab links |
| MGT-INT-03 | Icon buttons named only by `title` | `:583-620` | Medium | `RowActionButton` |
| MGT-INT-04 | Sort `th` not keyboard-operable, no `aria-sort` | `:631-638` | Medium | `SortableTh` with inner button |
| MGT-INT-05 | Search/clear/filters unlabeled | `:393-412`, `:452`, `:495` | Medium | `aria-label`s |
| MGT-INT-06 | Info only in `title` | `:279` | Medium | Visible second line |
| MGT-INT-07 | Custom combobox not keyboard-usable | `onboard-dialog.tsx:300-366` | High | shadcn Combobox |
| — | Status filter/text colours on tints | `:453`, DS-05 | Low | Neutral text |

## 7. Redesign recommendations

No full redesign needed. Recommended structural change shared with the four sub-pages: one intern-area layout with a sub-nav, so the feature reads as one module.

```text
Manage Interns                                   [+ Onboard intern]
Onboard interns, track status and reassign teams.
[ Directory | Timesheets | Leaves | Tasks | Teams ]   ← underline tabs, aria-current
[Total 42] [Active 30] [At risk 5] [On leave 4] [Inactive 3]
┌ Search… ┐ [Status ▾] [Team ▾] [Role ▾]        [Export CSV]
│ □ │ Name / MUID │ Team │ Role │ Status (+reason) │ Tenure │ ⋯ │
│ 3 selected · Reassign team · Clear │
```

Components: `PageHeader`, `TableTop`, `RowActionButton`/`DropdownMenu`, shadcn `Combobox`, `InlineErrorFallback`.

## 8. Final page assessment

- **Overall quality:** 3/5 — complete feature set, but bespoke styling, weak a11y on the primary onboarding input and misleading filter/selection behaviour.
- **Most important problems:** MGT-INT-07, MGT-INT-B1, MGT-INT-B2, MGT-INT-02, MGT-INT-03.
- **Redesign priority:** Low (targeted fixes + shared intern sub-nav).
- **Unverified areas:** Rendered visuals, real data volumes (number of teams/interns), behaviour of API errors, `UpdateDialog`/`InternDetailDialog`/`ReassignDialog` internals beyond class-level review — not browser-tested.
