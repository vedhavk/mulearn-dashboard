# Manage Event (detail)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

_No screenshot: none of the test accounts owns an event, so no `[id]` was available. Every finding below is from source and is marked Source-verified or Needs further verification._

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/manage-events/[id]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/manage-events/[id]/page.tsx) · [manage-event-detail-view.tsx](../../src/features/events/components/manage-event-detail-view.tsx) (629 lines) · `EventDetailView`, `EventDetailsCard`, `EventInlineEditForm`, `EventAnalyticsPanel`, `PublishFlowPanel`, `CoOwnersPanel`, `CollaboratorsPanel` (features/events) |
| Purpose | Event owners view, edit, publish, feature, cancel an event and manage co-owners/collaborators; see engagement analytics and edit history. |
| Roles with access | Inherits the `/dashboard/manage-events` prefix rule ([route-access.ts:241-254](../../src/lib/auth/route-access.ts)). Event-level permissions come from the API (`canApprove`, `canSelfPublish`, `canAdmin`). Reached from Manage Events cards and from collaborator invites. |
| Roles tested in browser | None (source review only). |
| Sections inspected | Top action bar, People Access panel, main content (view / inline edit), side column (analytics, Publishing / Edit History tabs), mobile bottom bar and "Manage Panels" sheet, confirm dialogs, loading and error states. |

## 2. Current UI analysis

- **Overall:** Rich and thoughtfully wired (dirty-check before Back, inline edit, history), but the responsive split hides the publishing workflow on tablets and buries content under a tall fixed bar on phones.
- **Layout & hierarchy:** Top card with Back + actions; `lg:grid-cols-3` with content (2/3) and a sticky side column (1/3). Whether a page `h1` is rendered depends on `EventDetailView layout="content-only"` (the only `h1` in the feature is in `event-hero-banner.tsx:95`) — Needs further verification.
- **Typography & spacing:** `CardTitle text-base` panels; history entries `text-[10px]` labels (line 82).
- **Navigation:** "Back" goes to `/dashboard/manage-events` (line 261) — good, deep-link safe (unlike `router.back()` elsewhere).
- **Component consistency:** Shared `Tabs`, `Sheet`, `ConfirmDialog`, `Switch`. Labels drift: "Collaborators" button → "People Access" panel → "People" on mobile.
- **Usability:** Three different layouts (≥1024, 640–1023, <640) with different sets of reachable features.

## 3. UI/UX issues (Category A)

### MEVT-D-01 · Analytics, publishing and edit history are unreachable at 640–1023px
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | Tablet (e.g. 768×1024) · any owner |

- **Current problem:** The side column is `hidden … lg:block` (line 453). The only other route to the same panels is the "Panels" button in the mobile bottom bar, which is `sm:hidden` (line 497), and the `SheetContent` itself is `sm:hidden` (line 539). The top bar shown from `sm` up (line 342) has Collaborators / Edit / Cancel Event but no Panels button.
- **Evidence:** Source (class names above).
- **User impact:** On tablets and small laptops an owner can't submit for approval / publish, toggle "Feature on homepage" or see analytics and history.
- **Why this priority:** Blocks the publishing task on a whole viewport class.
- **Suggested improvement:** Show the side column below the content from `sm` to `lg` (`sm:block lg:col-span-1`), or show the Panels button in the top bar for `<lg` and drop `sm:hidden` from the sheet.

### MEVT-D-02 · Mobile bottom bar stacks four or five full-width buttons over the content
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | 390×844 · any owner |

- **Current problem:** Fixed bar with `grid-cols-1` containing Edit, People, Panels, Cancel (and Save + Discard while editing) (lines 497-535) ≈ 4×36px + gaps + padding ≈ 200–250px of a 844px screen, while the page reserves only `pb-24` (96px, line 334).
- **Evidence:** Source.
- **User impact:** A quarter to a third of the screen is permanently covered; the end of the content can never scroll above the bar.
- **Why this priority:** Serious mobile layout problem.
- **Suggested improvement:** One primary action (Edit / Save) plus an overflow "More" menu (People, Panels, Cancel event) in a single 56px row; reserve matching bottom padding (`pb-[calc(56px+env(safe-area-inset-bottom))]`).

### MEVT-D-03 · "Cancel" vs "Cancel Event": ambiguous destructive label, delete icon, thin confirmation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Desktop says "Cancel Event" with a `Trash2` icon (lines 354-359); mobile says just "Cancel" (lines 527-532) right under Edit — it reads like "dismiss". The confirm says only "This action will cancel the event." (line 591) and the mutation is `deleteEvent` (line 593).
- **Evidence:** Source.
- **User impact:** Users may cancel a published event by mistake on mobile; they're not told whether attendees are notified, whether it can be undone, or whether it's a delete.
- **Why this priority:** Unclear high-impact action.
- **Suggested improvement:** Label "Cancel event" everywhere, use `CalendarX` (not trash) unless it deletes; confirm copy: "Cancel 'Rust Meetup'? Registered attendees will be notified. This can't be undone." with a destructive confirm button labelled "Cancel event".

### MEVT-D-04 · Error and loading states are minimal
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Loading = one `Skeleton h-48` (line 231); error = one line of red text "Failed to load event" (lines 234-241), with no Back, no Retry and no distinction between 404, 403 (not an owner) and network errors.
- **Evidence:** Source.
- **User impact:** A collaborator who follows an old link or loses access sees a near-blank page with no way out except the sidebar.
- **Why this priority:** Weak error/permission communication (DS-11).
- **Suggested improvement:** Skeleton mirroring the layout; `StateDisplay` with "Back to Manage Events" and Retry; specific 403/404 copy.

### MEVT-D-05 · "Feature on homepage" switch is not labelled
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Admin |

- **Current problem:** `<Switch>` sits next to `<p>Toggle featured visibility</p>` with no `id`/`htmlFor`/`aria-label` (lines 293-303).
- **Evidence:** Source.
- **User impact:** Screen readers announce an unnamed switch.
- **Why this priority:** Unnamed control.
- **Suggested improvement:** `<Label htmlFor="feature-switch">Feature on homepage</Label>` + `id` on the Switch; status text ("Featured" / "Not featured").

### MEVT-D-06 · Same panel, three names
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** Button "Collaborators"/"Hide Collaborators" (line 349), panel title "People Access" (line 381-383) with tabs "Co-owners | Collaborators", mobile button "People"/"Hide People" (line 522).
- **Evidence:** Source.
- **User impact:** Users can't map the toggle to the panel; "Collaborators" is both the panel and one of its tabs.
- **Why this priority:** Cosmetic copy.
- **Suggested improvement:** Call it "People" everywhere (button and panel), tabs "Co-owners" / "Collaborators".

### MEVT-D-07 · Destructive button colour token
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** "Cancel Event" uses `variant="destructive"` (DS-06: undefined text token).
- **Evidence:** button.tsx:15 via DS-06.
- **User impact:** Text colour may not be white on red.
- **Why this priority:** Shared issue.
- **Suggested improvement:** Fix DS-06.

## 4. Functional bugs (Category B)

### MEVT-D-B1 · Publishing / analytics panels inaccessible on tablet
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Open any owned event at a viewport between 640px and 1023px wide (e.g. iPad portrait 768px).
- **Expected:** Access to Publishing, Feature toggle, Analytics and Edit History.
- **Actual:** Side column hidden (`hidden lg:block`, line 453); Panels trigger and sheet both `sm:hidden` (lines 497, 539). No route to those features. (Same root cause as MEVT-D-01.)

_Backend observations_: none (page not loaded).

## 5. Responsiveness

| Viewport | Findings (source) |
|---|---|
| Desktop ≥1024 | Content + sticky side column; top-bar actions. Expected to work. |
| Tablet 640–1023 | Top-bar actions only; side panels unreachable (MEVT-D-01). |
| Mobile <640 | Top actions hidden; tall fixed bottom bar (MEVT-D-02); panels in a bottom sheet. |

Recommendation: one breakpoint rule — side column stacks below content under `lg`; a single compact action bar under `sm`.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MEVT-D-A1 | Unlabelled Feature switch | lines 293-303 | Medium | `Label`/`aria-label` |
| MEVT-D-A2 | Error text has no `role="alert"`, no recovery | lines 234-241 | Medium | `StateDisplay` |
| MEVT-D-A3 | Possible missing page `h1` in content-only layout | event-hero-banner.tsx:95 | Needs further verification | Ensure one h1 (event title) |
| MEVT-D-A4 | `text-[10px]` history labels | line 82 | Low | DS-04 |
| MEVT-D-A5 | Fixed bottom bar may cover focused elements (WCAG 2.4.11 Focus Not Obscured) | lines 497-535 | Medium | Smaller bar + `scroll-padding-bottom` |

## 7. Redesign recommendations

Targeted restructure of the responsive layout (not a full redesign):

```text
≥1024 (unchanged)                    <1024
┌ ← Back      [People] [Edit] [⋯] ┐  ┌ ← Back                 [⋯] ┐
│ ┌ content ───────┐ ┌ side ─────┐ │  │ content                    │
│ │ hero, details   │ │ analytics │ │  │ …                          │
│ │                 │ │ Publishing│ │  │ ┌ Publishing | History ──┐ │
│ └─────────────────┘ └───────────┘ │  │ └────────────────────────┘ │
└───────────────────────────────────┘  │ analytics                  │
                                       ├────────────────────────────┤
                                       │ [ Edit ]          [⋯ More] │  ← one 56px bar (<640 only)
                                       └────────────────────────────┘
⋯ More = People · Cancel event (destructive, confirmed)
```

**Fixes:** MEVT-D-01, MEVT-D-02, MEVT-D-03, MEVT-D-B1.

## 8. Final page assessment

- **Overall quality:** 3/5 (source estimate) — capable feature set, but tablet users lose publishing and mobile users lose a third of the screen.
- **Most important problems:** MEVT-D-01 / MEVT-D-B1, MEVT-D-02, MEVT-D-03.
- **Redesign priority:** Medium.
- **Unverified areas:** Everything visual (no event id for test accounts): actual h1, inline edit form, PublishFlowPanel states, co-owner management, analytics rendering, dark mode.
