# Learning Circle Invite Link

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/learning-circle/invite/[link_id]` (tested with an all-zero id → invalid invite) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/learning-circle/invite/[link_id]/page.tsx) · [invite-link-view.tsx](../../src/features/learning-circle/components/invite-link-view.tsx) · `useInviteByLink` in [use-learning-circle.ts:622-629](../../src/features/learning-circle/hooks/use-learning-circle.ts) · retry policy in [providers.tsx:19-33](../../src/app/providers.tsx) |
| Purpose | Landing page for a shared circle-invite link: shows the circle and inviter, Accept / Decline. |
| Roles with access | Any signed-in user. |
| Roles tested in browser | Learner (desktop, tablet, mobile); one extra run waiting for the final state. |
| Sections inspected | Loading state, invalid/expired state; valid invite card and success state from source. |

## 2. Current UI analysis

- **Overall:** Arriving from a link, users stare at a lone spinner on a blank card for ~10 seconds before learning the link is invalid. The invalid state itself is clear but has no heading and one generic exit.
- **Layout & hierarchy:** Loading: centred spinner. Invalid: red X tile → "Invalid or Expired Link" (`<p>`) → "This invitation is no longer available" → black pill "Browse Circles". Valid (source): gradient header "Circle Invitation / You've been invited to join" → circle name → "Invited by …" → Decline / Accept.
- **Typography & spacing:** `text-[13px]` body, black pill button unlike any primary button; valid card forces `fontFamily: var(--font-inter)` inline (line 100).
- **Navigation:** Single exit "Browse Circles".
- **Component consistency:** Custom buttons instead of `Button`; success state with party popper.
- **Usability:** Accept and Decline have equal weight; Decline leads to a celebratory "Response Submitted!".

## 3. UI/UX issues (Category A)

### LC-INV-01 · ~10 seconds of blank spinner before an invalid link is reported
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** The status endpoint returns 500 for an unknown link; the global QueryClient retries non-4xx errors 3 times with backoff ([providers.tsx:19-33](../../src/app/providers.tsx)), and the view shows only a spinner meanwhile ([invite-link-view.tsx:32-38](../../src/features/learning-circle/components/invite-link-view.tsx)).
- **Evidence:** Crawl screenshots (taken after network idle) still show the spinner at all three viewports; a dedicated run measured **10.4 s** until "Invalid or Expired Link" appeared.
- **User impact:** Users who tapped an invite link think the app is frozen and leave.
- **Why this priority:** Blocks the task (responding to an invite) for 10s with no feedback; entry from outside links.
- **Suggested improvement:** `retry: false` (or 1) for this query; skeleton of the invite card with "Checking your invitation…" text; ask backend to return 404 for unknown links.

![Invite link: spinner (crawl screenshot)](assets/learning-circle-invite/student-desktop.png)

### LC-INV-02 · Invalid state: no heading, one generic exit, can't tell why
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Title is a `<p>` (lines 46-48); "Invalid or Expired" covers invalid, expired, already used, server error and network failure (`isError || !invite`, line 40).
- **Evidence:** Automated `headings: []`; [invalid state](assets/learning-circle-invite/student-desktop-invalid-state.png).
- **User impact:** Users don't know whether to ask for a new link or retry; only exit is a generic list.
- **Why this priority:** Unhelpful state for a cross-user workflow.
- **Suggested improvement:** `h1`; distinguish "This invite has expired — ask {inviter} for a new link" vs "Something went wrong — Retry"; second action "My invitations" (`/dashboard/learning-circle/invites`).

![Invite link: invalid state after 10s](assets/learning-circle-invite/student-desktop-invalid-state.png)

### LC-INV-03 · Valid invite: equal-weight Decline/Accept, low-contrast Accept, celebratory "success" after Decline
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · any |

- **Current problem:** Decline (red tint) and Accept (white text on `bg-success` #4caf50, ~2.8:1) are side by side at equal size (152-179). After *either* action the page shows a green party-popper "Response Submitted! You're all set" + "Go to Circles" (62-85), not the circle that was joined.
- **Evidence:** Source.
- **User impact:** Decliners get a celebration; accepters aren't taken to their new circle.
- **Why this priority:** Confusing outcome of the workflow.
- **Suggested improvement:** Accept as primary `Button`, Decline as ghost; after Accept redirect to `/dashboard/learning-circle/{id}` with toast "You joined X"; after Decline show neutral "Invitation declined" + "Browse circles".

### LC-INV-04 · Off-system styling: black pill CTA, inline font override, gradient header with blobs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** "Browse Circles" is a black `rounded-full` link (lines 52-57); the valid card sets `fontFamily` inline (100) and uses decorative blurred circles (106-107).
- **Evidence:** Invalid-state screenshot; source.
- **User impact:** Inconsistent look between invite pages and the rest of the app.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `Button`/`StateDisplay`; remove inline font.

## 4. Functional bugs (Category B)

### LC-INV-B1 · Unknown invite link triggers three retries (≈10 s spinner)
- **Status:** Confirmed (1440×900 · Learner) · **Priority:** High
- **Steps to reproduce:** 1. Open `/dashboard/learning-circle/invite/00000000-0000-0000-0000-000000000000`.
- **Expected:** Invalid-link message within ~1 s.
- **Actual:** Spinner for 10.4 s (500 → retries), then the invalid state.
- Screenshot: [spinner](assets/learning-circle-invite/student-desktop.png), [final](assets/learning-circle-invite/student-desktop-invalid-state.png).

### LC-INV-B2 · Declining shows a success celebration
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Open a valid invite link. 2. Click Decline.
- **Expected:** Neutral "Invitation declined".
- **Actual:** "Response Submitted! You're all set" with a party popper (lines 62-85 render for any successful response).

_Backend observations_ (not investigated, not fixed): `GET /api/v1/dashboard/learningcircle/invite/status/00000000-…/` → **500** (should be 404); `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Spinner then centred invalid state; fine layout. |
| Tablet 768×1024 | Same; DS-16. |
| Mobile 390×844 | Same; valid card is `max-w-md` and should fit (not seen). |

Screenshots: [desktop](assets/learning-circle-invite/student-desktop.png) · [tablet](assets/learning-circle-invite/student-tablet.png) · [mobile](assets/learning-circle-invite/student-mobile.png) · [invalid state](assets/learning-circle-invite/student-desktop-invalid-state.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LC-INV-A1 | No `h1` in any state (valid card uses `h2`) | Automated `h1: 0`; source 46, 113 | Medium | `h1` per state |
| LC-INV-A2 | Spinner has no text / `role=status` | Source 32-38 | Medium | Live-region text |
| LC-INV-A3 | Accept: white on #4caf50 ≈ 2.8:1 | Source 166-168; DS-05 | Medium | Darker success token |
| LC-INV-A4 | 13px body, 10px initial avatar | Source 49, 140 | Low | DS-04 |

## 7. Redesign recommendations

None needed beyond the state fixes (LC-INV-01/02/03). Suggested valid state: circle name (`h1`), IG + college, inviter avatar, member count, next meeting; primary "Join circle", secondary "Decline".

## 8. Final page assessment

- **Overall quality:** 2/5 — clean visuals, but a 10-second blank wait and a misleading success state.
- **Most important problems:** LC-INV-01 / LC-INV-B1, LC-INV-02, LC-INV-03.
- **Redesign priority:** Low.
- **Unverified areas:** Valid invite and success states not seen (no real invite link; accepting would change data).
