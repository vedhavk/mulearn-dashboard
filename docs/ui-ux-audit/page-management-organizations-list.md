# Organizations List

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations/list` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/list/page.tsx) · [organizations-view.tsx](../../src/features/organizations/components/organizations-view.tsx) · [Table.tsx](../../src/components/dashboard/table/Table.tsx) / [Modal.tsx](../../src/components/dashboard/table/Modal.tsx) · [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) / [SearchBar.tsx](../../src/components/dashboard/table/SearchBar.tsx) |
| Purpose | Browse, create, edit, delete and export organizations by type (College, Company, Community, School). |
| Roles with access | Admins ([route-access.ts:148-149](../../src/lib/auth/route-access.ts); `requireRole(ADMIN_ROLES)` in `page.tsx:13`). Card "Manage Organizations" in Organization Hub ([management-sections.ts:225-231](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header (eyebrow, title, Export CSV, Add {type}), type tabs, `TableTop`, table with edit/delete, delete modal, create/edit dialog with cascading location selects. |

## 2. Current UI analysis

- **Overall:** Reasonable list with per-type columns and a react-hook-form dialog, but the type tabs lack semantics, the search box gets out of sync with the data on tab change, and the location form doesn't cascade properly.
- **Layout & hierarchy:** Eyebrow "Management" → title → description; actions right; underline type tabs; toolbar; table.
- **Typography & spacing:** `CardTitle` (`div`) `text-2xl sm:text-3xl` — no `h1` (DS-03).
- **Navigation:** No back link to Organization Hub; active type not in URL.
- **Component consistency:** Underline tabs here are the origin of Role Verification's tablist, but without its ARIA; delete uses the legacy `Table` modal rather than `ConfirmDialog`.
- **Usability:** "Add College/Company…" label follows the active tab — nice touch.

## 3. UI/UX issues (Category A)

### MGT-ORG-LIST-01 · No `h1`, decorative eyebrow, no back link
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Title "Organizations" is a `CardTitle` `div` (`organizations-view.tsx:253-255`) under an eyebrow pill "Management" (`:249-252`); no route back to the hub; page metadata says "Organizations List" and the hub card says "Manage Organizations".
- **Evidence:** Code above.
- **User impact:** No page heading for assistive tech; three names for one page.
- **Why this priority:** Heading structure + navigation.
- **Suggested improvement:** `PageHeader title="Organizations"` with breadcrumb; one name across hub card, metadata and heading.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-LIST-02 · Type tabs are plain buttons with no selected state for assistive tech
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Tabs are `<button>`s with colour/underline only (`:280-303`) — no `role="tab"`, `aria-selected`, or `aria-pressed`; container uses `no-scrollbar` (DS-01). Role Verification copied this strip and added partial ARIA ([role-verification-client.tsx:40-62](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx)). State is local (`:177`), so reload always returns to College.
- **Evidence:** Code above.
- **User impact:** Screen readers can't tell which type is shown; links can't target a type.
- **Why this priority:** Missing state on primary navigation of the page.
- **Suggested improvement:** shadcn `Tabs` styled as underline tabs, `value` bound to `?type=`; share the component with Role Verification.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-LIST-03 · Generic, unnamed row actions and delete confirmation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Legacy `Table` icon buttons labelled "Edit"/"Delete" ([Table.tsx:237-275](../../src/components/dashboard/table/Table.tsx)); confirmation "Are you sure you want to delete this college? This action cannot be undone." (`organizations-view.tsx:333-335`) without the org's name/code or member count.
- **Evidence:** Code above.
- **User impact:** Deleting an organization (with all its member links) without seeing which one.
- **Why this priority:** Destructive-action clarity.
- **Suggested improvement:** `ConfirmDialog variant="destructive" title="Delete {title} ({code})?"`, mention linked members if available and suggest Transfer instead; `aria-label="Delete {title}"`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-LIST-04 · Location fields don't cascade; required fields unmarked; Submit disabled without reason
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** States load independently of the chosen country (`useStatesDropdown(open)`, `:444-445`); District is enabled with an empty list until a State is chosen (`:695-698`); none of Name/Code/Country/State/District shows a required marker; errors are plain `<p>`s without `aria-describedby` (`:566-568`, `:579-581`, `:641-645`, `:683-685`, `:722-726`); Submit is disabled while any dropdown loads (`:537-541`, `:778`) with no explanation; `DialogContent aria-describedby={undefined}` (`:546`).
- **Evidence:** Code above.
- **User impact:** Admins can pick a state from another country, open an empty district list, and face a disabled button without knowing why.
- **Why this priority:** Form friction on the page's create/edit workflow.
- **Suggested improvement:** Load states by country and reset state/district on country change; `disabled={!selectedState}` on District with placeholder "Select a state first"; `*` on required labels; `FormField`/`FormMessage`; show "Loading options…" next to the disabled Submit.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-LIST-05 · Affiliation can't be cleared once set
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Affiliation `Select` lists only affiliations (`:737-763`) with no "None" option, though the schema allows `null` (`:414`).
- **Evidence:** Code above.
- **User impact:** A wrongly affiliated college can't be un-affiliated from the UI.
- **Why this priority:** Edge case.
- **Suggested improvement:** Add a "No affiliation" item mapping to `null`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-LIST-06 · Sort can't be reset; "Export CSV" scope unclear; rows options differ from siblings
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Sort toggles `col` ↔ `-col` only (`:213-216`) with an unlabeled icon button and no direction indicator (`Thead.tsx:44-51`); Export CSV exports only the active type (`useOrgsCsvDownload(activeTab)`, `:202`) but is labelled generically (`:261-269`); rows-per-page offers 5/10/20/50/100 with default 20 (`:179`, `:311`) vs 10/25/50/100 elsewhere.
- **Evidence:** Code above.
- **User impact:** Minor confusion; inconsistent controls across Management.
- **Why this priority:** Cosmetic/minor.
- **Suggested improvement:** `nextSortState`; label "Export {type}s CSV"; standard rows options.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ORG-LIST-B1 · Switching type clears the search filter but the search box still shows the old text
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. On College, search "engineering". 2. Click the Company tab.
- **Expected:** Either the search persists (box and results agree) or the box is cleared.
- **Actual:** The tab handler calls `setSearch("")` (`organizations-view.tsx:287-292`), but `SearchBar` keeps its own `search` state ([SearchBar.tsx:28-38](../../src/components/dashboard/table/SearchBar.tsx)), so the box still reads "engineering" while results are unfiltered.
- Fix: keep the search across tabs (don't reset), or make `SearchBar` controlled / remount it with `key={activeTab}`.

### MGT-ORG-LIST-B2 · Delete modal has no pending state; API failure leaves an unhandled rejection
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Delete an organization; double-click Delete or confirm while the API fails.
- **Expected:** Disabled button while pending; graceful error.
- **Actual:** Same as MGT-ORG-AFF-B1: `Modal` awaits the click without pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)); `handleDeleteRow` awaits `mutateAsync` with no `try/catch` (`:218-222`).

### MGT-ORG-LIST-B3 · List API errors render as "No data to display"
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Make `useOrgsList` fail.
- **Expected:** Error state.
- **Actual:** No error surfaced by page or hook ([use-organizations.ts:37-49](../../src/features/organizations/hooks/use-organizations.ts)) (DS-11).

_Backend observations_ (not investigated, not fixed): some rows carry only location names and not `*_uuid`s, so the edit form matches by label (`:451-518`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | College: 5 columns + actions with `min-w` widths (~790 px) fit. |
| Tablet 768×1024 | Company tab: 6 columns ≈ 900 px → horizontal scroll inside `overflow-x-auto` + `min-w-[600px]` + `Table`'s own scroller (`:322-323`) — nested scrollers with hidden scrollbars (DS-01, DS-14). |
| Mobile 390×844 | Header buttons wrap; tabs scroll with no affordance; table scroll only; dialog `w-[95vw] max-h-[90vh] overflow-y-auto` — OK, but `overflow-visible` and `overflow-y-auto` are both set on `DialogContent` (`:547`). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-LIST-01 | No `h1` | `organizations-view.tsx:253` | Medium | `PageHeader` |
| MGT-ORG-LIST-02 | Tabs without state semantics | `:280-303` | Medium | shadcn `Tabs` |
| MGT-ORG-LIST-03 | Generic action names | `Table.tsx:237-275` | Medium | Row-specific labels |
| MGT-ORG-LIST-04 | Errors not linked; no required markers | `:566-726` | Medium | `FormMessage`, `*` |
| — | Search input unlabeled (shared) | `SearchBar.tsx` | Medium | `aria-label` |

## 7. Redesign recommendations

Not required.

## 8. Final page assessment

- **Overall quality:** 3/5 — solid foundation; tab semantics, form cascade and the search desync need fixing.
- **Most important problems:** MGT-ORG-LIST-B1, MGT-ORG-LIST-04, MGT-ORG-LIST-02, MGT-ORG-LIST-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes (number of colleges per page), behaviour of API errors, whether states are country-specific in the API — not browser-tested.
