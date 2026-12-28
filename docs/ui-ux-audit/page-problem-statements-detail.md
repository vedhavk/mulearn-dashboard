# Problem Statement detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.
> Listing: [page-problem-statements.md](page-problem-statements.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/problem-statements/[idOrSlug]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/problem-statements/[idOrSlug]/page.tsx) · [problem-statement-detail-view.tsx](../../src/features/problem-statements/components/problem-statement-detail-view.tsx) · [problem-statement-about-section.tsx](../../src/features/problem-statements/components/problem-statement-about-section.tsx) · [problem-statement-participation.tsx](../../src/features/problem-statements/components/problem-statement-participation.tsx) |
| Purpose | Read one problem statement and act on it (mark "I'm trying it", submit a solution, share). |
| Roles with access | All authenticated roles (under [route-access.ts:63](../../src/lib/auth/route-access.ts)); Admin/Company get a "Manage" button. |
| Roles tested in browser | Learner (desktop/tablet/mobile) on "Low-cost water quality sensor for fish farms". |
| Sections inspected | Back link, company, h1, meta row, Share, About (markdown + Show more), Skills, sticky "Your participation" card. |

## 2. Current UI analysis

- **Overall:** A clean, focused detail page and a good sibling to the listing: a real text "Back to Problem Statements" link (detail-view.tsx:69-71), company identity, h1, status/category/deadline/participants meta, Share, a readable markdown body capped at 240px with Show more (`max-h-60`, about-section.tsx:74) and a sticky action card on desktop (`lg:sticky`, detail-view.tsx:205).
- **Layout & hierarchy:** `lg:grid-cols-[minmax(0,1fr)_320px]` with the participation card on the right (:204-205). On `<lg` the participation card comes first, above the description.
- **Typography & spacing:** h1 `text-2xl md:text-3xl font-bold`; body `text-sm text-foreground/90` (reads well; desktop line length ~90 characters).
- **Navigation:** Proper `Link` back to the listing; Share uses the Web Share/clipboard flow (:141).
- **Component consistency:** `Card`, `Badge`, `Button`; same status badges as the listing.
- **Usability:** Clear primary ("I'm Trying It") and secondary ("Submit Solution") actions with helper copy that changes by state (:209-215).

## 3. UI/UX issues (Category A)

### PS-D-01 · Section titles aren't headings (h1 → h3 jump)
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** "About this problem" and "Your participation" are `CardTitle` (div) (about-section.tsx:63, detail-view.tsx:208); the only other heading is the `h3` "Skills you'll use".
- **Evidence:** Automated headings: `H1: Low-cost water quality…`, `H3: Skills you'll use`.
- **User impact:** Screen-reader heading navigation skips the main sections.
- **Why this priority:** Semantics, not blocking.
- **Suggested improvement:** Render both card titles as `h2` and Skills as `h3` (DS-03).

![Detail at 1440px](assets/problem-statements-detail/student-desktop.png)

### PS-D-02 · Date has no label
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** The meta row shows a calendar icon and "Jan 15, 2027" (`formatDeadline`, detail-view.tsx:176-179) — the user has to guess it is the deadline.
- **Evidence:** Screenshot.
- **User impact:** Ambiguous (start date? posted date?).
- **Why this priority:** Copy clarity.
- **Suggested improvement:** "Deadline 15 Jan 2027 · 18 days left".

### PS-D-03 · Mobile/tablet put the actions before the problem
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 and 768×1024 · Learner |

- **Current problem:** The `aside` is first in DOM order (detail-view.tsx:205) so on narrow screens "Your participation" sits above "About this problem".
- **Evidence:** Mobile/tablet screenshots.
- **User impact:** Users are asked to commit before reading the brief; screen-reader order is also action-first.
- **Why this priority:** Minor IA.
- **Suggested improvement:** Put About first in the DOM and use `lg:order-*`/`col-start` for the desktop sidebar; on mobile keep a compact sticky "I'm trying it" bar instead.

![Detail at 390px](assets/problem-statements-detail/student-mobile.png)

### PS-D-04 · Generic tab title
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** `metadata.title = "Problem Statement"` (page.tsx:5) — every statement has the same browser tab name, which hurts a page that is meant to be shared.
- **Evidence:** Code.
- **User impact:** Indistinguishable tabs/bookmarks; poor link previews.
- **Why this priority:** Minor.
- **Suggested improvement:** `generateMetadata` with the statement title and company.

## 4. Functional bugs (Category B)

No functional bugs found. (No hydration error was logged on this route, unlike the listing.)

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Two columns; plenty of white space below short content. Good. |
| Tablet 768×1024 | Single column; Share wraps under meta; fine. |
| Mobile 390×844 | Single column; Show more works; action-first order (PS-D-03). |

![Detail at 768px](assets/problem-statements-detail/student-tablet.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| PS-D-A1 | Missing h2s | PS-D-01 | Low | `h2` card titles. |
| PS-D-A2 | Show more has `aria-expanded` — good; the clipped text isn't `aria-hidden`, so AT reads it all anyway (fine) | about-section.tsx:84-91 | — | Keep. |
| PS-D-A3 | "Open" chip contrast | DS-05 | Low | Token fix. |

## 7. Redesign recommendations

None needed — a good reference for detail pages (text back link, h1 + meta row, sticky action card, capped long text).

## 8. Final page assessment

- **Overall quality:** 4/5 — clear and well-built; small semantic/copy fixes.
- **Most important problems:** PS-D-03, PS-D-02, PS-D-01.
- **Redesign priority:** None.
- **Unverified areas:** Trying/Submitted states, submission dialog, Manage button for Company/Admin, closed-statement copy (mutations / roles not exercised).
