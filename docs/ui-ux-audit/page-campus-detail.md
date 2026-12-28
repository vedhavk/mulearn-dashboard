# Campus detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/campus/[id]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/campus/[id]/page.tsx) · [campus-view.tsx](../../src/features/campus/components/campus-view.tsx) · [stats-cards.tsx](../../src/features/campus/components/stats-cards.tsx) · [weekly-karma-card.tsx](../../src/features/campus/components/weekly-karma-card.tsx) · [campus-detail-sections.tsx](../../src/features/campus/components/campus-detail-sections.tsx) |
| Purpose | Public profile of one campus: karma, rank, members, weekly trend, leadership, IG chapters, top learners, karma by cluster. |
| Roles with access | Any authenticated user (no entry in route-access; reached from [Search · Campuses](page-search-campuses.md)). |
| Roles tested in browser | Learner (desktop, tablet, mobile) on the seeded "St. Josephs College of Engineering and Technology". |
| Sections inspected | Header banner, 4 stat cards, Weekly Karma Trend, Campus Lead, Active IG Chapters, Execom, Top 10 Campus Leaderboard, Karma by Cluster, loading skeleton, not-found branch. |

## 2. Current UI analysis

- **Overall:** A tidy dashboard-style profile with a clear h1 and sensible sections, but most widgets don't cope with a campus that has little activity (all-zero chart, "#1" rank with 0 karma), and the tablet layout squeezes the two-column cards until text truncates or wraps awkwardly.
- **Layout & hierarchy:** Header card with h1 (`text-3xl md:text-4xl font-extrabold`, campus-view.tsx:140) and zone/code chips, then a 4-up stat row, a full-width chart, a 2-column block (Lead + IG chapters | Execom) and a 2-column block (Top 10 | Karma by cluster) (:198-224). Order is reasonable: identity → numbers → trend → people.
- **Typography & spacing:** Stat labels are uppercase tracked micro text; "LAST 7 DAYS" badge is `text-[10px]` (weekly-karma-card.tsx:19) and chart dates `text-[10px]` (DS-04).
- **Navigation:** No breadcrumb or "Back to search"; the only way back is the browser. Execom members link to profiles (campus-detail-sections.tsx:86), but the Campus Lead and the Top-10 rows don't.
- **Component consistency:** Uses `Card`/`CardTitle` (div) for every section, so the page has only one heading (h1) — section titles aren't headings (DS-03). Header has decorative blur blobs labelled "Premium Header Banner" (campus-view.tsx:131-135, DS-13); stat icons sit in pastel tiles.
- **Usability:** Data-rich and readable at desktop; meaning of some numbers is unclear (see CAMP-D-03).

## 3. UI/UX issues (Category A)

### CAMP-D-01 · Weekly Karma Trend draws seven flat bars and hides the values
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** When every day is 0 the chart still renders (empty state only triggers for `data.length === 0`, weekly-karma-card.tsx:24, 69) with each bar forced to `Math.max(height, 2)%` (:44). Value labels are `opacity-0` until hover when 0 (:38), and the tooltip is hover-only (:46).
- **Evidence:** Desktop screenshot: a 280px-tall white area with seven thin black lines and day labels — looks like a broken chart.
- **User impact:** Visitors can't tell whether data failed to load or the campus had no activity; keyboard/touch users never see values.
- **Why this priority:** Misleading visual, not blocking.
- **Suggested improvement:** If `sum === 0`, show "No karma earned in the last 7 days" in the existing empty-state box. Otherwise always print values above bars, and give the chart an `aria-label` summary ("Weekly karma: Tue 0, Wed 12, …").

![Campus detail at 1440px](assets/campus-detail/student-desktop.png)

### CAMP-D-02 · Mobile chart is clipped with a hidden horizontal scroll
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner |

- **Current problem:** The chart has `min-w-[480px]` inside `overflow-x-auto scrollbar-none` (weekly-karma-card.tsx:25-26) — wider than a 390px screen, with no scrollbar (DS-01).
- **Evidence:** Mobile screenshot: "SAT 12/2…" cut at the right edge; SUN/MON invisible.
- **User impact:** Two of seven days are hidden and nothing tells the user to swipe.
- **Why this priority:** Content clipped on mobile.
- **Suggested improvement:** Drop the min-width; 7 bars fit in 340px with `gap-1` and single-letter day labels ("T 22").

![Campus detail at 390px: chart cut off at Saturday](assets/campus-detail/student-mobile.png)

### CAMP-D-03 · "Rank #1 among all campuses" with 0 karma; ties shown as ranks
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The stat row shows TOTAL KARMA **0** next to RANK **#1 among all campuses** (stats-cards.tsx:11-18). The Top-10 list ranks ten people 1–10 who all have 0 karma.
- **Evidence:** Desktop screenshot. The Leaderboard page (Campus · Overall) ranks MBCET #1 and this campus #2 — see [page-leaderboard.md](page-leaderboard.md).
- **User impact:** Numbers look fake; users lose trust in rankings.
- **Why this priority:** Visible inconsistency in headline data.
- **Suggested improvement:** Show "Unranked" / "—" when karma is 0, and use shared ranks for ties ("=1"). Make both pages read the same rank source (backend).

### CAMP-D-04 · Raw role codes, "Global Ig"-style copy and grammar
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Execom roles render the backend value verbatim: "CRD CampusIGCoLead", "CRD CampusIGLead" (`member.role_title`, campus-detail-sections.tsx:96). Counts read "1 members" (:176, :205). Execom initials ("AM", "FR") have no avatar circle, unlike the Top-10 list.
- **Evidence:** Desktop screenshot.
- **User impact:** Jargon and grammar errors make the page feel unfinished.
- **Why this priority:** Copy/cosmetic.
- **Suggested improvement:** Map role codes to labels ("Creative Design · IG Co-lead"); pluralise counts; reuse the `Avatar` fallback.

### CAMP-D-05 · Tablet: two-column cards are too narrow (truncation and broken rows)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024 · Learner |

- **Current problem:** At 768px the `md:grid-cols-2` sections (campus-view.tsx:210, 221) get ~235px each because the sidebar stays open (DS-16). "Creative Design" truncates to "Creativ…", Top-10 names/MUIDs truncate, and Karma-by-Cluster rows wrap the value under the label ("Unclustered / 0 karma · 16 / members").
- **Evidence:** `student-tablet.png`.
- **User impact:** Key names unreadable on tablets.
- **Why this priority:** Readability problem at a common width.
- **Suggested improvement:** Switch these grids to `lg:grid-cols-2`; in Karma by Cluster put the value on its own line by design (`flex-col sm:flex-row`).

![Campus detail at 768px](assets/campus-detail/student-tablet.png)

### CAMP-D-06 · Failure looks like "Campus Not Found"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all |

- **Current problem:** Any `!info` — including a network/500 error — renders "Campus Not Found … with ID: {id}" (campus-view.tsx:115-127). `isError` is never read (DS-19).
- **Evidence:** Code.
- **User impact:** A temporary outage tells users the campus doesn't exist, and shows them a raw UUID.
- **Why this priority:** Misleading state on failure.
- **Suggested improvement:** Distinguish 404 (not found + link to Search) from other errors (`StateDisplay variant="error"` + Retry). Don't print the ID.

### CAMP-D-07 · No way back and inconsistent profile links
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** No breadcrumb/back link; only Execom names are links (campus-detail-sections.tsx:86-94). Tab title is the static "Campus Details | μLearn" (page.tsx:5), not the campus name.
- **Evidence:** Code + screenshots.
- **User impact:** Hard to return to search results; browser tabs/history all read "Campus Details".
- **Why this priority:** Navigation friction.
- **Suggested improvement:** Breadcrumb "Search › Campuses › {name}"; link Campus Lead and Top-10 rows to `/profile/{muid}`; `generateMetadata` with the campus name.

### CAMP-D-08 · Mobile: four tall stat cards cost ~740px
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Learner |

- **Current problem:** Stats stack one per row (`md:grid-cols-2 lg:grid-cols-4`), each ~170px tall.
- **Evidence:** Mobile screenshot: chart starts at y≈1,090.
- **User impact:** Long scroll before any trend or people data.
- **Why this priority:** Mobile density.
- **Suggested improvement:** `grid-cols-2` on mobile with compact stat tiles.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23). Total members (32) differs from the search card (27). Campus rank differs from the Leaderboard page. The automated crawl captured the h1 as "St. Josephs **Colege**…" while the rendered page shows "College" — possibly a different field during load; **needs further verification**.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Clean layout; empty chart dominates (CAMP-D-01). |
| Tablet 768×1024 | Stats 2×2 (good); 2-column people cards too narrow (CAMP-D-05). |
| Mobile 390×844 | Everything stacks; chart clipped (CAMP-D-02); 3,000px page. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CAMP-D-A1 | Chart has no text alternative; values hover-only | weekly-karma-card.tsx:38, 46 | Medium | Visible values + `role="img"` with summary label, or a visually-hidden table. |
| CAMP-D-A2 | Section titles are `div`s (CardTitle), only one heading on the page | headings: `H1` only | Low | Render CardTitle `as="h2"` (DS-03). |
| CAMP-D-A3 | 10px text (chart dates, "LAST 7 DAYS") | weekly-karma-card.tsx:19, 59 | Low | `text-xs` minimum (DS-04). |
| CAMP-D-A4 | Decorative blobs and icons not hidden | campus-view.tsx:134-135 | Low | `aria-hidden`. |

## 7. Redesign recommendations

Not needed as a whole; fix the widgets. Suggested compact mobile order:

```text
Mobile
┌ St. Josephs College of Engineering… ┐
│ Central Zone · SJC                  │
├──────────────┬──────────────────────┤
│ Karma 0      │ Rank —               │
│ Members 32   │ Active (30d) 4       │
├─────────────────────────────────────┤
│ Last 7 days: no karma earned        │
├─────────────────────────────────────┤
│ Top learners (link rows)            │
│ Leadership (lead + execom, linked)  │
│ IG chapters · Karma by cluster      │
└─────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3/5 — well structured, but low-activity campuses expose misleading widgets, and tablet/mobile squeeze content.
- **Most important problems:** CAMP-D-03, CAMP-D-01, CAMP-D-02, CAMP-D-05, CAMP-D-06.
- **Redesign priority:** Low.
- **Unverified areas:** Social links block (seeded campus has none); a campus with real karma; other roles (only the Learner was captured for this route); dark mode.
