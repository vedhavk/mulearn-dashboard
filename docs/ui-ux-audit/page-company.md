# Company workspace overview

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/page.tsx) (a static server component, 161 lines) · sidebar: [nav-config.ts:82-87, :413-509](../../src/lib/nav-config.ts) · [app-sidebar.tsx:127-197](../../src/components/dashboard/app-sidebar.tsx) |
| Purpose | A hub of 10 link cards into the company workspace (jobs, tasks, mentors, analytics, co-admins, impact, collaborations, IG sponsorship, event templates, events). |
| Roles with access | Any signed-in user at the proxy level (`roles: []`, [route-access.ts:290-292](../../src/lib/auth/route-access.ts)). Company pages are then gated client-side by `CompanyAccessGate`, which allows owners, co-admins and company mentors. |
| Roles tested in browser | Company (owner of a freshly registered, **not yet verified** company) at desktop, tablet and mobile. Learner, Mentor and Enabler at desktop: all three get the "You're not part of a company on muLearn" lock screen ([student-desktop.png](assets/company/student-desktop.png)). This is the lock-screen half of DS-24, and the same applies to every company page in this batch except IG Requests and Edit Company Profile, which redirect to `/dashboard` instead. |
| Sections inspected | Header, the 10-card grid, the sidebar company workspace (Operations / Insights & partners), the company home at `/dashboard` for comparison. |

## 2. Current UI analysis

- **Overall:** A plain grid of 10 identical cards, each with a grey icon tile, a title, two lines of marketing copy and a "View X →" link. The cards show no counts, no status and no next step. For an unverified company it gives no sign that nine of the ten destinations will fail. The sidebar marks every one of them with a lock.
- **Layout & hierarchy:** One h1 ("Company Dashboard", `text-3xl`, an ad-hoc header rather than `PageHeader`, DS-03) above a 3-column grid (`md:grid-cols-2 lg:grid-cols-3`, :129). The 10th card sits alone in the last row at desktop.
- **Typography & spacing:** Card descriptions are `text-xs` muted text (:145) and the action link is `text-xs font-semibold` (:150). That's small for the only content on the page. `gap-6` grid.
- **Navigation:** **No sidebar item points to this page.** `grep '"/dashboard/company"'` finds it only in `notification-href.ts:86` and the tour (`tour/steps/pages/company.ts:16`). The brand logo and "Home" go to `/dashboard`, which for a company is a *separate* company home ("Find your next hire.") with its own verification banner. Users therefore have two "company dashboards", and they can only reach this one by accident.
- **Component consistency:** It uses the shadcn `Card`. Each card is wrapped in a `Link`, so cards are real links (it does *not* have the DS-17 problem), but they have no focus-visible style (:134-139).
- **Usability:** As a launcher it duplicates the sidebar, but it disagrees with the sidebar on names, membership and lock state (CO-02, CO-03).

## 3. UI/UX issues (Category A)

### CO-01 · The overview is orphaned and duplicates both the sidebar and the company home
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** No nav entry links to `/dashboard/company` (nav-config.ts has `company-*` items for every sub-page but none for the hub). Meanwhile `/dashboard` renders a company-specific home ("Company Dashboard / Find your next hire.", verification banner, locked "Active Job Listings" and "Talent Pool" widgets). That makes two pages called "Company Dashboard".
- **Evidence:** The sidebar item list captured in the browser ends the Company group with "Event Templates". There is no "Overview" item. Compare [company-desktop.png](assets/company/company-desktop.png) with [dashboard-home/company-desktop.png](assets/dashboard-home/company-desktop.png): both are labelled "Company Dashboard".
- **User impact:** A company POC either never finds this page or finds two dashboards that tell different stories. The home page says "Verification pending" and this page says nothing.
- **Why this priority:** A navigation and IA problem, but no task is blocked, because the sidebar reaches every destination.
- **Suggested improvement:** Merge the two. Make `/dashboard` (company home) the single company overview, with a verification status, counts and next actions. Redirect `/dashboard/company` to it, or keep the route as a "Workspace" landing page and add it as the first row of the Company group. See §7.

![Company overview at 1440px: ten identical link cards, sidebar company group cut off below the fold](assets/company/company-desktop.png)

### CO-02 · Cards look fully available while the company is unverified and the sidebar shows every destination as locked
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** The cards are static (:30-115) and never read `useCompanyProfile().status`. At the same time the sidebar replaces the icon of all 11 company rows, and Talent Pool, with a lock (app-sidebar.tsx:131-138). The overview has no pending banner. That banner exists only on `/dashboard`.
- **Evidence:** Browser capture of the sidebar: "Job Management [lock] … Event Templates [lock]". All 10 cards render normally ([company-tablet.png](assets/company/company-tablet.png)). Following them leads to nine pages that fail in six different ways (see "Pending-verification messaging" below).
- **User impact:** The first thing a newly registered company does is explore its workspace. Every click ends in an error that doesn't explain itself, so the product feels broken instead of "waiting for approval".
- **Why this priority:** It confuses the primary workflow for every new company account.
- **Suggested improvement:** Read the company status once, in the layout's `CompanyAccessGate` or a `useCompanyStatus` hook. Render one `VerificationBanner` (status, submitted date, what is reviewed, "Edit registration" link) at the top of **every** company page. Mark each card with "Available after verification" and dim it, as the sidebar already does.

**Pending-verification messaging across the workspace (DS-19, DS-11):**

| Page | What an unverified owner sees |
|---|---|
| `/dashboard` (home) | Orange "Verification pending" banner ✅ the only clear message |
| Jobs, Create job (and job detail/edit, by source) | `CompanyStatusGuard` blur overlay "Feature Locked · Pending Verification" ✅ |
| Co-admins, Collaborations, Impact & Feedback | "We couldn't load …" + "Try again" (retrying can never succeed) |
| Analytics | "Failed to load summary analytics … Contact an administrator" |
| IG Sponsorship | Red "Sponsorship Required — You must be the company owner or an accepted co-admin" (shown *to the owner*) |
| Event Templates, IG Requests | A normal empty state ("No Event Templates Yet" / "No data to display") |
| Mentors, Tasks | A full-page red box "Failed to load …", with no heading and no action |
| Overview (this page) | Nothing |

### CO-03 · Overview cards and sidebar items disagree on names and membership
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** The card titles differ from the sidebar labels: "Manage Jobs & Gigs" vs "Job Management", "Co-Admin Management" vs "Co-Administrators", "Interest Group Sponsorships" vs "IG Sponsorships". The tab titles are different again ("Company Jobs", "Company Administrators"). The overview has a "Manage Events" card (:108-115) that points to `/dashboard/manage-events`, which the sidebar files under the *Management* group (`group: "platform"`, nav-config.ts:592-599), not under Company. The sidebar has "IG Requests" and "Problem Statements", which have no card. "Problem Statements" also appears twice in the sidebar (main list and Company › Operations, DS-10).
- **Evidence:** [company-desktop.png](assets/company/company-desktop.png) vs [company-desktop-sidebar-company-group.png](assets/company/company-desktop-sidebar-company-group.png).
- **User impact:** Users can't build a mental map of the workspace when every surface uses different names and sets.
- **Why this priority:** A visible inconsistency with navigation friction.
- **Suggested improvement:** Generate both the cards and the sidebar from the same `NAV_ITEMS` entries (title, icon, description). Move "Manage Events" into the Company group for company actors. Use one name per destination.

### CO-04 · The sidebar's "Operations / Insights & partners" split misfiles items, and the workspace is buried below learner navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024 · Company |

- **Current problem:** `NAV_SUBGROUP_LABELS` (nav-config.ts:84-87) puts **Co-Administrators** (team and settings), **Event Templates** (an operational tool) and **IG Sponsorships** (a spending decision) under "Insights & partners", next to Analytics. "IG Requests" sits under Operations while its sibling "IG Sponsorships" sits under Insights. The Company group comes after 10 learner rows, Talent Pool and a "Management" group, inside a scroll region that is 607 px tall with 1135 px of content and a hidden scrollbar (DS-01). At 1440×900 the Company group is cut off at its "OPERATIONS" label.
- **Evidence:** Probe: the sidebar scroller is `client=607 scroll=1135`. In [company-desktop.png](assets/company/company-desktop.png) the sidebar ends at "Company ▾ / OPERATIONS" above Settings. The tablet capture shows only 3 of 11 company rows.
- **User impact:** A company POC's actual job is hidden below Leaderboard, µVerse and Weekly Twitches. The group labels don't predict where an item lives.
- **Why this priority:** Navigation friction and poor information organisation on every company page.
- **Suggested improvement:** For company actors, put the company workspace first and collapse the learner items into an "Explore μLearn" group. Re-bucket the rows into **Hiring** (Jobs, Talent Pool), **Community** (Tasks, Mentors, Events, Event templates, Problem statements), **Partnerships** (Collaborations, IG sponsorship, IG requests), **Insights** (Analytics, Impact & feedback) and **Company settings** (Profile, Co-admins). See §7.

![Sidebar company group scrolled into view: 11 locked rows under Operations and Insights & partners](assets/company/company-desktop-sidebar-company-group.png)

### CO-05 · Template-style card grid with no data: long on mobile, low information
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Company |

- **Current problem:** There are 10 identical cards with grey icon tiles and marketing copy, some of which overpromises ("gig funnel stages, candidate conversion indexes, and ecosystem talent distribution"). At 390 px the cards stack into one column more than 2,600 px tall (the screenshot is clipped at 2,600 px before "Manage Events").
- **Evidence:** [company-mobile.png](assets/company/company-mobile.png).
- **User impact:** Users scroll a long way to learn nothing they couldn't get from the menu.
- **Why this priority:** Density versus usefulness. Readable, but wasteful.
- **Suggested improvement:** Replace the grid with the status-first overview in §7: a verification card, 3–4 KPI tiles, "Needs your attention" and compact quick links (a 2-column icon list on mobile).

![Company overview at 390px: ten stacked cards, over 2,600px tall](assets/company/company-mobile.png)

### CO-06 · Learner gamification and learner navigation shown to a company POC
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024 · Company |

- **Current problem:** The top bar shows the learner level/karma pill ("lvl1 · 0/20"). The main nav lists Leaderboard, µVerse, Weekly Twitches and Projects for a company account.
- **Evidence:** The top-right of every company screenshot, e.g. [company-desktop.png](assets/company/company-desktop.png).
- **User impact:** A company representative is treated as a learner earning karma, which is confusing and undercuts the product's credibility with partners.
- **Why this priority:** It's role-inappropriate content on every page, but it doesn't block tasks.
- **Suggested improvement:** Hide the karma pill and learner-only rows when the user's primary role is Company, and keep them under "Explore μLearn" if they're still wanted.

### CO-07 · Tab title duplication
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all · Company |

- **Current problem:** `title: "Company Dashboard | μLearn"` (:23-24) produces "Company Dashboard | μLearn | μLearn" (DS-22).
- **Evidence:** Automated results `title`.
- **User impact:** Cosmetic.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `title: "Company workspace"`.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): this page makes no failing calls itself. The global `GET /api/v1/dashboard/company/profile/` call (DS-23) succeeds for this role.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column grid, with the last card alone. The sidebar company group is cut off below the fold (CO-04). |
| Tablet 768×1024 | Full 240 px sidebar (DS-16) leaves a 2-column grid of narrow cards whose descriptions wrap to 5 lines. Only 3 company nav rows are visible ([company-tablet.png](assets/company/company-tablet.png)). |
| Mobile 390×844 | A single column more than 2,600 px tall (CO-05). Cards are full-width links, so the tap targets are fine. |

Recommendation: replace the grid with the overview in §7. On mobile, show quick links as a 2-column icon list.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-A1 | Card links have no focus-visible style. `hover:bg-muted/50` is the only state (:139). | page.tsx:134-139 | Medium | Add `focus-visible:ring-2 ring-ring ring-offset-2 rounded-xl` to the `Link`. |
| CO-A2 | The whole card is the link name: the title, the description *and* "View Jobs →" are read as one long accessible name. | page.tsx:133-155 | Low | Use the title as the link (`<CardTitle><Link …>` plus the stretched-link pattern) and mark the arrow text `aria-hidden`. |
| CO-A3 | Locked sidebar rows are still links. The lock is shown only as an icon swap and `opacity-70`, with the tooltip only in collapsed mode, so screen-reader users get no "locked" state. | app-sidebar.tsx:138-176, :186-194 | Medium | Add `aria-describedby` or visually hidden "(available after verification)" text. Decide whether the rows are links or disabled (mentor rows use `aria-disabled` spans, :178-185). |
| CO-A4 | The description text is 12 px muted grey. | :145 | Low | Use `text-sm`. |

## 7. Redesign recommendations

**Why:** The workspace has three overlapping entry points (the `/dashboard` company home, this hub and the sidebar group) that disagree on names, membership and lock state. None of them tells an unverified company what is going on, except the home banner. The proposal below folds them into one overview and one sidebar structure.

**Proposed IA (company actors):**

```text
SIDEBAR (company actor)
──────────────────────────
 ▣ Overview                 ← /dashboard (single company home; /dashboard/company redirects here)
 HIRING
   Jobs                     /dashboard/company/jobs
   Talent pool              /dashboard/talent-pool
 COMMUNITY
   Tasks                    /dashboard/company/tasks
   Mentors                  /dashboard/company/mentors
   Events                   /dashboard/manage-events  (moved out of "Management")
   Event templates          (tab inside Events, not a separate row)
   Problem statements       /dashboard/manage-problem-statements
 PARTNERSHIPS
   Collaborations           /dashboard/company/collaborations
   IG sponsorship           /dashboard/company/ig-sponsorship  (with "Requests" tab = IG requests)
 INSIGHTS
   Analytics                /dashboard/company/analytics
   Impact & feedback        /dashboard/company/feedback
 COMPANY SETTINGS
   Company profile          /dashboard/company/profile  (view + Edit)
   Co-admins                /dashboard/company/admin   (danger zone lives here)
 ── Explore μLearn ▸ (collapsed: Interest groups, Events, Leaderboard, …)
```

**Overview wireframe (desktop, unverified):**

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Acme Labs ▾                                   [Edit profile]  [+ Post a job]  │ ← h1 = company name
├──────────────────────────────────────────────────────────────────────────────┤
│ ⏳ Verification in progress · submitted 26 Dec                                │
│ Our team is checking your registration document. Most reviews take 2–3       │
│ working days. Until then you can complete your profile and invite co-admins; │
│ posting jobs, tasks and sponsorships unlocks after approval.                 │
│ Checklist: ✔ Basic info  ✔ Legal document  ○ Logo  ○ Culture   [Review registration] │
├──────────────┬──────────────┬──────────────┬─────────────────────────────────┤
│ Open jobs    │ Applicants   │ Tasks live   │ Profile views (30d)             │
│   —  🔒      │   —  🔒      │   —  🔒      │   —                              │
├──────────────┴──────────────┴──────────────┴─────────────────────────────────┤
│ Needs your attention                          │ Quick links                  │
│ • Add a company logo (shown on job posts)     │ Jobs 🔒      Tasks 🔒        │
│ • Invite a co-admin (0 of 5 seats used)       │ Mentors 🔒   Events 🔒       │
│ • Verification pending – nothing else to do   │ Collaborations 🔒 Analytics 🔒│
└───────────────────────────────────────────────┴──────────────────────────────┘
```

**Mobile (390):** the banner collapses to two lines plus a "Details" disclosure. KPI tiles go in a 2×2 grid. "Needs your attention" becomes a list. Quick links are a 2-column icon list (~400 px total instead of 2,600 px).

**Components:** a `VerificationBanner` (one shared component driven by `company.status`: pending / rejected with reason / inactive), rendered by the company layout so that **every** company page shows it. `StatCard` from the existing analytics page. Shared `StateDisplay` variants `locked` (pending) and `error` (retryable), so pages stop inventing their own (see the table under CO-02). Sidebar rows built from one source with a `locked` flag rendered as `aria-disabled` plus a hint.

**How it fixes the issues:** CO-01 (one overview, reachable from "Overview"), CO-02 (one status message everywhere), CO-03 (one naming source), CO-04 (task-based groups, company first), CO-05 (data instead of brochure copy), CO-06 (learner items moved to "Explore").

## 8. Final page assessment

- **Overall quality:** 2/5. Clean and consistent cards, but an orphaned, data-less launcher that ignores the company's verification state.
- **Most important problems:** CO-02, CO-01, CO-04, CO-03.
- **Redesign priority:** High (major redesign: merge with the company home, restructure the sidebar IA).
- **Unverified areas:** The verified-company state (no verified test company was available). Whether the "Manage Events" card works for a company (requires the `events:manage` permission; the page was not opened in this batch).
