# Manage Interest Groups

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interest-groups` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interest-groups/page.tsx) · [manage-interest-groups-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interest-groups/manage-interest-groups-client.tsx) · [manage-ig-table.tsx](../../src/features/manage-ig/components/manage-ig-table.tsx) · [ig-request-table.tsx](../../src/features/manage-ig/components/ig-request-table.tsx) · dialogs [ig-form-dialog.tsx](../../src/features/manage-ig/components/ig-form-dialog.tsx), [ig-detail-panel.tsx](../../src/features/manage-ig/components/ig-detail-panel.tsx) |
| Purpose | Admin list of interest groups (create, edit, view, delete, activate/deactivate, CSV export), plus a second tab to review IG creation requests. |
| Roles with access | `FELLOW_MANAGEMENT_ROLES` = Admin, Fellow ([page.tsx:10](../../src/app/(dashboard)/dashboard/management/manage-interest-groups/page.tsx), [route-access.ts:139-141](../../src/lib/auth/route-access.ts), [roles.ts:113](../../src/lib/auth/roles.ts)). Reached from Community Settings → "Interest Groups" ([management-sections.ts:268-275](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Tabs, IG table (toolbar, 13 columns, status chip, active switch, row actions, delete `ConfirmDialog`), IG Requests table (status filter, approve/reject/cancel actions, submit-request dialog). The 1,431-line create/edit dialog was only skimmed. |

## 2. Current UI analysis

- **Overall:** Rich functionality and better than average details: `ConfirmDialog` with a precise consequence message, row-specific `aria-label`s on IG actions, a disabled state while toggling. The page structure is upside down (tabs above the title), the table is very wide, and the request actions are unlabelled icons.
- **Layout & hierarchy:** `Tabs` (Manage IGs / IG Requests) come first ([manage-interest-groups-client.tsx:8-14](../../src/app/(dashboard)/dashboard/management/manage-interest-groups/manage-interest-groups-client.tsx)). Each panel then renders its own `h1` + description + actions ([manage-ig-table.tsx:205-220](../../src/features/manage-ig/components/manage-ig-table.tsx), [ig-request-table.tsx:264-275](../../src/features/manage-ig/components/ig-request-table.tsx)).
- **Typography & spacing:** `text-2xl font-bold tracking-tight` `h1` per tab (DS-03). Category chips use `.ig-cat-*` (DS-05).
- **Navigation:** No back link to Community Settings. The sidebar has its own "Interest Groups" entries (DS-10).
- **Component consistency:** It uses `ConfirmDialog` (good), but the request actions use bare icon `Button`s with tooltips instead of `RowActionButton`.
- **Usability:** Status and the Active switch repeat the same information. Admins also see a "Submit Request" button meant for requesters.

## 3. UI/UX issues (Category A)

### MGT-IG-01 · IG request actions are icon-only buttons with no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin, Fellow (screen-reader users) |

- **Current problem:** Approve (✓), Reject (✗) and Cancel (⊘) are `Button`s containing only an icon. Their names live in a `TooltipContent`, with no `aria-label` ([ig-request-table.tsx:198-238](../../src/features/manage-ig/components/ig-request-table.tsx)).
- **Evidence:** See the cited lines. Compare the IG table's own buttons, which do have `aria-label={`Edit ${ig.name}`}` ([manage-ig-table.tsx:251-269](../../src/features/manage-ig/components/manage-ig-table.tsx)).
- **User impact:** Screen readers announce "button, button, button" on every row, so the primary review actions are unusable without sight. The tooltip text isn't reliably exposed as the name.
- **Why this priority:** Primary actions without an accessible name.
- **Suggested improvement:** Replace them with `RowActionButton icon={Check} label={`Approve ${row.ig_name}`} tone="success"` (and similar for Reject and Cancel). It sets both the tooltip and the `aria-label`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-IG-02 · Tabs above the page title; the `h1` changes per tab
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The `TabsList` is the first element on the page ([manage-interest-groups-client.tsx:8-14](../../src/app/(dashboard)/dashboard/management/manage-interest-groups/manage-interest-groups-client.tsx)). The `h1` is inside each `TabsContent` and switches between "Interest Groups" and "IG Requests" ([manage-ig-table.tsx:207](../../src/features/manage-ig/components/manage-ig-table.tsx), [ig-request-table.tsx:267](../../src/features/manage-ig/components/ig-request-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Users see the controls before the context, and the page title changes under them.
- **Why this priority:** Readability and hierarchy problem.
- **Suggested improvement:** Render one `PageHeader title="Interest groups"` above the tabs. Inside each tab, use an `h2` and the tab-specific actions. Show the pending count in the tab ("Requests (4)").

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-IG-03 · 13-column table; Status and Active show the same thing
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** Sl.no + 10 columns + Actions ([manage-ig-table.tsx:49-65](../../src/features/manage-ig/components/manage-ig-table.tsx)). "Status" (chip) and "Active" (switch) both show active/inactive ([94-128](../../src/features/manage-ig/components/manage-ig-table.tsx)). Four audit columns are always visible.
- **Evidence:** See the cited lines (DS-14).
- **User impact:** The table needs about 1,600 px, so the important columns (name, members, status) scroll away from the actions.
- **Why this priority:** Readability and information organisation.
- **Suggested improvement:** Merge Status and Active into one column. Show the switch for active/inactive groups and a chip for requested/rejected. Hide the created/updated columns below `xl` (`hidden xl:table-cell`), or move them to the detail panel.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-IG-04 · Reject and Cancel requests have no confirmation or reason
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** `onClick={() => handleUpdateStatus(id, "rejected")}` and `"cancelled"` run immediately ([ig-request-table.tsx:219](../../src/features/manage-ig/components/ig-request-table.tsx), [234](../../src/features/manage-ig/components/ig-request-table.tsx)). No reason is collected, and the icons sit 6 px apart from Approve.
- **Evidence:** See the cited lines.
- **User impact:** A mis-tap rejects someone's IG proposal, and the requester never learns why.
- **Why this priority:** Workflow risk on a decision that affects other users.
- **Suggested improvement:** Open a `ConfirmDialog` for Reject with an optional "Reason (sent to requester)" `Textarea`. Move Cancel into a `⋯` menu.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-IG-05 · Active switch label lacks the IG name and toggles instantly
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Fellow |

- **Current problem:** `aria-label={status === "active" ? "Deactivate" : "Activate"}` ([manage-ig-table.tsx:121-126](../../src/features/manage-ig/components/manage-ig-table.tsx)) doesn't say which IG. Deactivating an IG (which hides it from all members) happens on one tap.
- **Evidence:** See the cited lines.
- **User impact:** Screen-reader users hear "Deactivate, switch" on every row.
- **Why this priority:** Minor accessibility and some risk.
- **Suggested improvement:** `aria-label={`${ig.name} active`}` (the switch state conveys on/off). Confirm deactivation with "Members will no longer see {name}."

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-IG-06 · "Submit Request" on the admin review tab
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Fellow |

- **Current problem:** The Requests tab's primary button is "Submit Request" ([ig-request-table.tsx:272-274](../../src/features/manage-ig/components/ig-request-table.tsx)), while the first tab offers "Create IG" ([manage-ig-table.tsx:216-218](../../src/features/manage-ig/components/manage-ig-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins have two ways to "make an IG", and the review tab's main action isn't reviewing.
- **Why this priority:** Workflow clarity.
- **Suggested improvement:** Remove "Submit Request" from this admin page (requesters have their own flow), or demote it to `variant="outline"` with the label "Request on behalf of a user".

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-IG-B1 · Searching or changing rows-per-page keeps the old page number
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Go to page 3 of Interest Groups. 2. Search for an IG that returns fewer than 3 pages.
- **Expected:** The view resets to page 1.
- **Actual:** `onSearchText={setSearch}` and `onPerPageNumber={setPerPage}` are passed directly ([manage-ig-table.tsx:223-224](../../src/features/manage-ig/components/manage-ig-table.tsx)). The hook doesn't reset `page` ([use-manage-ig.ts:28-43](../../src/features/manage-ig/hooks/use-manage-ig.ts)). The query asks for page 3 of the filtered set, which comes back empty, and the shared table hides the pagination when there are no rows ([Table.tsx:303-309](../../src/components/dashboard/table/Table.tsx)), so there is no way back except clearing the search. The Requests tab wires its toolbar the same way ([ig-request-table.tsx:277-286](../../src/features/manage-ig/components/ig-request-table.tsx)).
- **Fix:** `onSearchText={(v) => { setPage(1); setSearch(v); }}`, and the same for `setPerPage`, in both tables (or inside the hook's setters).

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 13 columns overflow next to the sidebar, with the hidden scrollbar (DS-01). |
| Tablet 768×1024 | The header stacks at `<sm`, inline above. The table scrolls (DS-14). |
| Mobile 390×844 | `TabsList` is `w-full overflow-x-auto` (good). The table is essentially unusable. The request actions are `h-8` icon buttons, about 32 px (DS-09). |

Recommended: below `md`, show one card per IG: name + category chip, "N members", the active switch, and a `⋯` menu.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-IG-01 | Icon-only request actions without names | [ig-request-table.tsx:198-238](../../src/features/manage-ig/components/ig-request-table.tsx) | High | `RowActionButton` with labels |
| MGT-IG-05 | Switch label without IG name | [manage-ig-table.tsx:125](../../src/features/manage-ig/components/manage-ig-table.tsx) | Low | Include name |
| — | Category chips low contrast | [manage-ig-table.tsx:77-92](../../src/features/manage-ig/components/manage-ig-table.tsx) | Medium | DS-05 |
| — | IG row actions have specific labels | [manage-ig-table.tsx:251-269](../../src/features/manage-ig/components/manage-ig-table.tsx) | — | No change needed |

## 7. Redesign recommendations

Not a full redesign. Restructure the header and tabs, merge Status and Active, and hide the audit columns. That addresses MGT-IG-02 and -03.

## 8. Final page assessment

- **Overall quality:** 3/5 — feature-rich with some good accessibility details, held back by structure, table width and unlabelled request actions.
- **Most important problems:** MGT-IG-01, MGT-IG-B1, MGT-IG-03, MGT-IG-02.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real IG counts, the 1,431-line create/edit dialog and the detail panel (skimmed only), and the behaviour of API errors (the list ignores `isError`, DS-11). Nothing was browser-tested.
