# Dashboard Home

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/page.tsx) → [home-page.tsx](../../src/features/home/components/home-page.tsx) → `mulearner-home.tsx`, `mentor-home.tsx`, `enabler-home.tsx`, `company-home.tsx` |
| Purpose | The landing page after login. It switches between four completely different layouts depending on role. |
| Roles with access | Every signed-in user (`routeAccessMap["/dashboard"] = []`). The layout picked is: Mentor → Company → dual-role toggle (Campus role + Student) → Campus role → Learner (`home-page.tsx:95-104`). |
| Roles tested in browser | Learner, Mentor (unverified), Enabler (pending), Company (pending verification) |
| Sections inspected | Quick-action row, hero/greeting, stat list, Learning Circles card, Interest Groups card, event calendar, Top Performers, verification banners, Learner/Enabler toggle, Enabler campus analytics, Mentor application form, Company locked widgets, first-visit tour and "What's new" dialog |

## 2. Current UI analysis

- **Overall:** four unrelated pages share one URL. The Learner and Enabler homes are card dashboards, the unverified Mentor home is just a long application form, and the Company home is a marketing hero with locked placeholders. None of them shares a header, a grid or a card style with the others.
- **Layout & hierarchy (Learner):** the first thing on the page is a row of four large tiles (μJourney, My Circles, Events, Projects) that repeat sidebar items. The greeting hero, which holds the only personal data, sits second. The right column is a month calendar whose dots have no legend.
- **Typography & spacing:** the greeting is a 40px display `h1`. Card titles are bold `div`s, not headings, so the outline goes straight from `h1` to an `h3` inside the calendar (DS-03). Chips and calendar labels are 11px, and the XP counter in the top bar is 9px (DS-04).
- **Navigation:** "View all", "Browse" and "Full board" are plain text links in different styles. Each tile in the quick-action row is a second way to reach a sidebar page.
- **Component consistency:** the two hero CTAs are a gradient-blue filled button and a blue outline button. Elsewhere in the app, primary buttons are black (`--primary: #000`). See DS-18 for the contrast failure.
- **Usability:** the numbers contradict each other. A brand-new account with 0 karma shows "Rank #2", an "Active learner" badge and "Top Performers: No performers data available" all at once.

## 3. UI/UX issues (Category A)

### HOME-01 · The quick-action row repeats the sidebar and pushes personal content down
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 and 390×844 · Learner, Enabler |

- **Current problem:** the four tiles (μJourney, My Circles, Events, Projects) link to items that are already in the sidebar. On mobile they stack into four full-width 120px cards, about 520px of scrolling before any content ([student-mobile.png](assets/dashboard-home/student-mobile.png)).
- **Evidence:** screenshots below; `quick-action-row.tsx`.
- **User impact:** the most valuable space on the page repeats navigation instead of showing what to do next.
- **Why this priority:** visible friction and poor information organisation on the most-visited page.
- **Suggested improvement:** drop the row, or turn it into a single "Next step" card that changes with the user's state (e.g. "Join your first Learning Circle" when Active Circles = 0, "Finish task X to reach Level 2"). If shortcuts stay, make them a 2×2 grid of compact 56px rows on mobile.

![Learner home, desktop](assets/dashboard-home/student-desktop.png)

### HOME-02 · The stats contradict each other for new users
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Enabler (learner view) |

- **Current problem:** a new account with 0 karma, 0 circles and a 0-day streak shows an "Active learner" pill, "Rank #2", and a Top Performers card saying "No performers data available".
- **Evidence:** [student-desktop.png](assets/dashboard-home/student-desktop.png); `hero-card.tsx`, `home-stats-panel.tsx`, `karma-earners-card.tsx`.
- **User impact:** users stop trusting the numbers, and gamification that rewards nothing feels fake.
- **Why this priority:** a readability and credibility problem, not a blocker.
- **Suggested improvement:** show "Unranked" until karma > 0. Derive the status pill from activity ("New member" / "Active this week" / "Inactive 14 days"). Hide Top Performers when it's empty, or say "Leaderboard updates every Monday".

### HOME-03 · "My Circles: 0" sits above a list of circles the user isn't in
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** the tile says "0 active circles", but the Learning Circles card below lists four circles plus "+8 more circles" with no "Suggested for you" label. It reads as the user's own circles.
- **User impact:** users think they're already in circles, or can't tell which circles are theirs.
- **Why this priority:** a misleading label on a core feature.
- **Suggested improvement:** title the card "Suggested circles" when the user has none, and give each row a "Join" or "View" action. Show "My circles" only for real memberships.

### HOME-04 · The calendar shows unexplained dots and stray decorative circles, and disappears on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · all roles |

- **Current problem:** dots under dates have no legend and no tooltip. Two large faint circle outlines overlap the date grid (`event-calendar-card.tsx`). The automated check found SVG circles extending past the right edge (`r=1448`). On mobile the calendar is gone, with no replacement list of upcoming events.
- **User impact:** the widget takes a whole column and tells the user nothing.
- **Why this priority:** cosmetic and low information, nothing broken.
- **Suggested improvement:** replace it with an "Upcoming" list (next 3 events and meetings: date chip, title, IG, time) that works at every width. If the month grid stays, add a legend and a selected-day panel, and remove the decorative circles (DS-13).

### HOME-05 · The Enabler home opens in the Learner view, and the toggle has no state for assistive tech
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Enabler |

- **Current problem:** a dual-role user lands on the Learner layout every time. The campus view, which is the reason they're an Enabler, sits behind a "Learner | Enabler" toggle that doesn't remember the choice (`useState("student")`, `home-page.tsx:91`). The toggle buttons have no `aria-pressed` (checked in the browser: `null`).
- **User impact:** an extra click on every visit, and screen-reader users can't tell which view is active.
- **Why this priority:** daily friction for a key role, plus a missing a11y state.
- **Suggested improvement:** default to the campus view for Campus roles and remember the choice in `localStorage` or the URL (`?view=campus`). Render it as shadcn `Tabs`, or a `ToggleGroup` with `aria-pressed`.

![Enabler home: campus view behind the toggle](assets/dashboard-home/enabler-desktop-enabler-view.png)

### HOME-06 · Verification banners are unreadable orange-on-orange
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Enabler, Company |

- **Current problem:** the "pending verification" banners use `--warning` (#ff8d0c) text on about a 10% tint of itself. The computed ratio is about **2.1:1**, against the 4.5:1 required.
- **Evidence:** [enabler-desktop.png](assets/dashboard-home/enabler-desktop.png), [company-desktop.png](assets/dashboard-home/company-desktop.png); `verification-status-banner.tsx`; DS-05.
- **User impact:** the most important message for a pending account is the hardest text on the page to read, and it doesn't say what happens next or how long it takes.
- **Why this priority:** critical contrast failure on primary status information.
- **Suggested improvement:** use a dark amber text token (about #92400e on #fffbeb, 7:1) with an icon. Add a timeline line ("Submitted 28 Dec · usually reviewed within 2 working days") and one action ("Edit application" / "Contact support").

### HOME-07 · The unverified Mentor home is a second application form, with no warning at signup
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** after a 3-step signup where the user already chose "IG Mentor / Freelancer", the home page is an "Apply to Become a Mentor" form (About you, Expertise, Motivation, Availability, LinkedIn, Preferred IGs). Signup never mentioned this step. The form title is not a heading (the page has `h1 = 0`). Length rules ("min 50 characters") live only in placeholders, which disappear on typing (DS-15). The form card sits inside another white card.
- **Evidence:** [mentor-desktop.png](assets/dashboard-home/mentor-desktop.png); `mentor-home.tsx`.
- **User impact:** people who think they've finished signing up hit a second wall, and many may never submit, so mentors never get approved.
- **Why this priority:** a confusing primary workflow for a whole role.
- **Suggested improvement:** tell users during signup ("Mentor accounts are reviewed; you'll fill a short application next"), or move this form into the signup wizard. On the home page, show a progress card ("Application: not started → submitted → under review → approved") above the form, and put helper text and counters under the fields. See the mentor journey redesign in [page-mentor.md](page-mentor.md) §7.

![Mentor home](assets/dashboard-home/mentor-desktop.png)

### HOME-08 · The Company home spends its best space on a marketing hero while everything is locked
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Company (pending) |

- **Current problem:** under the pending banner, a full-width blue "Find your next hire." hero promotes features the company can't use yet. Below it are three stat tiles, two very tall "Locked" cards (each with a lock icon, a "LOCKED" chip and the sentence "Available after company verification", saying the same thing three times) and a calendar. On mobile the tile labels truncate ("APPLICATION…", "Available af…") and the LOCKED chip crowds the label. The stat tiles showed loading skeletons for over 3 seconds on desktop before resolving.
- **Evidence:** [company-desktop.png](assets/dashboard-home/company-desktop.png), [company-mobile.png](assets/dashboard-home/company-mobile.png); `company-home.tsx`.
- **User impact:** a new company POC can't see what to do while waiting, or what they can prepare in the meantime.
- **Why this priority:** a poorly organised first-run experience for a revenue-relevant role.
- **Suggested improvement:** while pending, replace the hero and locked cards with a setup checklist: "✓ Account created · ✓ Company details submitted · ◻ Admin verification (pending) · ◻ Add logo · ◻ Invite a co-admin · ◻ Draft your first job (publishes after approval)". Show one locked-state explanation once, not per card.

![Company home on mobile: truncated locked tiles](assets/dashboard-home/company-mobile.png)

### HOME-09 · Learner gamification shows in the top bar for Mentors and Companies
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor, Company |

- **Current problem:** the "lvl1 0/20" XP bar (`GameProgressBar`, `app-topbar.tsx`) shows for every role, including Company accounts that can never earn karma.
- **User impact:** noise that makes the product feel like it was built for students only.
- **Why this priority:** cosmetic and role-inappropriate, but harmless.
- **Suggested improvement:** render the bar only for roles that earn karma (Student, Pre Member, Enabler in learner view), and give it an accessible label ("Level 1, 0 of 20 karma to Level 2").

### HOME-10 · First visit stacks three interruptions
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · all new accounts |

- **Current problem:** a brand-new account gets the "Account created" toast, the "What's new 5.8.1" dialog (release notes for a product they've never used) and a 16-step product tour, one after another. Every section then starts its own extra tour on first visit (DS-20). "What's new" is dismissed by a cookie, so it comes back on every new browser.
- **Evidence:** [student-keyboard-focus.png](assets/dashboard-home/student-keyboard-focus.png) (tour step 1 of 16); `dashboard-overlays.tsx`, `whats-new-popup.tsx`.
- **User impact:** onboarding fatigue. Users click through without reading.
- **Why this priority:** workflow friction at the most important moment.
- **Suggested improvement:** never show "What's new" to accounts created after the release. Cut the home tour to 4–5 steps, and replace per-page tours with a dismissible "New here?" hint inside each page's empty state. Store dismissal on the user, not a cookie.

## 4. Functional bugs (Category B)

### HOME-B1 · The tour's buttons have no visible keyboard focus
- **Status:** Confirmed (Tab trace in the browser: `focusVisible=false` on "Skip tour"/"Next") · **Priority:** Medium
- **Steps to reproduce:** 1. Log in with a fresh account. 2. When the tour opens, press Tab repeatedly.
- **Expected:** a visible focus ring on the focused tour button.
- **Actual:** focus moves between "Skip tour" and "Next" with no visible indicator (driver.js popover styles override focus).
- Screenshot: [student-keyboard-focus.png](assets/dashboard-home/student-keyboard-focus.png)

### HOME-B2 · Every non-company home requests the company profile
- **Status:** Confirmed (network: `400 GET /api/v1/dashboard/company/profile/` on Learner, Mentor and Enabler homes) · **Priority:** Low
- **Expected:** company data is requested only when the user is acting for a company.
- **Actual:** the request runs for every role and fails. `useCompanyProfile({ enabled: isCompany })` in the top bar is gated, so another caller isn't. Source-trace it under `src/features/company-jobs/hooks`.

_Backend observations (not investigated):_ the unverified Mentor home gets `400 mentor/status`, `400 mentor/overview` and `403` on session/availability lists. The pending Enabler already receives campus analytics, including the named "Top Students" list and campus activity, before admin approval. Confirm whether that's intended.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Learner: three-column layout works. The calendar column is the tallest element, which leaves white space under Top Performers. |
| Tablet 768×1024 | The full 240px sidebar stays open (DS-16), leaving about 500px for content. Cards squeeze into single columns ([student-tablet.png](assets/dashboard-home/student-tablet.png)). |
| Mobile 390×844 | The page is longer than 2,600px. The four quick-action tiles stack at full width (HOME-01). The calendar is hidden with no alternative. Company tiles truncate (HOME-08). No horizontal overflow. |

**Recommended:** on mobile, order the page as Next step → Stats → Suggested circles → Upcoming. Quick actions become a 2×2 grid or go away. Collapse the sidebar to icons from 768px to 1279px.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| HOME-A1 | White on brand blue (#2e85fe) is 3.88:1 for "Continue learning", the active "Home" nav item and calendar "Next"; blue text on white is 3.53:1 ("Explore Learning Circles") | Computed in the browser (probe) | High | DS-18: darken the primary blue to about #1d6fe0 (4.6:1) or use 16px bold |
| HOME-A2 | Card titles are not headings; the outline jumps from `h1` to `h3` | Heading dump: `H1 Good afternoon…, H3 December, 2026` | Medium | Make card titles `h2` (DS-03) |
| HOME-A3 | Two `<main>` elements and no skip link | Probe: `mains: 2`, `skipLink: false` | Medium | DS-07 |
| HOME-A4 | 20 text nodes under 12px (XP "0/20" at 9px, chips and weekday labels at 11px) | Probe | Medium | DS-04: minimum 12px, 14px for chips |
| HOME-A5 | The Learner/Enabler toggle has no `aria-pressed` | Browser attribute check | Medium | HOME-05 |
| HOME-A6 | Pending banner at 2.1:1 | Computed | High | HOME-06 |
| HOME-A7 | Calendar dots carry meaning through colour and shape only | Visual | Low | Add a legend and `aria-label` on days with events |

## 7. Redesign recommendations

The Learner home needs a **task-first layout**. Today it's a collection of widgets. The question a learner has when they open the dashboard is "what should I do next?", and nothing on the page answers it.

**Proposed information architecture (Learner):**
1. Greeting and one Next-step card (dynamic, based on state).
2. Progress strip: Level · Karma · Streak · Rank (or "Unranked").
3. My circles (or "Suggested circles" with Join).
4. Upcoming (events, meetings and deadlines merged into one list).
5. Interest groups you follow.

```text
Desktop ≥1280                                            Mobile 390
┌──────────────────────────────────────────────┬─────────┐ ┌──────────────────────┐
│ Good afternoon, Asha                          │ Upcoming│ │ Good afternoon, Asha │
│ ┌──────────────────────────────────────────┐ │ ─────── │ │ ┌──────────────────┐ │
│ │ NEXT STEP  Join your first circle  [Find]│ │ 09 Jan  │ │ │ NEXT STEP        │ │
│ └──────────────────────────────────────────┘ │ Game Jam│ │ │ Join a circle →  │ │
│ Level 1 ▓▓░░ 0/20   Karma 0   Streak 0d   –  │ 12 Jan  │ │ └──────────────────┘ │
│──────────────────────────────────────────────│ LC meet │ │ L1 · 0 karma · 0d    │
│ Suggested circles                 View all → │ 15 Jan  │ │ Suggested circles    │
│ ▸ Test Learning Circle · AI · 0 members [Join]│ PS due │ │ ▸ Test LC · AI [Join]│
│ ▸ Web Dev Weekly · WebDev · 3       [Join]   │         │ │ ▸ Web Dev · 3  [Join]│
│──────────────────────────────────────────────│ Top this│ │ Upcoming             │
│ Your interest groups               Browse → │ week    │ │ 09 Jan Game Jam      │
│ Web Development · Data Science · DevOps      │ 1 …     │ │ 12 Jan LC meeting    │
└──────────────────────────────────────────────┴─────────┘ └──────────────────────┘
```

**Components:** one `DashboardCard` (title `h2`, optional action link, 16px padding, `rounded-xl`, `shadow-sm`). Use plain list rows instead of the pastel-gradient tiles. The Next-step card uses the only filled primary button on the page.

**Company (pending):** replace the hero and locked cards with the setup checklist described in HOME-08. **Mentor (unverified):** an application status stepper above the form (HOME-07). **Enabler:** remember the chosen view, and pin the campus KPIs as the first row.

## 8. Final page assessment

- **Overall quality:** 2.5/5. The Enabler campus view is solid; the Learner, Mentor and Company variants have weak hierarchy and contradictory or locked content.
- **Most important problems:** HOME-06, HOME-07, HOME-A1, HOME-01, HOME-08.
- **Redesign priority:** High (Learner and Company variants), Medium (Mentor flow), Low (Enabler).
- **Unverified areas:** the verified Mentor and verified Company homes, the Campus Lead dual-role home and the Intern home (no accounts); dark-mode home was checked only from the shared screenshot ([desktop-dark-home.png](assets/shared/desktop-dark-home.png)).
