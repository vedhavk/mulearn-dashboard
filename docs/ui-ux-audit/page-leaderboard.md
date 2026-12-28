# Leaderboard

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/leaderboard` (`?category=students|campus&timeframe=monthly|overall`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/leaderboard/page.tsx) · [leaderboard-view.tsx](../../src/features/leaderboard/components/leaderboard-view.tsx) · [leaderboard-controls.tsx](../../src/features/leaderboard/components/leaderboard-controls.tsx) · [category-selector.tsx](../../src/features/leaderboard/components/category-selector.tsx) · [timeframe-toggle.tsx](../../src/features/leaderboard/components/timeframe-toggle.tsx) · [podium.tsx](../../src/features/leaderboard/components/podium.tsx) · [leaderboard-card.tsx](../../src/features/leaderboard/components/leaderboard-card.tsx) |
| Purpose | Rank learners or campuses by karma, monthly or all-time. |
| Roles with access | All authenticated roles ([route-access.ts:54](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | Learner (desktop/tablet/mobile; switched to Overall, Campus·Overall, searched); Mentor, Enabler, Company (desktop screenshots). |
| Sections inspected | Header, Students/Campus selector, Monthly/Overall toggle, search, podium (needs ≥3 rows), list, pagination, empty/error states. |

## 2. Current UI analysis

- **Overall:** Simple and URL-driven (category and timeframe are query params — shareable), with a podium + list design and proper loading/error states. On dev the Students views are empty and the Campus view exposes a hard-coded "Learner" column; the empty-state copy logic is inverted.
- **Layout & hierarchy:** Header with description (leaderboard-controls.tsx:40-45) → category buttons left / timeframe buttons right → search (`max-w-md`) → podium (only when ≥3 rows on page 1 with no search, leaderboard-view.tsx:37) → list with column headers → pagination.
- **Typography & spacing:** Column headers `text-[10px] uppercase tracking-widest` (:102-113, DS-04). Empty state is a lone `text-muted-foreground` line in a 50vh box (:140-148).
- **Navigation:** Category/timeframe update the URL (browser: `?timeframe=overall&category=campus`). Rows and podium cards are `Link`s (leaderboard-card.tsx:42, podium.tsx:14).
- **Component consistency:** Desktop category = two buttons; mobile category = a `Select` (category-selector.tsx) while timeframe stays as buttons. Both toggles use filled blue for "selected" and outline for "unselected", identical to primary/secondary buttons elsewhere.
- **Usability:** Timeframe buttons expose `aria-pressed` (timeframe-toggle.tsx:80, 90) — good.

## 3. UI/UX issues (Category A)

### LB-01 · Empty leaderboard is a bare sentence
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner (also Company/Mentor/Enabler) |

- **Current problem:** Students · Monthly and Students · Overall both render only "No leaderboard data available." centred in empty space (:140-148).
- **Evidence:** `student-desktop.png`, `student-desktop-overall.png`.
- **User impact:** Learners don't learn why (new month? nobody has karma yet?) or how to get on the board.
- **Why this priority:** Weak state on the page's main view.
- **Suggested improvement:** `StateDisplay` with icon, "No karma earned yet this month", and a CTA "Earn karma → μJourney / Tasks". Show the viewer's own rank row even when empty ("You: 0 karma").

![Leaderboard, Students · Monthly](assets/leaderboard/student-desktop.png)

### LB-02 · Two toggle groups that look like four primary buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 and 390×844 · Learner |

- **Current problem:** "Students | Campus" (left) and "Monthly | Overall" (right) are separate button pairs with the selected one filled blue (DS-18 contrast) and pushed to opposite edges. On mobile the category turns into a `Select` but timeframe stays as buttons, centred.
- **Evidence:** Desktop/mobile screenshots.
- **User impact:** Reads as four CTAs rather than two filters; different control types per breakpoint.
- **Why this priority:** Visual hierarchy/consistency.
- **Suggested improvement:** Two `ToggleGroup`/segmented controls side by side above the search ("Learners | Campuses" · "This month | All time"), same on all breakpoints.

![Leaderboard at 390px](assets/leaderboard/student-mobile.png)

### LB-03 · Naming: "Students" vs "Learners"; description ignores Campus view
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Category label "Students" while the rest of the product says "Learners" (Search tab, list column). Description "Recognizing top learners in the μLearn community" stays on the Campus view.
- **Evidence:** Screenshots.
- **User impact:** Inconsistent vocabulary.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** "Learners" / "Campuses"; description per category.

### LB-04 · Ties at 0 karma get distinct ranks
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Campus · Overall lists MBCET #1 and St. Josephs #2, both with 0 karma.
- **Evidence:** `student-desktop-campus-overall.png`.
- **User impact:** Rankings look arbitrary; the campus page claims St. Josephs is #1 ([page-campus-detail.md](page-campus-detail.md) CAMP-D-03).
- **Why this priority:** Data presentation, minor.
- **Suggested improvement:** Show equal ranks for ties ("=1") and hide entries with 0 karma or label them "Unranked".

### LB-05 · Learner gamification shown identically to Company accounts
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** Company users get the same learner leaderboard (and the topbar "lvl1 0/20" progress bar).
- **Evidence:** `company-desktop.png`.
- **User impact:** Irrelevant gamification for recruiters; they'd rather see top learners by skill.
- **Why this priority:** Role-appropriateness, low impact.
- **Suggested improvement:** For Company, hide the personal level badge; consider a "Top learners by IG" view.

## 4. Functional bugs (Category B)

### LB-B1 · Empty-state messages are swapped
- **Status:** Confirmed (step 1, 1440×900 · Learner); step 2 Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open `/dashboard/leaderboard` (Students · Monthly) with no karma data. 2. Then type a name that doesn't exist.
- **Expected:** Step 1: "No karma yet this month." Step 2: "No results found."
- **Actual:** Step 1 shows the generic "No leaderboard data available." The month-specific copy is only reachable *while searching*: `!search ? "No leaderboard data available." : category === "students" && timeframe === "monthly" ? "No karma yet this month." : "No results found."` (leaderboard-view.tsx:142-146). So a failed search on Students · Monthly says "No karma yet this month."
- **Fix:** `search ? "No results found." : category === "students" && timeframe === "monthly" ? "No karma yet this month." : "No leaderboard data available."`

### LB-B2 · Campus leaderboard column says "Learner"
- **Status:** Confirmed · **Priority:** Low
- **Steps to reproduce:** Open `?category=campus&timeframe=overall`.
- **Expected:** Column header "Campus".
- **Actual:** "LEARNER" above college names — hard-coded at leaderboard-view.tsx:106-110.
- **Fix:** `{category === "campus" ? "Campus" : "Learner"}`.

![Campus · Overall: "Learner" header above campuses](assets/leaderboard/student-desktop-campus-overall.png)

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Students · Monthly and Overall return no rows although the campus page lists learners (all with 0 karma); campus rank differs between this page and the campus detail page.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Toggles at opposite edges; 50vh empty area. |
| Tablet 768×1024 | No overflow (automated `wide` empty); same layout as desktop. |
| Mobile 390×844 | Category becomes a Select; timeframe buttons centred; fine. Podium layout not verifiable (no data). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LB-A1 | Search input unlabeled | automated `unlabeled: Search by name or MUID` (DS-21) | Medium | `aria-label`. |
| LB-A2 | List is a div grid with visual column headers, no table/list semantics | leaderboard-view.tsx:95-123 | Low | `<ol>` with rank as list number, or `<table>`. |
| LB-A3 | 10px column headers | :102-113 (DS-04) | Low | `text-xs`. |
| LB-A4 | Category buttons (desktop) — verify `aria-pressed` like the timeframe toggle | category-selector.tsx | Low | Add if missing. |
| LB-A5 | Selected toggle white-on-blue 3.88:1 | DS-18 | Low | Token fix. |

## 7. Redesign recommendations

Not required; fix states and controls.

```text
┌ Leaderboard ───────────────────────────────────────────┐
│ Top learners by karma                                  │
│ [Learners | Campuses]  [This month | All time]          │
│ [🔍 Search by name or MUID]                             │
│ ┌ You · #— · 0 karma  → Earn karma ┐                    │
│ (podium when ≥3)                                        │
│ #  Learner / Campus                     Karma           │
│ =1 MBCET                                 0              │
└────────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3/5 — clean, URL-driven, accessible timeframe toggle; poor empty state and two copy bugs.
- **Most important problems:** LB-B1, LB-01, LB-B2, LB-02.
- **Redesign priority:** Low.
- **Unverified areas:** Podium and pagination with real data; tablet/mobile with entries; the error state.
