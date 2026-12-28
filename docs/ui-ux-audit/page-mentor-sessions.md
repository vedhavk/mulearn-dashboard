# Mentor › Sessions

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mentor/sessions` (supports `?tab=upcoming|all|requests|pending`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mentor/sessions/page.tsx) · [sessions-page.tsx](../../src/features/mentor/sessions/components/sessions-page.tsx) · [session-create-dialog.tsx](../../src/features/mentor/sessions/components/session-create-dialog.tsx) · [incoming-requests-list.tsx](../../src/features/mentor/sessions/components/incoming-requests-list.tsx) · dialogs (edit sheet, participants, approve, karma) in the same folder |
| Purpose | Mentor's session workspace: upcoming and all sessions, incoming student session requests, create/edit/complete/delete. Associate-management users also get a "Pending" approval tab and karma/status controls. |
| Roles with access | `ROLES.MENTOR` (prefix rule). The sidebar row is **locked** for mentors whose application isn't `APPROVED` ([nav-config.ts:382-390](../../src/lib/nav-config.ts), [app-sidebar.tsx:176-185](../../src/components/dashboard/app-sidebar.tsx)), but the page itself has no gate. |
| Roles tested in browser | Mentor (unverified) at desktop, tablet, mobile; other roles redirected. |
| Sections inspected | Header, New Session dialog (opened, not submitted), tabs, empty state, sidebar locked row, row actions (source). |

## 2. Current UI analysis

- **Overall:** The sidebar says "locked", but the page is fully interactive: a primary "New Session" button, three tabs and a cheerful "Nothing here. Yet." illustration. The only sign of the lock is a muted line inside the New Session dialog.
- **Layout & hierarchy:** h1 "Sessions" + CTA → tabs (Upcoming · All Sessions · Student Requests) → content. No description.
- **Typography & spacing:** Matches the sibling pages. Status chips use raw Tailwind palette tints (emerald/amber/blue/stone/rose, [sessions-page.tsx:55-66](../../src/features/mentor/sessions/components/sessions-page.tsx), DS-08).
- **Navigation:** Deep-linkable tab (`?tab=`) is good (Home's "Session requests" card uses `?tab=requests`), but tab changes don't update the URL.
- **Component consistency:** `StateDisplay` default `no-results` copy (generic "keep exploring" text) for an empty workspace; legacy shared `Table` with up to eight icon buttons per row.
- **Usability:** Errors are invisible (DS-19). Row actions are icon-only with tooltips.

![Sessions at 1440px: locked in sidebar, open on the page](assets/mentor-sessions/mentor-desktop.png)

## 3. UI/UX issues (Category A)

### MENT-SESS-01 · Locked in the sidebar, fully open on the page
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Mentor (unverified) |

- **Current problem:** The nav row is a lock icon and a non-link, but the URL renders the whole workspace, and it is linked from Home (`upcoming-sessions-card.tsx:54`, `session-requests-card.tsx:47`) and from the mentor profile (`sessions-tab.tsx:52-103`, `mentor-profile-sidebar.tsx:42`). The page never checks approval and the "New Session" CTA is always enabled ([sessions-page.tsx:485-491](../../src/features/mentor/sessions/components/sessions-page.tsx)).
- **Evidence:** [mentor-desktop.png](assets/mentor-sessions/mentor-desktop.png); after scrolling the sidebar, the active-but-locked row is unreadable ([mentor-desktop-sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png)).
- **User impact:** The mentor gets mixed messages ("locked" vs a working CTA) and can try to create sessions that can't be saved.
- **Why this priority:** Confusing permission state on the primary mentor workflow.
- **Suggested improvement:** Wrap the page in the shared `MentorAccessGate` ([page-mentor.md §7](page-mentor.md#7-redesign-recommendations)). While unapproved, show the locked panel with the application status, and keep tabs and CTA hidden or disabled.

### MENT-SESS-02 · 403 shown as "Nothing here. Yet. Curiosity doesn't always find answers…"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** `useSessions` and `usePendingSessions` are read for `data`/`isLoading` only ([sessions-page.tsx:251-264](../../src/features/mentor/sessions/components/sessions-page.tsx)). Both list calls return 403, and the table renders the default `no-results` `StateDisplay` (`:179`) with learner-exploration copy (DS-19).
- **Evidence:** Results JSON `fails: 403 /mentor/session/list/?pageIndex=1…, 403 …status=SCHEDULED…`, screenshot above.
- **User impact:** Wrong message and wrong tone. A mentor workspace that says "keep exploring" reads as broken or unserious.
- **Why this priority:** Misleading state that doesn't block anything.
- **Suggested improvement:** Distinguish locked (403) → gate, error → `QueryErrorState` + Retry, and empty → "No upcoming sessions. Schedule one for your IG. [New session]".

### MENT-SESS-03 · New Session dialog: blocker is a muted note, "Create Session" stays enabled, jargon "mentor grant"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** In place of the scope picker, the dialog shows a dashed grey box: "You need an active mentor grant for an interest group, campus or company to create a session." ([session-create-dialog.tsx:283](../../src/features/mentor/sessions/components/session-create-dialog.tsx)). The rest of the form (dates, mode, link, repeat) is editable, and "Create Session" is enabled.
- **Evidence:** [mentor-desktop-new-dialog.png](assets/mentor-sessions/mentor-desktop-new-dialog.png).
- **User impact:** The mentor can fill everything in and only fail on submit. "Grant" means nothing to them (see MENT-06 for the four inconsistent versions of this message).
- **Why this priority:** Workflow friction with unclear copy.
- **Suggested improvement:** Don't open the form when there is no scope. Show `MentorAccessNotice` ("Sessions unlock when your mentor application is approved" / "Pick an IG you mentor") with a link. If the form opens, disable submit and style the note as a warning, not placeholder grey.

### MENT-SESS-04 · Icon-only row actions without accessible names
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Mentor / Associate |

- **Current problem:** Copy Session ID, Edit, Participants, Mark Complete, Delete and Award Karma are `size="icon"` buttons with **no `aria-label`**. The name lives only in a Radix tooltip ([sessions-page.tsx:136-227](../../src/features/mentor/sessions/components/sessions-page.tsx); only "Join meeting" and "View location on map" have labels, `:105`, `:124`). Disabled buttons (Copy when not scheduled, Edit when terminal) also get no tooltip, because disabled elements don't fire hover.
- **Evidence:** Code above.
- **User impact:** Screen-reader users hear "button" × 6 per row. Keyboard and touch users can't find out what a disabled icon would do.
- **Why this priority:** Critical a11y: unnamed controls on the main table.
- **Suggested improvement:** Use the shared `RowActionButton` (as Mentor Verification does) with `aria-label="{action} {session title}"`. Collapse rarely used actions (Copy ID, Delete, Karma) into a "⋯" menu, leaving Join + Edit + Complete visible.

### MENT-SESS-05 · "Copy Session ID" as the way to invite learners
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Mentor |

- **Current problem:** The only sharing affordance copies the raw session UUID ([sessions-page.tsx:142-149](../../src/features/mentor/sessions/components/sessions-page.tsx)), which learners must paste into a "Join session" dialog.
- **Evidence:** Code above.
- **User impact:** An awkward invite flow and an internal identifier exposed as UX.
- **Why this priority:** Workflow polish.
- **Suggested improvement:** "Copy invite link" (`/dashboard/sessions/{id}`) that opens the join flow directly.

### MENT-SESS-06 · Vocabulary drift: student / learner / mentee
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor |

- **Current problem:** The tab is "Student Requests", the sibling page is "Mentees", and the rest of the product says "learners".
- **Evidence:** Tab strip in [mentor-desktop.png](assets/mentor-sessions/mentor-desktop.png).
- **User impact:** Minor confusion about who is who.
- **Why this priority:** Copy consistency.
- **Suggested improvement:** Use "Learner requests" (or "Mentee requests") everywhere.

## 4. Functional bugs (Category B)

No functional bugs confirmed (the populated list and mutations couldn't be exercised: no data, no submits allowed).

- _Needs further verification:_ tabs are uncontrolled (`defaultValue={defaultTab}`, [sessions-page.tsx:295](../../src/features/mentor/sessions/components/sessions-page.tsx)), so client-side navigation to `?tab=requests` from inside the page won't switch tabs.

_Backend observations_ (not investigated, not fixed): `403 /mentor/session/list/?pageIndex=1&perPage=10&sortBy=-created_at`, `403 …&status=SCHEDULED…`, `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`, `400 /company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Layout fine; the locked sidebar row is below the fold (MENT-02). |
| Tablet 768×1024 | Fits; full sidebar kept (DS-16). ![Sessions at 768px](assets/mentor-sessions/mentor-tablet.png) |
| Mobile 390×844 | Header and CTA fit; tabs fit at 390px ("Student Requests" is the widest). A populated table with up to 8 icon actions will need a card layout (DS-14). ![Sessions at 390px](assets/mentor-sessions/mentor-mobile.png) |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MENT-SESS-04 | 6 icon buttons with no accessible name | sessions-page.tsx:136-227 | High | `aria-label` / `RowActionButton` |
| MENT-SESS-A1 | Disabled icon buttons give no reason | sessions-page.tsx:150,165 | Medium | Keep focusable with `aria-disabled` + tooltip text |
| MENT-SESS-A2 | Locked nav row unreadable when active (muted text on blue, 70% opacity) | [sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png) | Medium | See MENT-04 |
| MENT-SESS-A3 | Status chips are raw palette tints, contrast not tokenised (DS-05/DS-08) | sessions-page.tsx:55-66 | Low | Status tokens |

## 7. Redesign recommendations

Use the shared gate and locked panel from [page-mentor.md §7](page-mentor.md#7-redesign-recommendations). For approved mentors, a session list that leads with time:

```text
Desktop (approved)
┌──────────────────────────────────────────────────────────────────────────────┐
│ Sessions                       Mentoring for: [Web Dev IG ▾]  [+ New session]│
│ Upcoming 3 | Learner requests 2 | All                                         │
│ ┌ Today ───────────────────────────────────────────────────────────────────┐ │
│ │ 18:00  Intro to React hooks · Online · 12 joined   [Join] [Edit] ⋯        │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
│ ┌ Fri 3 Jan ───────────────────────────────────────────────────────────────┐ │
│ │ 16:00  Portfolio review · Offline (Kochi) · 4 joined  [Map] [Edit] ⋯      │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

The "Mentoring for" picker replaces the topbar PersonaSwitcher (MENT-05) and fills the dialog's scope field.

## 8. Final page assessment

- **Overall quality:** 2/5. A capable feature undermined by an ungated page, invisible errors and unnamed actions.
- **Most important problems:** MENT-SESS-01, MENT-SESS-04, MENT-SESS-03.
- **Redesign priority:** Medium.
- **Unverified areas:** Populated table, edit sheet, participants/approve/karma dialogs, the Student Requests list and the Associate "Pending" tab (no data; Associate role not tested).
