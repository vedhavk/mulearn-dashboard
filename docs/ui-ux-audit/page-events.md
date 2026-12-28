# Events

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/events` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/events/page.tsx) · [events-client.tsx](../../src/app/(dashboard)/dashboard/events/events-client.tsx) · [events-filters.tsx](../../src/features/events/components/events-filters.tsx) · [event-card.tsx](../../src/features/events/components/event-card.tsx) · [interest-button.tsx](../../src/features/events/components/interest-button.tsx) · [events-pagination.tsx](../../src/features/events/components/events-pagination.tsx) · [featured-events-carousel.tsx](../../src/features/events/components/featured-events-carousel.tsx) |
| Purpose | Discover published events, filter by cluster/type, mark interest, open details. |
| Roles with access | All authenticated roles ([route-access.ts:62](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | Learner (desktop/tablet/mobile, keyboard names, forced dark mode); Mentor, Enabler, Company (desktop screenshots, identical). |
| Sections inspected | Sticky h1, featured carousel slot, search + cluster/type/sort filters, event card grid, "I'm Going" button (not clicked), pagination text. |

## 2. Current UI analysis

- **Overall:** Image-led cards with overlaid text, a three-filter toolbar and a sticky title. With one event on dev the page looks empty; the filter logic underneath is client-side on a server-paged list, which will give wrong results once there are more events (EVT-B1).
- **Layout & hierarchy:** Ad-hoc sticky header with only an h1 and a bottom border (events-client.tsx:192-196) — no description, unlike sibling pages using `PageHeader`. Then the featured carousel (renders `null` when nothing is featured, featured-events-carousel.tsx:65), the filters, a 4-column grid and "Showing 1 out of 1".
- **Typography & spacing:** Card date `text-[11px]` (event-card.tsx:213, DS-04); large dead gap (~50px) between the header rule and the toolbar because the empty carousel still sits inside `space-y-6 py-6`.
- **Navigation:** Each card has a full-card overlay `<button aria-label="View event details">` that `router.push`es to the detail (event-card.tsx:165-170, events-client.tsx:230-232) — keyboard-operable, but not a link (DS-17).
- **Component consistency:** The cluster filter is a `DropdownMenu` styled as a tinted, `border-2`, `rounded-full` pill with a colour dot (events-filters.tsx:112-120) next to two ordinary `Select`s — three controls, two styles. Search uses the shared `SearchBar` (DS-21, unlabeled).
- **Usability:** Card shows type + cluster stickers, date, title, organiser, venue and the interest toggle — a good summary when a cover image exists.

## 3. UI/UX issues (Category A)

### EVT-01 · Tablet: filter dropdowns run off-screen
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** Filters switch to a row at `md` (events-filters.tsx:99, 110) — exactly where the 240px sidebar is still open (DS-16). The toolbar's right edge is at x=1188 on a 768px viewport.
- **Evidence:** `student-tablet.png`: only the cluster pill's left half ("● All") is visible; "All Types" and "Newest first" are fully off-screen. Automated `wide` list: filter row r=1188, type select r=996.
- **User impact:** Tablet users can't filter by type or change sort at all.
- **Why this priority:** Controls clipped and unreachable.
- **Suggested improvement:** Switch the row layout at `lg`, or wrap (`flex-wrap`) with the search taking a full row.

![Events at 768px: filters clipped](assets/events/student-tablet.png)

### EVT-02 · Every card's main control is called "View event details"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The overlay button has a fixed label (event-card.tsx:169) and uses `router.push` instead of a link.
- **Evidence:** Browser: card buttons = "View event details | I'm Going · 0".
- **User impact:** Screen-reader users hear the same name for every card; nobody can middle-click/open in new tab or copy the link (DS-17 — mitigated keyboard-wise here, but still a non-link).
- **Why this priority:** Navigation/a11y friction on the primary action.
- **Suggested improvement:** `<Link href={/dashboard/events/${id}} aria-label={`${title}, ${date}`}>` as the stretched overlay.

### EVT-03 · Three filters, two visual languages, no labels
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The cluster control is a heavy grey `border-2` pill with a dot whose value is just "All" (events-filters.tsx:114-120); the type and sort controls are standard Selects ("All Types", "Newest first"). None has a label.
- **Evidence:** Desktop screenshot.
- **User impact:** "All" doesn't say "all clusters"; the pill looks like a selected button rather than a filter.
- **Why this priority:** Visible inconsistency in the main toolbar.
- **Suggested improvement:** Use the same `Select` for all three with labels/values "Cluster: All", "Type: All", "Sort: Newest"; keep colour dots inside the options only.

![Events at 1440px](assets/events/student-desktop.png)

### EVT-04 · "I'm Going · 0" — unclear wording, weak contrast on images
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The interest toggle is an outline button (`variant="outline"`) with brand-blue text over the card's dark/purple image scrim (interest-button.tsx:37-52); its label switches between "I'm Going · 0" and "Going · 0" (:51), so the same word means both the action and the count. No `aria-pressed`.
- **Evidence:** Desktop screenshot: blue text/border on a purple-black gradient (DS-18 contrast family).
- **User impact:** Unclear whether "I'm Going" registers you (it doesn't — the detail page has a separate "Register Now"); state is announced only by text change.
- **Why this priority:** Confusing primary interaction.
- **Suggested improvement:** Rename to "Interested" with a heart toggle (`aria-pressed`), show the count as "12 interested" separately, and use a solid white-on-scrim style on image cards.

### EVT-05 · Text over cover images relies on the image being dark
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner; dark mode forced |

- **Current problem:** Date (11px), title, organiser and venue are white text on the image with a `from-foreground/90` gradient (event-card.tsx:183, 212-222). In dark mode `foreground` is near-white, so the scrim becomes a light wash and the text flips to dark.
- **Evidence:** Light: busy illustration behind 11px text. Dark (class forced): card becomes a pale pink wash with dark text — readable but inverted relative to the rest of the dark UI.
- **User impact:** Legibility depends on each organiser's image; tiny date text is hardest hit.
- **Why this priority:** Readability on the primary card.
- **Suggested improvement:** Put the text block below the image on a solid `bg-card` (image 16:9 on top), or use a fixed `black/80` scrim independent of theme; date ≥12px.

![Events, dark mode](assets/events/student-desktop-dark.png)

### EVT-06 · Header and spacing: ad-hoc header, empty gap, mobile padding mismatch
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 and 390×844 · Learner |

- **Current problem:** The sticky header is a bare h1 + border (events-client.tsx:192-196) with ~50px of empty space below it (empty carousel slot, :198-201). On mobile the filters get `px-4` (:203) but the grid does not, so filters are indented 16px more than the cards.
- **Evidence:** Desktop and mobile screenshots.
- **User impact:** Page looks unfinished; misaligned columns on mobile.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `PageHeader title="Events" description="Hackathons, workshops and meetups across μLearn"`; render the carousel wrapper only when there are featured events; same horizontal padding for filters and grid.

![Events at 390px](assets/events/student-mobile.png)

### EVT-07 · Filters and sort are not in the URL; karma lock is unexplained
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** Search/cluster/type/sort/page are `useState` only (events-client.tsx:31-36), unlike Projects and Search. Events with `min_karma` show a lock icon and a bare number (event-card.tsx:245-250).
- **Evidence:** Code.
- **User impact:** Back from a detail page resets filters; users don't know "🔒 500" means "needs 500 karma".
- **Why this priority:** Minor friction.
- **Suggested improvement:** Sync to query params; label the lock "500 karma required" with a tooltip.

## 4. Functional bugs (Category B)

### EVT-B1 · Cluster and type filters only filter the current page of 12
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Have >12 published events. 2. Choose a cluster (e.g. "Maker").
- **Expected:** All Maker events, paged.
- **Actual:** The request only sends search/status/sort/page (events-client.tsx:93-99); cluster and type are applied with `Array.filter` to the 12 events already loaded (:105-124). Maker events on page 2+ are invisible on page 1, and pages can be empty while "Next" is still offered.

### EVT-B2 · The chosen sort is overridden by a hidden cluster/type order
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Leave cluster = All. 2. Choose "Oldest first" (or any sort).
- **Expected:** Events in the chosen order.
- **Actual:** After the server sorts, the client re-sorts by cluster order, then event-type order, then start date **descending** (:127-154), so the user's sort only applies within a cluster/type bucket.

### EVT-B3 · "Showing X out of N" mixes filtered and unfiltered counts
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** Filter by a cluster with few events on the current page.
- **Expected:** Consistent counts.
- **Actual:** `currentCount` is the client-filtered length but `N` is the server's unfiltered total (:237-244).

_Fix for all three:_ send `event_scope`/`event_type` to the API (or fetch with them as query params) and drop the client-side filter/sort.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Mentor: `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | One card in a 4-column grid; large empty area; gap under header. |
| Tablet 768×1024 | Filters clipped (EVT-01, DS-16). |
| Mobile 390×844 | Filters stack full-width (good); card 4:5 image ≈ 450px tall; padding mismatch (EVT-06). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| EVT-A1 | Search input unlabeled | automated `unlabeled: Search events...` (DS-21) | Medium | `aria-label="Search events"`. |
| EVT-A2 | Identical card button names | EVT-02 | Medium | Include title in the name. |
| EVT-A3 | Interest toggle has no `aria-pressed` | interest-button.tsx:37 | Low | Add it. |
| EVT-A4 | 11px date over images | event-card.tsx:213 | Low | ≥12px, solid background. |
| EVT-A5 | Hover lift `hover:-translate-y-1` without motion-reduce | event-card.tsx:163 (DS-02) | Low | `motion-safe:`. |

## 7. Redesign recommendations

Moderate: keep the image card, fix the toolbar and move text off the image.

```text
Desktop
┌ Events ─────────────────────────────────────────────────────────┐
│ Hackathons, workshops and meetups across μLearn                 │
│ [🔍 Search events……]  Cluster [All ▾]  Type [All ▾]  Sort [▾]   │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │
│ │ [cover 16:9] │ │ [cover]      │ │ [cover]      │               │
│ │ HACKATHON·CRE│ │              │ │              │               │
│ │ Game Jam: 48…│ │              │ │              │               │
│ │ 9–11 Jan · On│ │              │ │              │               │
│ │ by Game Dev  │ │              │ │              │               │
│ │ ♡ Interested · 12 people     │ │              │               │
│ └──────────────┘ └──────────────┘ └──────────────┘               │
│ Showing 1–12 of 40                     ‹ Prev  1 2 3  Next ›     │
└─────────────────────────────────────────────────────────────────┘
Tablet (sidebar open): toolbar wraps to two rows; 2 columns.
```

- **Components:** `PageHeader`, `SearchBar` (labelled), three `Select`s, `Card` with `Link` overlay, `Toggle` for interest.
- **Fixes:** EVT-01/03 (toolbar), EVT-02 (link), EVT-04/05 (CTA and legibility), EVT-06 (header), EVT-B1–B3 (server-side filters).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — attractive card, but a broken tablet toolbar and filtering logic that will mislead users as soon as there are more than 12 events.
- **Most important problems:** EVT-B1, EVT-01, EVT-04, EVT-02, EVT-B2.
- **Redesign priority:** Medium.
- **Unverified areas:** Featured carousel (no featured events on dev); pagination and filter bugs with real volume (only 1 event); "I'm Going" toggling (mutation); ended-event and karma-locked card variants.
