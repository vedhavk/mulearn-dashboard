# Search · Mentors

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.
> Sibling tabs: [Search · Learners](page-search-students.md) (the gradient-monogram card is criticised in detail there) · [Search · Campuses](page-search-campuses.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/search/mentors` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/search/mentors/page.tsx) · [search/layout.tsx](../../src/app/(dashboard)/dashboard/search/layout.tsx) · [MentorsSearchClient.tsx](../../src/features/search/components/MentorsSearchClient.tsx) · [UserSearchCard.tsx](../../src/features/search/components/UserSearchCard.tsx) · [SearchTabsClient.tsx](../../src/features/search/components/SearchTabsClient.tsx) · [SearchInput.tsx](../../src/features/search/components/SearchInput.tsx) |
| Purpose | Find mentors by name/skill and open their public profile. |
| Roles with access | All authenticated roles (`"/dashboard/search": { roles: [] }`, [route-access.ts:58](../../src/lib/auth/route-access.ts)). Sidebar item "Search". |
| Roles tested in browser | Learner (desktop, tablet, mobile, interaction run); Mentor, Enabler, Company (desktop screenshots). |
| Sections inspected | Shared "Find & Connect" header, search input, Learners/Mentors/Campuses tab links, mentor card grid, infinite scroll, loading/error/empty branches, keyboard focus on cards. |

## 2. Current UI analysis

- **Overall:** A thin search page: one input, three tab links and a grid of large pastel cards. It works, and the search/error states are handled properly, but the cards spend most of their area on a decorative monogram and say almost nothing about why you would contact a mentor.
- **Layout & hierarchy:** `PageHeader` "Find & Connect" with a one-line description (layout.tsx:20-24, `mb-10`), then the search input, then the tab links *below* the input (MentorsSearchClient.tsx:51-59), then the grid (`sm:2 / lg:3 / xl:4` columns, :77). At 1440px three mentor cards fill a 1170px-wide content area with a lot of white space below; the page is 900px tall with 3 results.
- **Typography & spacing:** Card names are `text-2xl font-bold` (UserSearchCard.tsx:76) — larger than the page's own h1 visual weight in the card grid. Chips are `text-[11px]` (:89, DS-04), karma is mono `text-xs`.
- **Navigation:** Tabs are real `<Link>`s (good: back button and deep links work), but the active tab has no `aria-current` (SearchTabsClient.tsx:24-34; browser: `aria-current = null`).
- **Component consistency:** Uses the shared `PageHeader`, `Input`, `Card`, `StateDisplay` and `Spinner`. The card itself shares `pickCardGradient` with Learners and Campuses (DS-13).
- **Usability:** Typing updates the URL (`?q=`) with `router.replace` (:34-39), so a search can be shared. The query is lost as soon as you switch tab (see SRCH-M-04).

**Upstream issue #392 (search placeholder does not change between tabs) — verified as no longer reproducible.** In the browser (1440×900, Learner) the placeholder read "Search learners by name, skill, or role…" on Learners, "Search mentors by name, skill, or role…" on Mentors, and "Search campuses by school or college…" on Campuses after clicking each tab link. Each tab passes its own `placeholder` (MentorsSearchClient.tsx:54, CampusesSearchClient.tsx:111). #392 can be closed as fixed by whoever owns it; this audit does not modify it.

## 3. UI/UX issues (Category A)

### SRCH-M-01 · Gradient-monogram card wastes ~60% of each card on decoration
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner (same on Mentor/Enabler/Company) |

- **Current problem:** Every mentor without a photo gets a `aspect-square` card with a pastel gradient and a 72px, 20%-opacity first letter (UserSearchCard.tsx:47, 59-65). The same card is used for Learners — see the full critique in [page-search-students.md](page-search-students.md) — and the same gradient palette is used for Campuses (DS-13).
- **Evidence:** Desktop screenshot: three 276×276px cards; name, one chip and a MUID bar are the only information. On mobile each card is ~360×360px, so three mentors take 1,150px of scroll.
- **User impact:** Low information density; cards look like generic "AI-template" tiles and all mentors look the same.
- **Why this priority:** Visible quality/readability problem on a primary discovery page, not a blocker.
- **Suggested improvement:** Same fix as Learners: a compact row/card (48px avatar or initials, name, headline, IG chips, karma, action). See §7.

![Mentors tab at 1440px: three pastel monogram cards](assets/search-mentors/student-desktop.png)

### SRCH-M-02 · Cards show nothing mentor-specific and there is no way to "connect"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The mentor card is identical to the learner card: name, up to three IG chips, MUID, karma, and an arrow (UserSearchCard.tsx:73-125). There is no expertise/headline, organisation, availability, mentee count, or "Request mentorship"/"Message" action, although the page is titled "Find & Connect".
- **Evidence:** Screenshots for all four roles show the same three cards with "0 Karma Pts" — karma is a learner metric and means little for a mentor.
- **User impact:** A learner looking for help cannot judge which mentor fits; every decision requires opening a profile.
- **Why this priority:** Weak information organisation in the page's primary workflow.
- **Suggested improvement:** Mentor variant of the card: headline/expertise (from the mentor profile), organisation, IGs, "Available for office hours" badge if known, and a primary "View profile" plus secondary "Request mentorship" when that flow exists. Drop karma for mentors.

### SRCH-M-03 · MUID is the most prominent line and is truncated
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 and 768×1024 · Learner |

- **Current problem:** The detail bar shows the MUID in bold (`seedcampusmentor12@mulearn`) as the "prominent line" (UserSearchCard.tsx:36-38, 109-113). It is truncated to "seedcampusmentor1…" at desktop and "seedcampusme…" at tablet.
- **Evidence:** Desktop and tablet screenshots.
- **User impact:** An internal ID that looks like an email competes with the name, and the truncated version is useless.
- **Why this priority:** Cosmetic/readability.
- **Suggested improvement:** Show MUID as secondary `text-xs text-muted-foreground` under the name (or only on the profile) and give the space to the headline.

### SRCH-M-04 · Query is dropped when switching tab; tabs sit below the input
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Each tab is a plain link to `/dashboard/search/<tab>` (MentorsSearchClient.tsx:12-16, SearchTabsClient.tsx:34), so `?q=` is not carried over. The tab row is rendered under the search input (:51-59), i.e. the scope selector comes after the query.
- **Evidence:** Browser run: typed "asha" on Learners (URL became `?q=asha`), clicked "Mentors" → URL `/dashboard/search/mentors`, input value empty.
- **User impact:** Users who search for a name and then want to check the Mentors tab must retype it. Placing scope after the query also hides that the search is scoped.
- **Why this priority:** Workflow friction on every tab switch.
- **Suggested improvement:** Build tab hrefs with the current `q` (`/dashboard/search/mentors?q=${q}`), move the tabs above the input (or render them as a segmented control attached to it), and set `aria-current="page"` on the active link.

### SRCH-M-05 · Tablet: chips wrap over the monogram and the layout depends on a fixed square
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024 · Learner |

- **Current problem:** Header and footer are `absolute` inside an `aspect-square` card (UserSearchCard.tsx:47, 74, 83). At 768px (two columns, DS-16 sidebar still open) the "Internet Of Things (IOT) And Robotics" chip wraps to two lines and becomes a pill-shaped block that covers the monogram; a long two-line name plus three chips would collide with the title.
- **Evidence:** `student-tablet.png` — third card.
- **User impact:** Visually broken cards at a common tablet width; risk of overlapping text with real data (see the Campuses tablet overlap, SRCH-C-01).
- **Why this priority:** Layout fragility with visible artefacts.
- **Suggested improvement:** Use normal flow (flex column) with `min-h` instead of absolute positioning over a fixed aspect ratio; truncate chips with `max-w-full truncate`.

![Mentors at 768px: chip wraps into a block](assets/search-mentors/student-tablet.png)

### SRCH-M-06 · Naming: "Find & Connect" vs "Search" vs "Search Mentors"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Sidebar says "Search", h1 says "Find & Connect" (layout.tsx:21), the tab title says "Search Mentors | μLearn" (page.tsx:6), and the description talks about "members across our global community" even on the Mentors tab.
- **Evidence:** Browser `document.title` = "Search Mentors | μLearn"; h1 "Find & Connect".
- **User impact:** Three names for one place; the description doesn't tell users what the Mentors tab is for.
- **Why this priority:** Cosmetic inconsistency.
- **Suggested improvement:** h1 "Search" (matching the nav) with a tab-specific description, e.g. "Find mentors by name, skill or interest group."

### SRCH-M-07 · No result count and no fallback for infinite scroll
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** Results load via an `IntersectionObserver` sentinel (`h-10` div, MentorsSearchClient.tsx:83-89). There is no "N mentors" count and no "Load more" button for keyboard/screen-reader users or when the observer misfires.
- **Evidence:** Code; only 3 mentors exist on the dev backend so paging could not be exercised.
- **User impact:** Users can't tell how many matches exist; keyboard users must tab through every card to trigger more.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Show "Showing 24 of 132 mentors" above the grid and a visible "Load more" button under the sentinel.

## 4. Functional bugs (Category B)

No functional bugs found. The query, loading, error (`isError` → "Failed to load results. Please try again.", MentorsSearchClient.tsx:67-72) and empty (`StateDisplay variant="no-results"`) branches are all handled — better than most pages (cf. DS-19).

**403s on `/user/info/` and `/profile/user-level-feed/` (Learner):** recorded once by the automated crawl. On a fresh load in the interaction run only the usual `400 /company/profile/` (DS-23) occurred, and the topbar level badge rendered normally ("lvl1 0/20", fed by `useUserLevelFeed` in [GameProgressBar.tsx](../../src/features/mujourney/components/GameProgressBar.tsx)). Nothing visible on the page depends on `/user/info/`. Most likely a transient auth-refresh race. **Needs further verification** if it recurs.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` on every load (DS-23); crawl only: `403 /api/v1/dashboard/user/info/`, `403 /api/v1/dashboard/profile/user-level-feed/` (Learner); `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/` (Mentor, DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 cards in a 4-column grid, large white area below. Fine but sparse. |
| Tablet 768×1024 | Two columns beside the 240px sidebar (DS-16). Chip wraps into a block (SRCH-M-05); MUID truncated to ~12 chars. |
| Mobile 390×844 | Tabs become a 3-column grid (good). Each card is ~360px tall → 3 mentors = ~1,150px of scroll (page 1,458px). |

![Mentors at 390px](assets/search-mentors/student-mobile.png)

Recommendation: on mobile use a list row (~72px per mentor) instead of square cards.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SRCH-M-A1 | Card link accessible name starts with the monogram and runs on: "S Seed Campus Mentor 12 Space seedcampusmentor12@mulearn 0 K…" | Browser focus trace on first card | Low | `aria-hidden` on the monogram span (UserSearchCard.tsx:62) and the arrow pill; give the link `aria-label={`${full_name}, view profile`}`. |
| SRCH-M-A2 | Active tab not exposed | `aria-current` null (SearchTabsClient.tsx:34) | Low | `aria-current={isActive ? "page" : undefined}`. |
| SRCH-M-A3 | Search input has only `aria-label="Search"` (same on all three tabs) | SearchInput.tsx:26 | Low | Pass a tab-specific label ("Search mentors"). |
| SRCH-M-A4 | 11px chips | UserSearchCard.tsx:89 (DS-04) | Low | `text-xs` minimum. |
| — | Focus ring is visible (2px black ring on the rounded card) — good. | `student-desktop-card-focus.png` | — | Keep. |

![Keyboard focus on the first mentor card](assets/search-mentors/student-desktop-card-focus.png)

## 7. Redesign recommendations

The search page is functionally sound; the card is the weak part. Shared redesign for Learners/Mentors (see [page-search-students.md](page-search-students.md) §7 for the learner version):

```text
Desktop
┌ Search ─────────────────────────────────────────────────────────┐
│ [ Learners | Mentors• | Campuses ]                               │
│ [🔍 Search mentors by name, skill or IG……………………] [IG ▾] [Sort ▾]│
│ 32 mentors                                                       │
│ ┌──────────────────────────────┐ ┌──────────────────────────────┐│
│ │ (AV) UX Audit Mentor          │ │ (AV) Pranav P                ││
│ │      Senior designer @ Acme   │ │      IoT engineer            ││
│ │      [UI/UX] [Web]  Available │ │      [IoT & Robotics]        ││
│ │      [View profile] [Request] │ │      [View profile] [Request]││
│ └──────────────────────────────┘ └──────────────────────────────┘│
│                       [ Load more ]                              │
└─────────────────────────────────────────────────────────────────┘
Mobile: same card as a full-width row (avatar left, text right), ~96px tall.
```

- **Components:** `PageHeader`, `Tabs` styled as links with `aria-current`, `SearchInput` + `Select` for IG, `Avatar` (initials fallback in brand-neutral grey), `Badge` for IGs, `Button` pair.
- **Fixes:** SRCH-M-01/02/03 (content), M-04 (query preserved, tabs first), M-05 (normal flow), M-07 (count + Load more).

## 8. Final page assessment

- **Overall quality:** 3/5 — solid plumbing (URL state, error state, real links, visible focus) with a decorative, information-poor card.
- **Most important problems:** SRCH-M-02, SRCH-M-01, SRCH-M-04, SRCH-M-05.
- **Redesign priority:** Medium (card redesign shared with Learners).
- **Unverified areas:** Infinite scroll with >1 page (only 3 mentors on dev); whether the backend actually matches "skill, or role" as the placeholder promises; photo-card variant (no test mentor has a photo); dark mode of the photo scrim.
