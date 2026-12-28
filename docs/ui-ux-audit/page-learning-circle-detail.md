# Learning Circle Detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/learning-circle/[id]` (tested with "Test Learning Circle", where the Learner is not a member) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/learning-circle/[id]/page.tsx) · [circle-detail.tsx](../../src/features/learning-circle/components/circle-detail.tsx) · [meeting-card.tsx](../../src/features/learning-circle/components/meeting-card.tsx) · [member-list.tsx](../../src/features/learning-circle/components/member-list.tsx) · [invite-section.tsx](../../src/features/learning-circle/components/invite-section.tsx) |
| Purpose | One circle: description, lead, metrics, meetings (with RSVP), members, and for leads: invitations, scheduling, transfer, delete. |
| Roles with access | Any signed-in user (prefix `/dashboard/learning-circle`). |
| Roles tested in browser | Learner as non-member (desktop, tablet, mobile). Lead/member views reviewed in source only. |
| Sections inspected | Back link, top bar (IG + "Active"), Join Circle, college, title, description, Circle lead, Metrics, Meetings list, Members card. |

## 2. Current UI analysis

- **Overall:** Clean two-column layout, but the reading order is inverted (a label, a status badge and the Join button come before the circle's name), the "Active" badge is hard-coded, and the meeting cards rely on unexplained colour bars and letters.
- **Layout & hierarchy:** "‹ Back" → main card: "Learning Circle — AI" + "Active" → Join Circle → college → `h1` title → description → Circle lead / Metrics rows → "Meetings" underlined tab → meeting cards; right column: `h3` Members.
- **Typography & spacing:** Arbitrary sizes (`text-[28px]`, `text-[15px]`, `text-[13px]`, `text-[12px]`, `text-[10px]`) rather than the type scale (DS-03/DS-04).
- **Navigation:** Back is a real `<Link>` to `/dashboard/learning-circle` but labelled only "Back"; meeting titles link to meeting pages.
- **Component consistency:** A single fake tab ("Meetings" with red underline); status badge styled like an outline button.
- **Usability:** For non-members the only action is "Join Circle" (one click, no explanation of whether approval is needed).

## 3. UI/UX issues (Category A)

### LC-D-01 · Inverted hierarchy: label, badge and Join button above the circle's name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Order is "Learning Circle — AI" / "Active" → Join Circle → college → `h1` ([circle-detail.tsx:150-220](../../src/features/learning-circle/components/circle-detail.tsx)).
- **Evidence:** Screenshots.
- **User impact:** Users act before knowing what they join; the eye lands on a generic label first.
- **Why this priority:** Visual hierarchy of the primary content.
- **Suggested improvement:** Header: IG chip · college → `h1` title → description → meta row (lead, members, karma) → primary action ("Join circle") on the right (desktop) / full-width below (mobile).

![Circle detail desktop](assets/learning-circle-detail/student-desktop.png)

### LC-D-02 · "Active" badge is hard-coded and looks like a button
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · any |

- **Current problem:** `<span …border…>Active</span>` is static text (lines 157-162) — every circle, including inactive ones, says "Active". Its bordered style matches the outline buttons.
- **Evidence:** Source; screenshot shows the outlined "Active" next to the IG label.
- **User impact:** False status; looks clickable.
- **Why this priority:** Misleading information.
- **Suggested improvement:** Derive from data (e.g. last meeting within 30 days) or remove; use a `Badge` style, not a bordered button look.

### LC-D-03 · Circle lead listed, but Members says "No members yet"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** "Circle Lead: SJCstudent" while the Members card shows "No members yet — Members will appear here once they join"; the list card also says "0 members".
- **Evidence:** Screenshots. Lead comes from `members.owner || created_by` (lines 124-127), member list from a different field.
- **User impact:** Contradictory; a circle with a lead looks abandoned.
- **Why this priority:** Visible data inconsistency.
- **Suggested improvement:** Always include the lead in Members (with a "Lead" badge) and count them.

### LC-D-04 · Meeting cards: colour-only status, meaningless letter avatars, date without time
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Status is a 40×6px colour bar plus a pulsing dot ([meeting-card.tsx:40-57](../../src/features/learning-circle/components/meeting-card.tsx)); the purple circle shows the first letter of the *location* ("S" for Seminar Hall, "O" …, line 74); date "24 Dec - 2026" (line 77) with no time; the title link is only 19px tall.
- **Evidence:** Screenshots; automated `small`: "Intro to Git 72x19", "Intro to Python 100x19". Both meetings show the green "live" bar and pulsing dot although they took place on 23–24 Dec (see LC-MEET-B1).
- **User impact:** Users can't tell upcoming/live/ended without colour; no time to plan; tiny tap target.
- **Why this priority:** Readability + colour-only meaning.
- **Suggested improvement:** Text status badge ("Ended", "Live", "Sat 28 Dec · 7:00 pm"), location with a pin icon instead of a letter, whole card as a link.

### LC-D-05 · Metrics row repeats the category and shows empty numbers
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Metrics chips "#0 Rank", "0 Karma", "AI" (the IG again; already in "Learning Circle — AI").
- **Evidence:** Screenshot.
- **User impact:** Noise; "#0 Rank" is meaningless.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Show "Unranked" or hide when 0; drop the IG chip here.

### LC-D-06 · Single fake tab, generic "Back"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** "Meetings" with a red underline as if one of several tabs (lines 280-300); back link reads only "Back" (140-147) while siblings say "Back to Circles"/"Back to Circle".
- **Evidence:** Screenshots.
- **User impact:** Suggests missing tabs; ambiguous navigation.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Plain `h2` "Meetings"; "← Learning Circles".

### LC-D-07 · Join gives no explanation of approval
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · non-member |

- **Current problem:** "Join Circle" calls `joinCircle.mutate` (line 100); afterwards the button may turn into a "Requested" pill (pending approval) — but before clicking nothing says the lead must approve.
- **Evidence:** Source 164-195.
- **User impact:** Users think they joined and then can't RSVP.
- **Why this priority:** Workflow clarity.
- **Suggested improvement:** Label "Request to join" when approval is required, with helper text "The circle lead will approve your request"; success toast with what happens next.

## 4. Functional bugs (Category B)

### LC-D-B1 · Infinite spinner when the circle can't be loaded
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open `/dashboard/learning-circle/<non-existent id>` (or have the request fail).
- **Expected:** Not-found / error state with a way back.
- **Actual:** `if (isLoading || !circle)` renders a spinner (lines 115-121), so a failed or empty response spins forever.

### LC-D-B2 · Status badge always "Active"
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** Open any circle.
- **Expected:** Real status.
- **Actual:** Hard-coded "Active" (lines 157-162). (UI side in LC-D-02.)

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Two columns; Members card is a large grey empty box. |
| Tablet 768×1024 | DS-16; single column; Members below meetings. |
| Mobile 390×844 | Stacks cleanly; Circle lead / Metrics labels above values; Join button small (36px) and left-aligned. |

Screenshots: [desktop](assets/learning-circle-detail/student-desktop.png) · [tablet](assets/learning-circle-detail/student-tablet.png) · [mobile](assets/learning-circle-detail/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LC-D-A1 | Meeting status conveyed by colour bar/dot only | [meeting-card.tsx:40-57](../../src/features/learning-circle/components/meeting-card.tsx) | Medium | Text badge |
| LC-D-A2 | Meeting title links 19px tall | Automated `small` | Medium | Whole-card link, ≥ 44px |
| LC-D-A3 | Pulsing dot animation without reduced-motion guard | Source 51-56 | Low | `motion-safe:animate-ping` (DS-02) |
| LC-D-A4 | "Members" is an `h3` with no `h2`; 10px avatar letters | Automated headings; source 73 | Low | Heading order; DS-04 |
| LC-D-A5 | Join button uses brand blue (white text 3.88:1) | DS-18 | Medium | Token fix |

## 7. Redesign recommendations

Light restructure rather than a redesign:

```text
┌────────────────────────────────────────────┬──────────────────┐
│ ← Learning Circles                         │ Members (1)      │
│ [AI] · St. Joseph's College                │ ● SJCstudent Lead│
│ Test Learning Circle (h1)  [Request to join]│                  │
│ Circle for campus score testing            │ Invite (leads)   │
│ Lead SJCstudent · 1 member · 0 karma       │                  │
│ Meetings (h2)                              │                  │
│ ┌ Intro to Git · Ended · 24 Dec 7:13 pm ┐  │                  │
│ │ Seminar Hall · 0 attended          ›  │  │                  │
│ └───────────────────────────────────────┘  │                  │
└────────────────────────────────────────────┴──────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3/5 — tidy, but misleading statuses and inverted order.
- **Most important problems:** LC-D-01, LC-D-03, LC-D-04, LC-D-02, LC-D-B1.
- **Redesign priority:** Low.
- **Unverified areas:** Member and lead views (invite manager, schedule meeting, transfer, delete, RSVP) were not seen — the Learner isn't a member and joining would change data.
