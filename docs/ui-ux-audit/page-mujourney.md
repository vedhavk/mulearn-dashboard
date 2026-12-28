# µJourney

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mujourney` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mujourney/page.tsx) · [MuJourneyDashboard.tsx](../../src/features/mujourney/components/MuJourneyDashboard.tsx) · [JourneyTabs.tsx](../../src/features/mujourney/components/JourneyTabs.tsx) · [TaskList.tsx](../../src/features/mujourney/components/TaskList.tsx) · [TaskCard.tsx](../../src/features/mujourney/components/TaskCard.tsx) · [TaskDetailPanel.tsx](../../src/features/mujourney/components/TaskDetailPanel.tsx) · [connect-banner.tsx](../../src/components/dashboard/connect-banner.tsx) |
| Purpose | The learner's task catalogue by level ("Start Journey"), IG-specific tasks ("Become Expert") and event tasks, with a side panel per task to submit proof of work. |
| Roles with access | Public — also viewable signed out ([public-routes.ts:16-22](../../src/lib/auth/public-routes.ts)). Sidebar "µJourney" for Learner/Mentor/Enabler; not in the Company sidebar but reachable. |
| Roles tested in browser | Anonymous, Learner (desktop/tablet/mobile); Mentor, Enabler, Company (desktop). Interactions: Become Expert tab and a task panel opened on mobile (Learner). |
| Sections inspected | Header, tabs, Filter by select, search, General + Level 1–6 carousels, task cards, task detail panel, Become Expert empty state, Connect-Discord bar, anonymous view. |

## 2. Current UI analysis

- **Overall:** A long stack of horizontal carousels of very large, identical-looking cards. Every card says "pending", every card says "Interest Group: General Tasks", and progress per level is not shown anywhere. The page is 4,936px tall on desktop for what is essentially a checklist.
- **Layout & hierarchy:** `h1` µJourney + subtitle → pill tabs + "Filter by:" native select → full-width search → per level: `h2` "Level 1" + subtitle ("Foundation") → carousel of 350×380px cards with hover-only arrows.
- **Typography & spacing:** ~100px gap between each level heading and its cards; cards use bold "Label:" + grey value rows (`text-base`), a full-width 44px "View" button and a large status pill.
- **Navigation:** Tabs are buttons (no tab semantics); filter resets on tab change.
- **Component consistency:** Native `<select>` while the rest of the app uses Radix `Select`; tabs are a custom black pill bar unlike shadcn `Tabs` elsewhere; status pill uses `text-warning` (DS-05).
- **Usability:** Hard to scan: you cannot see how many tasks a level has, which are done, or what is worth most karma without scrolling sideways in each row.

## 3. UI/UX issues (Category A)

### MUJ-01 · Fixed "Complete your setup" bar covers task cards and empty states
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Learner, Anonymous |

- **Current problem:** Non-dismissible fixed bar ([connect-banner.tsx:24-47](../../src/components/dashboard/connect-banner.tsx)); shown on `/dashboard/mujourney` to anyone without Discord, including signed-out visitors (see MUJ-B1).
- **Evidence:** At 390px on the Become Expert tab the bar sits exactly over the empty-state message ("You haven't joined any interest groups yet." is only half visible below it). On desktop it covers the bottom of the first card row.
- **User impact:** The one sentence telling a learner what to do next is hidden.
- **Why this priority:** Hides key content on mobile and can't be dismissed.
- **Suggested improvement:** Inline dismissible alert above the tabs; hide for signed-out visitors and companies.

![Become Expert at 390px: setup bar covers the empty-state text](assets/mujourney/student-mobile-become-expert.png)

### MUJ-02 · Every unfinished task is labelled "pending"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner, Anonymous |

- **Current problem:** `getTaskStatus` returns `"pending"` for anything not completed ([TaskList.tsx:49-53](../../src/features/mujourney/components/TaskList.tsx)); the badge prints the raw lowercase value ([TaskCard.tsx:66-73](../../src/features/mujourney/components/TaskCard.tsx)). The filter calls the same state "Incomplete".
- **Evidence:** All cards show an orange "pending" pill, also for the anonymous visitor.
- **User impact:** "Pending" normally means "submitted, awaiting review"; learners can't tell started/submitted/not-started apart. Orange draws the eye to 40+ identical badges.
- **Why this priority:** Misleading status vocabulary on the core page.
- **Suggested improvement:** Show no badge for not-started tasks; use "Completed ✓" (success) and, if the API supports it, "In review". Match the filter wording ("Not started / Completed").

### MUJ-03 · Per-level carousels hide most tasks; arrows are hover-only and overlap the card
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Each level is a horizontal scroller with hidden scrollbar ([TaskList.tsx:94-98](../../src/features/mujourney/components/TaskList.tsx), DS-01). Arrow buttons are `opacity-0 group-hover:opacity-100` (73-90), so touch users never see them, and when shown the left arrow sits on top of the first card's text.
- **Evidence:** Desktop: left arrow covers "Int**erest Group**" of the first General card; only 3.2 cards visible per row. Mobile: one card + 15px sliver of the next per level, no arrows.
- **User impact:** Learners don't know how many tasks a level has or that they can scroll; keyboard users must tab through every card.
- **Why this priority:** Navigation and discoverability friction on the primary content.
- **Suggested improvement:** Replace carousels with a vertical, collapsible list per level (see §7) or a wrapping grid; if a carousel stays, keep arrows visible, inset them outside the cards, and add "1–3 of 12".

![µJourney desktop](assets/mujourney/student-desktop.png)

### MUJ-04 · Oversized cards and spacing: 4.9k px for a task list, no level progress
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Fixed `h-[380px]` cards (`w-[85vw]` on mobile, [TaskList.tsx:111](../../src/features/mujourney/components/TaskList.tsx)), ~100px gaps under each level heading. No "x / y done" or karma total per level, although the Profile's "Mu Voyage" tab has exactly that ("0/1230 Karma").
- **Evidence:** `scrollHeight` 4,936 (desktop) / 4,993 (mobile).
- **User impact:** Slow to scan; the motivating progress information lives on a different page.
- **Why this priority:** Density vs. usefulness problem on a primary page.
- **Suggested improvement:** Compact rows (~64px): title, karma, IG, hashtag copy button, status icon; level header with progress bar "0 / 1,230 karma · 0 of 12 tasks".

### MUJ-05 · Repetitive card content and a redundant "View" button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Every card repeats "Interest Group: General Tasks"; the whole card is already a `role="button"` and also contains a full-width "View" button ([TaskCard.tsx:39-61, 128-145](../../src/features/mujourney/components/TaskCard.tsx)).
- **Evidence:** Desktop screenshot.
- **User impact:** Noise; two tab stops per card.
- **Why this priority:** Cosmetic/efficiency.
- **Suggested improvement:** Show IG only when it is not "General"; drop the inner button and make the title the link/button.

### MUJ-06 · "Filter by:" is a native select whose label isn't associated, and it filters by status only
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** `<span>Filter by:</span>` next to an unlabelled `<select>` ([MuJourneyDashboard.tsx:86-99](../../src/features/mujourney/components/MuJourneyDashboard.tsx)); the search input is placeholder-only.
- **Evidence:** Automated `unlabeled`: `select[select-one]` and the search input, all roles/viewports.
- **User impact:** Screen-reader users hear "combo box, All"; visually it is a different control from the rest of the app.
- **Why this priority:** Unlabelled primary filter control.
- **Suggested improvement:** Radix `Select` with `aria-label="Filter tasks by status"`; label the search ("Search tasks"); consider karma/IG filters.

### MUJ-07 · Signed-out visitors get a personal-progress page with no sign-up prompt
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Anonymous |

- **Current problem:** Anonymous view is identical to the learner's: "Your Learning Path", every task "pending", "View" panels with "Submit Proof of Work", sidebar shows "Profile", plus the Connect-Discord bar.
- **Evidence:** `anon-desktop.png`.
- **User impact:** Visitors are asked to connect Discord before having an account; the value proposition (earn karma, level up) isn't tied to a "Sign up" action.
- **Why this priority:** Confusing onboarding funnel for a public page.
- **Suggested improvement:** For visitors: header "Explore the µJourney" + "Sign up to track your progress" CTA, hide statuses and the submit button (show "Sign in to submit").

![µJourney signed out](assets/mujourney/anon-desktop.png)

### MUJ-08 · Task panel repeats the title as description; "General Task" vs "General Tasks"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Learner |

- **Current problem:** Panel shows "Appraisal Task2" twice (title + description), IG "General Task" while cards say "General Tasks"; karma is missing from the panel.
- **Evidence:** [task panel](assets/mujourney/student-mobile-task-panel.png).
- **User impact:** Least information where the learner decides to act.
- **Why this priority:** Copy/content polish.
- **Suggested improvement:** Hide description when equal to title; add karma, level and "how to submit" steps; consistent IG fallback label.

![Task panel at 390px](assets/mujourney/student-mobile-task-panel.png)

## 4. Functional bugs (Category B)

### MUJ-B1 · Connect-Discord bar shown to signed-out visitors
- **Status:** Confirmed (1440×900, 768×1024, 390×844 · Anonymous) · **Priority:** Medium
- **Steps to reproduce:** 1. Sign out. 2. Open `/dashboard/mujourney`.
- **Expected:** No account-linking prompt for visitors.
- **Actual:** "Complete your setup · Connect Discord" shows, because `user.data` is undefined → `exist_in_guild !== true` ([connect-banner.tsx:28-35](../../src/components/dashboard/connect-banner.tsx)). The link leads to a signed-in page.

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 for Learner/Mentor/Enabler (DS-23); Mentor `mentor/status/` 400 and `mentor/tasks/ig-dropdown/` 403. Anonymous: one `ERR_SSL_PROTOCOL_ERROR` resource failure.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3.2 cards per row, hover arrows overlap card text (MUJ-03); setup bar over row 1. |
| Tablet 768×1024 | DS-16 sidebar; ~1.4 cards per row; no arrows on touch. |
| Mobile 390×844 | Tabs fit; "Filter by" wraps to its own row; one 85vw card per level with no scroll affordance; 4,993px tall; setup bar covers content. |

Screenshots: [desktop](assets/mujourney/student-desktop.png) · [tablet](assets/mujourney/student-tablet.png) · [mobile](assets/mujourney/student-mobile.png) · [anon mobile](assets/mujourney/anon-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MUJ-A1 | Filter select and search have no accessible name | Automated `unlabeled` (all roles) | High | `aria-label`s (MUJ-06) |
| MUJ-A2 | Tabs are buttons without `role=tab`/`aria-selected` | [JourneyTabs.tsx:38-56](../../src/features/mujourney/components/JourneyTabs.tsx) | Medium | shadcn `Tabs` |
| MUJ-A3 | Nested interactive: `role="button"` card containing a `<button>` | [TaskCard.tsx:39-61, 130-144](../../src/features/mujourney/components/TaskCard.tsx) | Medium | One control per card |
| MUJ-A4 | Carousel arrows invisible until hover/focus; no touch equivalent | [TaskList.tsx:73-90](../../src/features/mujourney/components/TaskList.tsx) | Medium | Always visible or vertical list |
| MUJ-A5 | "pending" orange text on tint | Screenshot | Low | DS-05 |
| MUJ-A6 | Smooth scrolling ignores reduced motion | `behavior: "smooth"` (61-64) | Low | DS-02 |

## 7. Redesign recommendations

**Why:** The page's job is "what should I do next, and how far am I?". Carousels of 380px cards answer neither.

**IA:** Header with overall progress → tabs (Journey / Become Expert / Events) → per level a collapsible section with progress, open by default for the current level → compact task rows → side panel (keep).

```text
Desktop
┌────────────────────────────────────────────────────────────────┐
│ µJourney (h1)                       Level 1 · 0 / 1,230 karma ▓░│
│ [Journey] [Become expert] [Events]     Status ▾  Search tasks…  │
├────────────────────────────────────────────────────────────────┤
│ ▾ Level 1 · Foundation          0 of 12 done   ▓░░░░░  0/180   │
│   ○ Complete your µLearn profile       20 karma  #seed-gen…  ›  │
│   ○ Introduce yourself on Discord      20 karma  #seed-gen…  ›  │
│   ✓ Join your first Interest Group     30 karma  done 12 Dec ›  │
│ ▸ Level 2 · Explorer            0 of 9 done    ░░░░░░  0/450   │
│ ▸ Level 3 · Intermediate  🔒 unlocks at Level 2                 │
└────────────────────────────────────────────────────────────────┘
Mobile
┌──────────────────────────┐
│ µJourney   Lvl 1 ▓░ 0/1230│
│ [Journey][Expert][Events]│
│ Status ▾  🔍             │
│ ▾ Level 1 · 0/12         │
│  ○ Complete profile  20 ›│
│  ○ Introduce yourself 20›│
│ ▸ Level 2 · 0/9          │
└──────────────────────────┘
```

**Components:** shadcn `Tabs`, `Accordion` per level, `Progress`, a `TaskRow` (button opening the existing `Sheet` panel), Radix `Select`, labelled search. Signed-out variant swaps progress for a "Sign up to track progress" banner.

**Fixes:** MUJ-02/03/04/05/06/07, MUJ-A2/A3/A4; also cuts page height by ~75%.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — content is there but the presentation hides progress and misleads with "pending".
- **Most important problems:** MUJ-01, MUJ-02, MUJ-03, MUJ-04, MUJ-07.
- **Redesign priority:** Medium.
- **Unverified areas:** Submitting proof of work (mutating) not tried; Events tab and locked-level rendering not seen with real progress (test accounts have no completed tasks).
