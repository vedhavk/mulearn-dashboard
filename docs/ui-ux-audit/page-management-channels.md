# Channels

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/channels` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/channels/page.tsx) · [channel-page.tsx](../../src/features/channels/components/channel-page.tsx) · shared table: [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) |
| Purpose | CRUD list of Discord channels (name + Discord channel ID) known to the platform. |
| Roles with access | `MANAGEMENT_ROLES` = Admin, Associate, Fellow ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/channels/page.tsx), [route-access.ts:193-195](../../src/lib/auth/route-access.ts), [roles.ts:115-119](../../src/lib/auth/roles.ts)). Reached from the Community Settings card "Channels" ([management-sections.ts:292-299](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header card, toolbar (search, rows per page), table, row actions, Create / Edit / Delete dialogs. |

## 2. Current UI analysis

- **Overall:** A plain, functional CRUD table. The weak points are the form dialogs: the labels aren't connected to their inputs, validation is toast-only, and the edit form drops the Discord ID the user typed (see B1).
- **Layout & hierarchy:** The page is wrapped in a `Card`. The title is a `CardTitle` (a `div`) with the "Create Channel" button on the right ([channel-page.tsx:196-207](../../src/features/channels/components/channel-page.tsx)). There is no `h1` and no back link to Community Settings.
- **Typography & spacing:** Title `text-2xl sm:text-3xl`, which differs from `PageHeader` (DS-03). The table uses `text-sm md:text-base` ([Table.tsx:152](../../src/components/dashboard/table/Table.tsx)).
- **Navigation:** None back to the parent hub. The page title "Channels" matches the card.
- **Component consistency:** Delete uses a hand-built `Dialog` ([channel-page.tsx:259-296](../../src/features/channels/components/channel-page.tsx)) instead of the project's `ConfirmDialog`. Row actions are text buttons, while other management tables use icon buttons.
- **Usability:** It isn't explained what "Discord ID" means (channel ID, role ID, server ID?) or how to find it.

## 3. UI/UX issues (Category A)

### MGT-CHAN-01 · Form labels are not associated with their inputs
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The labels use `htmlFor="create-channel"`, `"add-channel"` and `"edit-channel"` (twice), but none of the `Input`s has an `id` ([channel-page.tsx:305-335](../../src/features/channels/components/channel-page.tsx), [359-390](../../src/features/channels/components/channel-page.tsx)).
- **Evidence:** No `id=` prop on any of the four inputs.
- **User impact:** Screen readers announce only the placeholder ("e.g. announcements"). Clicking a label doesn't focus its field.
- **Why this priority:** The primary inputs of the page's only forms have no programmatic label.
- **Suggested improvement:** Move both dialogs to `Form` + `FormField` + `FormLabel` + `FormControl` + `FormMessage`, which wires `id` and `aria-describedby` automatically. Use unique ids (`channel-name`, `channel-discord-id`).

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CHAN-02 · Validation only through toasts; no required markers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** Empty fields trigger `toast.error("Name and Discord ID are required.")` ([channel-page.tsx:105-107](../../src/features/channels/components/channel-page.tsx), [136-138](../../src/features/channels/components/channel-page.tsx)). No field is marked required, and the Discord ID isn't checked to be numeric.
- **Evidence:** See the cited lines (DS-15).
- **User impact:** The error appears away from the field and disappears on its own. Non-numeric IDs reach the API.
- **Why this priority:** Form friction on the page's main task.
- **Suggested improvement:** Use a zod schema `{ name: z.string().trim().min(1), discord_id: z.string().regex(/^\d{17,20}$/, "Discord IDs are 17–20 digits") }` with inline `FormMessage`, and add a `*` to both labels.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CHAN-03 · "Discord ID" unexplained and editable although it is the record key
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The field has only the placeholder "e.g. 1234567890" ([channel-page.tsx:326-327](../../src/features/channels/components/channel-page.tsx)). In Edit it looks editable, but the update URL is built from it ([channels.api.ts:64-69](../../src/features/channels/api/channels.api.ts)) and the submitted value is replaced (B1).
- **Evidence:** See the cited lines.
- **User impact:** Admins don't know which Discord ID to paste. In Edit they believe they changed it, but they didn't.
- **Why this priority:** A confusing workflow on the main form.
- **Suggested improvement:** Add helper text: "Right-click the channel in Discord → Copy Channel ID (Developer Mode required)." In Edit, show the Discord ID read-only (`disabled` + copy button), or make it properly editable once B1 is fixed.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CHAN-04 · API errors look like an empty list
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** Only `data` and `isLoading` are read from `useChannel` ([channel-page.tsx:61-66](../../src/features/channels/components/channel-page.tsx)). The shared table then shows "No data to display" ([Table.tsx:303-307](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** `isError` and `refetch` are not used (DS-11).
- **User impact:** Admins think there are no channels and may re-create them.
- **Why this priority:** Misleading state on a data page.
- **Suggested improvement:** `if (isError) return <QueryErrorState onRetry={refetch} />` (the component exists in `src/components/ui/query-error-state.tsx`). For the empty state, use `StateDisplay` with a "Create Channel" action.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CHAN-05 · No page heading or way back to Community Settings
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The title is `CardTitle` (a `div`) ([channel-page.tsx:198-200](../../src/features/channels/components/channel-page.tsx)). There is no `h1`, no breadcrumb and no "Back to Community Settings" link, unlike the sub-hubs ([community/page.tsx:30-36](../../src/app/(dashboard)/dashboard/management/community/page.tsx)).
- **Evidence:** See the cited lines (DS-03).
- **User impact:** Screen readers find no page heading. Admins must use the browser back button or the sidebar to reach the hub.
- **Why this priority:** Navigation friction.
- **Suggested improvement:** Render `<PageHeader title="Channels" description="Discord channels the bot can post to." action={<Button>Create Channel</Button>} />` above the table. Add a breadcrumb `Management › Community › Channels`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-CHAN-06 · Row actions are two full-width text buttons per row
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Mobile · Admin, Associate, Fellow |

- **Current problem:** Each row shows `Edit` (outline) and `Delete` (destructive) buttons ([channel-page.tsx:171-188](../../src/features/channels/components/channel-page.tsx)). The destructive variant is affected by DS-06. A red button on every row is visually loud.
- **Evidence:** See the cited lines.
- **User impact:** A noisy table, and Delete sits next to Edit where it is easy to hit by mistake.
- **Why this priority:** Cosmetic, plus a small mis-tap risk.
- **Suggested improvement:** Replace both with one `⋯` `DropdownMenu` (`aria-label="Actions for {name}"`) that contains Edit and a red "Delete…" item, as other admin tables do with `RowActionButton`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-CHAN-B1 · Editing a channel discards the Discord ID typed by the user
- **Status:** Source-verified (frontend); effect on stored data needs further verification · **Priority:** High
- **Steps to reproduce:** 1. Click Edit on a channel. 2. Change the Discord ID (and/or name). 3. Click Save Changes.
- **Expected:** The new Discord ID is sent and saved.
- **Actual:** `handleEditSubmit` sends `{ ...editForm, discord_id: editId }` ([channel-page.tsx:140-141](../../src/features/channels/components/channel-page.tsx)), where `editId` is the row's internal `id` ([channel-page.tsx:128](../../src/features/channels/components/channel-page.tsx)). `updateChannels` uses `data.discord_id` both as the URL key and in the body ([channels.api.ts:64-69](../../src/features/channels/api/channels.api.ts)). The edited Discord ID is always dropped. If the backend stores the body field, the channel's Discord ID is overwritten with the internal id.
- **Fix:** Pass the row id separately, e.g. `updateChannels({ id: editId, data: editForm })` → `endpoints.channels.update(id)`.

_Backend observations_ (not investigated, not fixed): whether the backend's update endpoint keys on internal id or Discord ID could not be checked.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 6 columns (Sl.no + 4 + Action) fit comfortably. |
| Tablet 768×1024 | Fits. The header button sits inline from `sm`. |
| Mobile 390×844 | Header stacks and "Create Channel" goes full width ([channel-page.tsx:197-203](../../src/features/channels/components/channel-page.tsx)), which is good. The table scrolls horizontally with no visible scrollbar (DS-01, DS-14). Only the custom indicator bar hints at overflow ([Table.tsx:289-301](../../src/components/dashboard/table/Table.tsx)). The dialogs are `w-[95vw]` and stack their buttons, which is good. |

Recommended: below `md`, render each channel as a two-line row (name bold + Discord ID mono on line 1; "Created by X · date" muted on line 2) with the `⋯` menu on the right.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-CHAN-01 | Labels not bound to inputs | [channel-page.tsx:305-390](../../src/features/channels/components/channel-page.tsx) | High | `FormLabel`/`FormControl`, unique ids |
| — | Sort buttons are icon-only with no name or `aria-sort` | [Thead.tsx:44-52](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label="Sort by {Label}"`, `aria-sort` on `th` |
| — | Search input is placeholder-only | [SearchBar.tsx:76-86](../../src/components/dashboard/table/SearchBar.tsx) | Medium | `aria-label={placeholder}` |
| — | "Rows per page" text not linked to its Select | [TableTop.tsx:109-117](../../src/components/dashboard/table/TableTop.tsx) | Low | `aria-label="Rows per page"` on `SelectTrigger` |
| MGT-CHAN-02 | Errors only in toasts | [channel-page.tsx:105-107](../../src/features/channels/components/channel-page.tsx) | Medium | Inline `FormMessage` |

## 7. Redesign recommendations

Not required. Fix B1, move the dialogs to `Form`, and add `PageHeader` and an error state.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — a simple, usable table, but the edit flow is broken and the forms aren't accessible.
- **Most important problems:** MGT-CHAN-B1, MGT-CHAN-01, MGT-CHAN-02, MGT-CHAN-04.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes, the backend semantics of the update endpoint (B1's real impact), and the behaviour of API errors on create/delete. Nothing was browser-tested.
