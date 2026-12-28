# Public Profile

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/profile/[muid]` (tested with `/profile/<an existing learner μID>`) |
| Source | [page.tsx](../../src/app/(dashboard)/profile/[muid]/page.tsx) · [publicprofile-client.tsx](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx) · reuses `ProfileHeader`, `ProfileStats`, `ProfileTabs`, `ProfileSidebar` from `features/profile` and `CompanyPublicView` from `features/company-jobs` |
| Purpose | Shareable view of another user's (or a company's) profile. MUIDs contain `@`; anything else is treated as a company slug ([publicprofile-client.tsx:43-48](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx)). |
| Roles with access | Public — viewable without sign-in ([public-routes.ts:29-31](../../src/lib/auth/public-routes.ts)). Rendered inside the dashboard shell. |
| Roles tested in browser | Learner (desktop, tablet, mobile). The tested MUID returned 400 from all three profile endpoints, so only the not-found / private state was seen. A read-only attempt to find a public MUID from the leaderboard found no profile links. |
| Sections inspected | Not-found/private state, page shell; populated layout reviewed in source only. |

## 2. Current UI analysis

- **Overall:** The only state observed is a centred shield icon with "Profile not found — The requested profile could not be found or is private." It is calm but a dead end, and there is no `h1`.
- **Layout & hierarchy:** Full-height white card with a small centred message in the top third. Populated view = same structure as the own profile (banner → stats → tabs + sidebar) per source.
- **Typography & spacing:** Title is a `<p className="text-lg">` ([publicprofile-client.tsx:106](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx)).
- **Navigation:** The route is outside `/dashboard`, so no sidebar item is active (not even "Profile"). No back link, no breadcrumbs.
- **Component consistency:** Ad-hoc empty state instead of `StateDisplay` (DS-11); full-screen app `Loader` while loading.
- **Usability:** Shared links to private profiles give the visitor nothing to do; the owner of a private profile opening their own link is not told how to make it public.

## 3. UI/UX issues (Category A)

### PUBPROF-01 · Not-found / private state is a dead end with no heading or next step
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Learner |

- **Current problem:** Icon + two paragraphs, no action, no `h1` ([publicprofile-client.tsx:102-111](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx)).
- **Evidence:** Automated `h1: 0`, `headings: []` at all viewports; screenshot below.
- **User impact:** Someone following a shared link has no way forward (search people, go home, sign up); screen-reader users get no page heading.
- **Why this priority:** Navigation friction on a page that is reached mostly from outside links.
- **Suggested improvement:** `StateDisplay` with `h1` "This profile isn't available", body "It may be private or the link may be wrong.", actions "Search learners" (`/dashboard/search`) and "Go to dashboard" (or "Sign up" for visitors).

![Public profile: not-found state](assets/public-profile/student-desktop.png)

### PUBPROF-02 · Private and non-existent profiles are indistinguishable, even for the owner
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · any |

- **Current problem:** Any failure collapses into "could not be found or is private". When the viewer is the profile owner and their profile is private, they get the same message instead of "Your profile is private".
- **Evidence:** Single branch `if (studentQuery.isError || !profile)` (102); `useUserProfile()` is already loaded (58) so the owner case is detectable.
- **User impact:** Users who share their link before turning on "Public Profile" think the link is broken.
- **Why this priority:** Confusing outcome of the profile-sharing workflow.
- **Suggested improvement:** If `viewer.muid === muid` → "Your profile is private. Turn on **Public Profile** in Profile settings" + button to `/dashboard/profile`. Otherwise use the backend status (404 vs 403) to choose the copy.

### PUBPROF-03 · No active navigation state and no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Sidebar highlights nothing on `/profile/...`; the page has no back link.
- **Evidence:** Desktop screenshot: no highlighted item.
- **User impact:** Orientation lost when arriving from Leaderboard or Search.
- **Why this priority:** Minor navigation friction.
- **Suggested improvement:** Add a "← Back" link (history-aware with fallback to `/dashboard/search`) above the banner.

### PUBPROF-04 · Populated view reuses own-profile widgets that may not fit a visitor
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | All · any |

- **Current problem:** The populated view renders the same stat row, tabs and `ProfileSidebar` as the owner's page ([publicprofile-client.tsx:124-188](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx)); whatever the own-profile issues are (contradictory stats, mobile ordering — see [page-profile.md](page-profile.md) PROF-02/04) likely repeat here.
- **Evidence:** Source only; no public profile was reachable.
- **User impact:** Visitors (recruiters, peers) may see learner gamification first instead of skills/projects.
- **Why this priority:** Unverified.
- **Suggested improvement:** For visitors lead with About, skills/IGs, projects and achievements; move karma/grit into a secondary tab.

## 4. Functional bugs (Category B)

### PUBPROF-B1 · Server or network errors are shown as "not found or private"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open a valid public profile while the profile API returns 5xx or the network drops.
- **Expected:** "Something went wrong" with Retry.
- **Actual:** "Profile not found … or is private" (same branch for every error, line 102). See DS-19.

_Backend observations_ (not investigated, not fixed): For the tested MUID, `profile/user-profile/`, `profile/user-log/` and `profile/get-user-levels/` all return 400 (a private profile presumably; 403/404 would be clearer). `company/profile/` 400 (DS-23). The page also fires `user-log` and `get-user-levels` even though the profile request failed — wasted calls.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Empty state fine, sits in the top third of an otherwise blank 800px card. |
| Tablet 768×1024 | Same; DS-16 sidebar. |
| Mobile 390×844 | Same; text wraps well. |

Screenshots: [desktop](assets/public-profile/student-desktop.png) · [tablet](assets/public-profile/student-tablet.png) · [mobile](assets/public-profile/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| PUBPROF-A1 | No `h1` (or any heading) in the not-found state | Automated `h1: 0` all viewports | Medium | Render the title as `h1` |
| PUBPROF-A2 | Tab strip and switches inherit own-profile problems | Shared components (see PROF-A1/A3) | Medium | Fix in shared components |
| PUBPROF-A3 | Full-screen `Loader` without live-region text | [publicprofile-client.tsx:90-97](../../src/app/(dashboard)/profile/[muid]/publicprofile-client.tsx) | Low | Skeleton with `aria-busy` |

## 7. Redesign recommendations

No redesign needed for the state shown; fix the empty/private states (PUBPROF-01/02). For the populated visitor view, see PUBPROF-04.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the state users most often hit (private profile) is a dead end.
- **Most important problems:** PUBPROF-01, PUBPROF-02, PUBPROF-B1.
- **Redesign priority:** Low.
- **Unverified areas:** The populated profile, company slug view and anonymous visitor view were not seen (no public MUID available to the test accounts; making the test profile public would change data).
