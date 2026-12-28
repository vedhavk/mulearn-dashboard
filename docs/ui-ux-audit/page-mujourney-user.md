# µJourney — Another User's Journey

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mujourney/[muid]` (tested with `/dashboard/mujourney/<an existing learner μID>`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mujourney/[muid]/page.tsx) · [mujourney-client.tsx](../../src/app/(dashboard)/dashboard/mujourney/[muid]/mujourney-client.tsx) · `JourneyHeader`, `LevelCard` from `features/mujourney` · `usePublicUserJourney` |
| Purpose | Read-only view of another user's task progress by level. |
| Roles with access | Public (prefix `/dashboard/mujourney`, [public-routes.ts:16-22](../../src/lib/auth/public-routes.ts)). No sidebar entry; reached by URL. |
| Roles tested in browser | Learner (desktop, tablet, mobile). The tested MUID's journey returned 400, so only the error state was seen. |
| Sections inspected | Error state, back button; populated layout from source. |

## 2. Current UI analysis

- **Overall:** For a private profile the page shows red "Failed to load journey", a grey line "Private Profile" (the raw backend message) and "Back to MuJourney". It reads as a crash, not as a privacy setting.
- **Layout & hierarchy:** `min-h-screen` flex centring puts the message in the middle of a ~950px card. No heading. Populated view: ghost "Back to MuJourney" → `JourneyHeader` "`{muid}`'s Journey" → one `LevelCard` per non-empty level.
- **Typography & spacing:** `text-destructive` for a non-error condition.
- **Navigation:** Back goes to the viewer's own µJourney, regardless of where they came from.
- **Component consistency:** Hand-rolled spinner (`border-blue-600`) and error block instead of `StateDisplay` (DS-11).
- **Usability:** No path to the user's profile or to search.

## 3. UI/UX issues (Category A)

### MUJ-U-01 · Private journey is presented as a red failure with a raw backend message
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Learner |

- **Current problem:** `if (error || !journeyData?.response)` renders "Failed to load journey" in red and `error.message` underneath ([mujourney-client.tsx:76-90](../../src/app/(dashboard)/dashboard/mujourney/[muid]/mujourney-client.tsx)).
- **Evidence:** Screenshot: "Failed to load journey / Private Profile / Back to MuJourney".
- **User impact:** Viewers think the app is broken; the owner isn't told how to make the journey visible.
- **Why this priority:** Confusing state on the page's most common outcome.
- **Suggested improvement:** Distinguish private (lock icon, neutral colour): "This journey is private" + "View your own journey"; not found: "We couldn't find that learner" + "Search learners"; server error: error variant with Retry. Never print the raw API message as the body.

![µJourney of a private user at 390px](assets/mujourney-user/student-mobile.png)

### MUJ-U-02 · No heading and odd vertical centring in error/loading states
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | All · Learner |

- **Current problem:** No `h1`; `min-h-screen` inside the content card centres the message ~470px down on mobile.
- **Evidence:** Automated `h1: 0`; screenshots.
- **User impact:** Wasted space, no page title for assistive tech.
- **Why this priority:** Cosmetic + minor a11y.
- **Suggested improvement:** Use `StateDisplay` (top-aligned, `h1` title).

### MUJ-U-03 · Title uses the raw MUID ("x@mulearn's Journey") instead of the person's name
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · any |

- **Current problem:** `displayName = decodeURIComponent(muid)` ([mujourney-client.tsx:93-104](../../src/app/(dashboard)/dashboard/mujourney/[muid]/mujourney-client.tsx)); `subtitle` is an empty template string.
- **Evidence:** Source.
- **User impact:** Impersonal and harder to read; no context (level, karma).
- **Why this priority:** Copy polish.
- **Suggested improvement:** Show full name + avatar + "Level 3 · 1,240 karma", link to `/profile/{muid}`.

### MUJ-U-04 · "Back to MuJourney" ignores where the viewer came from
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · any |

- **Current problem:** Hard link to `/dashboard/mujourney` (85-87, 97-102); label uses "MuJourney" while the nav says "µJourney".
- **Evidence:** Source.
- **User impact:** Visitors from a profile lose their place; anonymous visitors are sent to a page about *their* progress.
- **Why this priority:** Minor navigation friction.
- **Suggested improvement:** "← Back to {name}'s profile" when a profile is known; otherwise breadcrumb "µJourney › {name}".

### MUJ-U-05 · Other users' unfinished tasks are labelled "pending"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · any |

- **Current problem:** `LevelCard` → `TaskList` labels every incomplete task "pending" (see [page-mujourney.md](page-mujourney.md) MUJ-02).
- **Evidence:** [TaskList.tsx:49-53](../../src/features/mujourney/components/TaskList.tsx).
- **User impact:** Suggests the user submitted work awaiting review.
- **Why this priority:** Misleading but low traffic.
- **Suggested improvement:** Show only completed tasks (with date) and a count "12 of 40 tasks done" for a public view.

## 4. Functional bugs (Category B)

No functional bugs found beyond the state handling above.

_Backend observations_ (not investigated, not fixed): `GET /api/v1/dashboard/profile/get-user-levels/<muid>/` → 400 with message "Private Profile" (403 would be the conventional status). `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Error text centred in a tall card. |
| Tablet 768×1024 | Same; DS-16. |
| Mobile 390×844 | Same; message at mid-screen. Populated view would inherit MuJourney's horizontal carousels (see page-mujourney MUJ-03). |

Screenshots: [desktop](assets/mujourney-user/student-desktop.png) · [tablet](assets/mujourney-user/student-tablet.png) · [mobile](assets/mujourney-user/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MUJ-U-A1 | No `h1` in any non-populated state | Automated `h1: 0` | Medium | `StateDisplay` with heading |
| MUJ-U-A2 | Loading spinner has text but no `role=status` | Source 68-75 | Low | `role="status"` / `aria-live="polite"` |
| MUJ-U-A3 | Red text for a non-error state conveys false severity | Screenshot | Low | Neutral styling |

## 7. Redesign recommendations

Not needed as a separate page design; reuse the µJourney level layout proposed in [page-mujourney.md](page-mujourney.md) §7 in a read-only mode with a person header.

## 8. Final page assessment

- **Overall quality:** 2/5 — the common private case looks like a crash.
- **Most important problems:** MUJ-U-01, MUJ-U-02.
- **Redesign priority:** Low.
- **Unverified areas:** Populated journey not seen (no public MUID available).
