# Manage Dynamic Types

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/dynamic-type` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/dynamic-type/page.tsx) · [dynamic-type-page.tsx](../../src/features/dynamic-type/components/dynamic-type-page.tsx) · [dynamic-role-table.tsx](../../src/features/dynamic-type/components/dynamic-role-table.tsx) · [dynamic-user-table.tsx](../../src/features/dynamic-type/components/dynamic-user-table.tsx) · [dynamic-type-form-dialog.tsx](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx) |
| Purpose | Maps roles and individual users to "type" categories (e.g. role "Campus Lead" → type "Campus") that drive dynamic permissions. |
| Roles with access | `ADMIN_ROLES` = Admin ([page.tsx:19](../../src/app/(dashboard)/dashboard/management/dynamic-type/page.tsx), [route-access.ts:202-204](../../src/lib/auth/route-access.ts)). Reached from System & Configurations → "Dynamic Type" ([management-sections.ts:335-342](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + Create button, desktop tab buttons / mobile select, role-mapping and user-mapping tables (search, CSV, pagination, edit/delete), create/edit dialog. |

## 2. Current UI analysis

- **Overall:** One of the tidier management pages. It has a real `h1` and description, `react-hook-form` + zod with inline `FormMessage`, and a mobile tab select. The weak points are jargon, the custom tab semantics, and edit dialogs that hide what is being edited.
- **Layout & hierarchy:** `h1` "Manage Dynamic Types" + description + "Create Mapping" on the right ([dynamic-type-page.tsx:47-66](../../src/features/dynamic-type/components/dynamic-type-page.tsx)), tabs ([68-110](../../src/features/dynamic-type/components/dynamic-type-page.tsx)), then the active table.
- **Typography & spacing:** `text-2xl font-bold tracking-tight`, close to `PageHeader` but hand-written (DS-03).
- **Navigation:** No back link to System & Configurations.
- **Component consistency:** The tabs are `Button`s with ARIA added by hand instead of shadcn `Tabs`. Delete uses the shared table `Modal`.
- **Usability:** "Type", "Role Mappings" and "User Mappings" aren't explained beyond one example in the subtitle.

## 3. UI/UX issues (Category A)

### MGT-DYN-01 · Incomplete tab semantics on desktop; unlabelled select on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** The buttons have `role="tab"` and `aria-selected`, but their container is a `<nav>` with no `role="tablist"`. They have `aria-label` equal to their visible text, and the panel is an unlabelled `role="tabpanel"` with no `aria-controls` or `aria-labelledby` ([dynamic-type-page.tsx:90-115](../../src/features/dynamic-type/components/dynamic-type-page.tsx)). Arrow-key navigation isn't implemented. The mobile `SelectTrigger` has no label ([dynamic-type-page.tsx:72-86](../../src/features/dynamic-type/components/dynamic-type-page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Assistive technology gets a broken tab pattern: tabs with no tablist, and a panel with no name.
- **Why this priority:** Accessibility friction on the page's main switch.
- **Suggested improvement:** Replace both with shadcn `<Tabs value={activeTab} onValueChange={setActiveTab}>`. It gives correct roles, `aria-controls` and arrow keys, and its `TabsList` can scroll on mobile, so the separate Select can go.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-02 · Edit dialog doesn't show which mapping is being edited
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The table passes `initialType` to the dialog ([dynamic-role-table.tsx:157-169](../../src/features/dynamic-type/components/dynamic-role-table.tsx)), but `EditRoleForm` / `EditUserForm` ignore it and show only a "New Role" / "New User" field ([dynamic-type-form-dialog.tsx:205-275](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx), [352-409](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx)). The description is generic: "Change the role for this type mapping." ([dynamic-type-form-dialog.tsx:431-433](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins change a permission mapping without seeing the type it belongs to, which makes it easy to edit the wrong row.
- **Why this priority:** Risky workflow on a permission-related setting.
- **Suggested improvement:** Show a read-only summary at the top of the edit form: "Type: **Campus** · Current role: **Campus Lead**". Set the description to "Change which role is mapped to Campus."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-03 · Jargon and a hub description that contradicts the page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The hub card says "Configure dynamic content types." ([management-sections.ts:337](../../src/lib/management-sections.ts)), but the page maps roles and users to permission types ([dynamic-type-page.tsx:52-55](../../src/features/dynamic-type/components/dynamic-type-page.tsx)). The page never says what a "type" controls.
- **Evidence:** See the cited lines.
- **User impact:** Admins can't tell from the hub whether this is the page they need, or what changing a mapping will do.
- **Why this priority:** Poor information scent on a permission-affecting tool.
- **Suggested improvement:** Rename it to "Role & user types" with the description "Group roles and users into types used for dynamic permissions." Add an info callout under the header that lists which features read these types (for example Notifications capability access).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-04 · Delete confirmation is generic and has no pending state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The message reads "Are you sure you want to delete this role mapping?" without the role or type ([dynamic-role-table.tsx:135-136](../../src/features/dynamic-type/components/dynamic-role-table.tsx)). The shared `Modal`'s confirm button has no disabled or pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)), and `deleteRole` is fire-and-forget ([dynamic-role-table.tsx:100-102](../../src/features/dynamic-type/components/dynamic-role-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins can't confirm that they are deleting the right mapping. The dialog closes before the request finishes.
- **Why this priority:** A risky destructive action with weak confirmation.
- **Suggested improvement:** Use `ConfirmDialog` with `title={`Remove ${role} from ${type}?`}`, `isPending={mutation.isPending}`, and close it in `onSuccess`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-05 · User mapping uses free-text MUID/email instead of a user picker
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "User (MUID or Email)" and "New User (MUID or Email)" are plain `Input`s ([dynamic-type-form-dialog.tsx:323-336](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx), [380-395](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx)). Other admin forms use the shared `MuidSearchInput` lookup, for example the Karma Voucher add dialog ([add-voucher-dialog.tsx:88-104](../../src/features/karma-voucher/components/add-voucher-dialog.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Typos are only caught by the API after submit. Admins can't confirm that they chose the right person.
- **Why this priority:** Workflow friction and error-proneness.
- **Suggested improvement:** Replace both inputs with `MuidSearchInput` (shows name + MUID). Store the selected MUID in the form field.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-06 · API errors look like an empty list
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `const { data: rows = [], isLoading } = useDynamicRoles()` ([dynamic-role-table.tsx:36](../../src/features/dynamic-type/components/dynamic-role-table.tsx)). The user table does the same. An error renders "No data to display".
- **Evidence:** DS-11.
- **User impact:** Admins may think all mappings were lost.
- **Why this priority:** A misleading state on a permissions page.
- **Suggested improvement:** Read `isError`/`refetch` and render `QueryErrorState`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-DYN-07 · Create button's accessible name hides which mapping it creates
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · screen-reader users |

- **Current problem:** The visible text is "Create Mapping", and `aria-label="Create new mapping"` overrides it ([dynamic-type-page.tsx:57-65](../../src/features/dynamic-type/components/dynamic-type-page.tsx)). The dialog creates a role or a user mapping depending on the active tab.
- **Evidence:** See the cited lines.
- **User impact:** Users are only told after opening the dialog what kind of mapping they will create.
- **Why this priority:** Cosmetic and clarity.
- **Suggested improvement:** Use the label `{activeTab === "role" ? "Add role mapping" : "Add user mapping"}` and remove the redundant `aria-label`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-DYN-B1 · Deleting the last row on the last page leaves an empty table with no pagination
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Go to the last page of role mappings when it holds one row. 2. Delete that row.
- **Expected:** The view moves back to the previous page.
- **Actual:** `page` isn't clamped when `totalPages` shrinks ([dynamic-role-table.tsx:58-65](../../src/features/dynamic-type/components/dynamic-role-table.tsx)). The page slice is empty, so the shared table shows "No data to display" and hides the pagination ([Table.tsx:303-309](../../src/components/dashboard/table/Table.tsx)). The only way back is to change search or rows per page.
- **Fix:** `useEffect(() => { if (page > Math.max(totalPages, 1)) setPage(Math.max(totalPages, 1)); }, [page, totalPages]);` in both tables.

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Role table: 4 columns. User table: 6 columns. Both fit. |
| Tablet 768×1024 | Desktop tab buttons show from `md`. Fine. |
| Mobile 390×844 | The header stacks and the Create button goes full width. A Select replaces the tabs, which is good. The user table (Sl.no, Type, Name, Email, MUID, Action) scrolls horizontally (DS-01, DS-14). The dialog is `sm:max-w-[480px]` with a scrollable body, which is good. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-DYN-01 | Broken tab pattern; unlabelled mobile select | [dynamic-type-page.tsx:72-115](../../src/features/dynamic-type/components/dynamic-type-page.tsx) | Medium | shadcn `Tabs` |
| MGT-DYN-07 | `aria-label` overrides visible label | [dynamic-type-page.tsx:61](../../src/features/dynamic-type/components/dynamic-type-page.tsx) | Low | Remove `aria-label` |
| — | Shared table sort/search controls unlabelled | [Thead.tsx:44-52](../../src/components/dashboard/table/Thead.tsx), [SearchBar.tsx:76-86](../../src/components/dashboard/table/SearchBar.tsx) | Medium | `aria-label`s |
| — | Forms use `FormLabel` + `FormMessage` | [dynamic-type-form-dialog.tsx:132-189](../../src/features/dynamic-type/components/dynamic-type-form-dialog.tsx) | — | No change needed |

## 7. Redesign recommendations

Not required. Fix the tabs, add context to the edit dialog, and use a user picker.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — well-structured forms and a real `h1`, held back by jargon and an edit flow that hides its context.
- **Most important problems:** MGT-DYN-02, MGT-DYN-03, MGT-DYN-01, MGT-DYN-05.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes (the list is loaded whole and paged client-side), what the types actually control downstream, and the behaviour of API errors. Nothing was browser-tested.
