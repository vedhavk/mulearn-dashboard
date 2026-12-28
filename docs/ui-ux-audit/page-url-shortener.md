# URL Shortener

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/url-shortener` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/url-shortener/page.tsx) · [url-shortener-view.tsx](../../src/features/url-shortener/components/url-shortener-view.tsx) · [url-shortener-form-modal.tsx](../../src/features/url-shortener/components/url-shortener-form-modal.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Modal.tsx](../../src/components/dashboard/table/Modal.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx) |
| Purpose | Create, list, search, edit, copy and delete `mulearn.org/r/<alias>` short links, and open per-link analytics. |
| Roles with access | `MANAGEMENT_ROLES` = Admins, Associate, Fellow ([route-access.ts:236-238](../../src/lib/auth/route-access.ts), [roles.ts:115-119](../../src/lib/auth/roles.ts)). Sidebar item **"Url Shortner"** ([nav-config.ts:583-590](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header (chip, title, Create button), TableTop (search, per-page), 7-column table with 4 icon row actions, pagination, delete confirm modal, create/edit dialog. |

## 2. Current UI analysis

- **Overall:** A functional CRUD table with a well-built create/edit dialog (labelled fields, inline errors, pending state). The weak points are the page header (no real h1, nav label typo), a wide 7-column table, and the shared Modal/Table row actions.
- **Layout & hierarchy:** The title "URL Shortener" is a `CardTitle`, which renders a `<div>` (url-shortener-view.tsx:119-121; card.tsx:31-37). **The page has no h1.** A decorative "URL Management" pill sits above it (:115-118).
- **Typography & spacing:** `space-y-6` with a transparent Card wrapper (`border-0 bg-transparent shadow-none`, :111). The Card adds nothing but markup.
- **Navigation:** Sidebar "Url Shortner" vs tab title "URL Shortener" (page.tsx:5) vs visible title "URL Shortener" (DS-10).
- **Component consistency:** Uses the shared `Table`'s built-in analytics, copy, edit and delete icons and the legacy table `Modal` for delete, not `ConfirmDialog` or the `customActionRender` + per-row `aria-label` pattern used on Manage IG (manage-ig-table.tsx:246-272).
- **Usability:** The primary action is clear. The table is search-first. A row click does nothing. Users must find the small TrendingUp icon to open analytics.

## 3. UI/UX issues (Category A)

### URL-01 · Sidebar label typo "Url Shortner", and the page has no h1
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** The nav item title is `"Url Shortner"` (nav-config.ts:584), misspelled and wrongly cased. On the page, the title is a `CardTitle` `<div>` (url-shortener-view.tsx:119), so the document has no `h1`. A decorative "URL Management" chip (:115-118) adds a third name.
- **Evidence:** DS-10 (typo), DS-03 (heading structure).
- **User impact:** Looks careless in the main nav. Screen-reader users have no page heading. Search for "shortener" in any future command palette fails.
- **Why this priority:** A visible naming inconsistency between the nav label and the page title.
- **Suggested improvement:** Rename the nav item to "URL Shortener". Replace the Card/CardHeader with `<PageHeader title="URL Shortener" description="Create and manage mulearn.org/r/ short links." actions={<Button>Create link</Button>} />` and drop the chip.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-02 · Row actions are four unlabelled-per-row icons, and analytics is hidden among them
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** The shared `Table` renders ghost icon buttons with generic labels "View analytics", "Copy", "Edit", "Delete" (Table.tsx:213-277). Every row's buttons sound identical to a screen reader. Rows are not clickable (no `onRowClick`), so analytics, arguably the most common action after copy, is a 32px TrendingUp icon.
- **Evidence:** `analytics`, `onCopyClick`, `onEditClick`, `onDeleteClick` props (url-shortener-view.tsx:157-165).
- **User impact:** Keyboard and screen-reader users can't tell which link a button affects. Sighted users must learn four icons. Touch targets are below 44px (DS-09).
- **Why this priority:** Friction and a11y in the core list workflow.
- **Suggested improvement:** Use `customActionRender`: an inline "Copy" button with text, plus a `⋯` `DropdownMenu` (`aria-label="Actions for {title}"`) containing Analytics, Edit and Delete. Make the Title cell a link to `/dashboard/url-shortener/{id}/analytics`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-03 · The 7-column table has no mobile layout, and long URLs stretch rows
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · Associate |

- **Current problem:** Sl.No + Title, Short URL, Long URL, Created By, Updated By, Created On, Updated On + a 4-button action column (url-shortener-view.tsx:21-29). Cells use `break-words` (Table.tsx:184), so a long destination URL wraps into a tall column. The only mobile handling is `overflow-x-auto` with hidden scrollbars (Table.tsx:150, DS-01, DS-14).
- **Evidence:** See lines.
- **User impact:** On a laptop the table is already wide. On mobile, the actions are far off-screen to the right with no visible scrollbar.
- **Why this priority:** Readability and workflow friction, serious on mobile.
- **Suggested improvement:** Cut the desktop columns to Title (with short URL under it in mono), Destination (truncated with `title` tooltip), Clicks (if the API provides it), Updated (relative date) and Actions. Move Created By/On and Updated By into the analytics page. Below `md`, render two-line rows: title + copy button, then `mulearn.org/r/alias → destination`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-04 · Delete confirmation is generic, and the copy can't be undone
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** The confirm modal heading is "Delete" and the body is "Are you sure you want to delete this short URL?" (url-shortener-view.tsx:166-168). It doesn't name the link, and doesn't warn that any shared or printed `mulearn.org/r/alias` will stop working. The legacy `Modal` (Modal.tsx:31-59) is used instead of `ConfirmDialog`.
- **Evidence:** See lines.
- **User impact:** Easy to delete the wrong row, and the users who hold the shared link lose it.
- **Why this priority:** A destructive action without enough context.
- **Suggested improvement:** `ConfirmDialog` with title `Delete "{title}"?` and description "mulearn.org/r/{alias} will stop redirecting immediately. This can't be undone.", `variant="destructive"`, `confirmLabel="Delete link"`, and `isPending`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-05 · Copy gives no fallback and builds the link from a hard-coded domain
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Associate |

- **Current problem:** `navigator.clipboard.writeText(fullUrl); toast.success(...)` (url-shortener-view.tsx:98-102) runs without `await` or catch, so "copied" is shown even when the clipboard is denied. The domain `https://mulearn.org/r/` is hard-coded here, in the form prefix (url-shortener-form-modal.tsx:158) and in the analytics page.
- **Evidence:** Compare the analytics page's `CopyBtn`, which does await and catch (analytics-view.tsx:87-95).
- **User impact:** A false "copied" message, and the user pastes something stale.
- **Why this priority:** An edge case, and cosmetic in effect.
- **Suggested improvement:** Reuse the analytics page's `CopyBtn` (await, error toast, check-mark feedback) and move the base URL to one constant or env var.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-06 · No error state for the list
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** Only `data` and `isLoading` are read from `useShortUrlsList` (url-shortener-view.tsx:42). On failure the table shows "No data to display" (Table.tsx:305-309). There is no `DataTableErrorBoundary` (Manage IG uses one, manage-ig-table.tsx:233).
- **Evidence:** DS-11.
- **User impact:** "You have no links" when the API is down.
- **Why this priority:** A misleading state on the main list.
- **Suggested improvement:** If `isError`, render `InlineErrorFallback` with `refetch`. For the true empty state, show `StateDisplay` with a "Create your first link" button.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-07 · Per-page options [5…100] and a decorative header wrapper
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Associate |

- **Current problem:** `perPageOptions={[5, 10, 20, 50, 100]}` (url-shortener-view.tsx:141) differs from the other tables (10/20/50 on Zonal and District, 10/25/50 on Manage IG). There are ad-hoc max-width overrides on the search bar (:146-148) and a transparent `Card` wrapper (:111).
- **Evidence:** See lines. DS-14.
- **User impact:** Small inconsistencies between admin tables.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Standardise per-page to `[10, 20, 50]` across `TableTop` users and drop the className overrides.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### URL-B1 · Delete confirm button has no pending state (double delete possible)
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Click Delete on a row. 2. In the modal, click "Delete" twice quickly, or once on a slow network.
- **Expected:** The button disables while the request runs, and the modal closes after success.
- **Actual:** The shared `Modal` confirm button is never disabled. It awaits `click(id)` and only then closes (Modal.tsx:46-55), so each extra click sends another delete. If the first request fails, the modal still closes (the `setIsOpen(false)` runs after the swallowed error, url-shortener-view.tsx:78-83). This affects every page that uses `Table`'s `onDeleteClick`/`onVerifyClick`.

### URL-B2 · "Short URL copied" shown even when the copy fails
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Use a browser or iframe without clipboard permission, or plain http. 2. Click Copy.
- **Expected:** An error message.
- **Actual:** `writeText` isn't awaited, so the success toast fires anyway (url-shortener-view.tsx:100-101). The promise rejection is unhandled.

_Backend observations_ (not investigated, not fixed): `totalCount` falls back between `pagination.total` and `pagination.count` (url-shortener-view.tsx:51), which suggests the response shape isn't consistent.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 7 data columns + Sl.No + actions. Long URLs wrap into tall rows (URL-03). |
| Tablet 768×1024 | Horizontal scroll with hidden scrollbar (DS-01). The header row is `flex items-end justify-between` (url-shortener-view.tsx:113), so title and button stay side by side. Fine. |
| Mobile 390×844 | The header doesn't wrap (`flex` without `flex-wrap`, :113). "Create New URL" plus the title at `text-2xl` fit tightly at 390px. The table has to be scrolled sideways to reach the actions. The dialog is fine (`sm:` widths in the form modal). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| URL-01 | No h1 (title is a `div`) | url-shortener-view.tsx:119, card.tsx:31 | Medium | `PageHeader` |
| URL-02 | Identical per-row action labels ("Edit", "Delete"…) | Table.tsx:221-275 | Medium | `aria-label="Edit {title}"` |
| URL-A1 | Sort buttons unlabelled | Thead.tsx:43-51 | Medium | See ZONAL-04 |
| URL-A2 | The create/edit dialog is good: `Label htmlFor`, inline errors, `isPending` | url-shortener-form-modal.tsx:111-200 | — | Keep as the reference pattern; add `aria-describedby` linking errors to inputs |
| — | Touch targets (DS-09), hidden scrollbars (DS-01) | | Low | |

## 7. Redesign recommendations

No major redesign. Simplify the table (URL-03) and adopt `PageHeader` + `ConfirmDialog` + per-row action menu (URL-01, 02, 04).

```text
┌ PageHeader: URL Shortener ───────────────────── [+ Create link] ┐
│ Create and manage mulearn.org/r/ short links.                   │
└─────────────────────────────────────────────────────────────────┘
[Search links…]                                        [20 ▾]
┌ Title / short link ─────────┬ Destination ──────┬ Updated ┬────┐
│ Hackathon form              │ forms.gle/abc…    │ 2d ago  │[⧉]⋯│
│ mulearn.org/r/hack25        │                   │         │    │
└─────────────────────────────┴───────────────────┴─────────┴────┘
Mobile: card rows → title + [Copy] / alias → destination / ⋯
```

## 8. Final page assessment

- **Overall quality:** 3/5. A solid dialog and a workable table. It loses points for the nav typo, missing h1, generic delete confirmation and the wide table.
- **Most important problems:** URL-01, URL-02, URL-03, URL-B1.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real data volumes (URL lengths, number of links); how the page behaves when the API errors; whether search covers long URLs.
