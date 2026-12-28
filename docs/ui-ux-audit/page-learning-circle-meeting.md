# Learning Circle Meeting

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/learning-circle/[id]/meeting/[meet_id]` (tested with "Intro to Git" in "Test Learning Circle") |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/learning-circle/[id]/meeting/[meet_id]/page.tsx) · [meeting-detail-view.tsx](../../src/features/learning-circle/components/meeting-detail-view.tsx) (890 lines) · [join-meeting-modal.tsx](../../src/features/learning-circle/components/join-meeting-modal.tsx) · [meeting-report-form.tsx](../../src/features/learning-circle/components/meeting-report-form.tsx) · [attendee-report-view.tsx](../../src/features/learning-circle/components/attendee-report-view.tsx) |
| Purpose | One meeting: status, date/time/location, RSVP / join with code, attendee list, reports. |
| Roles with access | Any signed-in user. |
| Roles tested in browser | Learner as non-member (desktop, tablet, mobile). |
| Sections inspected | Back link, non-member banner, meeting card (eyebrow, status, title, description, date, time, location, attendee count), Attendees section. |

## 2. Current UI analysis

- **Overall:** Well structured info card, but it claims "Live Now" for a meeting that ended four days earlier, and the non-member banner is grey, comes before the page title and sends users back to where Join lives instead of offering Join.
- **Layout & hierarchy:** "← Back to Circle" pill → grey banner (`h3` "You're not a member of this circle" + "Go to Circle") → card: "Meeting — AI ●" + "Live Now" badge → `h1` "Intro to Git" → description → 4-column meta (Date, Time + "1h 30m • Live now", Location, Attendees) → Attendees `h3` "(0 joined)" + empty box.
- **Typography & spacing:** Arbitrary sizes (`text-[22px]/[28px]`, `[15px]`, `[16px]`).
- **Navigation:** Two buttons to the same circle ("Back to Circle", "Go to Circle").
- **Component consistency:** Status config is local to this file; meeting cards on the circle page use a different (colour-bar) status language.
- **Usability:** Status text is the most important thing on a meeting page and it is wrong.

## 3. UI/UX issues (Category A)

### LC-MEET-01 · Non-member banner looks disabled, precedes the title and doesn't offer Join
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Grey bordered box with `h3` placed before the page `h1` ([meeting-detail-view.tsx:390-420](../../src/features/learning-circle/components/meeting-detail-view.tsx)); CTA "Go to Circle" duplicates "Back to Circle".
- **Evidence:** Automated heading order: `H3 You're not a member…` → `H1 Intro to Git`; screenshots.
- **User impact:** Looks like a greyed-out section; the user needs an extra page to join.
- **Why this priority:** Workflow friction and heading order.
- **Suggested improvement:** Info `Alert` (blue/neutral) *below* the meeting header: "Join Test Learning Circle to RSVP" + "Request to join" button (same mutation as circle page); drop "Go to Circle".

![Meeting as non-member](assets/learning-circle-meeting/student-desktop.png)

### LC-MEET-02 · Attendee count shown twice; empty attendee box for non-members
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** "Attendees · 0 Joined" in the meta grid and "Attendees (0 joined)" as the next section header with a large empty box.
- **Evidence:** Screenshot.
- **User impact:** Redundant.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Keep the count in the meta row only; show the list section only when there are attendees (or show "Attendees appear after check-in").

### LC-MEET-03 · Mobile meta stacks into a 330px column of label/value pairs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Learner |

- **Current problem:** The 4-column meta becomes four stacked blocks with ~30px gaps.
- **Evidence:** Mobile screenshot.
- **User impact:** Long scroll for four facts.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** 2×2 grid on mobile, or one line each with icon + value ("📅 Dec 24, 2026 · 7:13–8:43 PM").

![Meeting at 390px](assets/learning-circle-meeting/student-mobile.png)

### LC-MEET-04 · Two different status languages for meetings
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Detail page: text badges ("Live Now", "Ended", "Recurring", …; `STATUS_CONFIG`, lines 60-96). Circle page cards: unlabeled colour bars + pulsing dot ([meeting-card.tsx:40-57](../../src/features/learning-circle/components/meeting-card.tsx)).
- **Evidence:** Compare with [circle detail](assets/learning-circle-detail/student-desktop.png).
- **User impact:** Users must learn two encodings.
- **Why this priority:** Visible inconsistency between parent and child pages.
- **Suggested improvement:** Extract `getStatus` + badge into a shared `MeetingStatusBadge` used by both.

## 4. Functional bugs (Category B)

### LC-MEET-B1 · Meeting shows "Live Now" four days after it ended
- **Status:** Confirmed (1440×900, 768×1024, 390×844 · Learner) · **Priority:** High
- **Steps to reproduce:** 1. Open the "Intro to Git" meeting (scheduled Dec 24, 2026, 7:13–8:43 PM) on Dec 28, 2026.
- **Expected:** "Ended".
- **Actual:** Badge "Live Now", subtitle "1h 30m • Live now", green dot; the description even reads "Past session 2". `getStatus` trusts `is_started` and otherwise treats any past start time as live; it never compares the computed end time (`getEndTime`, lines 115-122) with now ([meeting-detail-view.tsx:124-155](../../src/features/learning-circle/components/meeting-detail-view.tsx)). The circle page's cards show the same "live" state.
- Screenshot: [desktop](assets/learning-circle-meeting/student-desktop.png).

_Backend observations_ (not investigated, not fixed): `is_ended` appears to stay false after the scheduled end; `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine layout; wrong status. |
| Tablet 768×1024 | DS-16; meta grid wraps to 2 columns. |
| Mobile 390×844 | Banner CTA becomes full width (good); meta stacked (LC-MEET-03). |

Screenshots: [desktop](assets/learning-circle-meeting/student-desktop.png) · [tablet](assets/learning-circle-meeting/student-tablet.png) · [mobile](assets/learning-circle-meeting/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LC-MEET-A1 | `h3` banner heading before the `h1` | Automated headings | Medium | Move banner after header / use non-heading text |
| LC-MEET-A2 | "Live Now" green text on green tint | Screenshot; DS-05 | Low | Token fix |
| LC-MEET-A3 | Green dot next to "Meeting — AI" conveys status by colour only | Screenshot | Low | Remove (badge already states it) |

## 7. Redesign recommendations

None needed beyond fixing status logic, the non-member banner and the shared status badge.

## 8. Final page assessment

- **Overall quality:** 3/5 — clear structure, but the core status is wrong.
- **Most important problems:** LC-MEET-B1, LC-MEET-01, LC-MEET-04.
- **Redesign priority:** Low.
- **Unverified areas:** Member views (RSVP, join-with-code modal, report form, attendee report) not seen; would require joining the circle.
