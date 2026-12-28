# Achievement List

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/list` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/list/page.tsx) · [achievements-table.tsx](../../src/features/achievements/components/achievements-table.tsx) · [achievement-form-dialog.tsx](../../src/features/achievements/components/achievement-form-dialog.tsx) |
| Purpose | Browse, search, create, edit and delete achievements. |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-achievements/list/page.tsx)). Reached from the hub card "Achievement List" or hub search. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + Create button, search, table (icon, name, level based, has VC, created on, actions), create/edit dialog incl. QSeverse template autofill and icon upload, delete confirmation. |

## 2. Current UI analysis

- **Overall:** A functional CRUD table with a well-built form (react-hook-form, `FormLabel`/`FormMessage`, delete behind `ConfirmDialog`). Weaknesses: no page `h1` or way back, key fields (active, type) hidden from the table, no pagination, and a template-lock bug in the form.
- **Layout & hierarchy:** `h2` "Achievements" + subtitle and full-width-on-mobile "Create Achievement" button ([achievements-table.tsx:196-211](../../src/features/achievements/components/achievements-table.tsx)), search on its own row with `py-4` (line 213) adding extra gap on top of `space-y-4`, then the table.
- **Typography & spacing:** Page title is an `h2` `text-2xl`; no `h1` on the page (DS-03).
- **Navigation:** No back link/breadcrumb to the hub (see MGT-ACH-02).
- **Component consistency:** Uses shared `ReusableTable`/`THead`; but the sibling Rules page wraps the same table in a `Card` and puts its Create button in the search row, while this page uses no card and puts Create in the header ([rules-table.tsx:252-269](../../src/features/achievements/components/rules-table.tsx)).
- **Usability:** Row actions are labelled (`sr-only` + tooltip) — good. Inactive achievements are indistinguishable from active ones (MGT-ACH-LIST-03).

## 3. UI/UX issues (Category A)

### MGT-ACH-LIST-01 · No page `h1`, no way back to the hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The page wrapper renders only `<AchievementsTable />` ([page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/list/page.tsx)); the panel's title is `<h2>` ([achievements-table.tsx:198](../../src/features/achievements/components/achievements-table.tsx)). There is no back link or breadcrumb.
- **Evidence:** cited lines; module-wide pattern (MGT-ACH-02, DS-03).
- **User impact:** Screen-reader users get no page-level heading; everyone must use the browser back button to reach the other achievement tools.
- **Why this priority:** Navigation friction + heading-structure a11y.
- **Suggested improvement:** Use `PageHeader` (title "Achievements", action = Create button) with a "‹ Manage Achievements" back link, or the shared module layout proposed in MGT-ACH-01.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-02 · Search box has no label
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `<Input placeholder="Search achievements..." />` with no `<Label>` or `aria-label` ([achievements-table.tsx:214-219](../../src/features/achievements/components/achievements-table.tsx)) (DS-15).
- **Evidence:** cited lines.
- **User impact:** Screen readers announce an unnamed edit field.
- **Why this priority:** Missing accessible name on the page's main filter.
- **Suggested improvement:** Add `aria-label="Search achievements by name"` and a leading `Search` icon like the other admin tables.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-03 · Table hides Active status and Type; inactive achievements look live
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Columns are icon, Name, Level Based, Has VC, Created On ([achievements-table.tsx:25-31](../../src/features/achievements/components/achievements-table.tsx)). The form lets admins set **Active** ("Make this achievement visible and earnable", [achievement-form-dialog.tsx:766-788](../../src/features/achievements/components/achievement-form-dialog.tsx)) and **Type**, but neither is shown, and there is no filter for them. "Has VC" is jargon next to the form's "Verifiable Credential".
- **Evidence:** cited lines. The Logs › Analytics tab does show Type ([achievement-analytics.tsx:19](../../src/features/achievements/components/achievement-analytics.tsx)), so the data exists.
- **User impact:** An admin cannot see which achievements are switched off without opening each edit dialog.
- **Why this priority:** Poor information organisation on the module's primary table.
- **Suggested improvement:** Columns: icon · Name (with Type as muted second line) · Status chip (Active / Inactive, text + icon, not colour-only) · Level · Credential (VC) · Created. Add a Status filter `Select` ("All / Active / Inactive") next to search. Rename "Has VC" → "Credential".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-04 · Whole list rendered at once, no pagination
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** `page={1}` and `perPage={filteredAndSorted.length || 1}` ([achievements-table.tsx:228-229](../../src/features/achievements/components/achievements-table.tsx)) with empty `<div />` children where pagination would go (lines 236-237), so every achievement (with its icon image) renders in one long table.
- **Evidence:** cited lines.
- **User impact:** Long scroll and many image loads as the catalogue grows; the sticky context (headers) is lost.
- **Why this priority:** Scales poorly, but achievements are likely tens, not thousands (Needs verification of real volume).
- **Suggested improvement:** Paginate client-side at 25 rows with the shared `Pagination`, or make the `thead` `sticky top-0 bg-card`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-05 · Forced 800px table inside two nested scroll containers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · Admin |

- **Current problem:** The table is wrapped in `overflow-x-auto` → `min-w-[800px]` ([achievements-table.tsx:222-223](../../src/features/achievements/components/achievements-table.tsx)), and `ReusableTable` adds its own `overflow-x-auto` container ([Table.tsx:150](../../src/components/dashboard/table/Table.tsx)). On a 390px screen half the table (Created On + Actions) sits off-screen with no visible scrollbar (DS-01, DS-14).
- **Evidence:** cited lines.
- **User impact:** Mobile admins may not discover the Edit/Delete buttons at all.
- **Why this priority:** Serious mobile friction; actions are reachable only by blind horizontal swiping.
- **Suggested improvement:** Drop the outer wrapper and `min-w-[800px]`. Under `md`, render each achievement as a row card: icon + name + status chip on line 1, "Level · VC · created" muted on line 2, and a `⋯` `DropdownMenu` (`aria-label="Actions for {name}"`) with Edit/Delete.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-06 · Failed load looks like an empty catalogue
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Only `data` and `isLoading` are read from `useAchievements()` ([achievements-table.tsx:34](../../src/features/achievements/components/achievements-table.tsx)); on error the table shows "No data to display" (DS-11).
- **Evidence:** cited line; `ReusableTable` empty state ([Table.tsx:305-307](../../src/components/dashboard/table/Table.tsx)).
- **User impact:** An admin may think all achievements were deleted and start re-creating them.
- **Why this priority:** Misleading state on the primary data view.
- **Suggested improvement:** Read `isError`/`refetch` and render `InlineErrorFallback` ("Couldn't load achievements" + Retry) instead of the table.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-07 · Icon field: no programmatic label, toggle state not exposed
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Icon" is a `<span>` ([achievement-form-dialog.tsx:505-508](../../src/features/achievements/components/achievement-form-dialog.tsx)); the URL `Input` beneath it has only a placeholder (lines 547-553). The URL/Upload switch is two plain `<button>`s whose selected state is shown by colour only, no `aria-pressed` (lines 511-536). Level and icon-file errors are bare `<p>` (lines 651-655, 729-733) not tied to their controls.
- **Evidence:** cited lines (DS-15).
- **User impact:** Screen-reader users hear "edit text, https://example.com/icon.png" with no field name and can't tell which icon mode is active.
- **Why this priority:** Unlabelled input in a create/edit form.
- **Suggested improvement:** Make the caption a `<Label htmlFor="achievement-icon-url">`; render the mode switch as a shadcn `ToggleGroup type="single"` with `aria-label="Icon source"`; show errors through `FormMessage` (use `form.setError` instead of local `levelError`/`iconFileError` state).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-LIST-08 · Turning QSeverse off silently wipes the whole form
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** `handleQSeverseToggle(false)` calls `form.reset(emptyFormValues)` ([achievement-form-dialog.tsx:192-198](../../src/features/achievements/components/achievement-form-dialog.tsx)), erasing anything typed — including description and manual edits — with no warning or undo.
- **Evidence:** cited lines.
- **User impact:** An admin who flips the switch to compare loses their draft.
- **Why this priority:** Data loss is limited to an unsaved draft; easy to retype.
- **Suggested improvement:** Only clear the values the template supplied (keep user-typed fields), or ask "Clear the template values?" with `ConfirmDialog` when the form is dirty.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-LIST-B1 · With a QSeverse template active, a field the template left empty locks itself after the first keystroke
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Create Achievement → turn on "Use QSeverse Template". 2. Pick a template with no `template_type` (or no tags / no banner). 3. Type one character into **Type** (or add one tag, or paste an icon URL).
- **Expected:** The comment says fields the template didn't fill "must stay editable so the admin can still fill it in manually" ([achievement-form-dialog.tsx:167-169](../../src/features/achievements/components/achievement-form-dialog.tsx)).
- **Actual:** Lock flags are computed from the **current** value, not from what the template supplied: `isTypeLocked = isTemplateActive && !!watchedType` (lines 170-175). The first character makes `watchedType` truthy, so the input becomes `disabled` (line 493) and the admin can't finish typing or correct it. Same for Name (433), Tags (474), Icon (514, 551, 587) and the VC switch once turned on (757).
- **Fix direction:** Store the set of template-supplied keys in state inside `handleTemplateSelect` (lines 201-229) and lock only those.

_Backend observations_ (not investigated): none from source.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Table fits; long catalogue scrolls without sticky header (LIST-04). |
| Tablet 768×1024 | 800px minimum forces slight horizontal scroll inside the `container` padding; hidden scrollbar (DS-01). |
| Mobile 390×844 | Header stacks and Create becomes full-width (good, [line 206](../../src/features/achievements/components/achievements-table.tsx)); table needs ~2× screen width, actions off-screen (LIST-05). Dialog `sm:max-w-lg` with inner `max-h-[60vh]` scroll is usable, but the scroll area has no visible scrollbar (DS-01). Row action buttons are 32px (DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LIST-01 | No `h1` | [achievements-table.tsx:198](../../src/features/achievements/components/achievements-table.tsx) | Medium | `PageHeader` |
| LIST-02 | Search input unlabelled | [achievements-table.tsx:214](../../src/features/achievements/components/achievements-table.tsx) | Medium | `aria-label` |
| LIST-07 | Icon URL input unlabelled; mode toggle colour-only | [achievement-form-dialog.tsx:505-553](../../src/features/achievements/components/achievement-form-dialog.tsx) | Medium | `Label htmlFor`, `ToggleGroup` |
| — | Sort buttons in `THead` are icon-only with no name/`aria-sort` | [Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx) | Medium | Shared fix: `aria-label="Sort by {Label}"`, `aria-sort` on `th` |
| — | Edit/Delete icon buttons have `sr-only` text and tooltips | [achievements-table.tsx:162-186](../../src/features/achievements/components/achievements-table.tsx) | — | Good; keep |

## 7. Redesign recommendations

Not needed beyond the module shell (see [hub doc](page-management-manage-achievements.md) §7) and the column/mobile changes in LIST-03/05.

## 8. Final page assessment

- **Overall quality:** 3/5 — solid form and table plumbing, let down by hidden status, mobile table and a form lock bug.
- **Most important problems:** MGT-ACH-LIST-B1, MGT-ACH-LIST-03, MGT-ACH-LIST-05, MGT-ACH-LIST-06.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real catalogue size; QSeverse template contents (which fields real templates leave empty); behaviour of API errors; since not browser-tested.
