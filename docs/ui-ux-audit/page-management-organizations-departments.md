# Organization Departments

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations/departments` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/departments/page.tsx) · [departments-view.tsx](../../src/features/organizations/components/departments/departments-view.tsx) · [department-dialog.tsx](../../src/features/organizations/components/departments/department-dialog.tsx) |
| Purpose | Create, rename, delete and export the list of academic department names. |
| Roles with access | `FELLOW_MANAGEMENT_ROLES` = Admins, Fellow ([route-access.ts:157-158](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:12`). Card in Organization Hub ([management-sections.ts:241-247](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + "Create", `TableTop` (search, rows per page, CSV), one-column table with edit/delete, create/edit dialog, delete dialog. |

## 2. Current UI analysis

- **Overall:** Minimal CRUD page. The row actions are unnamed icon buttons with a filled red delete on every row, and the whole table flashes to a loader on every search or page change.
- **Layout & hierarchy:** Title + description, "Create" button; toolbar; a full-width table with only Sl.no, Name and actions.
- **Typography & spacing:** `CardTitle` (`div`) `text-2xl`, no `h1` (DS-03); no eyebrow (unlike Affiliation/List — inconsistent within the hub).
- **Navigation:** No back link to Organization Hub.
- **Component consistency:** Custom `customActionRender` with `Button variant="outline"` + `variant="destructive"` squares instead of `RowActionButton`; custom `DepartmentDialog` for both form and confirm instead of `ConfirmDialog`.
- **Usability:** Generic labels ("Create", "Submit", "Delete this department").

## 3. UI/UX issues (Category A)

### MGT-ORG-DEPT-01 · Edit and Delete row buttons have no accessible name at all
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin / Fellow |

- **Current problem:** Each row renders two icon-only buttons (`Pencil`, `Trash2`) with neither `aria-label` nor `title` (`departments-view.tsx:150-176`).
- **Evidence:** Code above.
- **User impact:** Screen-reader users hear "button, button" on every row and cannot edit or delete; sighted users get no tooltip either.
- **Why this priority:** Un-named controls for the page's only row actions (rubric: critical a11y).
- **Suggested improvement:** `RowActionButton icon={Pencil} label={\`Rename ${title}\`}` and `RowActionButton icon={Trash2} tone="destructive" label={\`Delete ${title}\`}`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-DEPT-02 · Filled red delete square on every row
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Fellow |

- **Current problem:** Delete is `variant="destructive" size="sm" className="h-8 w-8 p-0"` (`:164-174`) — a solid red block per row; the destructive variant's text token is undefined (DS-06).
- **Evidence:** Code above.
- **User impact:** A red column dominates the page and invites misclicks next to Edit.
- **Why this priority:** Visible inconsistency with other tables (ghost icon actions) and risk of error.
- **Suggested improvement:** Ghost icon button with `text-destructive` (as `RowActionButton` tone `destructive`).

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-DEPT-03 · No `h1`, no back link, generic "Create" label
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Fellow |

- **Current problem:** Title via `CardTitle` (`div`) (`:182-187`); primary button just "Create" (`:189-198`); dialog button "Submit" (`:277`); no route back to Organization Hub.
- **Evidence:** Code above.
- **User impact:** Heading structure; unclear action labels out of context (e.g. voice control, screen-reader button lists).
- **Why this priority:** Heading/navigation + copy clarity.
- **Suggested improvement:** `PageHeader title="Departments" description="Academic department names students pick at registration." action={<Button>Add department</Button>}`; dialog action "Add department" / "Save"; breadcrumb.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-DEPT-04 · Whole table replaced by a loader on every search, sort or page change
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Fellow |

- **Current problem:** `isLoading={isLoading || isFetching}` (`:227`) makes `Table` swap the table for a centred `Loader` during every refetch ([Table.tsx:139-145](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** Code above.
- **User impact:** Content flashes away while typing in search; position and context are lost.
- **Why this priority:** Readability/workflow friction on every interaction.
- **Suggested improvement:** Pass only `isLoading`; use `placeholderData: keepPreviousData` and a subtle top progress bar or dimmed rows while `isFetching`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-DEPT-05 · Delete confirmation doesn't name the department; validation via toast
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Fellow |

- **Current problem:** "Are you sure you want to delete this department? This may affect users linked to this department." (`:284-285`) without the name or user count; an empty name shows `toast.error("Department name is required")` (`:80-83`) instead of an inline message (DS-15).
- **Evidence:** Code above.
- **User impact:** Hard to double-check the target; error appears away from the field.
- **Why this priority:** Minor.
- **Suggested improvement:** `ConfirmDialog` with "Delete “{title}”?"; inline `FormMessage` under the name field; disable Save until non-empty.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-DEPT-06 · Full-width single-column table; description promises a link to organizations that isn't shown
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop · Admin / Fellow |

- **Current problem:** `COLUMNS` has only `title` (`:21`), so on desktop a 1,200 px table shows a number, a name and two buttons far apart; the description says "linked to organizations" (`:185-187`, metadata `page.tsx:7`) but no organization/user count is shown.
- **Evidence:** Code above.
- **User impact:** Long eye travel to row actions; no sense of usage before renaming/deleting.
- **Why this priority:** Cosmetic/information organisation.
- **Suggested improvement:** Constrain the table to `max-w-3xl`, or add "Users" count column if the API offers it; fix the description.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ORG-DEPT-B1 · CSV export silently truncated at 1,000 departments
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. With > 1,000 departments (or a broad search), click CSV.
- **Expected:** All matching departments exported, or a warning.
- **Actual:** Export refetches `{ page: 1, perPage: 1000 }` (`departments-view.tsx:39-42`) and writes whatever comes back (`:121-148`) without checking `pagination.count`.

_Backend observations_ (not investigated, not fixed): CSV is built client-side; other org pages use a server CSV endpoint (`useOrgsCsvDownload`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Very wide sparse table (MGT-ORG-DEPT-06). |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | "Create" full width; one data column fits; action squares are 32 px (DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-DEPT-01 | Unnamed icon buttons | `departments-view.tsx:150-176` | High | `RowActionButton` |
| MGT-ORG-DEPT-03 | No `h1` | `:182` | Medium | `PageHeader` |
| MGT-ORG-DEPT-05 | Toast-only validation | `:80-83` | Low | `FormMessage` |
| — | Sort button unlabeled | [Thead.tsx:44-51](../../src/components/dashboard/table/Thead.tsx) | Low | `aria-label` |

## 7. Redesign recommendations

Not required.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — tiny page with a critical accessibility gap on its only row actions and distracting loading behaviour.
- **Most important problems:** MGT-ORG-DEPT-01, MGT-ORG-DEPT-04, MGT-ORG-DEPT-02.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes, behaviour of API errors, `DepartmentDialog` focus handling — not browser-tested.
