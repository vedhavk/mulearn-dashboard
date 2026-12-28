# Organization Affiliations

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations/affiliation` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/affiliation/page.tsx) · [affiliation-view.tsx](../../src/features/organizations/components/affiliation/affiliation-view.tsx) · [affiliation-form-dialog.tsx](../../src/features/organizations/components/affiliation/affiliation-form-dialog.tsx) · [Table.tsx](../../src/components/dashboard/table/Table.tsx) / [Modal.tsx](../../src/components/dashboard/table/Modal.tsx) |
| Purpose | CRUD for university affiliations that colleges are linked to at registration. |
| Roles with access | `MANAGEMENT_ROLES` = Admins, Associate, Fellow ([route-access.ts:160-161](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:12`). Card in Organization Hub ([management-sections.ts:233-239](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, "Add Affiliation", `TableTop` (search, rows per page), table with edit/delete, legacy delete `Modal`, create/edit dialog. |

## 2. Current UI analysis

- **Overall:** Straightforward list page built on the shared `TableTop`/`Table`/`THead`. Weak spots are the legacy table delete modal (generic copy, no pending state) and the missing page heading.
- **Layout & hierarchy:** Eyebrow pill "Management" → title → description; primary "Add Affiliation" right-aligned; toolbar; table.
- **Typography & spacing:** Title is a `CardTitle` (`div`) at `text-2xl sm:text-3xl`; no `h1` (DS-03).
- **Navigation:** No back link to Organization Hub.
- **Component consistency:** Same header pattern as Organizations List (eyebrow pill + CardTitle), different from Departments and Transfer.
- **Usability:** Four audit columns (created/updated by/on) take space on desktop but are hidden below `lg`/`xl`.

## 3. UI/UX issues (Category A)

### MGT-ORG-AFF-01 · No `h1`; decorative "Management" eyebrow; no back link
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Associate / Fellow |

- **Current problem:** Title "Organization Affiliations" is rendered by `CardTitle`, which is a `div` ([card.tsx:31-38](../../src/components/ui/card.tsx)), at `affiliation-view.tsx:143-145`; above it an eyebrow pill "Management" with a Handshake icon (`:139-142`). No link back to Organization Hub.
- **Evidence:** Code above (DS-03).
- **User impact:** No page heading for assistive tech; the eyebrow repeats the obvious; users rely on browser Back.
- **Why this priority:** Heading structure + navigation friction.
- **Suggested improvement:** `PageHeader title="University affiliations" description="Universities that colleges can be affiliated to." action={<Button>Add affiliation</Button>}` and a breadcrumb "Management › Organizations › Affiliations"; drop the eyebrow.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-AFF-02 · Delete confirmation is generic and hides impact the page already knows
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Associate / Fellow |

- **Current problem:** Delete uses the legacy `Table` modal with fixed text "Are you sure you want to delete this affiliation? Organizations linked to it may be affected." (`affiliation-view.tsx:190-193`). The row already has `organization_count` (`:30-34`). Row icons are labelled just "Edit"/"Delete" ([Table.tsx:237-275](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** Code above.
- **User impact:** Admins can't tell which affiliation or how many colleges they are about to affect; screen readers hear "Delete" ×N with no row context.
- **Why this priority:** Destructive-action clarity.
- **Suggested improvement:** `ConfirmDialog variant="destructive" title="Delete “{title}”?" description="{n} colleges are linked to this affiliation and will lose it."`; disable delete (with tooltip) if the backend refuses linked affiliations; `aria-label="Delete {title}"`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-AFF-03 · Sort buttons unlabeled and can't return to default order
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Associate / Fellow |

- **Current problem:** `THead` renders an icon-only `Button` with `ArrowUpDown` and no `aria-label` ([Thead.tsx:44-51](../../src/components/dashboard/table/Thead.tsx)); `handleSort` toggles only `title` ↔ `-title` (`affiliation-view.tsx:110-113`) and never shows the current direction.
- **Evidence:** Code above. Other pages use `nextSortState` (asc → desc → none, [sort-cycle.ts](../../src/components/dashboard/table/sort-cycle.ts)).
- **User impact:** Screen-reader users hear "button"; nobody can see or reset the sort.
- **Why this priority:** Minor; one sortable column.
- **Suggested improvement:** Use `nextSortState`; give `THead` sort buttons `aria-label="Sort by {Label}"` and an arrow reflecting direction (shared fix).

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-AFF-04 · Audit columns vanish below `lg`/`xl` without an alternative
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Tablet/Mobile · Admin / Associate / Fellow |

- **Current problem:** Created By is `hidden lg:table-cell`; Created On / Updated By / Updated On are `hidden xl:table-cell` (`:35-58`).
- **Evidence:** Code above.
- **User impact:** On laptops < 1280 px and tablets, change history is unavailable anywhere.
- **Why this priority:** Secondary metadata.
- **Suggested improvement:** Show "Updated {date} by {name}" as a muted second line under the title for `< xl`, or in the edit dialog.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-AFF-05 · Button accessible name differs from its visible text; form errors not linked
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Associate / Fellow |

- **Current problem:** Visible "Add Affiliation" but `aria-label="Create affiliation"` (`:151-155`) — violates label-in-name (WCAG 2.5.3) for voice users. In the dialog the error `<p>` is not referenced by `aria-describedby`/`aria-invalid` (`affiliation-form-dialog.tsx:91-99`).
- **Evidence:** Code above.
- **User impact:** "Click Add affiliation" voice command may fail; screen readers don't announce the error on the field.
- **Why this priority:** Minor a11y.
- **Suggested improvement:** Remove the `aria-label`; use `FormField`/`FormMessage`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ORG-AFF-B1 · Legacy delete modal has no pending state; failure leaves it open with an unhandled rejection
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Click Delete on an affiliation. 2. Double-click "Delete", or confirm while the API returns an error.
- **Expected:** Button disabled while deleting; on error the modal stays open with feedback and no console error.
- **Actual:** `Modal`'s confirm runs `await click?.(id); setIsOpen(false)` with no disabled/pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)); `handleDeleteRow` awaits `mutateAsync` without `try/catch` (`affiliation-view.tsx:115-118`), so a failure throws out of the click handler (unhandled promise rejection) and the modal stays open; double clicks send two DELETEs. The hook toasts the error ([use-affiliations.ts:80-93](../../src/features/organizations/hooks/use-affiliations.ts)).

### MGT-ORG-AFF-B2 · List API errors render as "No data to display"
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Make `useAffiliationsList` fail.
- **Expected:** Error state.
- **Actual:** Neither the page nor the hook (`use-affiliations.ts:27-36`) surfaces the error; `DataTableErrorBoundary` only catches render throws (DS-11).

_Backend observations_ (not investigated, not fixed): none.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | All 6 columns visible at ≥ 1280 px. |
| Tablet 768×1024 | Title + Organizations only (others hidden) — fits; inner `md:min-w-[600px]`. |
| Mobile 390×844 | Header button full width; `TableTop` stacks; 2 data columns + actions fit without scroll. Action icons `size="icon"` (36 px, DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-AFF-01 | No `h1` | `affiliation-view.tsx:143` | Medium | `PageHeader` |
| MGT-ORG-AFF-02 | Generic "Edit"/"Delete" names | `Table.tsx:237-275` | Medium | Include row title |
| MGT-ORG-AFF-03 | Sort button unlabeled | `Thead.tsx:44-51` | Low | `aria-label` |
| MGT-ORG-AFF-05 | Label-in-name mismatch; unlinked errors | `:151-155`; dialog `:97-99` | Low | Remove override; `FormMessage` |
| — | `TableTop` search input has no label | [SearchBar.tsx](../../src/components/dashboard/table/SearchBar.tsx) | Medium | `aria-label` in shared component |

## 7. Redesign recommendations

Not required.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — simple, mostly shared components; generic delete and missing heading.
- **Most important problems:** MGT-ORG-AFF-02, MGT-ORG-AFF-B1, MGT-ORG-AFF-01.
- **Redesign priority:** None.
- **Unverified areas:** Rendered visuals, real data volumes, behaviour of API errors, whether the backend blocks deleting linked affiliations — not browser-tested.
