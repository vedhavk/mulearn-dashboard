# Search · Campuses

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.
> Sibling tabs: [Search · Learners](page-search-students.md) (gradient-monogram card critique) · [Search · Mentors](page-search-mentors.md). Destination: [Campus detail](page-campus-detail.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/search/campuses` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/search/campuses/page.tsx) · [search/layout.tsx](../../src/app/(dashboard)/dashboard/search/layout.tsx) · [CampusesSearchClient.tsx](../../src/features/search/components/CampusesSearchClient.tsx) · [CampusSearchCard.tsx](../../src/features/search/components/CampusSearchCard.tsx) |
| Purpose | Find a college/school by name, location or affiliation and open its campus page. |
| Roles with access | All authenticated roles ([route-access.ts:58](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | Learner (desktop/tablet/mobile + interaction run: `?type=school`, Country dropdown open); Mentor, Enabler, Company (desktop screenshots). |
| Sections inspected | Header, search input, School/College select, Country/State/Zone/Affiliation/Sort selects, tab links, campus cards, empty state, URL sync. |

## 2. Current UI analysis

- **Overall:** The most capable of the three search tabs (five filters + sort, all synced to the URL), wrapped in the same decorative pastel card. The toolbar is heavy for a dataset of two campuses and its controls are unlabeled.
- **Layout & hierarchy:** Search + "Filter by…" select on one row, a second row of five equal-width selects, then the Learners/Mentors/Campuses tabs, then a 3-column grid (CampusesSearchClient.tsx:106-248, 267). The tab switcher sits *under* the filters, so the page's scope is the last thing in the toolbar.
- **Typography & spacing:** Card titles `text-2xl font-bold` (CampusSearchCard.tsx:40), chips `text-[11px]` (:57, DS-04), mono campus code.
- **Navigation:** Cards are `<Link>`s to `/dashboard/campus/{id}` (:97-104) — good. School results are not (SRCH-C-05).
- **Component consistency:** shadcn `Select` everywhere (good), but "Filter by…" and "Default" have no visible label, unlike the Projects sort (`aria-label="Sort projects"`).
- **Usability:** Filter options load lazily on first focus (:86-96) — nice performance touch. Filter state survives reload via query params (:66-78).

## 3. UI/UX issues (Category A)

### SRCH-C-01 · Tablet: campus title is overlapped by the location and members chips
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** The card is `aspect-8/5` with an absolutely positioned header (title) and footer (chips + bar) (CampusSearchCard.tsx:25, 39, 54). At 768px each card is ~232px wide → ~145px tall, which is less than title + chips + bar, so they stack on top of each other.
- **Evidence:** `student-tablet.png`: "St. Josephs College of…" is drawn underneath "Kottayam, Central Zone" and "27 Members"; "MBCET" is hidden under "Thiruvananthapuram, South…".
- **User impact:** Campus names are unreadable on tablets — the one thing the card must show.
- **Why this priority:** Broken, overlapping layout (rubric: clipped layout).
- **Suggested improvement:** Put header and footer in normal flow (`flex flex-col justify-between min-h-[180px]`) instead of `absolute` over a fixed ratio; or switch to 1 column below `lg` while the sidebar is open (DS-16).

![Campuses at 768px: title and chips overlap](assets/search-campuses/student-tablet.png)

### SRCH-C-02 · Six unlabeled controls; "Filter by…" is really a School/College switch that can't be reset
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The select next to the search box shows the placeholder "Filter by…" but only offers "School" / "College" (:114-127) and has no "All" option, so once chosen it cannot be cleared without editing the URL. The sort select shows "Default" with no "Sort" label (:224-243). Country/State/Zone/Affiliation rely on their "All …" option text as a label.
- **Evidence:** Desktop screenshot (toolbar), `student-desktop-type-school.png` (select stuck on "School").
- **User impact:** Users can't tell what "Filter by…" filters or what "Default" sorts by; choosing School is a one-way trip.
- **Why this priority:** Visible workflow friction in the main toolbar.
- **Suggested improvement:** Replace "Filter by…" with a segmented control `[All | Colleges | Schools]`; prefix sort with an icon + "Sort:" label (as Problem Statements does); add a "Clear filters" link when any filter is active.

![Toolbar at 1440px](assets/search-campuses/student-desktop.png)

### SRCH-C-03 · Location filters are independent and over-specified for the data
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Country, State, Zone and Affiliation load four separate dropdown lists (`useCountriesDropdown`, `useStatesDropdown`, `useZoneDropdown`, `useAffiliations`, :97-100); State is not narrowed by Country, Zone not by State.
- **Evidence:** Country dropdown opened in the browser: options "All Countries | INDIA" only — the country filter is a no-op today.
- **User impact:** Five controls for a short list; impossible combinations (State from one country, Zone from another) return empty results.
- **Why this priority:** Information-organisation friction, not blocking.
- **Suggested improvement:** Hide Country while there is one country; cascade State → Zone; collapse location + affiliation into one "Filters" popover on narrow widths.

![Country dropdown: only INDIA](assets/search-campuses/student-desktop-country-open.png)

### SRCH-C-04 · Decorative card with three copies of the first letter
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Each card shows a 12rem watermark letter (:28), a second letter tile in the footer (:70) and the campus code next to it — plus pastel gradient from `pickCardGradient` (DS-13), a hover lift and a large shadow. Rank badge only appears when `campus.rank` exists.
- **Evidence:** Desktop screenshot: "S … SJC", "M … MBCET".
- **User impact:** Decoration crowds out useful data (rank, karma, active members) that the API already returns for sorting.
- **Why this priority:** Visual quality/consistency.
- **Suggested improvement:** Compact card: campus name (2 lines max), district · zone, members, karma, rank; drop the watermark and letter tile. Same direction as [page-search-students.md](page-search-students.md).

### SRCH-C-05 · School results are dead-end cards
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all |

- **Current problem:** When `searchType === "school"`, the card is wrapped in a plain `<div>` with focus classes but no link, and the "View Campus" pill is hidden (:78-83, 89-95).
- **Evidence:** Code. In the browser `?type=school` returned the empty state ("Nothing here. Yet.") because no schools exist on dev.
- **User impact:** Schools appear clickable (same card, hover lift) but do nothing; the focus classes are on an unfocusable element.
- **Why this priority:** Confusing affordance for a whole result type.
- **Suggested improvement:** Either link schools to their page or render a visibly static card (no hover lift/`cursor`), with text "School pages are coming soon".

### SRCH-C-06 · Mobile: six stacked filters push results below the fold
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner |

- **Current problem:** On mobile every select is `w-full` and stacks (:106, 131), so search + 6 selects + tabs take ~590px before the first card.
- **Evidence:** `student-mobile.png`: first card starts at y≈590.
- **User impact:** Users see no results on load and must scroll past filters they rarely use.
- **Why this priority:** Mobile readability/navigation friction.
- **Suggested improvement:** On `<sm`, show search + a "Filters (n)" button that opens a `Sheet` with the selects.

![Campuses at 390px](assets/search-campuses/student-mobile.png)

### SRCH-C-07 · Empty state doesn't mention filters
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** With a filter active, the generic `StateDisplay variant="no-results"` says "Nothing here. Yet. Curiosity doesn't always find answers on the first try…" (:264).
- **Evidence:** `student-desktop-type-school.png`.
- **User impact:** The user isn't told that the School filter caused the empty result or how to undo it.
- **Why this priority:** Copy/cosmetic.
- **Suggested improvement:** "No schools match these filters" + `[Clear filters]` button.

![School filter: empty state](assets/search-campuses/student-desktop-type-school.png)

### SRCH-C-08 · Long locations truncated at 160px; same tab-order/query issues as Mentors
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Location chip is `max-w-[160px] truncate` (:59) → "Thiruvananthapuram, South …". Tabs drop `q` and filters on switch and lack `aria-current` (see SRCH-M-04).
- **Evidence:** Desktop screenshot.
- **User impact:** Zone is hidden for long district names.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Show district and zone on separate lines or drop the cap; apply the SRCH-M-04 fix.

## 4. Functional bugs (Category B)

No functional bugs found. Error state is handled (`isError` → "Failed to load results", :257-262).

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` on every load (DS-23). Member counts disagree: the search card says SJC has **27 Members**, the campus page says **32** total members (see [page-campus-detail.md](page-campus-detail.md)).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Two cards in a 3-column grid; toolbar fits on two rows. |
| Tablet 768×1024 | Filters wrap to 3+2; **cards overlap their own text** (SRCH-C-01). |
| Mobile 390×844 | All controls stack (SRCH-C-06); cards are readable at full width. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SRCH-C-A1 | Selects have no accessible label beyond their current value ("Filter by…", "Default", "All States") | CampusesSearchClient.tsx:120, 145, 233 | Medium | `aria-label` on each `SelectTrigger` ("Campus type", "Country", …, "Sort by"). |
| SRCH-C-A2 | School cards: focus-ring classes on a non-focusable div | CampusSearchCard.tsx:91 | Low | Remove or make it a real link. |
| SRCH-C-A3 | Watermark letter and letter tile are read as text ("S SJC") | :28, :70 | Low | `aria-hidden="true"`. |
| SRCH-C-A4 | Hover lift `group-hover:-translate-y-1.5` has `motion-reduce` override — good | :25 | — | Keep. |

## 7. Redesign recommendations

```text
Desktop
┌ Search ───────────────────────────────────────────────────────────┐
│ [ Learners | Mentors | Campuses• ]                                 │
│ [🔍 Search colleges by name or code……]  [All|Colleges|Schools]     │
│ [State ▾] [Zone ▾] [Affiliation ▾]   Sort: [Karma ▾]  Clear filters│
│ 2 campuses                                                         │
│ ┌───────────────────────────────┐ ┌───────────────────────────────┐│
│ │ St. Josephs College of Eng…   │ │ MBCET                    #1   ││
│ │ Kottayam · Central Zone       │ │ Thiruvananthapuram · South    ││
│ │ 27 members · 0 karma     #2   │ │ 0 members · 0 karma           ││
│ └───────────────────────────────┘ └───────────────────────────────┘│
└───────────────────────────────────────────────────────────────────┘
Mobile: [🔍 search] [Filters (2)] → Sheet with the selects; one card per row.
```

- **Components:** `Tabs`-as-links, `SearchInput`, `ToggleGroup` for type, `Select` with labels, `Sheet` for mobile filters, plain `Card` in normal flow.
- **Fixes:** SRCH-C-01 (no absolute layout), C-02/C-03 (clear, cascading filters), C-04 (data over decoration), C-06 (mobile sheet), C-07 (filter-aware empty state).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — good URL-synced filtering undermined by a card that breaks at tablet width and an unlabeled toolbar.
- **Most important problems:** SRCH-C-01, SRCH-C-02, SRCH-C-06, SRCH-C-05.
- **Redesign priority:** Medium.
- **Unverified areas:** School results (none on dev); rank badge (no campus returned `rank`); paging; Mentor/Enabler/Company behaviour beyond the desktop screenshots (identical).
