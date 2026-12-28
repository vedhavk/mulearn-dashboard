# Interest Group Details (manage view)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/edit-ig/[id]` (template audited) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/edit-ig/[id]/page.tsx) · [ig-detail.tsx](../../src/features/manage-ig/components/ig-detail.tsx) · [ig-form-dialog.tsx](../../src/features/manage-ig/components/ig-form-dialog.tsx) (edit dialog) |
| Purpose | Shows one interest group's public profile, with an Edit button that opens the multi-step IG form dialog. |
| Roles with access | Inherits the `/dashboard/edit-ig` prefix rule: Admins, IG Lead, `"{code} IGLead"` ([route-access.ts:91-94](../../src/lib/auth/route-access.ts)). No sidebar entry; reached from cards on `/dashboard/edit-ig`. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back button, hero (icon, category, code, name, members, status, Edit), About, Prerequisites, Career opportunities, Top blogs, People/mentors/leads, "No Details Yet" fallback, sidebar (Quick Links, Office Hours Sessions, help note), edit dialog (stepper, fields). |

## 2. Current UI analysis

- **Overall:** A visually heavy "public profile" hero page with one Edit button. It reads as the learner view with an Edit button added. The editing itself happens in a full-screen dialog.
- **Layout & hierarchy:** One h1 (group name, ig-detail.tsx:178, scaling up to `lg:text-6xl`). Main sections use `h2` (e.g. :230). Sidebar cards use `h3`. The hierarchy is acceptable.
- **Typography & spacing:** Very large type and padding: hero `p-12`, `rounded-[2rem]`, cards `rounded-3xl p-8`. `text-[10px]` appears in partner chips, but that block is commented out.
- **Navigation:** "Back to Interest Groups" uses `router.back()` (ig-detail.tsx:121-129), see EDIT-IG-D-B1. No breadcrumb.
- **Component consistency:** Gradient hero with two blurred glow blobs (ig-detail.tsx:132, :154-155), `hover:scale-105` stat pills (:185, :200), and a raw `shadow-[0_0_10px_rgba(52,211,153,0.5)]` (:202). See DS-13 and DS-08. The error view is ad-hoc (:91-100) instead of `StateDisplay`.
- **Usability:** It's unclear which sections are editable or empty. Empty sections disappear entirely (`group.about && …`), so editors can't see what is missing until the whole group is empty ("No Details Yet… Check back soon!", :396-408, which is learner copy).

## 3. UI/UX issues (Category A)

### EDIT-IG-D-01 · Status indicator always shows a pulsing green dot
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Admin |

- **Current problem:** The status pill always renders `bg-success animate-pulse` with a green glow (ig-detail.tsx:202), whatever `group.status` is ("inactive", "requested", "rejected" all get the same green live dot). Only the text label changes (:206).
- **Evidence:** No conditional on status for the dot.
- **User impact:** An inactive or rejected group looks live. Colour is the strongest signal, and here it is wrong.
- **Why this priority:** Misleading status on the page's hero summary.
- **Suggested improvement:** Use the same status-to-class map as `ManageIGTable` (manage-ig-table.tsx:98-104) as a `Badge`. Animate only for "active", and respect reduced motion (DS-02).

_No screenshot: page requires the Admin or IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-D-02 · An editor can't see which sections are empty
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · IG Lead |

- **Current problem:** Each section renders only if it has data (ig-detail.tsx:224, :242, …). The empty fallback appears only when *all* fields are empty, and it uses learner copy: "This interest group is brand new… Check back soon!" (:396-408).
- **Evidence:** See lines.
- **User impact:** A lead whose IG has no prerequisites or blogs gets no prompt to add them. The page they edit hides exactly the gaps they should fill.
- **Why this priority:** Workflow friction on the page's purpose (editing).
- **Suggested improvement:** In the manage view, render every section. For empty ones show a muted placeholder card ("No prerequisites yet") with an "Add" button that opens the edit dialog on the matching step. Add a completeness meter ("6 of 9 sections filled") under the hero.

_No screenshot: page requires the IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-D-03 · Decorative hero dominates the page
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Admin |

- **Current problem:** Gradient hero, `rounded-[2rem]`, `shadow-xl shadow-primary/10`, two `blur-3xl` blobs, `backdrop-blur-md` pills that scale on hover, and an h1 up to `text-6xl` (ig-detail.tsx:132-217).
- **Evidence:** DS-13, DS-08, DS-02 (pulse and scale animations without reduced-motion handling).
- **User impact:** About 400px of hero before any content on desktop. Long IG names at 6xl wrap to several lines.
- **Why this priority:** Cosmetic, though it costs space.
- **Suggested improvement:** Use a flat `PageHeader`-style header: icon, name (`text-3xl`), category and code chips, status badge, member count, and Edit on the right. Keep the cover image as a small banner if one is set.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### EDIT-IG-D-04 · The Edit button is the only action and loses its label on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 390×844 · IG Lead |

- **Current problem:** Edit is absolutely positioned top-right inside the hero. On mobile it shows only a pencil (`hidden sm:block` on the label, ig-detail.tsx:143-152). It does have `aria-label` (:148). It overlaps the hero, where long chips wrap.
- **Evidence:** See lines.
- **User impact:** The primary action is easy to miss on phones and may sit over the category and code chips.
- **Why this priority:** Cosmetic and minor.
- **Suggested improvement:** Put Edit in normal flow in the header row. Keep the text label at every width; it is the page's primary action.

_No screenshot: page requires the IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-D-05 · Error and not-found states are ad-hoc and have no retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Admin |

- **Current problem:** A custom red box with an h3 "Server Error" / "Interest Group Not Found" (ig-detail.tsx:80-101). No retry, no h1, and the page uses `mx-auto max-w-4xl px-4 py-8`, which differs from the main layout.
- **Evidence:** DS-11.
- **User impact:** After a transient 5xx, users have to reload the page by hand.
- **Why this priority:** No way to recover from a failed load of the main data.
- **Suggested improvement:** `StateDisplay variant="error"` with a "Try again" button (`refetch`) and a link back to `/dashboard/edit-ig`. Use `variant="not-found"` for 404.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### EDIT-IG-D-06 · Edit dialog: field captions are `<p>` tags, and the list rows have only placeholders
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · IG Lead |

- **Current problem:** Core fields show a visible caption, but as a `<p>` that isn't linked to the input (e.g. "Name *", ig-form-dialog.tsx:500-510). The same goes for the "Leads" and "Mentors" pickers (:858-875), which all have the same placeholder "Search users by muid…". The repeating list editors have no caption at all and rely on the placeholder: blog title and URL (:706, :720), people name, designation and handle (:793-822). The partner fields "Partner name *", "Website URL *" (:922-970) sit in a block that is currently commented out.
- **Evidence:** See lines. DS-15.
- **User impact:** Screen readers announce unnamed inputs, and the three pickers can't be told apart. In list rows, the field's meaning disappears once it is filled in.
- **Why this priority:** a11y and readability friction in the editing workflow.
- **Suggested improvement:** Change the `<p>` captions to `<Label htmlFor>` (or `FormLabel`) and pass `id`/`aria-labelledby` into `MuidSearchInput`. For repeating rows, use a compact header row or `aria-label="Blog {n} title"`.

_No screenshot: page requires the IG Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### EDIT-IG-D-B1 · "Back to Interest Groups" goes to the browser's previous page
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Open `/dashboard/edit-ig/<id>` directly, from a bookmark, a new tab or a shared link. 2. Click "Back to Interest Groups".
- **Expected:** Goes to `/dashboard/edit-ig`.
- **Actual:** `router.back()` (ig-detail.tsx:123, and :84 in the error view) leaves the app or goes to whatever page came before. Use `<Link href="/dashboard/edit-ig">`.

### EDIT-IG-D-B2 · Office-hours sessions matched by name from only the first 100 sessions
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Have more than 100 office-hours sessions platform-wide. 2. Open an IG whose sessions are not in the first page.
- **Expected:** The IG's sessions are listed.
- **Actual:** `useOfficeHoursList({ pageIndex: 1, perPage: 100 })`, then a client-side filter on `session.interest_groups?.includes(group?.name)` (ig-detail.tsx:57-63). Sessions past 100 never appear, and a renamed IG loses all its sessions. Filter server-side by IG id.

_Backend observations_ (not investigated, not fixed): Impact Projects is commented out with "TODO: Impact Projects disabled — backend conflict" (ig-detail.tsx:696-697).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 8/4 grid with a sticky sidebar (`lg:sticky lg:top-8`). The hero is very tall (EDIT-IG-D-03). |
| Tablet 768×1024 | Single column (grid starts at `lg`). The sidebar's Quick Links drops below all content, so "Access Resources" may be far down. |
| Mobile 390×844 | The page adds `px-5` and then `px-2` on columns (ig-detail.tsx:119, :222) inside the dashboard padding, so the inset is doubled. The Edit button shows only an icon (EDIT-IG-D-04). The edit dialog goes full-screen `h-[100dvh]` with a mobile stepper (ig-form-dialog.tsx:430, :480), which is good. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| EDIT-IG-D-01 | The colour (green, pulsing) contradicts the status text | ig-detail.tsx:202 | Medium | Status-mapped badge |
| EDIT-IG-D-A1 | `animate-pulse`, `hover:scale-105`, `active:scale-95` without reduced-motion handling | ig-detail.tsx:185, 200, 202 | Low | `motion-safe:` prefixes (DS-02) |
| EDIT-IG-D-06 | Placeholder-only labels in the edit dialog | ig-form-dialog.tsx:706-970 | Medium | `FormLabel`s |
| EDIT-IG-D-A2 | White text on `bg-primary/90` with a 30% cover image behind it; contrast depends on the image | ig-detail.tsx:132-141 | Medium | Solid overlay, or drop the image behind the text |
| — | Back is a ghost `Button` with `aria-label` that repeats its own visible text | ig-detail.tsx:125 | Low | Remove the redundant `aria-label` |

## 7. Redesign recommendations

**Why:** The manage view reuses a learner-facing showcase layout. For editors, it hides empty sections and puts editing behind one button. A light editor-centred layout fixes EDIT-IG-D-01 to 03 and 05.

```text
← Interest Groups
┌ Header ────────────────────────────────────────────────────────┐
│ [icon] Web Development   WD · Coder · ● Active · 1,240 members │
│                                                 [ Edit group ] │
│ Profile completeness ▓▓▓▓▓▓░░░ 6/9                             │
└────────────────────────────────────────────────────────────────┘
┌ About ───────────────── [Edit] ┐ ┌ Quick links ───────────────┐
│ markdown…                      │ │ Office hours: Mon 6–8PM     │
└────────────────────────────────┘ │ Resources ↗                 │
┌ Prerequisites ──────── [Add] ┐   └─────────────────────────────┘
│ No prerequisites yet.         │  ┌ Upcoming office hours ─────┐
└───────────────────────────────┘  │ ...                         │
┌ Leads · Mentors · Think tank ─┐  └─────────────────────────────┘
└───────────────────────────────┘
```

Components: `PageHeader` with a back link, `Card` sections with per-section edit buttons that open `InterestGroupFormDialog` on the matching step, `Badge` for status, and `StateDisplay` for error and not-found.

## 8. Final page assessment

- **Overall quality:** 2.5/5. Content-rich and responsive, but it is a learner showcase with an Edit button, the status colour is wrong, and empty sections are invisible to editors.
- **Most important problems:** EDIT-IG-D-01, EDIT-IG-D-02, EDIT-IG-D-06, EDIT-IG-D-05.
- **Redesign priority:** Medium.
- **Unverified areas:** rendered visuals (hero contrast against real cover images); real data volumes; how the page behaves when the API errors; the 1431-line edit dialog was reviewed only for labels, layout and stepper, not field by field.
