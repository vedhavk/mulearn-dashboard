# My Invitations (Learning Circles)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/learning-circle/invites` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/learning-circle/invites/page.tsx) · [pending-invites.tsx](../../src/features/learning-circle/components/pending-invites.tsx) · `useActiveInvites` in [use-learning-circle.ts:115+](../../src/features/learning-circle/hooks/use-learning-circle.ts) |
| Purpose | List of pending circle invitations for the current user with Accept / Reject. |
| Roles with access | Any signed-in user. No sidebar entry; the only link is "Invites (n)" on the Learning Circles header, which is hidden for users without a college (LC-B1). |
| Roles tested in browser | Learner (desktop, tablet, mobile); Mentor, Enabler, Company (desktop). All had zero invitations. |
| Sections inspected | Back link, header, empty state; invitation rows from source. |

## 2. Current UI analysis

- **Overall:** Simple and calm empty state with an illustration. Invitation rows (source) are thin: an envelope icon, "Learning Circle - {name}", inviter and date in 11px, and two 32px icon-only buttons.
- **Layout & hierarchy:** Outlined pill "‹ Back to Circles" → `h1` "My Invitations" → "Pending circle invitations for you" → large grey empty panel (illustration, "No Pending Invitations").
- **Typography & spacing:** Inline `fontFamily`/`fontFeatureSettings` override (lines 41-46); `text-[24px]`, `text-[14px]`, `text-[11px]`.
- **Navigation:** Back link is a pill, unlike the text/ghost back links on sibling pages.
- **Component consistency:** Own empty state markup instead of `StateDisplay`; custom icon buttons instead of `Button`.
- **Usability:** Rows give no way to view the circle before accepting, and accept/reject happen on one click.

## 3. UI/UX issues (Category A)

### LC-INVS-01 · Orphan page: no navigation entry, and its only link is hidden for many users
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor, Enabler, Company |

- **Current problem:** Not in the sidebar; reachable only via "Invites (n)" on `/dashboard/learning-circle`, which disappears when the user has no college ([learning-circle-header.tsx:57-76](../../src/app/(dashboard)/dashboard/learning-circle/learning-circle-header.tsx)).
- **Evidence:** Mentor/Company Learning Circles screenshots show no Invites button; this page renders fine for them by URL.
- **User impact:** Invitations sent to mentors are effectively invisible; notifications are the only other path.
- **Why this priority:** Navigation gap for a whole role group.
- **Suggested improvement:** Always show "Invites (n)" (badge when n > 0); consider an "Invitations" tab on the Learning Circles page.

### LC-INVS-02 · Accept / Reject are 32px icon-only buttons that act immediately, with no circle details
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · any |

- **Current problem:** ✓ and ✕ buttons `h-8 w-8` with only `title` ("Accept"/"Reject"), no `aria-label` including the circle, no confirmation; the row isn't a link to the circle ([pending-invites.tsx:146-176](../../src/features/learning-circle/components/pending-invites.tsx)). Colour (green/red) carries meaning.
- **Evidence:** Source.
- **User impact:** Screen-reader users hear "button" or a generic "Accept" for every row; mis-taps on mobile reject invitations irreversibly; users can't inspect a circle first.
- **Why this priority:** Unnamed/unclear controls for a mutating action.
- **Suggested improvement:** Text buttons "Accept" / "Decline" (≥ 40px), `aria-label="Accept invitation to {circle}"`, row title links to the circle detail, toast with Undo on decline.

### LC-INVS-03 · Empty state has no next step
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** "No Pending Invitations — You don't have any pending circle invitations." in a 450px grey panel with no action.
- **Evidence:** Screenshots.
- **User impact:** Dead end.
- **Why this priority:** Minor.
- **Suggested improvement:** `StateDisplay` with "Browse circles" action; smaller illustration.

![My Invitations empty](assets/learning-circle-invites/student-desktop.png)

### LC-INVS-04 · Row copy and type: "Learning Circle - name", 11px meta, raw locale date
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · any |

- **Current problem:** Title "Learning Circle - {name}" with a hyphen prefix (114-121); inviter/date at `text-[11px]` (122); `toLocaleDateString()` without format (133).
- **Evidence:** Source.
- **User impact:** The circle name — the key information — is buried behind a constant prefix; meta hard to read.
- **Why this priority:** Cosmetic/copy.
- **Suggested improvement:** Title = circle name; meta "Invited by X · 2 days ago" at 13px; add IG and college.

### LC-INVS-05 · Back link style differs from sibling pages
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Outlined pill "‹ Back to Circles" here; text "‹ Back" on circle detail; pill "← Back to Circle" on meeting; ghost "← Back to Interest Groups" on IG detail.
- **Evidence:** Screenshots of the four pages.
- **User impact:** Inconsistent navigation affordance.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** One shared `BackLink` component (ghost, arrow, "← {parent name}").

## 4. Functional bugs (Category B)

### LC-INVS-B1 · Failed invite request renders as "No Pending Invitations"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useMyPendingInvites` / `useUserCircles` fail.
- **Expected:** Error state with Retry.
- **Actual:** `PendingInvites` only checks `isLoading` (lines 28-37) and then shows the empty state (DS-19).

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 (DS-23); Mentor `mentor/status/` 400 and `mentor/tasks/ig-dropdown/` 403.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Empty panel spans full width; fine. |
| Tablet 768×1024 | DS-16; fine. |
| Mobile 390×844 | Fine; rows (not seen) put two 32px icon buttons at the right edge — small targets (DS-09). |

Screenshots: [desktop](assets/learning-circle-invites/student-desktop.png) · [tablet](assets/learning-circle-invites/student-tablet.png) · [mobile](assets/learning-circle-invites/student-mobile.png) · [mentor](assets/learning-circle-invites/mentor-desktop.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LC-INVS-A1 | Icon-only Accept/Reject named only by `title` | Source 146-176 | High | `aria-label` with circle name / visible text |
| LC-INVS-A2 | Meaning by colour (green ✓ / red ✕) | Source | Medium | Text labels |
| LC-INVS-A3 | 32px targets | Source; DS-09 | Medium | ≥ 40–44px |
| LC-INVS-A4 | Row slide-up animation without reduced-motion guard | `lc-slide-up` + `animationDelay` (106-107); DS-02 | Low | `motion-safe:` |

## 7. Redesign recommendations

None as a page; fold it into the Learning Circles page as an "Invitations (n)" tab with proper rows (circle name link, IG, college, inviter, Accept / Decline text buttons).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — fine empty state; row actions and discoverability are weak.
- **Most important problems:** LC-INVS-02, LC-INVS-01, LC-INVS-B1.
- **Redesign priority:** Low.
- **Unverified areas:** No test account had invitations, so rows, accept/reject and their toasts were not seen.
