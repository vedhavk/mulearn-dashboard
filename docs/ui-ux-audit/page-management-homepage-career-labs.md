# Career Labs (Hiring Postings)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/homepage/career-labs` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/homepage/career-labs/page.tsx) · [hiring-table.tsx](../../src/features/career-labs/components/hiring-table.tsx) · [hiring-form-dialog.tsx](../../src/features/career-labs/components/hiring-form-dialog.tsx) · [hiring-view-dialog.tsx](../../src/features/career-labs/components/hiring-view-dialog.tsx) · [hiring-csv-import-dialog.tsx](../../src/features/career-labs/components/hiring-csv-import-dialog.tsx) |
| Purpose | CRUD for hiring postings (internships/jobs) shown in the public homepage's Career Labs section, with CSV export and bulk import. |
| Roles with access | `MANAGEMENT_ROLES` = Admin, Associate, Fellow ([page.tsx:15](../../src/app/(dashboard)/dashboard/management/homepage/career-labs/page.tsx)). The route has no entry of its own and inherits `/dashboard/management/homepage` through longest-prefix matching ([route-access.ts:121-123](../../src/lib/auth/route-access.ts), [316-319](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header + actions, status filter, toolbar, table + row actions, create/edit dialog, view dialog, delete modal. |

## 2. Current UI analysis

- **Overall:** A capable CRUD page with responsive column hiding and a well-built `react-hook-form` dialog. Weak points: naming, a fake tab control, nested scroll containers, and the shared delete modal.
- **Layout & hierarchy:** "Back to Homepage" ([page.tsx:18-24](../../src/app/(dashboard)/dashboard/management/homepage/career-labs/page.tsx)), then an eyebrow chip "Career Labs" + `CardTitle` "Hiring Postings", with Export / Bulk Import / Create on the right ([hiring-table.tsx:155-197](../../src/features/career-labs/components/hiring-table.tsx)). Below that come the status filter, `TableTop` and the table.
- **Typography & spacing:** `text-2xl sm:text-3xl` title in a `div` (DS-03). The eyebrow chip uses `bg-primary/6`.
- **Navigation:** It has a back link (good). Its target is a one-card hub (MGT-HOME-01).
- **Component consistency:** The status filter is hand-rolled `<button>`s instead of `Tabs`/`ToggleGroup`. Row actions are icon buttons with `aria-label`s (good), but the table uses the shared `Modal` for delete instead of `ConfirmDialog`.
- **Usability:** Columns are prioritised (audit columns hidden below `xl`). Required form fields aren't marked.

## 3. UI/UX issues (Category A)

### MGT-CLAB-01 · Three names for one page; no `h1`
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The hub card, metadata and eyebrow say "Career Labs" ([homepage/page.tsx:27](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx), [page.tsx:8](../../src/app/(dashboard)/dashboard/management/homepage/career-labs/page.tsx), [hiring-table.tsx:158-161](../../src/features/career-labs/components/hiring-table.tsx)). The title says "Hiring Postings" and it is a `CardTitle` `div`, not a heading ([hiring-table.tsx:162-164](../../src/features/career-labs/components/hiring-table.tsx)).
- **Evidence:** See the cited lines (DS-03).
- **User impact:** Users can't tell whether "Career Labs" and "Hiring Postings" are the same thing. There is no page heading for assistive technology.
- **Why this priority:** Visible inconsistency.
- **Suggested improvement:** `PageHeader title="Career Labs" description="Hiring postings shown on the public homepage."`. Remove the eyebrow chip and keep "Hiring postings" as the table caption.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLAB-02 · Status filter looks like tabs but has no tab or toggle semantics
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** All / Ongoing / Previous are plain `<button type="button">`s whose selected state is shown only by colour and an underline ([hiring-table.tsx:200-215](../../src/features/career-labs/components/hiring-table.tsx)). There is no `role="tab"`, `aria-selected` or `aria-pressed`.
- **Evidence:** See the cited lines.
- **User impact:** Screen readers can't tell which filter is active.
- **Why this priority:** Accessibility friction on the main filter.
- **Suggested improvement:** Use shadcn `Tabs` (`TabsList` + `TabsTrigger`), or a `ToggleGroup type="single"` with `aria-label="Posting status"`. Show counts in the labels ("Ongoing (12)").

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLAB-03 · Nested horizontal scroll containers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Tablet/Mobile · Admin, Associate, Fellow |

- **Current problem:** The table is wrapped in `overflow-x-auto` + `min-w-[700px]` ([hiring-table.tsx:229-230](../../src/features/career-labs/components/hiring-table.tsx)). The shared `Table` already has its own `overflow-x-auto` container and custom scroll indicator ([Table.tsx:147-151](../../src/components/dashboard/table/Table.tsx), [289-301](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** The outer wrapper scrolls the whole block, including the pagination, so the inner indicator never detects overflow. Both scrollbars are hidden (DS-01).
- **User impact:** On narrow screens the pagination scrolls sideways with the table, and there is no visible cue that more columns exist.
- **Why this priority:** A layout defect on tablet and mobile.
- **Suggested improvement:** Remove the outer wrapper and let `Table` handle overflow, or render a card list below `md` (see Responsiveness).

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLAB-04 · Required fields not marked in the posting form
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The schema requires Title, Organization, Role and Posted Date ([career-labs.schema.ts:47-50](../../src/features/career-labs/schemas/career-labs.schema.ts)), but every `FormLabel` is plain ([hiring-form-dialog.tsx:127-284](../../src/features/career-labs/components/hiring-form-dialog.tsx)). The 12 fields are presented as equals in a 2-column grid ([hiring-form-dialog.tsx:120](../../src/features/career-labs/components/hiring-form-dialog.tsx)).
- **Evidence:** See the cited lines. Inline `FormMessage` is present, which is good.
- **User impact:** Editors find out what is required only after submitting.
- **Why this priority:** Form friction.
- **Suggested improvement:** Add a `*` with `aria-hidden` and the text "Required" for screen readers to the required labels. Group the form into "Role" (title, organization, role, location, duration, vacancies), "Dates" (posted, last date) and "Links & extra".

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLAB-05 · Delete modal has no pending state and gives no item name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The shared `Modal` awaits `click` with no `try`, no disabled state and no spinner ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)). The copy is "Are you sure you want to delete this hiring posting?" with no title ([hiring-table.tsx:315-325](../../src/features/career-labs/components/hiring-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Users can click Delete twice. They can't confirm which posting they are removing from the public site.
- **Why this priority:** A risky destructive action with weak confirmation.
- **Suggested improvement:** `ConfirmDialog title={`Delete "${posting.title}"?`} description="It will disappear from the public homepage." isPending={deleteMutation.isPending}`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CLAB-06 · Vague primary action label
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The primary button says only "Create" ([hiring-table.tsx:186-194](../../src/features/career-labs/components/hiring-table.tsx)). All three header buttons are `size="sm"`, so the primary action barely stands out.
- **Evidence:** See the cited lines.
- **User impact:** A weak visual hierarchy in the header.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Change the label to "New posting" at default size. Move Export and Bulk Import into a `⋯` menu or keep them as `variant="ghost"`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-CLAB-B1 · Failed delete leaves the modal open with an unhandled rejection; double-delete possible
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Click Delete on a row. 2. Click Delete in the modal while the API is slow or failing; click again.
- **Expected:** The button is disabled while pending. On failure, an error is shown and the modal stays open in a stable state.
- **Actual:** `handleConfirmDelete` awaits `mutateAsync` ([hiring-table.tsx:137-140](../../src/features/career-labs/components/hiring-table.tsx)). `Modal` awaits it without `try/catch` ([Modal.tsx:49-52](../../src/components/dashboard/table/Modal.tsx)), so a rejection skips `setIsOpen(false)` and surfaces as an unhandled promise rejection. The button stays enabled, so repeat clicks send repeat requests.
- **Fix:** Use `ConfirmDialog` with `isPending`, or wrap the call in `try/catch` inside `Modal` and disable the button while it is pending.

_Backend observations_ (not investigated, not fixed): pagination relies on `pagination.total_items` ([hiring-table.tsx:109-112](../../src/features/career-labs/components/hiring-table.tsx)), a different shape from the other list endpoints (`totalPages`/`count`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | All 10 columns from `xl` (1280 px). With the sidebar, it is close to overflowing. |
| Tablet 768×1024 | The audit columns are hidden (`hidden xl:table-cell`, [hiring-table.tsx:63-81](../../src/features/career-labs/components/hiring-table.tsx)), leaving 6 data columns + 3 icon actions within a `min-w-[700px]` block, so it scrolls sideways. |
| Mobile 390×844 | The header buttons wrap (good). The table needs about 700 px and scrolls with its pagination (MGT-CLAB-03). The dialog is `max-h-[90vh] overflow-y-auto` with a 1-column form below `sm` (good). |

Recommended: below `md`, show one card per posting: title + status chip, "Organization · Location", "Last date · N vacancies", and a `⋯` menu.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-CLAB-02 | Filter buttons without state | [hiring-table.tsx:200-215](../../src/features/career-labs/components/hiring-table.tsx) | Medium | `Tabs` / `ToggleGroup` |
| — | Row action labels not row-specific ("Edit hiring posting") | [hiring-table.tsx:248](../../src/features/career-labs/components/hiring-table.tsx), [257](../../src/features/career-labs/components/hiring-table.tsx), [266](../../src/features/career-labs/components/hiring-table.tsx) | Low | `aria-label={`Edit ${hiring.title}`}` |
| MGT-CLAB-04 | Required fields unmarked | [hiring-form-dialog.tsx:127-160](../../src/features/career-labs/components/hiring-form-dialog.tsx) | Medium | `*` + sr text |
| — | Shared sort/search unlabelled | [Thead.tsx:44-52](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label` |

## 7. Redesign recommendations

Not required. Fix the naming, the filter semantics and the nested scroll, and add a mobile card list.

## 8. Final page assessment

- **Overall quality:** 3/5 — solid CRUD with good responsive column choices, weakened by naming, filter semantics and the delete flow.
- **Most important problems:** MGT-CLAB-03, MGT-CLAB-02, MGT-CLAB-05, MGT-CLAB-01.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes, the CSV import validation UX ([hiring-csv-import-dialog.tsx](../../src/features/career-labs/components/hiring-csv-import-dialog.tsx), not read in depth), and the behaviour of API errors (list errors render "No data to display", DS-11). Nothing was browser-tested.
