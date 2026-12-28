# Event detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/events/[id]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/events/[id]/page.tsx) · [event-detail-view.tsx](../../src/features/events/components/event-detail-view.tsx) · [event-hero-banner.tsx](../../src/features/events/components/event-hero-banner.tsx) · [event-identity-bar.tsx](../../src/features/events/components/event-identity-bar.tsx) · [event-registration-card.tsx](../../src/features/events/components/event-registration-card.tsx) · [event-mobile-bar.tsx](../../src/features/events/components/event-mobile-bar.tsx) · [event-organizer-card.tsx](../../src/features/events/components/event-organizer-card.tsx) |
| Purpose | Everything about one event: when/where, description, venue/meeting link, registration and interest, organiser. |
| Roles with access | All authenticated roles (under `/dashboard/events`, [route-access.ts:62](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | Learner (desktop/tablet/mobile, forced dark mode) on "Game Jam: 48 Hours, One Theme". |
| Sections inspected | Hero (back button, status, tags, h1), identity bar, About, Online Venue, registration card, organiser card, fixed mobile CTA bar. |

## 2. Current UI analysis

- **Overall:** A clear two-column event page (content left, registration right) with a strong h1 and h2 sections ("About This Event", "Online Venue", "Organizer"). It breaks at tablet width (hero overlap, fixed bar under the sidebar) and has several redundant or contradictory signals.
- **Layout & hierarchy:** Hero `aspect-[16/9] md:aspect-[4/1]` (event-hero-banner.tsx:28) → identity bar (date · time · location · mode · scope) → `lg` two-column grid. On `<lg` the registration card drops below the content and a fixed bottom bar appears (event-mobile-bar.tsx:20).
- **Typography & spacing:** h1 `text-3xl font-black sm:text-4xl` on the hero; section titles small bold. "11d left" is small orange text (DS-05 family).
- **Navigation:** Back is an icon button calling `router.back()` (event-hero-banner.tsx:46-54) — leaves the app when the page was opened from a shared link (see DS-NOTES "router.back as Back").
- **Component consistency:** Three registration buttons in three styles (bar "Register" black pill, card "Register Now" blue gradient, "I'm Going" outline).
- **Usability:** Join Meeting is prominent; registration deadline progress bar is a nice touch.

## 3. UI/UX issues (Category A)

### EVT-D-01 · Tablet: hero title collides with back button, status pill and tags
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** At `md` the hero becomes `aspect-[4/1]` (event-hero-banner.tsx:28): with the sidebar open (DS-16) the hero is ~490×122px, but the two-line `text-4xl` title plus tags need ~170px. Absolutely positioned content overflows upward.
- **Evidence:** `student-tablet.png`: "Game Jam: 48 Hours, One Theme" drawn over the back button and "Upcoming" pill; tags clipped at the top edge.
- **User impact:** Title unreadable; back button overlapped on tablets.
- **Why this priority:** Overlapping, clipped layout.
- **Suggested improvement:** Use `min-h-[200px]` with flow layout instead of a fixed `4/1` ratio, or keep `16/9` until `lg`.

![Event detail at 768px: hero overlap and bottom bar under sidebar](assets/events-detail/student-tablet.png)

### EVT-D-02 · Tablet: fixed CTA bar spans under the sidebar and covers content
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** The bar is `fixed inset-x-0 bottom-0 … lg:hidden` (event-mobile-bar.tsx:20) — full-width while the sidebar is visible at 768px. Its left half (event title/date) is hidden behind the sidebar; the page has no bottom padding, so the bar covers the Organizer card.
- **Evidence:** `student-tablet.png`: bar shows only "Register"; Organizer title/avatar hidden behind it.
- **User impact:** Organizer info unreachable at the bottom; the bar looks broken.
- **Why this priority:** Content obscured on a common viewport.
- **Suggested improvement:** Show the bar only `<md`, or offset it by the sidebar width (`md:left-[240px]`), and add `pb-20` to the page when the bar is shown.

### EVT-D-03 · Three competing registration CTAs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner |

- **Current problem:** On mobile the user sees "Register" (fixed bar, black), "Register Now" (blue gradient) and "I'm Going · 0" (outline) — two of them do the same thing, and "I'm Going" sounds like registering but only records interest.
- **Evidence:** `student-mobile.png`.
- **User impact:** Unclear which action actually signs you up.
- **Why this priority:** Confusing primary workflow.
- **Suggested improvement:** One primary "Register" (same style everywhere), one secondary "Interested ♡" toggle. Hide the card's Register button when the fixed bar is visible, or vice-versa.

![Event detail at 390px](assets/events-detail/student-mobile.png)

### EVT-D-04 · Contradictory location info
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** The identity bar shows "Location TBA" (fallback when `venue.city` is empty, event-identity-bar.tsx:38) next to an "Online" chip, while the page has an "Online Venue · Google Meet · Join Meeting" section. "Online" (grey) and "Global" (blue) chips use colour without meaning.
- **Evidence:** Desktop screenshot.
- **User impact:** Users wonder whether a physical venue is still to be announced.
- **Why this priority:** Visible inconsistency in key event info.
- **Suggested improvement:** For online events show "Online · Google Meet" instead of a location; label the scope chip ("Open to: everyone").

![Event detail at 1440px](assets/events-detail/student-desktop.png)

### EVT-D-05 · Empty hero is a 280px black slab (white in dark mode)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner; dark mode forced |

- **Current problem:** With no banner/cover the hero still renders at `aspect-[4/1]` with `bg-foreground` (event-hero-banner.tsx:28-41). In dark mode `foreground` is near-white, so it becomes a glaring white slab.
- **Evidence:** Light and dark screenshots.
- **User impact:** A third of the first screen is empty; dark-mode users get a bright flash.
- **Why this priority:** Visual hierarchy problem on every event without artwork.
- **Suggested improvement:** Without an image, render a compact header (title + tags on `bg-card`), or a brand pattern with fixed dark colours.

![Event detail in dark mode: white hero](assets/events-detail/student-desktop-dark.png)

### EVT-D-06 · Redundant status and minor copy issues
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** "Upcoming" appears twice (hero pill and registration card). Organiser subtitle reads "Global Ig" (should be "Global IG"). Tab title is the static "Event Details | μLearn" (page.tsx:5), not the event name.
- **Evidence:** Screenshot; browser `document.title`.
- **User impact:** Noise; tabs/history entries are indistinguishable.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Keep status in one place (registration card); fix casing; `generateMetadata` with the title.

### EVT-D-07 · Meeting link shown before registration
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | 1440×900 · Learner |

- **Current problem:** "Join Meeting" is visible and active for an event two weeks away to a user who has not registered.
- **Evidence:** Desktop screenshot.
- **User impact:** Possibly intended; if registration matters (attendance/karma), this bypasses it.
- **Why this priority:** Product-rule question.
- **Suggested improvement:** Confirm with product; if gated, show "Link available after registering".

### EVT-D-08 · Back uses history instead of a route
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** `router.back()` (event-hero-banner.tsx:49).
- **Evidence:** Code.
- **User impact:** From a shared link, Back leaves μLearn.
- **Why this priority:** Edge-case navigation.
- **Suggested improvement:** `<Link href="/dashboard/events">` with text "Events" (Problem Statements detail does this well).

## 4. Functional bugs (Category B)

No functional bugs found (registration and interest were not exercised).

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Good two-column layout; empty black hero. |
| Tablet 768×1024 | Hero overlap (EVT-D-01), fixed bar under sidebar (EVT-D-02). |
| Mobile 390×844 | Stacks well; fixed bar works; triple CTA (EVT-D-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| EVT-D-A1 | Back button is icon-only but labelled "Go back" — OK; size-9 (36px) | event-hero-banner.tsx:46-54 (DS-09) | Low | 44px on touch. |
| EVT-D-A2 | Fixed bar overlaps content (no bottom padding) | EVT-D-02 | Medium | `pb-20` when bar visible. |
| EVT-D-A3 | "11d left" orange small text | registration card (DS-05) | Low | Use foreground text + orange bar only. |
| EVT-D-A4 | Status pill pulse (`animate-pulse` for Live) without reduced-motion | event-hero-banner.tsx (DS-02) | Low | `motion-safe:`. |

## 7. Redesign recommendations

Not needed; fix the hero and CTA logic.

```text
Tablet/Mobile (no banner image)
┌ ‹ Events                                   Upcoming ┐
│ [gamedev] [game-jam]                                │
│ Game Jam: 48 Hours, One Theme                       │
│ 📅 9–11 Jan 2027 · 6:00 pm  ·  🌐 Online (Google Meet)│
├─────────────────────────────────────────────────────┤
│ About · Venue · Organizer                           │
└─────────────────────────────────────────────────────┘
[ fixed bar (<md only): Game Jam… 9 Jan      [Register] ]
```

## 8. Final page assessment

- **Overall quality:** 3/5 — good structure and headings; tablet layout broken and CTAs redundant.
- **Most important problems:** EVT-D-01, EVT-D-02, EVT-D-03, EVT-D-04.
- **Redesign priority:** Low.
- **Unverified areas:** Offline venue with map dialog; live/ended states; karma-locked registration; registered/"Going" state; tasks and collaborators sections (not present on this event).
