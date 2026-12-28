# Manage Locations

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-locations` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-locations/page.tsx) · [manage-location-page.tsx](../../src/features/manage-locations/components/manage-location-page.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx), [SearchBar.tsx](../../src/components/dashboard/table/SearchBar.tsx) |
| Purpose | CRUD for the location hierarchy Country → State → Zone → District used by users, colleges and events. |
| Roles with access | `ADMIN_ROLES` = Admin ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-locations/page.tsx), [route-access.ts:190-192](../../src/lib/auth/route-access.ts)). Reached from Community Settings → "Locations" ([management-sections.ts:284-291](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + Add button, level tabs, toolbar, table per level, add/edit dialog (name + parent selects + read-only ancestors), delete dialog. |

## 2. Current UI analysis

- **Overall:** One screen manages four related tables, which is a reasonable idea. The form underneath has no validation, labels that point nowhere, silent failures and no double-submit protection.
- **Layout & hierarchy:** Map icon + `CardTitle` "Location Management" + "Add {Level}" ([manage-location-page.tsx:402-422](../../src/features/manage-locations/components/manage-location-page.tsx)), level tab buttons ([426-442](../../src/features/manage-locations/components/manage-location-page.tsx)), `TableTop`, table, dialogs.
- **Typography & spacing:** `text-2xl font-bold` title in a `div` (DS-03). Form labels are `text-sm text-muted-foreground` (low emphasis for labels).
- **Navigation:** No back link. The card says "Locations", the metadata says "Manage Locations", and the title says "Location Management".
- **Component consistency:** It has its own `Dialog` for delete (fine, with item name and pending state) instead of `ConfirmDialog`. The tabs are `Button`s.
- **Usability:** The "Add" button label follows the active tab (good). The parent relationship is only partly editable (see MGT-LOC-04).

## 3. UI/UX issues (Category A)

### MGT-LOC-01 · Form labels point at non-existent ids; parent selects unlabelled
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin (screen-reader users) |

- **Current problem:** `htmlFor="country"`, `"state"` and `"district"` (the last one on the **Zone** label) don't match any element. The `SelectTrigger`s have no `id` or `aria-label` ([manage-location-page.tsx:565-580](../../src/features/manage-locations/components/manage-location-page.tsx), [603-618](../../src/features/manage-locations/components/manage-location-page.tsx), [641-656](../../src/features/manage-locations/components/manage-location-page.tsx)).
- **Evidence:** See the cited lines. Only the Name field is correctly bound ([513-523](../../src/features/manage-locations/components/manage-location-page.tsx)).
- **User impact:** The required parent field of State, Zone and District is announced only as "Select Country/State/Zone" from the placeholder, and clicking the label does nothing.
- **Why this priority:** A primary input without a programmatic label.
- **Suggested improvement:** Give each trigger an id (`<SelectTrigger id="location-parent">`) and point the label at it. Better, move the form to `Form`/`FormField`/`FormLabel`/`FormControl`, which wires this automatically.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-02 · No validation, required markers or inline errors
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** `useForm` has no resolver or rules ([manage-location-page.tsx:200-202](../../src/features/manage-locations/components/manage-location-page.tsx)). An empty Name, or a missing parent in create mode, is sent as is ([277-285](../../src/features/manage-locations/components/manage-location-page.tsx)). In edit mode a missing parent makes the submit silently `return` ([257-265](../../src/features/manage-locations/components/manage-location-page.tsx)) (see B1). The form has no `FormMessage`.
- **Evidence:** See the cited lines (DS-15).
- **User impact:** Admins can create nameless or orphan locations. When an edit is refused, nothing happens and nothing explains why.
- **Why this priority:** It blocks the edit task silently and corrupts reference data.
- **Suggested improvement:** Use a zod schema per level: `label: z.string().trim().min(1, "Name is required")`, with `country`/`state`/`zone` required for the matching level. Show inline `FormMessage`s and mark the labels with `*`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-03 · Level tabs are toggle buttons with lowercase labels and no tab semantics
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The tabs are `Button`s with `variant` showing the active one, `aria-label={`${tab} tab`}` ("countries tab"), and visible text styled by `capitalize` ([manage-location-page.tsx:426-441](../../src/features/manage-locations/components/manage-location-page.tsx)). There is no `tablist` or `aria-selected`. The row hides its scrollbar (`no-scrollbar`).
- **Evidence:** See the cited lines.
- **User impact:** The selected level is conveyed only visually. The accessible names are lowercase and redundant.
- **Why this priority:** Accessibility and consistency friction.
- **Suggested improvement:** Use shadcn `Tabs` with the triggers Countries / States / Zones / Districts, and put the count in each label.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-04 · Edit dialog shows stale read-only ancestors and can only change the direct parent
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** For a district, Country and State appear as disabled inputs taken from the row ([manage-location-page.tsx:177-185](../../src/features/manage-locations/components/manage-location-page.tsx), [527-560](../../src/features/manage-locations/components/manage-location-page.tsx)), while Zone is editable ([639-674](../../src/features/manage-locations/components/manage-location-page.tsx)). Picking a zone in another state leaves the read-only State and Country showing the old values. The zone list isn't filtered by the current state either.
- **Evidence:** See the cited lines.
- **User impact:** The dialog can show contradictory data, and admins can move a district into a zone from another country without noticing.
- **Why this priority:** A confusing workflow and a data-integrity risk.
- **Suggested improvement:** Use cascading selects (Country → State → Zone) that filter each list by the one above. Or show the full path of the chosen parent under the select ("Kerala › India").

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-05 · Audit columns take half of the table
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Tablet/Mobile · Admin |

- **Current problem:** Every level appends Created On / Created By / Updated By / Updated On ([manage-location-page.tsx:305-336](../../src/features/manage-locations/components/manage-location-page.tsx)). Districts show 8 data columns + Sl.no + Actions.
- **Evidence:** See the cited lines (DS-14).
- **User impact:** The meaningful hierarchy columns compete with metadata, and the table overflows below about 1,200 px.
- **Why this priority:** Readability and information organisation.
- **Suggested improvement:** Show a single "Updated" column ("2 Mar 2026 · by Anu") and hide it below `lg`. Move the full audit trail into the edit dialog footer.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-06 · Page naming and missing error state
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The title is "Location Management" ([manage-location-page.tsx:407-409](../../src/features/manage-locations/components/manage-location-page.tsx)), while the card says "Locations" and the metadata says "Manage Locations" ([page.tsx:7](../../src/app/(dashboard)/dashboard/management/manage-locations/page.tsx)). There is no `h1` (DS-03). Query errors render "No data to display", because `currentQuery.isError` is never read ([148-153](../../src/features/manage-locations/components/manage-location-page.tsx); DS-11).
- **Evidence:** See the cited lines.
- **User impact:** The naming is inconsistent, and failures look like empty data.
- **Why this priority:** Visible inconsistency.
- **Suggested improvement:** `PageHeader title="Locations"`, and `QueryErrorState` when `currentQuery.isError`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-LOC-07 · Dialog can't scroll its content
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Mobile landscape · Admin |

- **Current problem:** `DialogContent` has `overflow-visible max-h-[90vh]` ([manage-location-page.tsx:499-502](../../src/features/manage-locations/components/manage-location-page.tsx)), so content taller than 90vh (district edit with read-only Country + State + Zone select + buttons) spills out instead of scrolling.
- **Evidence:** See the cited lines.
- **User impact:** On short screens the Save button can end up off-screen.
- **Why this priority:** An edge-case layout issue.
- **Suggested improvement:** Use `overflow-y-auto`. The Select popover is already `position="popper"` and renders in a portal, so `overflow-visible` isn't needed.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-LOC-B1 · Edit with no parent selected silently does nothing
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Edit a State whose country label doesn't exactly match any dropdown label (the match is a case-insensitive label comparison, [manage-location-page.tsx:214-234](../../src/features/manage-locations/components/manage-location-page.tsx)). 2. Change the name. 3. Click Update.
- **Expected:** Either the save succeeds, or an error says "Select a country".
- **Actual:** `if (activeTab === "states" && !country) return;` ([manage-location-page.tsx:257-265](../../src/features/manage-locations/components/manage-location-page.tsx)) exits with no message and the dialog stays open.
- **Fix:** Replace the early returns with form validation (MGT-LOC-02). Match the existing parent by id, not by label.

### MGT-LOC-B2 · Save/Update button can be clicked repeatedly
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Add a Country. 2. Double-click Save on a slow connection.
- **Expected:** The button is disabled while saving.
- **Actual:** The button is disabled only while the dropdowns load (`disabled={isDropdownLoading}`, [manage-location-page.tsx:688-698](../../src/features/manage-locations/components/manage-location-page.tsx)). `formState.isSubmitting` isn't used, so duplicate locations can be created.
- **Fix:** `disabled={isDropdownLoading || formState.isSubmitting}`, with the label "Saving…".

### MGT-LOC-B3 · Sorting never toggles to descending
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Click the sort icon on "Country" twice.
- **Expected:** Ascending, then descending.
- **Actual:** `onIconClick={(column) => { setSortBy(column); … }}` always sets the ascending key ([manage-location-page.tsx:473-476](../../src/features/manage-locations/components/manage-location-page.tsx)). Every other management table toggles `-column`.
- **Fix:** `setSortBy((prev) => (prev === column ? `-${column}` : column))`.

### MGT-LOC-B4 · Switching level tabs leaves stale search text and sort key
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. On Districts, search "Ernakulam" and sort by Zone. 2. Click the Countries tab.
- **Expected:** The search box clears (or the filter stays applied), and an inapplicable sort resets.
- **Actual:** The tab click clears the `search` state ([manage-location-page.tsx:431-435](../../src/features/manage-locations/components/manage-location-page.tsx)), but `SearchBar` keeps its own internal input value ([SearchBar.tsx:76-80](../../src/components/dashboard/table/SearchBar.tsx)). The box still shows "Ernakulam" while the list is unfiltered. `sortBy` isn't reset, so `zone` is sent as the sort key to the countries endpoint.
- **Fix:** Reset `sortBy` on tab change and give `TableTop` a `key={activeTab}` so the search input remounts empty.

_Backend observations_ (not investigated, not fixed): how the countries/states endpoints react to an unknown `sortBy` key was not checked.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Districts (10 columns) only just fits next to the sidebar. |
| Tablet 768×1024 | Districts and Zones scroll horizontally, with the hidden scrollbar (DS-01). |
| Mobile 390×844 | The header stacks and "Add …" goes full width (good). The tab row scrolls with no affordance. The table is mostly off-screen. The dialog is `w-[95vw] max-w-md` (good) but can't scroll (MGT-LOC-07). |

Recommended: below `md`, show a list row per location: name bold, full path muted ("Ernakulam · Central zone · Kerala · India"), and a `⋯` menu.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-LOC-01 | Labels bound to nothing; selects unlabelled | [manage-location-page.tsx:565-656](../../src/features/manage-locations/components/manage-location-page.tsx) | High | ids / `FormField` |
| MGT-LOC-02 | No inline errors | [manage-location-page.tsx:200-294](../../src/features/manage-locations/components/manage-location-page.tsx) | High | zod + `FormMessage` |
| MGT-LOC-03 | Tabs without state | [manage-location-page.tsx:426-441](../../src/features/manage-locations/components/manage-location-page.tsx) | Medium | shadcn `Tabs` |
| — | Row actions labelled with item name | [manage-location-page.tsx:383](../../src/features/manage-locations/components/manage-location-page.tsx), [391](../../src/features/manage-locations/components/manage-location-page.tsx) | — | No change needed |
| — | Delete dialog names the item and shows pending | [manage-location-page.tsx:712-741](../../src/features/manage-locations/components/manage-location-page.tsx) | — | No change needed |

## 7. Redesign recommendations

The form needs a rework. The page layout can stay, but consider a hierarchy-first view:

```text
Locations                                                    [+ Add state]
[ Countries (3) | States (36) | Zones (12) | Districts (140) ]
Country [India ▾]  [Search states…]                           Rows [10 ▾]
State            Zones  Districts  Updated              ⋯
Kerala             3       14      2 Mar 2026 · Anu      ⋯
```

- A parent filter on each child level (Country for States, State for Zones, and so on) makes the tables shorter and the context clear.
- Add/Edit uses one zod-validated form with cascading parent selects (fixes MGT-LOC-01/02/04, B1, B2).

## 8. Final page assessment

- **Overall quality:** 2/5 — a sensible concept, but the form is unvalidated and inaccessible, with silent failures and possible duplicate submits.
- **Most important problems:** MGT-LOC-B1, MGT-LOC-01, MGT-LOC-02, MGT-LOC-B2, MGT-LOC-04.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real data volumes per level, the label-matching behaviour against real dropdown data (B1's frequency), and the behaviour of API errors. Nothing was browser-tested.
