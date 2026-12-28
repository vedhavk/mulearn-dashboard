# Search › Learners ("Find & Connect")

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced by ID. Sibling tabs: [page-search-mentors.md](page-search-mentors.md), [page-search-campuses.md](page-search-campuses.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/search/students` (`/dashboard/search` redirects here) |
| Source | [search/layout.tsx](../../src/app/(dashboard)/dashboard/search/layout.tsx) · [students/page.tsx](../../src/app/(dashboard)/dashboard/search/students/page.tsx) · [StudentsSearchClient.tsx](../../src/features/search/components/StudentsSearchClient.tsx) · [UserSearchCard.tsx](../../src/features/search/components/UserSearchCard.tsx) · [card-gradients.ts](../../src/lib/card-gradients.ts) |
| Purpose | Find other members by name, skill or role, and open their public profile. |
| Roles with access | Everyone, including signed-out visitors (public dashboard route, `src/lib/auth/public-routes.ts`). |
| Roles tested in browser | Signed-out visitor, Learner, Mentor, Enabler, Company (desktop); Learner (tablet and mobile) |
| Sections inspected | Page header, search input, Learners/Mentors/Campuses tab pills, result cards, infinite scroll, dark mode, signed-out shell |

## 2. Current UI analysis

- **Overall:** the page is a grid of very large pastel-gradient cards, each about 275px tall on desktop and 375px on mobile. Each card shows only a name, a giant faded monogram letter, the μID and karma. It's the clearest example in the app of the generic "AI-template" look (DS-13).
- **Layout & hierarchy:** the name is the biggest text (24px). The useful data (μID, karma, skills) is squeezed into a frosted pill at the bottom in 12px monospace. The monogram, which carries no information, takes the most space.
- **Typography & spacing:** "Karma Pts" is set in a monospace font that appears nowhere else. Interest chips are 11px (DS-04).
- **Navigation:** the tabs are styled as pill buttons under the search box. The search placeholder does change per tab ("Search learners…", "Search mentors…", "Search campuses…"), so upstream issue #392 doesn't reproduce here. That was checked in the source and the placeholder seen in the screenshot.
- **Component consistency:** the gradient card design is shared with Interest Groups, but differs from Problem Statements, which uses plain white cards with chips and is the clearer pattern.
- **Usability:** there are no filters (skill, IG, college, level), no sort, no result count and no "load more" indicator (it's infinite scroll). The Learners tab also returns mentors and company users ("Seed Company Mentor 20", "mentor4"); see the backend observation.

## 3. UI/UX issues (Category A)

### SRCH-S-01 · Huge gradient cards carry almost no information (major redesign)
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 (4 per row), 390×844 (1 per screen) · all roles |

- **Current problem:** each card spends about 70% of its area on a gradient and a single faded letter. On mobile a user sees about 2 people per screen and fewer than 7 in 2,600px of scrolling. Cards for people without interests look identical except for the name.
- **Evidence:** screenshots below; `UserSearchCard.tsx` (`pickCardGradient`, monogram block).
- **User impact:** finding the right person (by skill, college or level) means opening profiles one by one. On mobile it's mostly scrolling.
- **Why this priority:** the core task of the page (finding people) is badly served, with a serious mobile cost.
- **Suggested improvement:** replace the cards with compact people rows or cards (64–88px): avatar (real photo or initials, 40px), name, μID, college · level, top 3 skills, karma, and a "View profile" affordance. See §7.

![Learners tab, desktop (signed out)](assets/search/anon-desktop.png)
![Learners tab, mobile](assets/search-students/student-mobile.png)

### SRCH-S-02 · No filters, sort or result count
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** apart from free-text search, nothing narrows the list. The Campuses tab has six filter selects (country, state, zone, affiliation, sort), so the tabs aren't consistent with each other.
- **User impact:** "Find a React learner in my district" isn't possible.
- **Why this priority:** a navigation and information-organisation gap.
- **Suggested improvement:** add a filter bar (Interest group, Skill, College, Level, Sort by Karma/Recently active), show "1,240 learners" above results, and keep filters in the URL.

### SRCH-S-03 · Interest chips overlap the monogram, and text sits on busy gradients
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · signed-out visitor |

- **Current problem:** on cards with interests ("Asha Nair"), the chips are drawn over the big letter, so "A" shows through them.
- **Suggested improvement:** goes away with the SRCH-S-01 redesign. In the meantime, hide the monogram when chips are present.

### SRCH-S-04 · The tabs look like buttons, not navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** Learners/Mentors/Campuses are links styled as filled pills (`SearchTabsClient.tsx`) with no `aria-current`. The active one is brand blue (DS-18 contrast).
- **Suggested improvement:** use underline tabs (`Tabs` variant "line") above the search input, with `aria-current="page"`. The search box then belongs to the active tab.

### SRCH-S-05 · The page header is generic and takes vertical space
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all |

- **Current problem:** "Find & Connect" plus a 2-line marketing description ("…across our global community to share knowledge and grow together") and a 40px gap (`mb-10`) push results below the fold on tablet.
- **Suggested improvement:** title "Search" with a one-line description, or none. Reduce the gap to 24px.

## 4. Functional bugs (Category B)

### SRCH-S-B1 · Signed-out visitors see "Settings" and a red "Logout" button
- **Status:** Confirmed (1440×900, signed out) · **Priority:** Medium
- **Steps:** 1. Sign out. 2. Open `/dashboard/search`.
- **Expected:** the shell shows only public navigation plus "Log in / Sign up".
- **Actual:** the sidebar still renders "Settings" and a red "Logout" button. The top bar correctly shows Log in / Sign up. See the shared sidebar issue DS-10.

### SRCH-S-B2 · React error #310 for signed-out visitors
- **Status:** Confirmed (console `Minified React error #310`, signed out, desktop and tablet; not seen when signed in) · **Priority:** Medium
- **Expected:** no runtime errors.
- **Actual:** "Rendered more hooks than during the previous render": a component in the signed-out path changes its hook order after auth state resolves. The page still rendered. Reproduce with `next dev` to get the component name. Candidates: the top bar and sidebar branches that return early on `!data`.

### SRCH-S-B3 · Mobile top bar: "Log in" and "Sign up" wrap onto two lines
- **Status:** Confirmed (390×844, signed out) · **Priority:** Low
- **Actual:** the buttons wrap ("Log / in", "Sign / up") because the logo, theme toggle and both buttons don't fit. Add `whitespace-nowrap` and drop "Log in" to a text link, or hide the theme toggle under 400px. Screenshot: [interest-groups/anon-mobile.png](assets/interest-groups/anon-mobile.png) (same shell).

_Backend observations:_ the Learners tab returns users whose names and μIDs say they're mentors or company users (seed data). Confirm the endpoint filters by the Student role. `ERR_SSL_PROTOCOL_ERROR` for one third-party asset on public pages.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column grid, about 8 people visible per screen. No overflow. |
| Tablet 768×1024 | The sidebar takes 240px (DS-16): 2 columns of tall cards. |
| Mobile 390×844 | 1 card per screen, about 375px each (SRCH-S-01). The tab pills fit. The signed-out top bar wraps (SRCH-S-B3). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SRCH-S-A1 | The whole card is one link, so its accessible name is every text node concatenated (name, letter, μID, karma) | `UserSearchCard.tsx:43` | Medium | Put `aria-label="View {name}'s profile"` on the link, or mark the monogram `aria-hidden` |
| SRCH-S-A2 | The search input has only a placeholder | Visual and source | Medium | Add `aria-label="Search learners"` (DS-15) |
| SRCH-S-A3 | 11px chips and 12px monospace karma | Source | Low | DS-04 |
| SRCH-S-A4 | The active tab is white on #2e85fe (3.88:1) | Probe | Medium | DS-18 |
| SRCH-S-A5 | Infinite scroll gives screen readers no announcement when more results load | Source (`useInfiniteScroll`) | Low | Add an `aria-live="polite"` "Loaded 24 more learners", or a "Load more" button |

## 7. Redesign recommendations

**Why:** the page's job is matching people. The current card spends its pixels on decoration and hides the attributes people search by.

**Proposed IA:** Search (tabs Learners | Mentors | Campuses) → filter bar → result count and sort → dense result list → "Load more".

```text
Desktop
┌──────────────────────────────────────────────────────────────────────────┐
│ Search                                                                   │
│ Learners   Mentors   Campuses        (underline tabs, aria-current)      │
│ ┌───────────────────────────────┐ [Interest group ▾][Skill ▾][College ▾] │
│ │ 🔍 Search learners by name…   │ [Level ▾]          Sort: Karma ▾        │
│ └───────────────────────────────┘                                        │
│ 1,240 learners                                                           │
│ ┌──────────────────────────────────┐ ┌──────────────────────────────────┐│
│ │ (AN) Asha Nair           15,700 ⚡││ (RK) Ravi Kumar          820 ⚡  ││
│ │ asha@mulearn · L4                ││ ravi@mulearn · L2                ││
│ │ CET Trivandrum                   ││ MEC Kochi                        ││
│ │ [Web Dev] [DSA] [AI]   View →    ││ [Cyber] [DevOps]       View →    ││
│ └──────────────────────────────────┘ └──────────────────────────────────┘│
│                       [ Load more learners ]                             │
└──────────────────────────────────────────────────────────────────────────┘
Mobile: same rows full-width (≈88px each), filters collapse into a "Filters (2)" sheet button.
```

**Components:** `PersonRow` (shared with Mentors), with a real avatar via `Avatar` and initials fallback, chips at 12px with a neutral `secondary` badge variant, and filters as a `Sheet` on mobile. No gradients; colour only for level badges. This fixes SRCH-S-01, -02, -03 and -A1, and makes the three tabs consistent.

## 8. Final page assessment

- **Overall quality:** 2/5. It works, but it's slow to scan and has a decoration-first look.
- **Most important problems:** SRCH-S-01, SRCH-S-02, SRCH-S-B1.
- **Redesign priority:** High.
- **Unverified areas:** search-result relevance and the empty-results state (no search was typed in the browser), infinite-scroll behaviour at the end of the list, and the React #310 component (needs a dev build).
