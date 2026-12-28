# Interest Group — Learning Circles

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/interest-groups/[id]/learning-circles` (tested with "Civil", which has no circles) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/interest-groups/[id]/learning-circles/page.tsx) · [ig-circle-list.tsx](../../src/features/learning-circle/components/ig-circle-list.tsx) · [circle-card.tsx](../../src/features/learning-circle/components/circle-card.tsx) |
| Purpose | All learning circles of one IG with search, status filter and server pagination. |
| Roles with access | Signed-in users (`requireAuth()`, [page.tsx:24](../../src/app/(dashboard)/dashboard/interest-groups/[id]/learning-circles/page.tsx)), although the parent IG routes are public. Entry: "See all N" on the IG detail, shown only when the group has more circles than the preview ([ig-learning-circles.tsx:40-47](../../src/features/learning-circle/components/ig-learning-circles.tsx)). |
| Roles tested in browser | Learner (desktop, tablet, mobile). |
| Sections inspected | Back link, header, search, IG switcher, status pills, empty state. |

## 2. Current UI analysis

- **Overall:** The best-built page in this cluster: labelled search and IG select (`aria-label`), `aria-pressed` pills, skeleton loading, an error state with "Try again", a filtered-empty state with "Clear filters", and a real `<Link>` back. Issues are about consistency with the main Learning Circles page and dead-end empty states.
- **Layout & hierarchy:** "← Back to Civil" → `h1` "Learning Circles" + "Circles in Civil" → search + IG select → pills All / Not joined / Joined / Pending → grid or `StateDisplay`.
- **Typography & spacing:** Matches `PageHeader` sizes; pills are outlined brand blue.
- **Navigation:** Back link goes to the IG; the IG select `router.replace`s to another IG's circles.
- **Component consistency:** Different filter model from `/dashboard/learning-circle` (dropdown "All Circles / My Circles" there, four pills here).
- **Usability:** Empty state gives no next step.

## 3. UI/UX issues (Category A)

### IG-LC-01 · Empty state offers no next step
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** "No Learning Circles Yet — This interest group doesn't have any learning circles yet." with no action ([ig-circle-list.tsx:157-180](../../src/features/learning-circle/components/ig-circle-list.tsx)).
- **Evidence:** Screenshot.
- **User impact:** Learners interested in Civil can't start a circle or browse others from here.
- **Why this priority:** Workflow dead end.
- **Suggested improvement:** Actions "Start a circle in Civil" (opens `CreateCircleModal` with the IG preselected, only if the user has a college — otherwise explain) and "Browse all circles".

![IG learning circles: empty](assets/interest-groups-learning-circles/student-desktop.png)

### IG-LC-02 · Filter model differs from the main Learning Circles page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Here: pills All / Not joined / Joined / Pending. On `/dashboard/learning-circle`: a dropdown with All Circles / My Circles and no pending filter.
- **Evidence:** Compare this screenshot with [learning-circle](assets/learning-circle/student-desktop.png).
- **User impact:** Same data, two mental models; "Pending" requests can only be filtered here.
- **Why this priority:** Visible inconsistency between sibling pages.
- **Suggested improvement:** Use the pill set on both pages (it is the more complete one) and share the component.

### IG-LC-03 · Redundant IG switcher and filters shown when the group has no circles
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** A "Civil" dropdown under a heading that already says "Circles in Civil" and a back link "Back to Civil"; search and four pills render even with zero circles.
- **Evidence:** Screenshots.
- **User impact:** Clutter; on mobile the controls take ~190px above an empty state.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Hide search/pills when the unfiltered total is 0; move the IG switch into the heading ("Circles in [Civil ▾]") or drop it.

### IG-LC-04 · Page is hard to reach and requires sign-in while its parent is public
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · any |

- **Current problem:** Only linked via "See all" when a group has more circles than the preview; signed-out visitors following a shared link are redirected to login.
- **Evidence:** [ig-learning-circles.tsx:40-47](../../src/features/learning-circle/components/ig-learning-circles.tsx), [page.tsx:22-24](../../src/app/(dashboard)/dashboard/interest-groups/[id]/learning-circles/page.tsx).
- **User impact:** Low discoverability; visitors lose context.
- **Why this priority:** Minor.
- **Suggested improvement:** Always show "View all circles" in the IG detail block; for visitors, show a sign-in prompt on the IG page instead of a redirect.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. |
| Tablet 768×1024 | DS-16; controls fit. |
| Mobile 390×844 | Search and IG select stack; pills fit on one row; empty state fine. |

Screenshots: [desktop](assets/interest-groups-learning-circles/student-desktop.png) · [tablet](assets/interest-groups-learning-circles/student-tablet.png) · [mobile](assets/interest-groups-learning-circles/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| IG-LC-A1 | Outlined pills use brand blue text on white (3.53:1) | DS-18 | Medium | Darker blue token |
| IG-LC-A2 | Circle cards (when present) nest a Join button inside the card link | See LC-01 / LC-A1 | High | Fix in `CircleCard` |
| IG-LC-A3 | Search, IG select and pills are correctly labelled (`aria-label`, `aria-pressed`) | Source 96, 112, 132 | — | Keep; reuse on the main LC page |

## 7. Redesign recommendations

None needed; align with the main Learning Circles page (shared filter bar) and fix the empty state.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — solid states and labelling; dead-end empty state and filter drift.
- **Most important problems:** IG-LC-01, IG-LC-02.
- **Redesign priority:** None.
- **Unverified areas:** Populated grid and pagination not seen (Civil has no circles); Join from cards not exercised (mutating).
