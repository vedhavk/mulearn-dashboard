# Jobs (community job board)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/jobs` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/jobs/page.tsx) · [jobs-page-client.tsx](../../src/app/(dashboard)/dashboard/jobs/jobs-page-client.tsx) · [public-job-card.tsx](../../src/features/company-jobs/components/public-job-card.tsx) · [job-detail-modal.tsx](../../src/features/company-jobs/components/job-detail-modal.tsx) · [application-row.tsx](../../src/features/company-jobs/components/application-row.tsx) |
| Purpose | Learners browse jobs/gigs posted by companies, apply, and track applications. |
| Roles with access | `route-access.ts:270-278`: `roles: [ADMIN]` + `dynamicCheck` = everyone **except** Mentor and Company. So Learners, Enablers, Campus Leads etc. all get in (Enabler confirmed in browser). Mentor and Company are silently redirected to `/dashboard` (DS-24). **Sidebar item is commented out** ([nav-config.ts:350-359](../../src/lib/nav-config.ts)) and so is the home quick action ([quick-action-row.tsx:55](../../src/features/home/components/quick-action-row.tsx)). |
| Roles tested in browser | Learner (desktop, tablet, mobile; My Applications tab; job detail modal), Enabler (desktop); Mentor and Company redirected. Apply was not submitted. |
| Sections inspected | Header, Browse/My Applications tabs, sort, search, job cards, pagination, job detail modal, empty state. |

## 2. Current UI analysis

- **Overall:** The most complete of the URL-only pages: real tabs, sort, search, skeletons, error and empty states (`StateDisplay`), and job cards that are real `<button>`s (keyboard-operable, unlike DS-17). The main problems are aggressive title truncation, missing filters and a tablet toolbar overflow.
- **Layout & hierarchy:** One `h1` "Jobs", job titles as `h3` inside card buttons. Tabs left, sort + search right.
- **Typography & spacing:** Tab triggers `text-xs`, count badges `text-[10px]`, sort label chip `text-[10px]` (DS-04). Card metadata 12px.
- **Navigation:** Not in the sidebar; reachable by URL, the Learner page tour ([student.ts:303](../../src/features/tour/steps/pages/student.ts)) and — importantly — job notifications: `JOB_APPLICATION_STATUS` notifications link here ([notification-href.ts:67, 92](../../src/features/notification/lib/notification-href.ts)).
- **Component consistency:** Uses shared `Tabs`, `DropdownMenu`, `StateDisplay`, `Dialog`. Pagination is a hand-rolled Previous/Page x of y/Next row (different from the shared table pagination).
- **Usability:** Search is shared across both tabs; no filters for type/location/stipend; eligibility is only visible after opening a job.

## 3. UI/UX issues (Category A)

### JOBS-01 · Job titles truncated to one line, with 80px of the line wasted
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 and 1440×900 · Learner |

- **Current problem:** The title block has `pr-20` (public-job-card.tsx:35) reserving space for a top-right element that no longer exists, and the `h3` is `line-clamp-1` (line 51).
- **Evidence:** Tablet screenshot: "Technical…", "Cloud Suppo…", "UX…", "Product…", "Flutter…", "Backend…". Desktop: "Technical Writing Gig:…", "Illustration Gig: App Onboardin…".
- **User impact:** Learners can't tell jobs apart without opening each one; "UX…" is meaningless.
- **Why this priority:** The primary content of the page is unreadable at tablet width.
- **Suggested improvement:** Remove `pr-20`; use `line-clamp-2`; add `title={job.title}` for hover.

![Jobs at 768px: titles truncated, search pushed off-screen](assets/jobs/student-tablet.png)

### JOBS-02 · Tablet: search box pushed past the viewport
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** Toolbar is `sm:flex-row` with tabs + sort + `max-w-xs` search (jobs-page-client.tsx:149-268); with the 240px sidebar (DS-16) it doesn't fit.
- **Evidence:** Results JSON `wide`: search wrapper and input end at x=807 on 768px; screenshot shows only the search icon edge.
- **User impact:** Tablet users effectively lose search.
- **Why this priority:** Clipped primary control.
- **Suggested improvement:** Stack toolbar until `lg` (`lg:flex-row`), search full-width on its own row; fix DS-16.

### JOBS-03 · Search input and its clear button are unlabeled
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | All viewports · Learner, Enabler |

- **Current problem:** `Input id="jobs-search"` has only a placeholder (jobs-page-client.tsx:243-256); the clear `Button` contains only an `X` icon (lines 257-266).
- **Evidence:** Automated `unlabeled: input[text] ph="Search jobs…"`; browser probe: clear button `aria-label` null, no text.
- **User impact:** Screen readers announce "edit text" and an empty "button".
- **Why this priority:** Unlabeled primary input.
- **Suggested improvement:** `aria-label={tab === "browse" ? "Search jobs" : "Search applications"}`; clear button `aria-label="Clear search"`.

### JOBS-04 · No filters, despite promising matching
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Subtitle "Discover opportunities that match your skills and karma level" (jobs-page-client.tsx:142-144), but there is only sort + text search. Cards don't say whether the learner is eligible; that appears only in the modal (job-detail-modal.tsx:110-114, 368-386).
- **Evidence:** Screenshot; source.
- **User impact:** Learners open job after job to find ones they qualify for; no way to show only internships or remote gigs.
- **Why this priority:** Information organisation/workflow friction.
- **Suggested improvement:** Add filter chips: Type (Internship, Gig, Full-time, Part-time), Location (Remote / city), Paid only, "I'm eligible". Show an "Eligible" / "Not eligible yet" badge on each card (the API already returns `eligibility`).

### JOBS-05 · "Apply Now" is disabled with no reason; the required field is below the fold
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The Apply button is disabled until a resume link is entered (job-detail-modal.tsx:445-452), but the Resume Link field is at the very bottom of a long scrolling modal with hidden scrollbar (DS-01).
- **Evidence:** Job detail screenshot: pale "Apply Now" in the footer, no Resume field visible in the viewport.
- **User impact:** Learners think they can't apply.
- **Why this priority:** Friction in the page's main conversion action.
- **Suggested improvement:** Keep "Apply" enabled and move to a second step ("Apply → resume + note"), or pin a "Resume link required" hint next to the disabled button and auto-scroll/focus the field on click.

![Job detail modal at 1440px](assets/jobs/student-desktop-job-detail.png)

### JOBS-06 · Rupee amounts shown with a dollar icon
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Compensation uses `DollarSign` icons (job-detail-modal.tsx:246-258) next to "₹350.00/hr".
- **Evidence:** Modal screenshot.
- **User impact:** Mixed currency signal.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `IndianRupee` or a neutral `Wallet`/`Banknote` icon.

### JOBS-07 · Whole card is one button: long accessible name, heading inside a button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** `PublicJobCard` wraps company, `h3`, meta, badges and date in a single `<button>` (public-job-card.tsx:29-103).
- **Evidence:** Probe: card button text ≈105 characters; "View details →" is just a styled span.
- **User impact:** Screen readers read the whole card as a button name; heading navigation into cards is unreliable.
- **Why this priority:** Minor a11y; keyboard operation works.
- **Suggested improvement:** Card as `<article>` with the title as the button/link (stretched-link pattern) and `aria-describedby` for meta.

### JOBS-08 · Orphaned from navigation while notifications still send users here
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Learner |

- **Current problem:** Nav item and home quick action are commented out, but application-status notifications deep-link to `/dashboard/jobs`.
- **Evidence:** nav-config.ts:350-359, quick-action-row.tsx:55, notification-href.ts:67/92.
- **User impact:** A learner who applied once and dismisses the notification has no way to find "My Applications" again.
- **Why this priority:** Navigation gap for an active workflow.
- **Suggested improvement:** If the board is live, restore the nav item (it's already role-filtered); if not, stop linking notifications here. Either way make the choice explicit (feature flag) rather than commented code.

### JOBS-09 · Access rule and comments disagree
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Enabler; Mentor/Company redirect |

- **Current problem:** Described as the Learner board, but `dynamicCheck` admits every role except Mentor/Company (route-access.ts:270-278); Enabler can browse and apply. Mentors/Companies get a silent redirect (DS-24).
- **Evidence:** Enabler desktop results URL = `/dashboard/jobs`; Mentor/Company URL = `/dashboard`.
- **User impact:** Unclear product intent; Mentors who follow a shared job link get bounced without explanation.
- **Why this priority:** Low-impact policy inconsistency.
- **Suggested improvement:** Document the intended audience; show the lock-screen pattern with a reason for blocked roles.

### JOBS-10 · Sort control is heavier than the content
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Outlined blue pill "Sort" + 10px "Newest First" chip; tab count badges 10px (DS-04).
- **Evidence:** Screenshot.
- **User impact:** Visual noise; tiny text.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Plain `Select` labelled "Sort by" showing the current value at 14px.

## 4. Functional bugs (Category B)

### JOBS-B1 · Page size request ignored
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** Open Browse Jobs as Learner (12 jobs in the dataset).
- **Expected:** `perPage: 21` (jobs-page-client.tsx:109) → all 12 jobs on one page.
- **Actual:** 10 cards and "Page 1 of 2". The API seems to ignore the parameter name sent by `usePublicJobs`; check the query-param mapping.

_Backend observations_ (not investigated, not fixed): `400 company/profile/` for Learner/Enabler (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column grid; titles still truncated on longer names (JOBS-01). |
| Tablet 768×1024 | 2 columns, titles cut to one word; search clipped (JOBS-01, JOBS-02). |
| Mobile 390×844 | Single column, toolbar stacks (tabs / sort + search); titles readable at full width; 2508px page for 10 jobs. Pagination buttons 32px (DS-09). |

![Jobs at 390px](assets/jobs/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| JOBS-A1 | Search unlabeled; clear button unnamed | Automated + probe | High | `aria-label`s |
| JOBS-A2 | Card button name = all card text | Probe | Low | Stretched link on title |
| JOBS-A3 | Disabled Apply with no explanation | Modal screenshot | Medium | Hint / `aria-describedby` |
| JOBS-A4 | 10px tab badges/sort chip | Source | Low | DS-04 |
| JOBS-A5 | Pagination doesn't announce page change; no `nav` landmark | jobs-page-client.tsx:303-325 | Low | `<nav aria-label="Pagination">` + `aria-live` |

## 7. Redesign recommendations

Not a full redesign. Fix titles (JOBS-01), toolbar wrapping (JOBS-02), labels (JOBS-03), add filter chips + eligibility badge (JOBS-04) and make apply two-step (JOBS-05).

```text
┌ Jobs ─────────────────────────────────────────────────┐
│ [Browse 12] [My applications 0]                       │
│ [Search jobs……………………]  Sort: Newest ▾               │
│ Type: (Internship)(Gig)(Full-time)  Location: Remote ▾│
│ ☐ Only jobs I'm eligible for                          │
│ ┌ Thenmala Cloud ─────────── ✓ Eligible ┐             │
│ │ Technical Writing Gig: Kubernetes      │             │
│ │ Guides · Gig · Remote · ₹350/hr        │             │
│ └ Posted 16 Nov 2026 ───────────────────┘             │
└───────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3.5/5 — solid structure and states; truncation, tablet overflow and missing filters hold it back.
- **Most important problems:** JOBS-01, JOBS-02, JOBS-03, JOBS-08.
- **Redesign priority:** Low.
- **Unverified areas:** Applying (not submitted), application rows with data (test account has none), dark mode.
