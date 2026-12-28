# Weekly Twitches

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.
> Admin counterpart: [page-management-weekly-twitches.md](page-management-weekly-twitches.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/weekly-twitches` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/weekly-twitches/page.tsx) · [weekly-twitches-viewer.tsx](../../src/features/weekly-twitches/components/weekly-twitches-viewer.tsx) · [office-hours-cards.tsx](../../src/features/weekly-twitches/components/office-hours-cards.tsx) · [campus-content-cards.tsx](../../src/features/weekly-twitches/components/campus-content-cards.tsx) · [gys-cards.tsx](../../src/features/weekly-twitches/components/gys-cards.tsx) |
| Purpose | Browse the four recurring μLearn programmes: Office Hours, Salt Mango Tree, Inspiration Station Radio, Grab Your Superpowers. |
| Roles with access | All authenticated roles ([route-access.ts:66](../../src/lib/auth/route-access.ts)). Sidebar "Weekly Twitches" (duplicated label with the management page, DS-10). |
| Roles tested in browser | Learner (desktop/tablet/mobile; clicked all four tabs); Mentor, Enabler, Company (desktop screenshots). |
| Sections inspected | h1 + description, tab list (desktop) / select (mobile), per-tab search + status (+ zone) + sort, empty state. |

## 2. Current UI analysis

- **Overall:** A tabbed browser for four programmes whose names mean nothing to a newcomer, and all four are empty on dev. The page is therefore a header, four jargon tabs, a toolbar and an illustration.
- **Layout & hierarchy:** Ad-hoc h1 + description (weekly-twitches-viewer.tsx:35-39, not `PageHeader`), full-width `TabsList` on `sm+` (:66-79) or a `Select` on mobile (:43-59), then the tab's toolbar and grid.
- **Typography & spacing:** Consistent with shadcn defaults; the description is just the tab names in a sentence.
- **Navigation:** Active tab is local state (:30) — not linkable.
- **Component consistency:** Proper `Tabs` semantics (good, cf. DS-NOTES hand-rolled tabs). Toolbars differ by tab: Office Hours/GYS have search + status + sort; SMT/ISR add a zone filter and say "episodes" instead of "sessions".
- **Usability:** Empty state is friendly but doesn't explain what the programme is or when the next one happens.

## 3. UI/UX issues (Category A)

### WT-01 · Programme names are unexplained jargon
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Description = "Office Hours, Salt Mango Tree, Inspiration Station Radio, and Grab Your Superpowers." (viewer.tsx:36-39). Neither the page nor the tabs say what each programme is, who runs it, or how often.
- **Evidence:** Desktop screenshot.
- **User impact:** New learners can't tell why they'd open "Salt Mango Tree"; low engagement with a whole section.
- **Why this priority:** Comprehension problem for the page's core content.
- **Suggested improvement:** One-line explanation under each tab name (or in the tab panel header), e.g. "Office Hours — live Q&A with mentors every week"; page description "Weekly live sessions and shows from the μLearn community."

![Weekly Twitches at 1440px](assets/weekly-twitches/student-desktop.png)

### WT-02 · Tablet: tab list overflows ("Grab Your S…")
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** The `TabsList` shows from `sm` (640px) (:68) with four long labels; with the sidebar open (DS-16) it extends past the viewport (automated `wide`: tab button r=862).
- **Evidence:** `student-tablet.png`: last tab cut to "Grab Your S", no scroll affordance (DS-01).
- **User impact:** The fourth programme is hard to discover/reach on tablets.
- **Why this priority:** Clipped navigation control.
- **Suggested improvement:** Use the mobile `Select` up to `lg`, or let the tab list scroll with visible fade edges.

![Weekly Twitches at 768px: last tab clipped](assets/weekly-twitches/student-tablet.png)

### WT-03 · Mobile: search box squeezed to "Search sessi"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner |

- **Current problem:** The toolbar row is `flex flex-1 gap-2` without wrapping (office-hours-cards.tsx:52; same in gys-cards.tsx:52) so search, status and sort share 358px. Campus content cards use `flex-wrap` (campus-content-cards.tsx:70) — inconsistent.
- **Evidence:** `student-mobile.png`: search shows "Search sessi"; ~40px dead gap above it.
- **User impact:** Can't see what you're typing; cramped controls.
- **Why this priority:** Mobile usability friction.
- **Suggested improvement:** `flex-wrap` with search `basis-full` on mobile, like campus-content-cards.

![Weekly Twitches at 390px](assets/weekly-twitches/student-mobile.png)

### WT-04 · All four tabs are empty with a generic message and a toolbar for nothing
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner (all roles identical) |

- **Current problem:** Every tab shows the illustration + "No sessions found / No episodes found — There are currently no … listed here." while search/status/zone/sort remain visible.
- **Evidence:** Browser run over all four tabs; `student-desktop-salt.png`.
- **User impact:** The page feels abandoned; no next step (subscribe, see past recordings, go to Discord).
- **Why this priority:** Weak empty state on an entire page.
- **Suggested improvement:** Hide filters when the list is empty and unfiltered; explain the programme and link to where announcements happen ("New sessions are announced on Discord every Monday").

![Salt Mango Tree tab: empty](assets/weekly-twitches/student-desktop-salt.png)

### WT-05 · Active tab is not linkable; vocabulary differs per tab
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Switching tabs leaves the URL at `/dashboard/weekly-twitches` (viewer.tsx:30). Placeholders say "Search sessions…" on two tabs and "Search episodes…" on the others; only SMT/ISR have "All zones".
- **Evidence:** Browser run (URL unchanged after 3 tab clicks); screenshots.
- **User impact:** Can't share "the Inspiration Station tab"; inconsistent toolbars.
- **Why this priority:** Minor.
- **Suggested improvement:** `?tab=` param; keep the toolbar shape identical across tabs (disable zone where not applicable).

### WT-06 · Header is ad hoc
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** Hand-written h1/p (viewer.tsx:34-40) instead of `PageHeader` (DS-03).
- **Evidence:** Code.
- **User impact:** Slightly different spacing from siblings.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `PageHeader`.

## 4. Functional bugs (Category B)

No functional bugs found. All three card lists read `isError` and show an error state (office-hours-cards.tsx:105, campus-content-cards.tsx:142, gys-cards.tsx:105) — better than DS-19.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Mentor: `400 /mentor/status/`, `403 /mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Tabs stretch full width; fine. |
| Tablet 768×1024 | Tab list clipped (WT-02, DS-16). |
| Mobile 390×844 | Select replaces tabs (good); toolbar squeezed (WT-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| WT-A1 | Search unlabeled | automated `unlabeled: Search sessions...` | Medium | `aria-label`. |
| WT-A2 | Status/Sort selects labelled only by placeholder ("Sort by") | office-hours-cards.tsx:70, 86 | Low | `aria-label` on triggers. |
| WT-A3 | Mobile programme `Select` has no label | viewer.tsx:48 | Low | `aria-label="Programme"`. |
| — | Real `Tabs` with roles — good | viewer.tsx:62-97 | — | Keep. |

## 7. Redesign recommendations

The content model (four programmes) deserves an overview rather than bare tabs:

```text
Desktop
┌ Weekly Twitches ─────────────────────────────────────────────────┐
│ Weekly live sessions and shows from the μLearn community         │
│ ┌ Office Hours ─────┐┌ Salt Mango Tree ──┐┌ Inspiration Stn ─┐┌ GYS ┐│
│ │ Live Q&A w/ mentors││ Campus talk show   ││ Campus radio      ││ … ││
│ │ Next: Thu 6 pm     ││ 0 episodes         ││ 0 episodes        ││   ││
│ └────────────────────┘└────────────────────┘└───────────────────┘└───┘│
│ (selected programme)                                              │
│ [🔍 Search……] [Status ▾] [Zone ▾] [Sort ▾]                         │
│ cards… / empty: "No episodes yet — announcements on Discord →"    │
└──────────────────────────────────────────────────────────────────┘
Tablet/Mobile: programme cards become a horizontally scrollable chip row or Select.
```

- **Components:** `PageHeader`, selectable `Card`s acting as tabs (`role="tab"`), shared toolbar component used by all three lists, `StateDisplay` with action.
- **Fixes:** WT-01 (explanations), WT-02/03 (responsive), WT-04 (useful empty state), WT-05 (URL + consistent toolbar).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — technically sound tabs and error handling, but opaque naming, empty content and responsive clipping.
- **Most important problems:** WT-02, WT-01, WT-04, WT-03.
- **Redesign priority:** Medium.
- **Unverified areas:** Card and detail-dialog designs (no data on dev for any tab); zone filter behaviour.
