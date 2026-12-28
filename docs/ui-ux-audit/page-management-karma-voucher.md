# Karma Vouchers

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/karma-voucher` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/karma-voucher/page.tsx) · [karma-voucher-page.tsx](../../src/features/karma-voucher/components/karma-voucher-page.tsx) · [add-voucher-dialog.tsx](../../src/features/karma-voucher/components/add-voucher-dialog.tsx) · [edit-voucher-dialog.tsx](../../src/features/karma-voucher/components/edit-voucher-dialog.tsx) · [use-karma-voucher-logic.ts](../../src/features/karma-voucher/hooks/use-karma-voucher-logic.ts) |
| Purpose | Issue, edit, delete and bulk-import karma vouchers (codes users redeem for karma tied to a task hashtag), and export them as CSV. |
| Roles with access | `FELLOW_MANAGEMENT_ROLES` = Admin, Fellow ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/karma-voucher/page.tsx), [route-access.ts:166-168](../../src/lib/auth/route-access.ts), [roles.ts:113](../../src/lib/auth/roles.ts)). Reached from System & Configurations → "Karma Voucher" ([management-sections.ts:319-326](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + actions, toolbar (search, rows, Export CSV), 7-column table, delete modal, bulk-import dialog, add/edit dialogs. |

## 2. Current UI analysis

- **Overall:** A complete feature with sensible logic: errors are handled in hooks, import results are summarised, and the add flow uses a MUID lookup. The visual layer is weaker: the import dialog is styled for dark mode only, there is no heading, and the Add dialog has a cramped 3-column row and free-text period fields.
- **Layout & hierarchy:** An eyebrow chip "System Management" + `CardTitle` "Karma Vouchers", with "Bulk Import" and "Add Voucher" on the right ([karma-voucher-page.tsx:69-98](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). Then the toolbar and table.
- **Typography & spacing:** `text-2xl sm:text-3xl` in a `div` (DS-03). The import error list is `text-xs` with raw `text-neutral-500` ([karma-voucher-page.tsx:200-205](../../src/features/karma-voucher/components/karma-voucher-page.tsx)).
- **Navigation:** No back link. The eyebrow names "System Management", but the hub is called "System & Configurations".
- **Component consistency:** The import uses a native `<input type="file">` styled with raw `neutral-*` classes instead of a shared dropzone. The column list is declared twice ([117-125](../../src/features/karma-voucher/components/karma-voucher-page.tsx), [134-142](../../src/features/karma-voucher/components/karma-voucher-page.tsx)).
- **Usability:** The Add dialog explains that an email is sent automatically, which is good. Month and Week are free text.

## 3. UI/UX issues (Category A)

### MGT-KV-01 · No `h1`, wrong section eyebrow, singular/plural naming drift
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The eyebrow says "System Management" ([karma-voucher-page.tsx:72-75](../../src/features/karma-voucher/components/karma-voucher-page.tsx)), but the parent hub is "System & Configurations". The title "Karma Vouchers" is a `CardTitle` `div` ([76-78](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). The card and metadata say "Karma Voucher" ([page.tsx:7](../../src/app/(dashboard)/dashboard/management/karma-voucher/page.tsx)). There is no back link.
- **Evidence:** See the cited lines (DS-03).
- **User impact:** Wayfinding is inconsistent, and there is no page heading for assistive technology.
- **Why this priority:** Visible inconsistency.
- **Suggested improvement:** `PageHeader title="Karma vouchers" description="Issue one-time karma codes for tasks."` plus a breadcrumb `Management › System › Karma vouchers`. Rename the card to the plural.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-KV-02 · Bulk-import dialog is hard-coded for dark mode and the file input is unlabelled
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Fellow |

- **Current problem:** The dropzone uses `border-neutral-700`, `text-neutral-400`, and a file button with `file:bg-neutral-800 file:text-white` ([karma-voucher-page.tsx:172-180](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). The muted error MUID is `text-neutral-500` ([202](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). The "Upload XLSX file" text is a `<p>`, not a `<label>`.
- **Evidence:** See the cited lines (DS-08).
- **User impact:** In light theme a dark-grey box with a black button sits on a white dialog. Screen readers announce "file upload, button" with no purpose.
- **Why this priority:** A visible theme break and an unlabelled input on a primary flow.
- **Suggested improvement:** Use tokens (`border-border`, `text-muted-foreground`, `file:bg-secondary file:text-secondary-foreground`). Wrap the area in `<label htmlFor="voucher-file">` with the text "Choose an .xlsx file or drag it here". Show the chosen file name and size.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-KV-03 · Add dialog: cramped 3-column row and free-text Month/Week
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Mobile · Admin, Fellow |

- **Current problem:** Karma, Month and Week sit in `grid grid-cols-3 gap-4` with no breakpoint ([add-voucher-dialog.tsx:122-153](../../src/features/karma-voucher/components/add-voucher-dialog.tsx)). Month ("e.g. August") and Week ("e.g. W3") are free-text `Input`s ([133-148](../../src/features/karma-voucher/components/add-voucher-dialog.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** On a 390 px dialog each field is about 95 px wide, and the error text wraps badly. Free text leads to "Aug", "august" and "08" in the data, which breaks reporting.
- **Why this priority:** Mobile layout friction and data-quality risk on the main form.
- **Suggested improvement:** Use `grid-cols-1 sm:grid-cols-3`. Make Month a `Select` (January–December) and Week a `Select` (W1–W5), or use one "Period" month picker that derives both.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-KV-04 · "User" label not associated with the MUID search
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · screen-reader users |

- **Current problem:** `<Label>User</Label>` has no `htmlFor`, and `MuidSearchInput` receives no `id` or `aria-label` ([add-voucher-dialog.tsx:87-104](../../src/features/karma-voucher/components/add-voucher-dialog.tsx)). The error is a plain `<p>` that isn't linked through `aria-describedby` ([105-107](../../src/features/karma-voucher/components/add-voucher-dialog.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** The first and required field is announced only by its placeholder.
- **Why this priority:** Accessibility gap on a primary input. Medium, because a visible label exists next to it.
- **Suggested improvement:** Pass `id="voucher-user"` to `MuidSearchInput` (forward it to the input) and set `htmlFor="voucher-user"`. Link the error with `aria-describedby`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-KV-05 · "Claimed" shown as Yes/No text; no claimed filter
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Fellow |

- **Current problem:** The boolean `claimed` falls through to the table's generic formatter, which renders "Yes"/"No" ([karma-voucher-page.tsx:121](../../src/features/karma-voucher/components/karma-voucher-page.tsx), [Table.tsx:54](../../src/components/dashboard/table/Table.tsx)). The toolbar has no Claimed/Unclaimed filter.
- **Evidence:** See the cited lines.
- **User impact:** Admins can't quickly find unclaimed vouchers to chase or revoke.
- **Why this priority:** Readability and workflow, low impact.
- **Suggested improvement:** Render a chip (`Claimed` with a check, `Unclaimed` muted) and add a status `Select` to the toolbar.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

### MGT-KV-06 · Delete confirmation omits the voucher and its state
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Fellow |

- **Current problem:** "Are you sure you want to delete this karma voucher?" ([karma-voucher-page.tsx:129-131](../../src/features/karma-voucher/components/karma-voucher-page.tsx)) names neither the code nor the user, and doesn't warn when the voucher is already claimed. The shared `Modal` has no pending state ([Modal.tsx:46-56](../../src/components/dashboard/table/Modal.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins may delete the wrong voucher, or a claimed one, without realising.
- **Why this priority:** A destructive action with weak confirmation, but it is reversible by re-issuing.
- **Suggested improvement:** `ConfirmDialog title={`Delete voucher ${code}?`} description={claimed ? "Already claimed by X — deleting will not remove awarded karma." : "Issued to X."}`.

_No screenshot: page requires the Admin or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found. Import, delete and export errors are caught and toasted by the hooks ([use-karma-voucher-logic.ts:101-131](../../src/features/karma-voucher/hooks/use-karma-voucher-logic.ts)).

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 9 columns (Sl.no + 7 + actions) fit. |
| Tablet 768×1024 | The header buttons sit beside the title. The table scrolls (DS-14). |
| Mobile 390×844 | The header action row `flex gap-2` doesn't wrap ([karma-voucher-page.tsx:80](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). Two `h-10` buttons of about 150 px each fit only just. The Add dialog's 3-column row is cramped (MGT-KV-03). The import footer `flex justify-between` holds three buttons and may overflow ([213-235](../../src/features/karma-voucher/components/karma-voucher-page.tsx)). |

Recommended: add `flex-wrap` to the header and the import footer, and use `grid-cols-1 sm:grid-cols-3` in Add.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-KV-02 | Unlabelled file input | [karma-voucher-page.tsx:174-180](../../src/features/karma-voucher/components/karma-voucher-page.tsx) | Medium | `<label>` + tokens |
| MGT-KV-04 | "User" label not bound | [add-voucher-dialog.tsx:87-104](../../src/features/karma-voucher/components/add-voucher-dialog.tsx) | Medium | `id`/`htmlFor` |
| — | Field errors not linked with `aria-describedby` | [add-voucher-dialog.tsx:116-119](../../src/features/karma-voucher/components/add-voucher-dialog.tsx) | Low | Use `FormField`/`FormMessage` |
| — | Row edit/delete icons labelled only "Edit"/"Delete" | [Table.tsx:238-276](../../src/components/dashboard/table/Table.tsx) | Low | Row-specific labels |

## 7. Redesign recommendations

Not required. Fix the token usage in the import dialog, the form layout, and the header.

## 8. Final page assessment

- **Overall quality:** 3/5 — the logic is solid, but the import dialog is visually broken in light mode and the forms have some rough edges.
- **Most important problems:** MGT-KV-02, MGT-KV-03, MGT-KV-01, MGT-KV-04.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals (especially the light theme of the import dialog), real voucher volumes, the import template format, and the behaviour of API errors on the list query (it falls back to "No data to display", DS-11). Nothing was browser-tested.
