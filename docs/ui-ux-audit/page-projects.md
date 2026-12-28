# Projects

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/projects` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/projects/page.tsx) · [projects-listing-page.tsx](../../src/features/projects/components/projects-listing-page.tsx) · [project-card.tsx](../../src/features/projects/components/project-card.tsx) · [project-detail-modal.tsx](../../src/features/projects/components/project-detail-modal.tsx) · [project-wizard.tsx](../../src/features/projects/components/project-wizard.tsx) |
| Purpose | Browse, search, sort and upvote community projects; open details; add your own project. |
| Roles with access | All authenticated roles (sidebar "Projects", [nav-config.ts:295](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Learner (desktop/tablet/mobile, opened a detail modal, keyboard trace); Mentor, Enabler, Company (desktop screenshots — identical). |
| Sections inspected | Sticky header (title + count, search, sort, Add Project), project card grid, pagination, detail modal (opened, not edited), upvote controls (not clicked). |

## 2. Current UI analysis

- **Overall:** A visually striking grid of identical dark "folder" cards with an orange glow. Search, sort and server-side pagination are solid, but the card is theme-blind, duplicates its main action, and breaks at tablet width.
- **Layout & hierarchy:** `PageHeader` with title "Projects (12 total)" and the toolbar as `action` inside a sticky bar (projects-listing-page.tsx:106-161); 3-column grid below (:193-195); pagination only if >1 page (:211-220).
- **Typography & spacing:** Card title 18px `line-clamp-1` (project-card.tsx:288), description 12.5px at `text-white/45` (:297), creator caption `text-[11px]` (:260), status badge `text-[9px]` (:292, DS-04). Vote count padded to two digits ("01 Vote", :320).
- **Navigation:** Clicking a card opens a modal; the URL doesn't change (see PROJ-06).
- **Component consistency:** The card uses hard-coded colours (`#171717`, `#ff7a4d`, a radial gradient — :164-170, DS-08) and an SVG folder silhouette, unlike any other card in the app. The page renders its own `<main>` inside the layout's `<main>` (:104, DS-07).
- **Usability:** Search is debounced and synced to `?q=&sort=&page=` (:75-82) — shareable. Loading skeletons and an error state with "Try again" exist (:166-182) — good.

**Upstream issue #435 (Projects lacks filter/sort) — partially addressed.** Verified in the browser: a sort select exists ("Recent", options Oldest / Most voted / Least voted, :27-32) and a search box. There is still **no filter** (by skill/tech, interest group, campus, status, or "My projects"). Reference #435 when adding filters.

## 3. UI/UX issues (Category A)

### PROJ-01 · Tablet: toolbar overflows — "Add Project" clipped, search squeezed to "Search pr"
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** The header keeps title + search + sort + button on one row from `sm` up (`sm:flex-row`, projects-listing-page.tsx:119) while the sidebar takes 240px (DS-16). The automated check found the toolbar and button extending to x=810 on a 768px viewport.
- **Evidence:** `student-tablet.png`: "Add Pro…" cut off at the right edge; search input ~90px wide.
- **User impact:** The primary action is partially hidden on tablets; the search box is unusable.
- **Why this priority:** Clipped layout hiding a primary CTA.
- **Suggested improvement:** Stack toolbar under the title below `lg` (`lg:flex-row`), or move "Add Project" next to the title and let search take the full row.

![Projects at 768px: Add Project clipped](assets/projects/student-tablet.png)

### PROJ-02 · Tablet: fixed-ratio cards cut off votes and comments
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** The card is `aspect-[8/7]` with content absolutely positioned (`absolute inset-0 flex flex-col`, project-card.tsx:164, 183) and `overflow-hidden`. At ~205px wide there is no room for the bottom stats row.
- **Evidence:** `student-tablet.png`: every card ends after the description; "06 Votes · 2 Comments" are not visible at all.
- **User impact:** Vote/comment counts and the bottom upvote control disappear on tablets.
- **Why this priority:** Content and a control clipped.
- **Suggested improvement:** Let the card size to content (`min-h` instead of `aspect`), and use 1 column at `md` while the sidebar is open.

### PROJ-03 · Two upvote buttons per card, and padded "01 Vote"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The top-right pill (`↑ 1`) and the bottom "01 Vote" are both buttons named "Upvote project" that do the same thing (project-card.tsx:210-225 and :304-325). Counts are zero-padded ("01", "09").
- **Evidence:** Screenshot; keyboard trace: card → "Upvote project" → (next) "Upvote project" again.
- **User impact:** Doubles tab stops per card (3 per card × 12), confuses screen-reader users, and the padding reads like a rank ("01").
- **Why this priority:** Visible duplication and keyboard friction.
- **Suggested improvement:** Keep one upvote toggle (bottom-left, with label "Upvote (6)") and show the count plainly; remove `pad2`.

![Projects at 1440px](assets/projects/student-desktop.png)

### PROJ-04 · Dark-only, identical cards with low-contrast text
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Every card is the same near-black folder with an orange radial glow, "fixed dark-only treatment, theme-independent" (project-card.tsx:165-170). In light mode the page becomes a wall of black tiles; nothing differentiates projects except the tiny logo. Description `text-white/45` on `#171717` computes to ≈4.5:1 (borderline fail for 12.5px text); creator/date caption is 11px.
- **Evidence:** Desktop and mobile screenshots (12 identical dark tiles; mobile ~280px per card).
- **User impact:** Heavy, hard-to-scan grid; the design is decorative rather than informative (no tech stack, no status, no team size on the card).
- **Why this priority:** Visual hierarchy/readability across the whole page.
- **Suggested improvement:** Theme-aware `Card` with the project cover/screenshot (the detail modal already has screenshots) or logo, title, one-line description at `text-muted-foreground`, 2–3 tech chips, maker avatars, upvote + comment counts.

### PROJ-05 · No filtering (upstream #435)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Only search and sort exist (projects-listing-page.tsx:120-152). Projects carry skills ("Built with: Flutter, FastAPI, UI Design" in the modal) but they can't be filtered; there's no "My projects" view on this page.
- **Evidence:** Desktop toolbar; detail modal shows tech tags.
- **User impact:** Finding "IoT projects" or your own projects means paging through everything.
- **Why this priority:** Discovery friction (known upstream request #435).
- **Suggested improvement:** Add a "Tech" multi-select and a "Mine / All" toggle; keep sort.

### PROJ-06 · Project details are modal-only — not linkable or shareable
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** `detailId` is local state (projects-listing-page.tsx:50, 223-233); opening a project doesn't touch the URL.
- **Evidence:** Browser: after clicking the first card the dialog opened and the URL stayed `/dashboard/projects`.
- **User impact:** Can't share a project link, can't open in a new tab, browser Back leaves the page instead of closing the modal. Problem Statements solves this with a "View Full Page" route.
- **Why this priority:** Navigation friction for a social/showcase feature.
- **Suggested improvement:** Sync `?project=<id>` (or a `/dashboard/projects/[id]` page with the modal as an intercepted route).

![Project detail modal](assets/projects/student-desktop-detail-modal.png)

### PROJ-07 · Inconsistent dates and empty banner band in the modal
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Cards show `toLocaleDateString()` → "11/16/2026" (US order on an Indian product) once older than 30 days (project-card.tsx:111); the modal shows "Nov 16, 2026". The modal reserves ~160px for a banner and shows an empty pink gradient when none exists.
- **Evidence:** Card grid vs modal screenshot.
- **User impact:** Ambiguous dates (11/12 vs 12/11); wasted space in the modal.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use one formatter (`format(date, "d MMM yyyy")`) and hide the banner when there's no image.

### PROJ-08 · "(12 total)" inside the h1, page-level `<main>`
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** The count is part of the PageHeader title node (projects-listing-page.tsx:108-117), so the h1 reads "Projects (12 total)". The page wraps itself in `<main>` (:104) inside the layout's `<main>` (DS-07).
- **Evidence:** Automated heading capture `H1: "Projects\n(12 total)"`.
- **User impact:** Noisy heading for screen-reader users; duplicate landmark.
- **Why this priority:** Minor semantics.
- **Suggested improvement:** Put the count in `description` or a badge outside the h1; use `<div>` for the page wrapper.

## 4. Functional bugs (Category B)

No functional bugs found (voting and Add Project were not exercised — mutating actions are out of scope).

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Mentor: `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 columns, 12 cards, page 1,540px. OK, visually heavy. |
| Tablet 768×1024 | Toolbar overflow (PROJ-01) and clipped card footers (PROJ-02). |
| Mobile 390×844 | Toolbar stacks with full-width Add Project (good); 12 cards ≈ 3,760px. One logo failed to render in the capture (blank tile on "KSRTC Seat Tracker") — likely lazy image timing. |

![Projects at 390px](assets/projects/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| PROJ-A1 | Card is `role="button"` containing other buttons and a link (nested interactive) and its accessible name is the whole card text ("1 Meera Balakrishnan 11/16/2026 Student Bus Pass W…") | Browser focus trace; project-card.tsx:154-163 | Medium | Make the title an `<a>`/`<button>` with a stretched pseudo-element; keep vote/link outside it. Better than DS-17 (it is focusable) but still noisy. |
| PROJ-A2 | Duplicate "Upvote project" buttons | :221, :312 | Medium | One control (PROJ-03). |
| PROJ-A3 | 9–11px text (status badge, creator) | :260, :292 | Low | ≥12px (DS-04). |
| PROJ-A4 | Description ≈4.5:1 on dark | :297 | Low | `text-white/65`. |
| PROJ-A5 | Search and sort have `aria-label`s — good | :125, :140 | — | Keep (reference pattern for other pages). |

## 7. Redesign recommendations

The card is the weak part; the page shell is fine.

```text
Desktop
┌ Projects                                   [ + Add project ] ┐
│ [🔍 Search projects……] [Tech ▾] [Mine|All] Sort: [Recent ▾] │
│ 12 projects                                                  │
│ ┌──────────────────────┐ ┌──────────────────────┐ ┌────────┐ │
│ │ [cover / screenshot] │ │ [cover]              │ │ …      │ │
│ │ (logo) Student Bus…  │ │ (logo) Sign to Text  │ │        │ │
│ │ Carry your bus pass… │ │ Recognises 60 ISL…   │ │        │ │
│ │ [Flutter][FastAPI]   │ │ [ML][Android]        │ │        │ │
│ │ (av)(av) Meera +1    │ │ (av) Aiswarya        │ │        │ │
│ │ ▲ 6   💬 2   16 Nov  │ │ ▲ 9   💬 3   16 Nov  │ │        │ │
│ └──────────────────────┘ └──────────────────────┘ └────────┘ │
│                    ‹ Prev  Page 1 of 2  Next ›               │
└──────────────────────────────────────────────────────────────┘
Card click → /dashboard/projects?project=<id> (modal) with "Open full page".
```

- **Components:** `PageHeader` (actions), `Input`, `MultiSelect`/`Combobox` for tech, `ToggleGroup`, theme-aware `Card` in normal flow, `Avatar` group, single `Toggle` for upvote (`aria-pressed`).
- **Fixes:** PROJ-01/02 (flow layout, stacked toolbar), PROJ-03 (one vote control), PROJ-04 (theme + information), PROJ-05 (#435 filters), PROJ-06 (URL state).

## 8. Final page assessment

- **Overall quality:** 3/5 — good data plumbing and labelled controls; the bespoke dark card is heavy, duplicated and fragile.
- **Most important problems:** PROJ-01, PROJ-02, PROJ-03, PROJ-06, PROJ-05.
- **Redesign priority:** Medium (card + filters).
- **Unverified areas:** Upvoting, Add Project wizard and comments (mutations); pagination beyond page 1 (only 12 projects visible, page shows "12 total"); dark mode; behaviour of draft/rejected status badges.
