# μLearn Dashboard: UI/UX audit

This is a page-by-page UI/UX audit of the μLearn Dashboard, with redesign recommendations. **It is documentation only: no source code, styles, APIs or backend were changed.**

| | |
|---|---|
| Audited | 2026-12-28 |
| Code | branch `fix/mentor-onboarding` at `f05ab17b` (Next.js 16.2.9 production build, served locally) |
| Backend | the shared `dev.mulearn.org` API the repo is configured for |
| Continues | upstream epic [#549 "Adopt the design system"](https://github.com/gtech-mulearn/mulearn-dashboard/issues/549). The issue was read only, not modified or closed, and no duplicate was opened. Findings are checked against its accessibility baseline (`docs/architecture/07-ui-and-design-system.md`) |
| Shared problems | [shared-design-system.md](shared-design-system.md): 38 cross-page issues (DS-01 … DS-38) that page docs reference by ID |

## How to read this audit

Each `page-*.md` file covers one route and stands on its own. It has the same 8 sections: page information, current UI analysis, UI/UX issues (Category A), functional bugs (Category B), responsiveness, accessibility, redesign recommendations (with wireframes), and final assessment. Screenshots live in `assets/<page>/<role>-<viewport>.png`.

| Label | Meaning |
|---|---|
| **Confirmed** | Seen in a real browser (Playwright + Chromium) at the stated viewport and role |
| **Source-verified** | Established by reading the code; not reproduced in a browser (usually because no account for that role exists) |
| **Needs further verification** | Plausible, but neither the browser nor the source settles it |
| **High / Medium / Low** | High: blocks a task, fails WCAG AA, or risks wrong data or decisions. Medium: slows users down or confuses them. Low: polish |
| **Category A / B** | A = UI/UX improvement; B = functional bug. Backend behaviour appears only as "backend observations" and wasn't investigated |

Viewports: desktop 1440×900, laptop 1280×800 (spot checks), tablet 768×1024, mobile 390×844.

## Roles inspected

| Role | How | Coverage |
|---|---|---|
| Signed-out visitor | No session | Public and auth routes, redirects, public search |
| Learner (student) | Fictional account created through the real sign-up UI, onboarding completed | Every route Learners can reach, at all viewports |
| Mentor (unverified) | Fictional account via sign-up, application not submitted | Mentor workspace plus shared routes |
| Enabler (pending) | Fictional account via sign-up | Enabler home, campus manage, events plus shared routes |
| Company (pending verification) | Fictional company "UX Audit Test Company (fictional)" via the 5-step wizard | Whole company workspace plus shared routes |
| Admin, Associate, Intern, Campus Lead, IG Lead, Zonal, District, Company admin (verified), verified Mentor | **No account possible.** These roles can't be self-registered, and none were available in the repo | Audited from source only (marked Source-verified) |

The test accounts use `example.com` addresses and fictional names. Their credentials were kept in a local scratch folder outside the repository and are **not** in this folder or in Git. Screenshots were scanned for login identifiers: every μID (`…@mulearn`), including other dev-backend users', is covered with a grey box.

## Results at a glance

| | Count |
|---|---|
| Routes discovered (`page.tsx` files) | 132 |
| Page documents | 131 (the remaining route, `/dashboard/search`, is a redirect and is covered in [Search › Students](page-search-students.md); `/` redirects to login and is covered in [Login](page-auth-login.md)) |
| Pages with browser verification | 64 |
| Pages audited from source only | 67 (61 admin, intern and regional pages that need roles we couldn't create, plus 6 detail or callback pages without data) |
| **UI/UX issues (Category A)** | **786**: High 92 · Medium 428 · Low 266 |
| by status | Confirmed 294 · Source-verified 480 · Needs further verification 12 |
| **Functional bugs (Category B)** | **140** on 81 pages: High 15 · Medium 61 · Low 63 · unrated 1 |
| by status | Confirmed 23 · Source-verified 95 · Needs further verification 21 · unstated 1 |
| Shared design-system issues | 38: High 12 · Medium 19 · Low 7 |
| Redesign priority | High 8 pages · Medium 44 · Low 62 · None 17 |

### The five things to fix first

1. **Colour contrast.** The brand blue (3.88:1 with white) and every status chip (1.9–2.4:1) fail WCAG AA on almost every page ([DS-18](shared-design-system.md#ds-18--the-brand-blue-fails-contrast), [DS-05](shared-design-system.md#ds-05--status-and-category-chips-fail-contrast)). This is a token change with an app-wide effect.
2. **Pending and locked states.** Unverified mentors and companies see locked sidebar rows that still open, active "Create" buttons, generic errors with "Try again", and empty states instead of "waiting for approval" ([DS-24](shared-design-system.md#ds-24--two-different-permission--pending-patterns), [DS-26](shared-design-system.md#ds-26--sidebar-locks-are-cosmetic-and-mean-two-different-things), [DS-19](shared-design-system.md#ds-19--failed-requests-render-as-the-normal-empty-state)).
3. **Tablet layout.** At 768px the full sidebar stays open, and toolbars, filters and steppers are clipped on most list pages ([DS-16](shared-design-system.md#ds-16--tablet-keeps-the-full-desktop-sidebar), [DS-31](shared-design-system.md#ds-31--fixed-ratio-cards-and-mismatched-breakpoints-break-at-tablet-width)).
4. **Keyboard and screen-reader basics.** The combobox can't be used without a mouse, cards aren't links, icon buttons have no names or identical names, the `ghost` button hides its icons, and there's no skip link ([DS-25](shared-design-system.md#ds-25--the-shared-combobox-isnt-accessible), [DS-17](shared-design-system.md#ds-17--clickable-cards-arent-links), [DS-30](shared-design-system.md#ds-30--one-click-mutations-on-icon-buttons-with-identical-names), [DS-37](shared-design-system.md#ds-37--the-ghost-button-variant-makes-icons-invisible), [DS-07](shared-design-system.md#ds-07--landmarks-main-wraps-the-header-and-sidebar-no-skip-link)).
5. **One page template.** Use `PageHeader`, one card style, one state component and one type scale everywhere; most visual inconsistency comes from each module inventing its own ([DS-03](shared-design-system.md#ds-03--the-heading-scale-is-broken-and-page-titles-are-inconsistent), [DS-08](shared-design-system.md#ds-08--tokens-bypassed-radius-shadow-and-colour-sprawl), [DS-13](shared-design-system.md#ds-13--decorative-gradients-monograms-and-glows-the-template-look)).

## Pages needing a major redesign

| Page | Why |
|---|---|
| [Dashboard home](page-dashboard-home.md) | Learner and Company variants have weak hierarchy, contradictory stats and an unreadable verification banner. First visit stacks a tour, a What's new dialog and per-page tours |
| [Mentor home and journey](page-mentor.md) | Signup never mentions review. Home shows a second application form, and the mentoring workspace is hidden below the sidebar fold. The doc includes the full onboarding → approval → workspace flow |
| [Company overview](page-company.md) | Overview cards look available while the company is unverified, nothing in the sidebar links to the page, and it duplicates the company home. The doc includes the IA redesign |
| [Company profile edit](page-company-profile-edit.md) | The edit form differs from the registration wizard and rejects data the wizard saved (Confirmed bug); labels are missing |
| [Search › Students](page-search-students.md) | Decoration-first gradient cards that are slow to scan. Signed-out visitors see Settings and Logout, and the page throws React error #310 |
| [Campus manage](page-campus-manage.md) | An Enabler without a campus sees a zero-filled dashboard with live actions. The page has no `h1`, is 2,300–3,700px long, and uses 9–11px type |
| [Reports](page-reports.md) | The printed "PDF" includes the sidebar and top bar, nothing is saved, it isn't linked to events, and every role can open it |
| [Organizations › Transfer](page-management-organizations-transfer.md) | Source only. "Transfer & Delete Source" runs immediately from two free-text codes. Full Merge needs a UUID the UI never shows. The copy is developer jargon ("OneToOne", "Repoint") |

## Highest-priority functional bugs

| Bug | Page | Status |
|---|---|---|
| A founded year accepted at signup blocks the company edit form at step 1 | [company-profile-edit](page-company-profile-edit.md) CO-PROF-B1 | Confirmed |
| Meeting shows "Live Now" days after it ended | [learning-circle-meeting](page-learning-circle-meeting.md) LC-MEET-B1 | Confirmed |
| Unknown invite link retries a 500 three times (~10s blank spinner) | [learning-circle-invite](page-learning-circle-invite.md) LC-INV-B1 | Confirmed |
| Printed report includes the app chrome | [reports](page-reports.md) RPT-B1 | Confirmed |
| Register combobox can't be operated by keyboard or screen reader | [auth-register](page-auth-register.md) REG-B1 | Confirmed |
| Eligibility-rule edits on a job are silently discarded | [company-jobs-edit](page-company-jobs-edit.md) CO-JOB-E-B1 | Source-verified |
| Event cluster and type filters only filter the current page of 12 | [events](page-events.md) EVT-B1 | Source-verified |
| Publishing and analytics panels unreachable at 640–1023px | [manage-events-detail](page-manage-events-detail.md) MEVT-D-B1 | Source-verified |
| Editing a channel discards the typed Discord ID | [management-channels](page-management-channels.md) MGT-CHAN-B1 | Source-verified |
| College-levels gain and karma columns always show "-" | [management-college-levels](page-management-college-levels.md) MGT-CLVL-B1 | Source-verified |
| Achievement template field locks after the first keystroke | [management-manage-achievements-list](page-management-manage-achievements-list.md) MGT-ACH-LIST-B1 | Source-verified |
| Editing a location with no parent silently does nothing | [management-manage-locations](page-management-manage-locations.md) MGT-LOC-B1 | Source-verified |
| Task-verification role filter runs on the current page only | [management-tasks-task-verification](page-management-tasks-task-verification.md) MGT-TASKS-VER-B1 | Source-verified |
| Intern leaderboard search clears itself | [intern-leaderboard](page-intern-leaderboard.md) INT-LB-B1 | Source-verified |
| Intern tasks never shows more than 20 | [intern-tasks](page-intern-tasks.md) INT-TASKS-B1 | Source-verified |

Every page with at least one functional bug has a non-zero **Bugs** column in the index below (81 pages).

## Relation to existing issues

- **#549 "Adopt the design system"**: this audit is the page-level evidence for it. [shared-design-system.md §6](shared-design-system.md#6-proposed-common-standards-input-for-epic-549) proposes the common standards. The issue itself was not edited.
- **#392** (search placeholder per tab): no longer reproduces; see [search-mentors](page-search-mentors.md).
- **#435** (project filters): partly addressed; search and sort exist, filters don't. See [projects](page-projects.md).

## Page index

Issue counts are Category A (High / Medium / Low); **Bugs** is the number of Category B items.

### Public, auth & onboarding

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Auth callback (Google sign-in return)](page-auth-callback.md) | `/callback` | Source only | 0 / 1 / 1 | 0 | None |
| [Forgot password](page-auth-forgot-password.md) | `/forgot-password` | Browser + source | 0 / 1 / 2 | 0 | None |
| [Login](page-auth-login.md) | `/login` | Browser + source | 0 / 1 / 3 | 1 | None |
| [Register (sign-up wizard)](page-auth-register.md) | `/register` | Browser + source | 2 / 3 / 2 | 3 | Medium |
| [Reset password](page-auth-reset-password.md) | `/reset-password?token=…` | Browser + source | 0 / 1 / 1 | 0 | None |
| [Not found (404)](page-not-found.md) | `src/app/not-found.tsx` | Browser + source | 0 / 1 / 3 | 0 | Low |
| [Onboarding › Interests ("Choose your path")](page-onboarding-interests.md) | `/onboarding/interests` | Browser + source | 1 / 3 / 2 | 2 | Low |
| [Onboarding › Organization](page-onboarding-organization.md) | `/onboarding/organization` | Browser + source | 1 / 1 / 1 | 0 | Low |

### Learner (and shared)

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Campus detail](page-campus-detail.md) | `/dashboard/campus/[id]` | Browser + source | 0 / 5 / 3 | 0 | Low |
| [Changelog](page-changelog.md) | `/dashboard/changelog` | Browser + source | 0 / 2 / 3 | 0 | Medium |
| [Connect Discord](page-connect-discord.md) | `/dashboard/connect-discord` | Browser + source | 2 / 1 / 4 | 2 | Medium |
| [Courses (Learning Hub)](page-courses.md) | `/dashboard/courses` | Browser + source | 3 / 3 / 3 | 3 | Medium |
| [Dashboard Home](page-dashboard-home.md) | `/dashboard` | Browser + source | 2 / 6 / 2 | 2 | High |
| [Event detail](page-events-detail.md) | `/dashboard/events/[id]` | Browser + source | 2 / 3 / 3 | 0 | Low |
| [Events](page-events.md) | `/dashboard/events` | Browser + source | 1 / 4 / 2 | 3 | Medium |
| [Interest Group Detail](page-interest-groups-detail.md) | `/dashboard/interest-groups/[id]` | Browser + source | 1 / 3 / 2 | 1 | Medium |
| [Interest Group — Learning Circles](page-interest-groups-learning-circles.md) | `/dashboard/interest-groups/[id]/learning-circles` | Browser + source | 0 / 2 / 2 | 0 | None |
| [Interest Groups (Discover)](page-interest-groups.md) | `/dashboard/interest-groups` | Browser + source | 1 / 3 / 4 | 1 | Medium |
| [Jobs (community job board)](page-jobs.md) | `/dashboard/jobs` | Browser + source | 3 / 3 / 4 | 1 | Low |
| [Leaderboard](page-leaderboard.md) | `/dashboard/leaderboard` | Browser + source | 0 / 2 / 3 | 2 | Low |
| [Learning Circle Detail](page-learning-circle-detail.md) | `/dashboard/learning-circle/[id]` | Browser + source | 0 / 5 / 2 | 2 | Low |
| [Learning Circle Invite Link](page-learning-circle-invite.md) | `/dashboard/learning-circle/invite/[link_id]` | Browser + source | 1 / 2 / 1 | 2 | Low |
| [My Invitations (Learning Circles)](page-learning-circle-invites.md) | `/dashboard/learning-circle/invites` | Browser + source | 1 / 1 / 3 | 1 | Low |
| [Learning Circle Meeting](page-learning-circle-meeting.md) | `/dashboard/learning-circle/[id]/meeting/[meet_id]` | Browser + source | 0 / 2 / 2 | 1 | Low |
| [Learning Circles](page-learning-circle.md) | `/dashboard/learning-circle` | Browser + source | 2 / 3 / 2 | 3 | Medium |
| [µJourney — Another User's Journey](page-mujourney-user.md) | `/dashboard/mujourney/[muid]` | Browser + source | 0 / 1 / 4 | 0 | Low |
| [µJourney](page-mujourney.md) | `/dashboard/mujourney` | Browser + source | 1 / 5 / 2 | 1 | Medium |
| [μVerse (MuVerse)](page-muverse.md) | `/dashboard/muverse` | Browser + source | 0 / 1 / 3 | 0 | Low |
| [Problem Statement detail](page-problem-statements-detail.md) | `/dashboard/problem-statements/[idOrSlug]` | Browser + source | 0 / 0 / 4 | 0 | None |
| [Problem Statements](page-problem-statements.md) | `/dashboard/problem-statements` | Browser + source | 0 / 2 / 5 | 1 | None |
| [My Profile](page-profile.md) | `/dashboard/profile` | Browser + source | 1 / 5 / 3 | 2 | Medium |
| [Projects](page-projects.md) | `/dashboard/projects` | Browser + source | 2 / 4 / 2 | 0 | Medium |
| [Public Profile](page-public-profile.md) | `/profile/[muid]` | Browser + source | 0 / 2 / 2 | 1 | Low |
| [Reports (Event Report Generator)](page-reports.md) | `/dashboard/reports` | Browser + source | 1 / 4 / 1 | 2 | High |
| [Search · Campuses](page-search-campuses.md) | `/dashboard/search/campuses` | Browser + source | 1 / 4 / 3 | 0 | Medium |
| [Search · Mentors](page-search-mentors.md) | `/dashboard/search/mentors` | Browser + source | 0 / 4 / 3 | 0 | Medium |
| [Search › Learners ("Find & Connect")](page-search-students.md) | `/dashboard/search/students` | Browser + source | 1 / 1 / 3 | 3 | High |
| [Sessions (learner "My Sessions")](page-sessions.md) | `/dashboard/sessions` | Browser + source | 1 / 4 / 2 | 0 | Low |
| [Change Password (Settings → Account)](page-settings-account.md) | `/dashboard/settings/account` | Browser + source | 1 / 5 / 2 | 0 | Low |
| [Organization Settings (Change Organization)](page-settings-organization.md) | `/dashboard/settings/organization` | Browser + source | 1 / 4 / 2 | 3 | Low |
| [Settings (hub)](page-settings.md) | `/dashboard/settings` | Browser + source | 0 / 3 / 2 | 0 | Medium |
| [Talent Pool](page-talent-pool.md) | `/dashboard/talent-pool` | Browser + source | 2 / 4 / 0 | 0 | Medium |
| [Weekly Twitches](page-weekly-twitches.md) | `/dashboard/weekly-twitches` | Browser + source | 1 / 3 / 2 | 0 | Medium |

### Enabler & campus

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Campus Manage (Campus Dashboard)](page-campus-manage.md) | `/dashboard/campus/manage` | Browser + source | 2 / 6 / 1 | 1 | High |
| [Manage Event (detail)](page-manage-events-detail.md) | `/dashboard/manage-events/[id]` | Source only | 2 / 3 / 2 | 1 | Medium |
| [Manage Events](page-manage-events.md) | `/dashboard/manage-events` | Browser + source | 1 / 3 / 3 | 0 | Low |

### Mentor

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Manage Problem Statement (detail)](page-manage-problem-statements-detail.md) | `/dashboard/manage-problem-statements/[id]` | Source only | 0 / 2 / 3 | 0 | None |
| [Manage Problem Statements (company / admin list)](page-manage-problem-statements.md) | `/dashboard/manage-problem-statements` | Browser + source | 1 / 3 / 2 | 0 | Low |
| [Mentor › Mentees](page-mentor-mentees.md) | `/dashboard/mentor/mentees` | Browser + source | 0 / 5 / 1 | 2 | Medium |
| [Mentor › Opportunities](page-mentor-opportunities.md) | `/dashboard/mentor/opportunities` | Browser + source | 3 / 3 / 1 | 2 | Medium |
| [Mentor › Sessions](page-mentor-sessions.md) | `/dashboard/mentor/sessions` | Browser + source | 2 / 2 / 2 | 0 | Medium |
| [Mentor › Task Requests ("My Tasks")](page-mentor-task-requests.md) | `/dashboard/mentor/task-requests` | Browser + source | 2 / 4 / 1 | 1 | Low |
| [Mentor Dashboard (`/dashboard/mentor` → redirects to Home) and the mentor journey](page-mentor.md) | `/dashboard/mentor` | Browser + source | 3 / 4 / 1 | 3 | High |

### Company

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Company co-administrators](page-company-admin.md) | `/dashboard/company/admin` | Browser + source | 1 / 2 / 2 | 0 | Low |
| [Company analytics & insights](page-company-analytics.md) | `/dashboard/company/analytics` | Browser + source | 1 / 1 / 3 | 0 | Low |
| [Company collaborations](page-company-collaborations.md) | `/dashboard/company/collaborations` | Browser + source | 1 / 2 / 1 | 0 | Low |
| [Company event templates](page-company-event-templates.md) | `/dashboard/company/event-templates` | Browser + source | 1 / 2 / 1 | 0 | Medium |
| [Company impact & feedback](page-company-feedback.md) | `/dashboard/company/feedback` | Browser + source | 0 / 3 / 1 | 0 | Low |
| [Company IG requests](page-company-ig-requests.md) | `/dashboard/company/ig-requests` | Browser + source | 1 / 3 / 0 | 0 | Medium |
| [Company IG sponsorships](page-company-ig-sponsorship.md) | `/dashboard/company/ig-sponsorship` | Browser + source | 1 / 3 / 1 | 0 | Medium |
| [Company create job](page-company-jobs-create.md) | `/dashboard/company/jobs/create` | Browser + source | 1 / 2 / 0 | 0 | None |
| [Company job detail](page-company-jobs-detail.md) | `/dashboard/company/jobs/[jobId]` | Source only | 0 / 1 / 2 | 0 | None |
| [Company job edit](page-company-jobs-edit.md) | `/dashboard/company/jobs/[jobId]/edit` | Source only | 0 / 1 / 1 | 1 | None |
| [Company jobs](page-company-jobs.md) | `/dashboard/company/jobs` | Browser + source | 0 / 3 / 1 | 0 | Low |
| [Company mentors](page-company-mentors.md) | `/dashboard/company/mentors` | Browser + source | 1 / 2 / 0 | 0 | Low |
| [Edit company profile](page-company-profile-edit.md) | `/dashboard/company/profile/edit` | Browser + source | 4 / 3 / 0 | 2 | High |
| [Company tasks](page-company-tasks.md) | `/dashboard/company/tasks` | Browser + source | 1 / 2 / 1 | 0 | Low |
| [Company workspace overview](page-company.md) | `/dashboard/company` | Browser + source | 1 / 5 / 1 | 0 | High |

### Management (admin & staff)

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Channels](page-management-channels.md) | `/dashboard/management/channels` | Source only | 1 / 4 / 1 | 1 | Low |
| [College Levels](page-management-college-levels.md) | `/dashboard/management/college-levels` | Source only | 0 / 5 / 1 | 1 | Medium |
| [Community Settings (hub)](page-management-community.md) | `/dashboard/management/community` | Source only | 0 / 3 / 2 | 0 | Low |
| [Discord Moderation](page-management-discord-moderation.md) | `/dashboard/management/discord-moderation` | Source only | 0 / 5 / 1 | 1 | Medium |
| [Manage Dynamic Types](page-management-dynamic-type.md) | `/dashboard/management/dynamic-type` | Source only | 0 / 6 / 1 | 1 | Low |
| [System Error Log](page-management-error-log.md) | `/dashboard/management/error-log` | Source only | 1 / 4 / 1 | 1 | Medium |
| [Career Labs (Hiring Postings)](page-management-homepage-career-labs.md) | `/dashboard/management/homepage/career-labs` | Source only | 0 / 5 / 1 | 1 | Low |
| [Homepage (hub)](page-management-homepage.md) | `/dashboard/management/homepage` | Source only | 0 / 2 / 2 | 0 | Low |
| [Karma Vouchers](page-management-karma-voucher.md) | `/dashboard/management/karma-voucher` | Source only | 0 / 4 / 2 | 0 | Low |
| [Bulk Issue Achievements](page-management-manage-achievements-bulk-issue.md) | `/dashboard/management/manage-achievements/bulk-issue` | Source only | 0 / 4 / 2 | 1 | Low |
| [Issue / Revoke Achievement](page-management-manage-achievements-issue.md) | `/dashboard/management/manage-achievements/issue` | Source only | 1 / 4 / 2 | 1 | Low |
| [Achievement List](page-management-manage-achievements-list.md) | `/dashboard/management/manage-achievements/list` | Source only | 0 / 6 / 2 | 1 | Low |
| [Logs & Analytics (Achievements)](page-management-manage-achievements-logs.md) | `/dashboard/management/manage-achievements/logs` | Source only | 0 / 7 / 1 | 2 | Medium |
| [Achievement Rules](page-management-manage-achievements-rules.md) | `/dashboard/management/manage-achievements/rules` | Source only | 0 / 5 / 3 | 1 | Low |
| [Simulate Achievements](page-management-manage-achievements-simulate.md) | `/dashboard/management/manage-achievements/simulate` | Source only | 1 / 3 / 2 | 2 | Medium |
| [Manage Achievements (hub)](page-management-manage-achievements.md) | `/dashboard/management/manage-achievements` | Source only | 0 / 2 / 4 | 0 | Medium |
| [Manage Companies (legacy redirect)](page-management-manage-companies.md) | `/dashboard/management/manage-companies` | Source only | 0 / 2 / 2 | 0 | Low |
| [Manage Interest Groups](page-management-manage-interest-groups.md) | `/dashboard/management/manage-interest-groups` | Source only | 1 / 3 / 2 | 1 | Low |
| [Leave Reviews (Manage Interns)](page-management-manage-interns-leave-reviews.md) | `/dashboard/management/manage-interns/leave-reviews` | Source only | 0 / 5 / 2 | 3 | Low |
| [Intern Tasks (Manage Interns)](page-management-manage-interns-tasks.md) | `/dashboard/management/manage-interns/tasks` | Source only | 0 / 5 / 3 | 2 | Low |
| [Teams (Manage Interns)](page-management-manage-interns-teams.md) | `/dashboard/management/manage-interns/teams` | Source only | 0 / 4 / 3 | 1 | None |
| [Timesheets & Reviews (Manage Interns)](page-management-manage-interns-timesheets.md) | `/dashboard/management/manage-interns/timesheets` | Source only | 0 / 5 / 3 | 3 | Medium |
| [Manage Interns](page-management-manage-interns.md) | `/dashboard/management/manage-interns` | Source only | 1 / 6 / 2 | 4 | Low |
| [Manage Locations](page-management-manage-locations.md) | `/dashboard/management/manage-locations` | Source only | 2 / 3 / 2 | 4 | Medium |
| [Manage Roles](page-management-manage-roles.md) | `/dashboard/management/manage-roles` | Source only | 2 / 3 / 1 | 1 | Medium |
| [Manage Users](page-management-manage-users.md) | `/dashboard/management/manage-users` | Source only | 2 / 4 / 0 | 1 | Medium |
| [Mentor Verification (redirect → Role Verification › Mentor tab)](page-management-mentor-verification.md) | `/dashboard/management/mentor-verification` | Source only | 0 / 3 / 3 | 1 | Low |
| [Notifications management (announcements & push)](page-management-notifications.md) | `/dashboard/management/notifications` | Browser + source | 0 / 2 / 2 | 0 | None |
| [Organization Affiliations](page-management-organizations-affiliation.md) | `/dashboard/management/organizations/affiliation` | Source only | 0 / 2 / 3 | 2 | None |
| [Organization Departments](page-management-organizations-departments.md) | `/dashboard/management/organizations/departments` | Source only | 1 / 3 / 2 | 1 | Low |
| [Organizations List](page-management-organizations-list.md) | `/dashboard/management/organizations/list` | Source only | 0 / 4 / 2 | 3 | Low |
| [Organization Transfer & Merge](page-management-organizations-transfer.md) | `/dashboard/management/organizations/transfer` | Source only | 2 / 4 / 1 | 2 | High |
| [Organization Verification (redirect → Role Verification › College tab)](page-management-organizations-verify.md) | `/dashboard/management/organizations/verify` | Source only | 0 / 4 / 1 | 1 | Low |
| [Organization Hub](page-management-organizations.md) | `/dashboard/management/organizations` | Source only | 0 / 1 / 2 | 0 | None |
| [Role Verification](page-management-role-verification.md) | `/dashboard/management/role-verification` | Source only | 0 / 5 / 2 | 2 | Low |
| [Session Verification](page-management-session-verification.md) | `/dashboard/management/session-verification` | Source only | 1 / 3 / 2 | 3 | Medium |
| [Features (System & Configurations)](page-management-system-features.md) | `/dashboard/management/system/features` | Source only | 1 / 2 / 3 | 1 | Low |
| [System & Configurations (hub)](page-management-system.md) | `/dashboard/management/system` | Source only | 0 / 3 / 2 | 0 | Low |
| [Tasks Bulk Import](page-management-tasks-bulk-import.md) | `/dashboard/management/tasks/bulk-import` | Source only | 0 / 3 / 2 | 1 | Low |
| [Create Task](page-management-tasks-create.md) | `/dashboard/management/tasks/create` | Source only | 0 / 4 / 1 | 2 | Low |
| [Tasks List](page-management-tasks-list.md) | `/dashboard/management/tasks/list` | Source only | 2 / 4 / 1 | 2 | Medium |
| [Task Types](page-management-tasks-task-type.md) | `/dashboard/management/tasks/task-type` | Source only | 1 / 2 / 2 | 2 | Low |
| [Task Verification](page-management-tasks-task-verification.md) | `/dashboard/management/tasks/task-verification` | Source only | 0 / 3 / 2 | 2 | Low |
| [Task Hub](page-management-tasks.md) | `/dashboard/management/tasks` | Source only | 0 / 2 / 3 | 0 | Medium |
| [User Management (hub)](page-management-user-management.md) | `/dashboard/management/user-management` | Source only | 0 / 2 / 3 | 1 | Low |
| [Verification Portal (hub)](page-management-verification.md) | `/dashboard/management/verification` | Source only | 0 / 1 / 2 | 0 | Low |
| [Weekly Twitches (manage)](page-management-weekly-twitches.md) | `/dashboard/management/weekly-twitches` | Source only | 1 / 4 / 3 | 2 | Low |
| [Management (hub)](page-management.md) | `/dashboard/management` | Source only | 0 / 5 / 2 | 1 | Medium |

### Intern, regional & tools

| Page | Route | Verification | Issues H / M / L | Bugs | Redesign priority |
|---|---|---|---|---|---|
| [Collaboration invites (incoming)](page-collaborations-incoming.md) | `/dashboard/collaborations/incoming` | Source only | 1 / 3 / 2 | 1 | Low |
| [District Dashboard](page-district.md) | `/dashboard/district` | Source only | 0 / 5 / 1 | 1 | Medium |
| [Interest Group Details (manage view)](page-edit-ig-detail.md) | `/dashboard/edit-ig/[id]` | Source only | 0 / 4 / 2 | 2 | Medium |
| [Interest Groups (IG management list)](page-edit-ig.md) | `/dashboard/edit-ig` | Source only | 0 / 5 / 1 | 0 | Low |
| [Intern Leaderboard](page-intern-leaderboard.md) | `/dashboard/intern/leaderboard` | Source only | 1 / 3 / 4 | 3 | Medium |
| [Intern Leave Management](page-intern-leave.md) | `/dashboard/intern/leave` | Source only | 1 / 6 / 2 | 1 | Medium |
| [Intern Monthly Review](page-intern-monthly-review.md) | `/dashboard/intern/monthly-review` | Source only | 0 / 3 / 4 | 0 | Low |
| [Intern Activity Log (quest-log)](page-intern-quest-log.md) | `/dashboard/intern/quest-log` | Source only | 0 / 6 / 2 | 1 | Low |
| [Intern Task Tracker](page-intern-tasks.md) | `/dashboard/intern/tasks` | Source only | 1 / 5 / 2 | 4 | Medium |
| [Intern My Team](page-intern-team.md) | `/dashboard/intern/team` | Source only | 0 / 2 / 3 | 0 | None |
| [Intern Daily Timesheet](page-intern-timesheet.md) | `/dashboard/intern/timesheet` | Source only | 1 / 4 / 3 | 1 | Medium |
| [Intern Dashboard (home)](page-intern.md) | `/dashboard/intern` | Source only | 0 / 5 / 3 | 1 | Low |
| [URL Analytics](page-url-shortener-analytics.md) | `/dashboard/url-shortener/[id]/analytics` | Source only | 0 / 4 / 2 | 2 | None |
| [URL Shortener](page-url-shortener.md) | `/dashboard/url-shortener` | Source only | 0 / 5 / 2 | 2 | Low |
| [Zonal Dashboard](page-zonal.md) | `/dashboard/zonal` | Source only | 0 / 5 / 2 | 2 | Medium |

## Not verified, and why

| Area | Reason | Where noted |
|---|---|---|
| All Admin, Associate, Intern, Zonal, District, IG Lead and Campus Lead screens (61 pages) | These roles can't be self-registered and no accounts were available. The pages were audited from source; rendered visuals, real contrast and data volumes are unverified | Each page's §1 and §8 |
| Verified Mentor and verified Company states | Approval needs an admin; the test accounts stayed pending | [mentor](page-mentor.md), [company](page-company.md) |
| Populated data (memberships, applications, invites, campus analytics, paging) | The test accounts are new; nothing was joined, submitted or voted on, to avoid changing shared data | Page §8 "Unverified areas" |
| Google OAuth callback, OTP login, password-reset email, valid reset token | Needs real third-party accounts or email delivery | [auth-callback](page-auth-callback.md), [auth-login](page-auth-login.md), [auth-reset-password](page-auth-reset-password.md) |
| Form submissions and destructive actions | Not performed on the shared dev backend; dialogs were opened and closed only | Per page |
| Screen-reader output | Accessibility was checked with automated DOM checks, computed contrast and keyboard Tab traces, not with NVDA or VoiceOver | Each page §6 |
| Dark mode | Spot-checked on Home, Search, Events and event detail only | [shared-design-system.md](shared-design-system.md) DS-35 |

**Privacy note:** screenshots of search, leaderboard and problem-statement lists show *display names* of other accounts on the shared dev backend. Their μIDs are covered, but the names are not. Review this before publishing the folder outside the team.

## Method (short)

1. Mapped every route (`page.tsx`), the edge RBAC (`src/proxy.ts`, `src/lib/auth/route-access.ts`) and the sidebar (`src/lib/nav-config.ts`) to work out which role sees which page.
2. Created one fictional account per self-registrable role through the real sign-up UI and completed onboarding.
3. Crawled every route for every role at desktop, tablet and mobile widths, recording screenshots, overflow, headings, unnamed controls, unlabeled inputs and small targets. Redirected routes were recorded as redirects; their screenshots were discarded.
4. Ran targeted browser checks (contrast ratios from computed styles, keyboard Tab traces, dialogs, filters, print media, forced dark mode) and source review for each page.
5. Classified every finding by category, status and priority, and grouped repeated problems into the shared design-system document.
