# Company jobs

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/jobs` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/jobs/page.tsx) · [company-jobs-client.tsx](../../src/app/(dashboard)/dashboard/company/jobs/company-jobs-client.tsx) · [company-status-guard.tsx](../../src/features/company-jobs/components/company-status-guard.tsx) · [jobs-page-header.tsx](../../src/features/company-jobs/components/jobs-page-header.tsx) · [pending-job-approvals.tsx](../../src/features/company-jobs/components/pending-job-approvals.tsx) |
| Purpose | Lists the company's job postings (search, sort, create), with a pending-approval queue for co-admin-submitted jobs. |
| Roles with access | Company actors (`CompanyAccessGate`), wrapped in `CompanyStatusGuard`. Sidebar "Job Management" under *Operations* ([nav-config.ts:410-416](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile, plus a keyboard Tab trace. |
| Sections inspected | The `CompanyStatusGuard` "Feature Locked" overlay and the blurred page beneath (header, search, sort, Create Job, pending approvals, list). |

## 2. Current UI analysis

- **Overall:** **The only company list page that handles the unverified state on purpose.** `CompanyStatusGuard` blurs the page and shows a centred card: a clock icon, a "Pending Verification" chip, "Feature Locked", an explanation and an "Update Company Registration" button. It is a good base for a workspace-wide pattern, but it's used on just 4 routes (jobs, create, detail, edit).
- **Layout & hierarchy:** h1 "Jobs" (ad-hoc `text-2xl`, jobs-page-header.tsx:34) with the search, sort and Create Job in the header row. The overlay hides all of it.
- **Typography & spacing:** The overlay says the same thing three times: the chip "Pending Verification", the heading "Feature Locked", and the body text plus a second line "Available after company verification" (company-status-guard.tsx:83-97).
- **Navigation:** The nav says "Job Management", the overview card "Manage Jobs & Gigs", the h1 "Jobs" and the tab title "Company Jobs | μLearn". Four names.
- **Component consistency:** The overlay is bespoke. The `/dashboard` home uses a different orange banner for the same state.
- **Usability:** The CTA sends the owner to Edit Company Profile, where they can't change the verification document and are blocked on step 1 by validation ([company-profile-edit.md](page-company-profile-edit.md)).

## 3. UI/UX issues (Category A)

### CO-JOBS-01 · The CTA leads to an edit flow that can't fix the most likely problem
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company (unverified) |

- **Current problem:** "Update Company Registration" goes to `/dashboard/company/profile/edit` (:100-104). There, the verification document field is disabled ("cannot be changed", step-legal.tsx:61-74), and step 1 rejects the founded year accepted at registration (CO-PROF-B1).
- **Evidence:** [company-desktop.png](assets/company-jobs/company-desktop.png) and [company-profile-edit/company-desktop-next-blocked.png](assets/company-profile-edit/company-desktop-next-blocked.png).
- **User impact:** The suggested next step is a dead end.
- **Why this priority:** Friction on the recovery path. Users usually just wait for verification.
- **Suggested improvement:** Make the primary message "Nothing to do — we'll email you when approved", with "Review your registration" as a secondary link to a read-only summary. Allow editing the document link while pending.

![Jobs at 1440px: Feature Locked overlay over the blurred jobs page](assets/company-jobs/company-desktop.png)

### CO-JOBS-02 · The overlay is triple-worded and gives no timeline or context
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Company (unverified) |

- **Current problem:** The chip, the heading, the body and the extra caption all say "locked until verified". There's no submitted date, no expected review time and no contact.
- **Evidence:** Screenshots.
- **User impact:** The copy is redundant while the useful information is missing.
- **Why this priority:** Copy quality.
- **Suggested improvement:** Heading "Jobs unlock after verification". Body: "We're reviewing <Company> (submitted <date>). Most reviews take a few working days." Remove the caption and keep the chip.

### CO-JOBS-03 · The blurred page underneath still loads, fails and stays in the accessibility tree
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (visual) · Source-verified (a11y) | 1440×900 · Company (unverified) |

- **Current problem:** `children` are still rendered (`pointer-events-none select-none opacity-30 blur-[2px]`, :67-69). The jobs queries fire and 400. "We couldn't load the jobs waiting for your approval… Try again" shows through the blur. The wrapper has no `inert` or `aria-hidden`, so screen readers can read the blurred header, search and error. A keyboard trace from the page reached the overlay CTA first (the blurred controls were not hit in 8 Tabs), so focus behaviour **Needs further verification**.
- **Evidence:** Screenshot. The automated `unlabeled` result still reports the blurred "Search jobs..." input.
- **User impact:** Wasted requests, and screen-reader users hear a page they can't use plus an error.
- **Why this priority:** An a11y and consistency issue on a locked page.
- **Suggested improvement:** Don't render children while locked. Render a static skeleton preview instead, or add `inert` and `aria-hidden="true"` to the blurred wrapper.

### CO-JOBS-04 · Pattern not reused across the workspace
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** `CompanyStatusGuard` is imported only by the 4 job routes (grep). Tasks, mentors, analytics and the other pages fail in their own ways (table in [company.md CO-02](page-company.md)).
- **Evidence:** `grep -rln CompanyStatusGuard src`.
- **User impact:** Inconsistent states across sibling pages.
- **Why this priority:** A visible inconsistency.
- **Suggested improvement:** Move the status check to the company layout and render one banner or locked state for every gated page.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/jobs/?page=1&pageIndex=1&per_page=10&sortBy=-created_at` and `400 GET /api/v1/dashboard/company/jobs/pending/?…` while the overlay is shown. Both are mixed pagination param styles (`page` + `pageIndex`, `per_page` + `perPage`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The overlay is centred about 150 px from the top. Fine. |
| Tablet 768×1024 | Fine ([company-tablet.png](assets/company-jobs/company-tablet.png)). |
| Mobile 390×844 | The overlay card fits. The blurred header shows a truncated "Searc" search box and a "+ New" button behind it ([company-mobile.png](assets/company-jobs/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-JOBS-A1 | The blurred content is not `inert` or `aria-hidden` (CO-JOBS-03). | :67-69 | Medium | `inert` + `aria-hidden`. |
| CO-JOBS-A2 | The jobs search has only a placeholder ("Search jobs..."). | results `unlabeled`, jobs-page-header.tsx:49-51 | High (when unlocked) | Add `aria-label="Search jobs"`. |
| CO-JOBS-A3 | The overlay is not announced: there is no `role="status"` or focus move, so screen-reader users land on a blurred page. | :71-122 | Medium | Give the card `role="region" aria-labelledby` and move focus to its heading on mount. |
| CO-JOBS-A4 | The chip is orange text on a pale tint ("Pending Verification") (DS-05). | Screenshot | Low | Use darker text. |

## 7. Redesign recommendations

No page redesign is needed. Use this overlay as the seed of the shared `VerificationBanner` / locked state ([company.md §7](page-company.md)), without rendering live children.

## 8. Final page assessment

- **Overall quality:** 3.5/5 for the locked state (the best in the workspace). The unlocked list could not be assessed.
- **Most important problems:** CO-JOBS-01, CO-JOBS-03, CO-JOBS-04.
- **Redesign priority:** Low.
- **Unverified areas:** The whole unlocked jobs list, pending approvals, job cards and sorting (requires a verified company).
