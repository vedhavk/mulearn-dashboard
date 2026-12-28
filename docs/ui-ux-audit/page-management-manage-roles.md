# Manage Roles

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-roles` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-roles/page.tsx) · [roles-table.tsx](../../src/features/manage-roles/components/roles-table.tsx) · [user-role-assignment.tsx](../../src/features/manage-roles/components/user-role-assignment.tsx) · [role-form-dialog.tsx](../../src/features/manage-roles/components/role-form-dialog.tsx) · [bulk-import-dialog.tsx](../../src/features/manage-roles/components/bulk-import-dialog.tsx) |
| Purpose | List roles with member counts, create/edit/delete roles, bulk-import role assignments, and assign or remove a role for single users or in bulk. |
| Roles with access | `ADMIN_ROLES` = Admin ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-roles/page.tsx), [route-access.ts:142-144](../../src/lib/auth/route-access.ts)). Reached from User Management → "Manage Roles" ([management-sections.ts:73-80](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + actions, toolbar with CSV, roles table (Assign column + Action column), delete modal, Assign Role dialog (Single / Bulk Add / Bulk Remove tabs, user search, selected-user card, Assign/Remove buttons). |

## 2. Current UI analysis

- **Overall:** A powerful page with no safety net. Removing a role from one user, or from many, takes one click. The user search can't be operated by keyboard, and the row actions are split across two columns.
- **Layout & hierarchy:** An eyebrow chip "Management" + `CardTitle` "Manage Roles", with Bulk Import / Create on the right ([roles-table.tsx:177-210](../../src/features/manage-roles/components/roles-table.tsx)). Then `TableTop` with Export CSV, and the table.
- **Typography & spacing:** `text-2xl sm:text-3xl` title in a `div` (DS-03). The dialog title is `text-2xl` with a role `Badge` ([user-role-assignment.tsx:770-777](../../src/features/manage-roles/components/user-role-assignment.tsx)).
- **Navigation:** No back link to User Management. The eyebrow says "Management".
- **Component consistency:** The assignment dialog uses shadcn `Tabs` (good). The user search is a custom combobox without ARIA. The roles table puts "Assign" in a data column while Edit/Delete use the shared action column.
- **Usability:** Responsive column hiding exists (`hidden lg:/xl:table-cell`, [roles-table.tsx:46-69](../../src/features/manage-roles/components/roles-table.tsx)). The description is clamped with a `title` tooltip.

## 3. UI/UX issues (Category A)

### MGT-ROLES-01 · User search combobox can't be operated by keyboard
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin (keyboard / screen-reader users) |

- **Current problem:** The results list opens on typing. The input's `onBlur` closes it after 150 ms ([user-role-assignment.tsx:198-211](../../src/features/manage-roles/components/user-role-assignment.tsx)). Results are `<button>`s that only `preventDefault` on `mousedown` ([228-234](../../src/features/manage-roles/components/user-role-assignment.tsx)), so pressing Tab blurs the input and the list unmounts before focus arrives. There is no `role="combobox"`, `aria-expanded`, `aria-controls`, `role="listbox"` or arrow-key handling.
- **Evidence:** See the cited lines.
- **User impact:** Keyboard-only and screen-reader users can't select a user, so they can't assign or remove a role in the Single tab at all.
- **Why this priority:** An inoperable control in the page's core workflow.
- **Suggested improvement:** Replace it with the shadcn `Command` inside a `Popover` (combobox pattern), or reuse the project's `MuidSearchInput`. Support ↑/↓/Enter, `aria-activedescendant`, and keep the list open while focus is inside it.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ROLES-02 · Removing a role (single or bulk) has no confirmation
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** "Remove Role" in the Single tab sits right next to "Assign Role" in a 50/50 row and fires immediately ([user-role-assignment.tsx:186-192](../../src/features/manage-roles/components/user-role-assignment.tsx), [364-382](../../src/features/manage-roles/components/user-role-assignment.tsx)). "Remove from N users" in Bulk Remove also fires immediately ([677-681](../../src/features/manage-roles/components/user-role-assignment.tsx), [711-720](../../src/features/manage-roles/components/user-role-assignment.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** One mis-click strips permissions from a user, or from dozens of users (for example every Campus Lead), with no undo.
- **Why this priority:** An irreversible, high-impact permission change without protection.
- **Suggested improvement:** Separate Assign and Remove. The Single tab should show the selected user's current state ("Has this role ✓") with one contextual button. Wrap both removals in `ConfirmDialog`: "Remove **{role}** from **{n} users**?" with `isPending`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ROLES-03 · Row actions split across two columns
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Assign" is a data column built on the `id` field ([roles-table.tsx:70-86](../../src/features/manage-roles/components/roles-table.tsx)). Edit/Delete render in the separate shared Action column ([roles-table.tsx:235-237](../../src/features/manage-roles/components/roles-table.tsx), [Table.tsx:203-282](../../src/components/dashboard/table/Table.tsx)). Below `sm` the Assign button loses its text and shows only a `size-3` icon ([roles-table.tsx:82-83](../../src/features/manage-roles/components/roles-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** The most frequent action (assign users) sits apart from the others, and on mobile it becomes a tiny unlabelled icon.
- **Why this priority:** A visible inconsistency in the main table's workflow.
- **Suggested improvement:** Put the actions in one column: an outline "Members" button (opens the assignment dialog, shows the count) plus a `⋯` menu with Edit / Delete. Make the "Members" count cell itself a link to the dialog.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ROLES-04 · Deleting a role gives no name or member impact
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Are you sure you want to delete this role? This cannot be undone." ([roles-table.tsx:238-239](../../src/features/manage-roles/components/roles-table.tsx)). The shared `Modal` has no pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins could delete a role that 500 members hold without seeing which role or how many people it affects.
- **Why this priority:** A risky destructive action with weak confirmation.
- **Suggested improvement:** `ConfirmDialog title={`Delete "${role.title}"?`} description={`${role.members} members will lose this role.`}`. Require typing the role name when members > 0.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ROLES-05 · No `h1`, generic eyebrow, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The eyebrow says "Management", and the title "Manage Roles" is a `CardTitle` `div` ([roles-table.tsx:181-187](../../src/features/manage-roles/components/roles-table.tsx)). The hub card promises "Create and configure user role permissions." ([management-sections.ts:75](../../src/lib/management-sections.ts)), but the page has no permission editor.
- **Evidence:** See the cited lines (DS-03).
- **User impact:** There is no heading for assistive technology, and the hub copy sets the wrong expectation.
- **Why this priority:** Visible inconsistency.
- **Suggested improvement:** `PageHeader title="Roles" description="Create roles and manage who holds them."` plus a breadcrumb. Change the hub description to match.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ROLES-06 · Assignment dialog nests scroll areas; Bulk Add silently hidden for mentor roles
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The dialog is `h-[85vh]` with an `overflow-y-auto` body ([user-role-assignment.tsx:768](../../src/features/manage-roles/components/user-role-assignment.tsx), [784](../../src/features/manage-roles/components/user-role-assignment.tsx)). The bulk list inside is another `max-h-[42rem] overflow-y-auto` ([685](../../src/features/manage-roles/components/user-role-assignment.tsx)), and both scrollbars are hidden (DS-01). For any role whose title contains "mentor", the Bulk Add tab simply disappears ([764](../../src/features/manage-roles/components/user-role-assignment.tsx), [789-793](../../src/features/manage-roles/components/user-role-assignment.tsx)), with no explanation.
- **Evidence:** See the cited lines.
- **User impact:** Scrolling gets trapped in the inner list. Admins wonder where Bulk Add went.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Let only the list scroll (remove the outer `overflow-y-auto`, or remove the inner `max-h`). Show a disabled Bulk Add tab with a tooltip: "Mentors must be verified individually".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ROLES-B1 · Failed delete / bulk-remove leave unhandled rejections; double submission possible
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Delete a role while the API fails, or click Delete twice. 2. Or run Bulk Remove while the API fails.
- **Expected:** The button is disabled while pending, and errors are handled.
- **Actual:** `handleDeleteRow` awaits `mutateAsync` ([roles-table.tsx:145-148](../../src/features/manage-roles/components/roles-table.tsx)) inside `Modal`'s un-guarded `await click(id)` ([Modal.tsx:49-52](../../src/components/dashboard/table/Modal.tsx)), so a rejection is unhandled and the modal stays open with its button enabled. `BulkRemoveTab.handleRemove` awaits `mutateAsync` with no `try` ([user-role-assignment.tsx:677-681](../../src/features/manage-roles/components/user-role-assignment.tsx)).
- **Fix:** Use `mutate` with `onSuccess`, or wrap in `try/catch`. Disable the confirm button with `isPending`.

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | All 8 columns + actions from `xl`. Fine. |
| Tablet 768×1024 | The audit columns are hidden below `lg`/`xl` (good). Title, Description, Members, Assign and Actions remain. |
| Mobile 390×844 | Title (`min-w-[150px]`) + Description (`min-w-[200px]`) + Members + Assign + Actions is about 650 px, so it scrolls sideways. Assign becomes a 12 px icon. The assignment dialog is full width at `h-[85vh]`, and the Single tab's two half-width buttons fit. |

Recommended: below `md`, show one row per role: title + member count on line 1, description muted on line 2, and a "Members" button plus a `⋯` menu.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ROLES-01 | Search results unreachable by keyboard; no combobox ARIA | [user-role-assignment.tsx:198-256](../../src/features/manage-roles/components/user-role-assignment.tsx) | High | `Command` combobox |
| — | Assign button `aria-label="Assign role"` not row-specific | [roles-table.tsx:80](../../src/features/manage-roles/components/roles-table.tsx) | Low | `Assign users to ${title}` |
| — | Search input in dialog has only a placeholder | [user-role-assignment.tsx:209](../../src/features/manage-roles/components/user-role-assignment.tsx) | Medium | `aria-label="Search users"` |
| — | Bulk rows use `<label>` + `Checkbox` correctly | [user-role-assignment.tsx:737-757](../../src/features/manage-roles/components/user-role-assignment.tsx) | — | No change needed |

## 7. Redesign recommendations

Rework the **assignment dialog** (the table only needs MGT-ROLES-03):

```text
Members of "Campus Lead" (312)                                         ✕
[ Search members or add people…                           ]
┌───────────────────────────────────────────────────────────────┐
│ ☐ Anu R.   MUID anu@mulearn    Campus: CET     [Remove]       │
│ ☐ …                                                           │
└───────────────────────────────────────────────────────────────┘
2 selected  [Remove selected…]                  [+ Add people] [Import CSV]
```

- One member list (search filters it). "Add people" opens a combobox picker (fixes MGT-ROLES-01). Remove always goes through `ConfirmDialog` (fixes MGT-ROLES-02).
- This replaces the Single / Bulk Add / Bulk Remove split, where assigning and removing live in different tabs with different interactions.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — capable, but unsafe for permission changes and not keyboard-accessible in its key flow.
- **Most important problems:** MGT-ROLES-01, MGT-ROLES-02, MGT-ROLES-04, MGT-ROLES-03.
- **Redesign priority:** Medium (assignment dialog).
- **Unverified areas:** Rendered visuals, real member volumes (infinite scroll in Bulk Remove), the bulk-import dialog and the role form (skimmed), and the behaviour of API errors (the list ignores `isError`, DS-11). Nothing was browser-tested.
