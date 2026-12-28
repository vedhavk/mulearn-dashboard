# Weekly Twitches (manage)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/weekly-twitches` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/weekly-twitches/page.tsx) · [weekly-twitches-view.tsx](../../src/features/weekly-twitches/components/weekly-twitches-view.tsx) · tabs [office-hours-tab.tsx](../../src/features/weekly-twitches/components/office-hours-tab.tsx), [campus-content-tab.tsx](../../src/features/weekly-twitches/components/campus-content-tab.tsx), [gys-tab.tsx](../../src/features/weekly-twitches/components/gys-tab.tsx) · forms [office-hours-form.tsx](../../src/features/weekly-twitches/components/office-hours-form.tsx), [campus-content-form.tsx](../../src/features/weekly-twitches/components/campus-content-form.tsx), [gys-form.tsx](../../src/features/weekly-twitches/components/gys-form.tsx) · detail dialogs `*-detail-dialog.tsx` |
| Purpose | Create, edit, view and soft-delete the four Weekly Twitches content streams: Office Hours, Salt Mango Tree, Inspiration Station Radio and Grab Your Superpowers. |
| Roles with access | Route: Admin, Associate, IG Lead, Zonal Campus Lead, District Campus Lead ([route-access.ts:225-233](../../src/lib/auth/route-access.ts); same list in [page.tsx:15-20](../../src/app/(dashboard)/dashboard/management/weekly-twitches/page.tsx)). Sidebar item "Weekly Twitches" in the Management › Platform group: declared `roles: ASSOCIATE_MANAGEMENT_ROLES` plus a `dynamicCheck` that re-adds IG Lead / Zonal / District ([nav-config.ts:600-614](../../src/lib/nav-config.ts)). It works only because `use-filtered-nav.ts:106-112` falls back to `dynamicCheck` when the static roles fail. Neither list matches dynamic `"<IG> IGLead"` roles. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, tab switcher (desktop tabs / mobile select), each tab's toolbar + table + pagination, create/edit dialogs, view dialogs, delete confirmation. |

## 2. Current UI analysis

- **Overall:** A solid CRUD screen. It uses the shared table kit (`TableTop`, `Table`, `THead`, `Pagination`), `ConfirmDialog` for deletes, full-screen dialogs on mobile, required markers and inline field errors. Its weaknesses are form labels that aren't associated with their inputs, no error states, an unlabelled icon-only sort control, and status chips that borrow other features' colours.
- **Layout & hierarchy:** One `h1` + subtitle ([weekly-twitches-view.tsx:34-40](../../src/features/weekly-twitches/components/weekly-twitches-view.tsx)), then tabs, then the per-tab toolbar → table → pagination. The markup matches `PageHeader` but isn't the component (DS-03).
- **Typography & spacing:** Consistent `text-sm` labels and `text-xs` errors. Tables use `text-sm md:text-base`.
- **Navigation:** It is reached from the sidebar. The sidebar also has a learner-facing "Weekly Twitches" item (`/dashboard/weekly-twitches`) with the same `Radio` icon ([nav-config.ts:328-332](../../src/lib/nav-config.ts) vs [:601-604](../../src/lib/nav-config.ts)), see DS-10. The manage page has no link to preview the public view.
- **Component consistency:** The toolbars differ between tabs. Campus-content stacks full-width on mobile ([campus-content-tab.tsx:156](../../src/features/weekly-twitches/components/campus-content-tab.tsx)); Office Hours and GYS use a fixed `w-[140px]` row with no wrap ([office-hours-tab.tsx:136-138](../../src/features/weekly-twitches/components/office-hours-tab.tsx), [gys-tab.tsx:127-129](../../src/features/weekly-twitches/components/gys-tab.tsx)). The primary action is named "Add Session" on two tabs and "Add Episode" on the other two.
- **Usability:** The flows are clear. Posters can't be uploaded (MGT-WT-06).

## 3. UI/UX issues (Category A)

### MGT-WT-01 · Form field labels are `<p>` elements, not associated `<label>`s
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · all roles with access |

- **Current problem:** Every field caption in all three forms is `<p className="text-sm font-medium">Title *</p>` placed above an `<Input>` with no `id`/`htmlFor`/`aria-labelledby`. Examples: [office-hours-form.tsx:135-141](../../src/features/weekly-twitches/components/office-hours-form.tsx) (and 150, 166, 184, 200, 217, 234, 248), [campus-content-form.tsx:124,139,155,185,201,218,235](../../src/features/weekly-twitches/components/campus-content-form.tsx), [gys-form.tsx:117,132,148,165,194,210,227,244](../../src/features/weekly-twitches/components/gys-form.tsx). The inline errors aren't linked with `aria-describedby` or `aria-invalid` either.
- **Evidence:** Screen readers announce "edit text" for every field. Clicking the caption does not focus the input. The required `*` is visual only.
- **User impact:** The forms can't be completed reliably with assistive tech. This also breaks the project's own form baseline (DS-15).
- **Why this priority:** Critical a11y: the primary inputs have no labels.
- **Suggested improvement:** Switch to the shadcn `Form`/`FormField`/`FormLabel`/`FormControl`/`FormMessage` pattern, or at least `<Label htmlFor="oh-title">` + `id="oh-title"`, `aria-invalid={!!errors.title}` and `aria-describedby="oh-title-error"`. Mark required fields with `aria-required`. `app-version-item.tsx` is a working in-repo model.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-02 · Load errors render as "No data to display"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all |

- **Current problem:** Each tab only reads `{ data, isLoading }` ([office-hours-tab.tsx:58](../../src/features/weekly-twitches/components/office-hours-tab.tsx), [campus-content-tab.tsx:85](../../src/features/weekly-twitches/components/campus-content-tab.tsx), same in `gys-tab.tsx`). On error, `rows = []` and `Table` shows its generic "No data to display". There is no `StateDisplay`, no retry, and no filter-aware empty message. The learner-side cards in the same feature handle error, empty and filtered states properly ([office-hours-cards.tsx:105-133](../../src/features/weekly-twitches/components/office-hours-cards.tsx)). See DS-11.
- **Evidence:** See the lines above.
- **User impact:** An outage looks like "there is no content", and a manager may re-create sessions that already exist.
- **Why this priority:** Misleading state on the main view.
- **Suggested improvement:** Read `isError, refetch` and render `<SectionErrorFallback onRetry={refetch} />`. For empty results with filters, render `StateDisplay variant="no-results"` with a "Clear filters" action, as `OfficeHoursCards` already does.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-03 · Sort control is an unlabelled icon button with no current-sort indication
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all |

- **Current problem:** The Date and Time columns are `isSortable` ([office-hours-tab.tsx:31-43](../../src/features/weekly-twitches/components/office-hours-tab.tsx)). The shared `THead` renders a ghost `Button` containing only `<ArrowUpDown className="size-3" />`, with no `aria-label`, no `aria-sort` on the `<th>`, and the same icon whatever the state ([Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx)). Clicking toggles `date` ↔ `-date` ([office-hours-tab.tsx:93-96](../../src/features/weekly-twitches/components/office-hours-tab.tsx)).
- **Evidence:** There is no visual or programmatic sort state.
- **User impact:** Users can't tell whether the list is ascending, descending or unsorted. Screen-reader users hear "button".
- **Why this priority:** Navigation and readability friction, plus an a11y gap on a shared component.
- **Suggested improvement:** In `THead`, accept `sortBy` and render `ArrowUp`/`ArrowDown`/`ArrowUpDown` to match. Add `aria-label={`Sort by ${Label}`}` on the button and `aria-sort="ascending|descending|none"` on the `<th>`. The fix lands once and benefits every table.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-04 · Status chips reuse other features' classes; "Completed" styled as "Cancelled"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all |

- **Current problem:** `STATUS_COLORS = { upcoming: "app-status-applied", ongoing: "app-status-accepted", completed: "ig-status-cancelled" }` ([office-hours-tab.tsx:25-29](../../src/features/weekly-twitches/components/office-hours-tab.tsx), duplicated in [campus-content-tab.tsx:30-34](../../src/features/weekly-twitches/components/campus-content-tab.tsx) and [gys-tab.tsx:24-28](../../src/features/weekly-twitches/components/gys-tab.tsx)). "Ongoing" uses `--success` text on a 14% tint, which fails contrast (DS-05). Unknown statuses get no class at all (`?? ""`).
- **Evidence:** [globals.css:356-394](../../src/app/globals.css).
- **User impact:** Completed sessions look cancelled, and the green "Ongoing" chip is hard to read.
- **Why this priority:** Visible semantic inconsistency.
- **Suggested improvement:** Define `.wt-status-upcoming|ongoing|completed` (or a shared `StatusChip` with `tone="info|success|neutral"`) using AA-safe text tokens. Keep the map in one place in `lib/`.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-05 · Tab bar likely overflows between 640 px and ~1024 px
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Needs further verification | Tablet 768 · all |

- **Current problem:** At `sm` (≥640 px) the mobile `Select` is hidden and a `TabsList` with `sm:flex`, `w-auto` and no wrap or overflow handling appears ([weekly-twitches-view.tsx:43,66](../../src/features/weekly-twitches/components/weekly-twitches-view.tsx)). The four labels, including "Inspiration Station Radio" and "Grab Your Superpowers", need about 650 px. Once the sidebar is shown, the content column at 768–1024 px is likely narrower than that.
- **Evidence:** Width estimated from the label lengths at `text-sm`. Not rendered.
- **User impact:** The last tab is clipped or causes horizontal page scroll, which is hidden (DS-01).
- **Why this priority:** A probable layout break on tablet.
- **Suggested improvement:** Move the breakpoint to `lg` (`lg:hidden` for the Select, `hidden lg:flex` for the tabs), or add `overflow-x-auto` to the `TabsList`. Also shorten the tab labels to "Office Hours · Salt Mango Tree · Inspiration Station · Superpowers".

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-06 · No way to add a poster, so learner cards fall back to a placeholder
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all |

- **Current problem:** The poster upload is commented out "due to backend conflict" ([office-hours-form.tsx:59,109,112,271-282](../../src/features/weekly-twitches/components/office-hours-form.tsx)). The learner view still renders `poster_thumbnail` ([office-hours-cards.tsx:145](../../src/features/weekly-twitches/components/office-hours-cards.tsx)), and there is a dead `_posterFile` state.
- **Evidence:** See the lines above.
- **User impact:** Managers can't control how sessions look to learners, and nothing tells them why.
- **Why this priority:** A workflow gap with a known external cause, and cosmetic in effect.
- **Suggested improvement:** Until the backend is fixed, show a muted note in the form: "Poster upload is temporarily unavailable." Remove the unused state.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-07 · Inconsistent toolbars and action names across tabs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Mobile · all |

- **Current problem:** Campus-content tabs wrap the filters and the button full width on mobile ([campus-content-tab.tsx:156-185](../../src/features/weekly-twitches/components/campus-content-tab.tsx)). Office Hours and GYS put a fixed `w-[140px]` Select and the button on one non-wrapping row ([office-hours-tab.tsx:136-152](../../src/features/weekly-twitches/components/office-hours-tab.tsx), [gys-tab.tsx:127-143](../../src/features/weekly-twitches/components/gys-tab.tsx)). The buttons read "Add Session" vs "Add Episode". The search placeholder is the only label (DS-15).
- **Evidence:** See the lines above.
- **User impact:** The toolbar jumps around when switching tabs.
- **Why this priority:** Cosmetic inconsistency.
- **Suggested improvement:** Use the campus-content toolbar classes in all tabs. Name the button after the tab ("Add Office Hours session", "Add Salt Mango Tree episode").

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

### MGT-WT-08 · Mobile content switcher has no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Mobile 390 · all |

- **Current problem:** The `<SelectTrigger>` that replaces the tabs on mobile has no `aria-label` ([weekly-twitches-view.tsx:44-58](../../src/features/weekly-twitches/components/weekly-twitches-view.tsx)). It sits outside `<Tabs>`, so the hidden `TabsList` still provides `aria-labelledby` targets that are `display:none`.
- **Evidence:** See the lines above.
- **User impact:** Screen readers announce only the current value, for example "Office Hours, combobox".
- **Why this priority:** A minor a11y gap. The value still makes sense.
- **Suggested improvement:** Add `aria-label="Content type"` to the trigger.

_No screenshot: page requires the Admin / Associate / IG Lead / Zonal or District Campus Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-WT-B1 · Failed delete/save leaves an unhandled promise rejection
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Open Delete on any row. 2. Make the DELETE request fail. 3. Confirm.
- **Expected:** An error toast, the dialog stays open, and no uncaught error.
- **Actual:** The hook's `onError` toasts correctly, but `handleDelete` awaits `remove.mutateAsync` without `try/catch` ([office-hours-tab.tsx:116-120](../../src/features/weekly-twitches/components/office-hours-tab.tsx), [campus-content-tab.tsx:134-138](../../src/features/weekly-twitches/components/campus-content-tab.tsx), [gys-tab.tsx:107-111](../../src/features/weekly-twitches/components/gys-tab.tsx)). The rejection escapes `ConfirmDialog`'s `onClick`. The form `onSubmit`s do the same with `create/update.mutateAsync` ([office-hours-form.tsx:104-115](../../src/features/weekly-twitches/components/office-hours-form.tsx), [campus-content-form.tsx:100-102](../../src/features/weekly-twitches/components/campus-content-form.tsx), [gys-form.tsx:92-94](../../src/features/weekly-twitches/components/gys-form.tsx)). The UI recovers (pending clears), but error monitoring and the Next dev overlay report an uncaught error.
- Fix: `try { await …mutateAsync(…) ; close() } catch { /* toast shown by hook */ }`, or use `mutate(…, { onSuccess: close })`.

### MGT-WT-B2 · Edit form re-`reset()`s when the interest-group list arrives
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Open Edit on an Office Hours row before `useInterestGroupsList` has loaded (cold cache or slow network). 2. Start typing in Title.
- **Expected:** Edits are kept, and the IG selection fills in when the list loads.
- **Actual:** The effect depends on `igList` and calls `reset({...initialData})` again when it changes ([office-hours-form.tsx:80-102](../../src/features/weekly-twitches/components/office-hours-form.tsx)), which wipes anything typed. Before the list loads, `selectedIds` is empty, so the IG field briefly appears blank.
- Fix: Reset once per open, and set only `interest_groups` via `setValue` when `igList` resolves.

_Backend observations_ (not investigated, not fixed): the poster upload is disabled because of a "backend conflict" (comments at [office-hours-form.tsx:109-112](../../src/features/weekly-twitches/components/office-hours-form.tsx)). The API returns `interest_groups` as names, but writes expect ids ([office-hours-form.tsx:84-88](../../src/features/weekly-twitches/components/office-hours-form.tsx)), so an IG renamed since the session was created would silently drop from the selection.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The tables have 8 columns (Sl.no + 6 data + Action), which fit. The toolbar is fine. |
| Tablet 768×1024 | The tab bar probably overflows (MGT-WT-05). The tables scroll horizontally. `Table` draws its own scroll thumb ([Table.tsx:82-108](../../src/components/dashboard/table/Table.tsx)), which partly offsets DS-01. |
| Mobile 390×844 | The tabs become a full-width Select (good). The tables have no card layout and need sideways scrolling across ~8 columns, with the Action column last and off-screen (DS-14). The create/edit/view dialogs go full-screen (`h-[100dvh] w-screen`) with a scrolling form body, which is good. The icon action buttons are `size="icon"` (DS-09). |

Recommended: under `md`, render each row as a card with title + status chip, date · time, and a `⋯` DropdownMenu (`aria-label="Actions for {title}"`) holding View, Edit and Delete.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-WT-01 | Form labels not associated; errors not linked | [office-hours-form.tsx:135-145](../../src/features/weekly-twitches/components/office-hours-form.tsx) | High | `FormLabel`/`htmlFor`, `aria-invalid`, `aria-describedby` |
| MGT-WT-03 | Icon-only sort button with no label or `aria-sort` | [Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx) | Medium | `aria-label`, `aria-sort`, directional icon |
| — | Row action buttons say "View"/"Edit"/"Delete" without the row name, so lists repeat identical names | [office-hours-tab.tsx:196-229](../../src/features/weekly-twitches/components/office-hours-tab.tsx) | Low | `aria-label={`Edit ${row.title}`}` |
| MGT-WT-04 | Low-contrast "Ongoing" chip | DS-05 | Medium | AA text token |
| MGT-WT-08 | Mobile switcher unnamed | [weekly-twitches-view.tsx:48](../../src/features/weekly-twitches/components/weekly-twitches-view.tsx) | Low | `aria-label="Content type"` |

## 7. Redesign recommendations

No full redesign is needed. Do one consolidation: the three tabs are near-copies (each about 250–300 lines with the same state, handlers, toolbar and action column). Extract a `WeeklyTwitchTable` that takes `columns`, `useList`, `useMutations`, `Form`, `DetailDialog` and `itemLabel`. MGT-WT-02, -04 and -07 and B1 then get fixed once instead of three times.

## 8. Final page assessment

- **Overall quality:** 3.5/5. A functional, consistent CRUD screen with good mobile dialogs, held back by unlabelled form fields, missing error states and weak sort and status semantics.
- **Most important problems:** MGT-WT-01, MGT-WT-02, MGT-WT-03, MGT-WT-05.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals (tab overflow width, chip contrast), real data volumes and pagination, behaviour of API errors, whether Radix unmounts inactive tabs (which would reset each tab's search and page when switching). Not browser-tested.
