# Mentor Dashboard (`/dashboard/mentor` → redirects to Home) and the mentor journey

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mentor` — server `redirect("/dashboard")` for every visitor ([page.tsx:10-11](../../src/app/(dashboard)/dashboard/mentor/page.tsx)) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mentor/page.tsx) · what the mentor actually gets: [mentor-home.tsx](../../src/features/home/components/mentor-home.tsx) · [mentor-onboarding-form.tsx](../../src/features/mentor/onboarding/components/mentor-onboarding-form.tsx) · [use-onboarding.ts](../../src/features/mentor/onboarding/hooks/use-onboarding.ts) · sidebar locking [app-sidebar.tsx:128-209](../../src/components/dashboard/app-sidebar.tsx), [use-filtered-nav.ts:66-77](../../src/hooks/use-filtered-nav.ts), [nav-config.ts:241-409](../../src/lib/nav-config.ts) · [persona-switcher.tsx](../../src/features/mentor/components/persona-switcher.tsx) · [app-topbar.tsx:105-109](../../src/components/dashboard/app-topbar.tsx) |
| Purpose | Historic "mentor dashboard" URL. Today it only bounces to `/dashboard`, where `MentorHome` shows the mentor's application form, pending/rejected state or the mentor overview. This doc covers the redirect **and the end-to-end mentor journey** (signup → application → approval → workspace); the Home page itself is documented separately. |
| Roles with access | `ROLES.MENTOR` ([route-access.ts:281-283](../../src/lib/auth/route-access.ts)); other roles are redirected by the proxy, mentors by the page itself. |
| Roles tested in browser | Mentor (unverified IG mentor / freelancer, no application submitted) at desktop, tablet, mobile; Learner, Enabler, Company (all redirected). |
| Sections inspected | Redirect behaviour, Home "Apply to Become a Mentor" form, sidebar Mentoring workspace (locked/unlocked items), topbar XP bar and PersonaSwitcher, blocker copy in Sessions / Task Requests / Opportunities dialogs, pending / rejected / deactivated branches (source). |

## 2. Current UI analysis

- **Overall:** There is no mentor dashboard page. The mentor experience is spread across Home (application form / overview), a "Mentoring" sidebar group parked under twelve learner items, and four `/dashboard/mentor/*` pages that each handle the "not approved yet" case differently. An unverified mentor sees a learner dashboard plus a form, with nothing telling them where they are in the process.
- **Layout & hierarchy:** Home for an unapplied mentor is a single centred card ("Apply to Become a Mentor") inside the white page panel. No page heading, no progress or context. The Results JSON shows **0 `h1`** on every viewport.
- **Typography & spacing:** The form card uses standard shadcn sizes. On mobile the form card sits inside the page card, so there are two nested borders and about 16px of wasted inset on each side ([mentor-mobile.png](assets/mentor/mentor-mobile.png)).
- **Navigation:** The mentor workspace ("Mentoring": Sessions, Task Requests, Mentees) is the last group of the scrolling sidebar. At 1440×900 it starts at y≈668px, and the fixed footer (Settings, Take a Tour, Logout) starts at y≈676px, so the workspace is invisible until you scroll a sidebar that has no scrollbar (DS-01). Opportunities has no nav entry at all.
- **Component consistency:** The lock pattern (lock icon, muted text, non-link) is used for two of the four mentor pages. Each blocked page explains the blocker in a different place and with different words (see MENT-06).
- **Usability:** The mentor already said "I'm a mentor" at signup and is then asked to apply again. Neither step mentions admin review until after the second submission.

![Mentor home at 1440px: a second application form, learner nav and XP bar](assets/dashboard-home/mentor-desktop.png)

## 3. UI/UX issues (Category A)

### MENT-01 · The mentor journey asks twice and only reveals the review step at the end
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Mentor (unverified) |

- **Current problem:** At registration the user picks the Mentor role card, answers "Are you a FREELANCER?" and picks "IG Mentor" ([register-role-details.tsx:1014-1045](../../src/features/auth/components/register-role-details.tsx)). Nothing there says the role needs admin approval (the only "review" copy in that file is for companies, `:291`). After signup, Home shows a second form, "Apply to Become a Mentor" (about you ≥50 chars, ≥3 skills, motivation ≥30 chars, availability, LinkedIn, IGs) ([mentor-home.tsx:162-168](../../src/features/home/components/mentor-home.tsx)). The form has no heading context ("Step 2 of 3"), and no line says that an admin reviews the application or how long that takes. The user only learns that after submitting, on the "Application submitted" card (`:257-311`).
- **Evidence:** [dashboard-home/mentor-desktop.png](assets/dashboard-home/mentor-desktop.png), [mentor/mentor-mobile.png](assets/mentor/mentor-mobile.png). `/dashboard/mentor` lands on the same form (Results JSON `url: /dashboard`).
- **User impact:** New mentors think signup failed or that they are being asked to register twice. Some will ignore the form and look for mentor tools in the sidebar, where they find locked rows with no explanation (MENT-04).
- **Why this priority:** Confusing primary workflow for the role's very first task.
- **Suggested improvement:** Add a three-step onboarding stepper ("1 Account created ✓ · 2 Mentor application · 3 Admin review") above the form, with a line like "An admin reviews applications, usually within N days. Until then you can use μLearn as a learner." Mention the same at signup on the Mentor role card. See the §7 redesign.

### MENT-02 · The mentor workspace is hidden below the fold of the sidebar
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 and 768×1024 · Mentor |

- **Current problem:** The sidebar lists twelve learner items, then "Management", then "Mentoring". Measured at 1440×900: "Mentoring" label top = 668px; Sessions 700, Task Requests 744, Mentees 788. The fixed bottom block begins at about 676px, so all three rows sit behind it until you scroll the sidebar, and the sidebar has no visible scrollbar (DS-01). At 768×1024 the active "Mentees" pill is cut in half by the footer divider.
- **Evidence:** [mentor-mentees/mentor-desktop.png](assets/mentor-mentees/mentor-desktop.png) (no Mentoring group visible at all), [mentor-mentees/mentor-tablet.png](assets/mentor-mentees/mentor-tablet.png) (active item clipped), [mentor-sessions/mentor-desktop-sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png) (after scrolling).
- **User impact:** Mentors can't find their own tools, and nothing on screen suggests the sidebar scrolls.
- **Why this priority:** Navigation to the role's primary workspace is hidden.
- **Suggested improvement:** For users with the Mentor role, put the "Mentoring" group first (above the learner items) or show it as a role-switchable workspace (see §7). Always show a scroll affordance in the sidebar (fix DS-01 for `[data-sidebar=content]`).

### MENT-03 · Learner gamification is shown to mentors
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024 · Mentor (also Company) |

- **Current problem:** The topbar shows the learner XP bar ("lvl1 · 0/20") for every role (`GameProgressBar`, [app-topbar.tsx:106-108](../../src/components/dashboard/app-topbar.tsx), hidden only below `md`). The sidebar gives a mentor μJourney, Learning Circle, Leaderboard and μVerse ahead of their own tools.
- **Evidence:** Top right of every mentor screenshot, e.g. [mentor-sessions/mentor-desktop.png](assets/mentor-sessions/mentor-desktop.png). The Company test account shows the same bar ([manage-problem-statements/company-desktop.png](assets/manage-problem-statements/company-desktop.png)).
- **User impact:** The product reads as "you are a level-1 learner". A mentor's useful status (application state, upcoming sessions, pending requests) gets no space. Mentors do earn karma, so learner content is not wrong in itself, but it shouldn't be the first thing they see.
- **Why this priority:** Role-appropriateness and information hierarchy, not a blocker.
- **Suggested improvement:** While the mentor persona is active, replace the XP bar with a status chip ("Application in review" / "Mentor · 2 sessions this week"). Keep learner items in a collapsible "Learning" group below "Mentoring".

### MENT-04 · Locked vs unlocked mentor pages is inconsistent and unexplained
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** Only Sessions and Task Requests are locked (`isMentorFeatureItem`, [nav-config.ts:241-244](../../src/lib/nav-config.ts)). Mentees is a normal link, and Opportunities isn't in the sidebar at all. The locked rows are `<span aria-disabled>` with no `tabindex`, so keyboard users can't reach them. The explanatory tooltip ("Available after mentor approval", [app-sidebar.tsx:163-168](../../src/components/dashboard/app-sidebar.tsx)) is a `SidebarMenuButton` tooltip, which only appears when the sidebar is collapsed: hovering the locked row in the expanded sidebar showed **no tooltip** (`[role=tooltip]` count 0). The URLs stay reachable: Home cards and the mentor profile link straight to `/dashboard/mentor/sessions` and `/task-requests`, where the full page renders (see MENT-SESS-01, MENT-TR-02).
- **Evidence:** Browser probe at 1440×900: `locked focusable: SPAN tabindex=null Sessions | SPAN tabindex=null Task Requests`, tooltip `[]`. [mentor-desktop-sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png): when you are *on* the locked Sessions page, its row is an active blue pill whose text (muted at 70% opacity on brand blue) is unreadable.
- **User impact:** The lock says "not for you" without saying why or what to do. The pages behind it are reachable anyway, and the unlocked ones (Mentees, Opportunities) fail with empty states or toasts (DS-19).
- **Why this priority:** Confusing permission state on the primary workflow, plus controls keyboard users can't reach.
- **Suggested improvement:** Use one rule: every mentor page is either reachable with an in-page locked state or hidden. Recommended: keep the rows as links, show a small "In review" badge instead of a lock, and let each page render the shared locked panel from §7. If rows stay non-links, make them focusable buttons that open a popover with the reason and a link to the application.

### MENT-05 · PersonaSwitcher ("Act as") is hard to understand and changes little that is visible
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor with at least one mentor grant |

- **Current problem:** For mentors with grants, the topbar shows an outline pill (⇄ icon + "Learner" / "Mentor" / a scope name such as an IG), which opens an "Act as" radio menu: Learner, then one row per grant ([persona-switcher.tsx:93-120](../../src/features/mentor/components/persona-switcher.tsx)). Choosing a row POSTs `/mentor/persona/switch/` and toasts "You're now browsing as a learner" or "You're now mentoring as X" (`:72-90`). In the frontend, the active persona is read only by the Profile page ([profile-client.tsx:92-98](../../src/app/(dashboard)/dashboard/profile/profile-client.tsx)) and as the default scope in the New Session dialog ([session-create-dialog.tsx:69](../../src/features/mentor/sessions/components/session-create-dialog.tsx)). The sidebar, Home and XP bar don't change. Below `sm` the label is hidden and the button is a bare ⇄ icon (`:104`). The switcher is hidden entirely for unverified mentors (`if (!hasScopes) return null`, `:44`), so the test account never saw it.
- **Evidence:** Code above. Not visible in the browser for the test account (no grants).
- **User impact:** "Act as Learner" promises a mode change ("browsing as a learner") that the UI doesn't reflect. The word "persona" and the ⇄ icon don't explain that the choice sets which IG, campus or company new sessions are created for.
- **Why this priority:** A misleading control in the global chrome, but limited to approved mentors with grants.
- **Suggested improvement:** Rename it to what it does: a "Mentoring for: [IG name ▾]" scope picker inside the Mentoring workspace (and in the New Session dialog). If a true learner/mentor mode is wanted, make it a workspace switch that changes the sidebar and Home (see §7). Keep the text label visible on mobile, or move it into the account menu.

### MENT-06 · Four different explanations of the same blocker
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** The single fact "your mentor application isn't approved" is worded four ways, and three of them are wrong or jargon:
  - Sidebar tooltip (collapsed only): "Available after mentor approval".
  - New Session dialog: "You need an active mentor grant for an interest group, campus or company to create a session." ("grant" is internal jargon.)
  - Submit Task dialog: "You must be assigned to an Interest Group before submitting tasks. Contact your admin to get assigned." (This sends the user to an admin when the real next step is the application.)
  - New Opportunity dialog: the IG select placeholder "No linked IGs — link one from your profile". (The profile can't do this before approval.)
- **Evidence:** [mentor-sessions/mentor-desktop-new-dialog.png](assets/mentor-sessions/mentor-desktop-new-dialog.png), [mentor-task-requests/mentor-desktop-submit-dialog.png](assets/mentor-task-requests/mentor-desktop-submit-dialog.png), [mentor-opportunities/mentor-desktop-new-dialog.png](assets/mentor-opportunities/mentor-desktop-new-dialog.png).
- **User impact:** Mentors get contradictory next steps and may contact admins unnecessarily.
- **Why this priority:** Inconsistent copy that causes workflow friction.
- **Suggested improvement:** Add one `MentorAccessNotice` component driven by the onboarding state (`not_applied | pending | rejected | approved-without-scope`) with one approved message per state and a single CTA ("Finish your application", "View application", "Choose an IG to mentor"). Use it in every dialog and page.

### MENT-07 · "Do you want to modify your application?" uses a switch as a disclosure
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Mentor (pending) |

- **Current problem:** The pending card reveals the edit form with a `Switch` labelled "Do you want to modify your application? Enable this to edit your submitted details." ([mentor-home.tsx:291-305](../../src/features/home/components/mentor-home.tsx)).
- **Evidence:** Code above.
- **User impact:** A switch means "setting on/off", not "show a form". Turning it off throws away unsaved edits without warning.
- **Why this priority:** Cosmetic or interaction-pattern mismatch.
- **Suggested improvement:** Use an "Edit application" button that opens the form in a sheet, with Cancel and Save.

### MENT-08 · Application page has no heading and two unlabeled inputs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Mentor |

- **Current problem:** The form title is a `CardTitle` (div) ([mentor-onboarding-form.tsx:187-193](../../src/features/mentor/onboarding/components/mentor-onboarding-form.tsx)), so the page has 0 headings (DS-03). The skill tag input ("Type a skill and press Enter…") and the availability `select` have no programmatic label (Results JSON `unlabeled`).
- **Evidence:** Results JSON for `mentor|desktop/tablet/mobile`: `h1: 0`, `headings: []`, `unlabeled: ["input[text] ph=\"Type a skill and press Enter…\"", "select[select-one]"]`.
- **User impact:** Screen-reader users land on an untitled page and can't tell which field the skill input belongs to.
- **Why this priority:** Unlabeled required input in the role's primary form.
- **Suggested improvement:** Render the title as `<h1>` (via `PageHeader`) and connect the visible "Expertise" and "Weekly availability" labels with `htmlFor` / `aria-labelledby`.

## 4. Functional bugs (Category B)

### MENT-B1 · "Update your preferred IGs" links to a route that redirects back to Home
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Be an approved mentor with no IG roles. 2. On Home, the My IGs card says "No IGs linked yet. Update your preferred IGs." 3. Click the link.
- **Expected:** A place to edit preferred IGs (mentor profile edit).
- **Actual:** `href="/dashboard/mentor"` ([my-igs-card.tsx:46-50](../../src/features/home/components/mentor/my-igs-card.tsx)) redirects to `/dashboard`, the page you were already on.

### MENT-B2 · A failed status request shows the "Apply" form and locks the workspace
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Be an approved mentor. 2. Make `GET /mentor/status/` fail with a 5xx or network error.
- **Expected:** An error with Retry. Workspace state unchanged.
- **Actual:** `deriveOnboardingState` returns `not_applied` whenever there is no data, not only on a 400 ([use-onboarding.ts:82-90](../../src/features/mentor/onboarding/hooks/use-onboarding.ts)), so Home shows a blank application form. The sidebar treats any non-`APPROVED` result, errors included, as pending ([use-filtered-nav.ts:76-77](../../src/hooks/use-filtered-nav.ts)) and locks Sessions and Task Requests.

### MENT-B3 · Home fires mentor overview, session and availability requests before an application exists
- **Status:** Confirmed (network) · **Priority:** Low
- **Steps to reproduce:** 1. Log in as the Mentor test account (no application). 2. Open `/dashboard` or `/dashboard/mentor`.
- **Expected:** Only the status request until the mentor is approved.
- **Actual:** `useMentorOverview`, `useMentorSessions("SCHEDULED"/"PENDING")` and `useAvailabilitySlots` run unconditionally ([mentor-home.tsx:112-125](../../src/features/home/components/mentor-home.tsx)) and return 400/403 on every load.

_Backend observations_ (not investigated, not fixed): on `/dashboard/mentor` (→ `/dashboard`): `400 /mentor/status/` (by design this means "no application", see `use-onboarding.ts:82-88`), `400 /mentor/overview/`, `403 /mentor/session/list/?status=SCHEDULED|PENDING`, `403 /mentor/availability/`, `403 /mentor/tasks/ig-dropdown/`, `400 /company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Form centred at about 670px wide in a 1180px panel; the Mentoring sidebar group is hidden behind the footer (MENT-02). |
| Tablet 768×1024 | Full 240px sidebar kept (DS-16); the form fits. The Mentoring group shows only partly ([mentor-tablet.png](assets/mentor/mentor-tablet.png)). |
| Mobile 390×844 | Form card nested in the page card (double border, narrow fields); placeholder text wraps to two lines in textareas; the XP bar is hidden (good). ![Mentor home on mobile](assets/mentor/mentor-mobile.png) |

Recommended: drop the inner card border below `sm`; show the stepper as a compact "Step 2 of 3" line on mobile.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MENT-08 | No h1; skill input and availability select unlabeled | Results JSON | Medium | `PageHeader` h1; associate labels |
| MENT-04 | Locked nav rows are non-focusable spans; reason only in a tooltip that never shows in expanded mode | Browser probe | High | Focusable link/button + visible "In review" badge |
| MENT-04 | Active locked row: muted text on brand-blue pill at 70% opacity | [sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png) | Medium | Don't combine `isActive` with restricted styling |
| MENT-05 | PersonaSwitcher icon-only below `sm` (has `aria-label`, but sighted users get no label) | persona-switcher.tsx:104 | Low | Keep the label or move it into the account menu |
| — | Register "Are you a FREELANCER?" switch has no associated label | register-role-details.tsx:1019-1023 | Medium | `<Label htmlFor>` / `aria-labelledby` |

## 7. Redesign recommendations

**Why:** The mentor role has no home of its own. Onboarding is split across signup and a dashboard form, review is never previewed, the workspace is buried under learner navigation, and every mentor page invents its own blocked state. A small set of changes fixes MENT-01…06 and MENT-MEE/OPP/SESS/TR blocked-state issues together.

### Proposed flow

```text
Signup ─────────────► Application ─────────────► Admin review ─────────────► Workspace
(role: Mentor)        (one form, after signup     (status card on Home,       (Mentoring workspace
 says "Mentors are     OR merged into signup)      pages show locked panel,    first in sidebar,
 reviewed by an                                    notification on decision)   scope picker)
 admin after you
 apply")
```

1. **Signup (Mentor card):** Add a one-line note: "Mentor accounts are reviewed. After signup you'll fill a short application (5 min)." Ideally move the application fields into the signup wizard as the last mentor step, so there is one form. If they stay separate, keep the stepper so the second form reads as step 2.
2. **Home while not approved:** One onboarding page with a stepper, the form (or the submitted summary) and a "Meanwhile" panel that links to learner features.
3. **Mentor pages while not approved:** Every `/dashboard/mentor/*` page renders the same locked panel in place of its content (no active CTAs, no data requests). The sidebar rows stay links with an "In review" badge.
4. **Approved:** The sidebar shows "Mentoring" first. The XP bar is replaced by a mentor status chip. The PersonaSwitcher becomes a "Mentoring for" scope picker in the workspace header.

### Wireframe: Home, application in review (desktop)

```text
┌ topbar ─────────────────────────────────────────────── [● Application in review] (🔔) (UA) ┐
├ sidebar ──────────────┬───────────────────────────────────────────────────────────────────┤
│ MENTORING             │  Become a μLearn mentor                                       (h1)│
│  ◷ Sessions   In review│  ①──────────②──────────③                                          │
│  ◷ Task requests  …   │  Account     Application   Admin review                            │
│  ◷ Mentees        …   │  created ✓   submitted ✓   in progress · usually 3–5 days          │
│  ◷ Opportunities  …   │ ┌───────────────────────────────────────────────────────────────┐ │
│ LEARNING        ▾     │ │ What happens next                                             │ │
│  Home · Profile ·     │ │ An admin reviews your expertise and preferred IGs. We'll       │ │
│  μJourney · Events…   │ │ notify you here and by email. Mentor tools unlock on approval. │ │
│                       │ │ [View / edit application]                                     │ │
│                       │ └───────────────────────────────────────────────────────────────┘ │
│                       │ ┌ Meanwhile ────────────────┐ ┌ What you'll be able to do ───────┐ │
│                       │ │ Explore IGs · Events ·    │ │ Run sessions · Review task        │ │
│                       │ │ Learning circles          │ │ requests · Track mentees          │ │
│                       │ └───────────────────────────┘ └──────────────────────────────────┘ │
└───────────────────────┴───────────────────────────────────────────────────────────────────┘
```

### Wireframe: shared locked panel on any mentor page (mobile)

```text
┌──────────────────────────────┐
│ ☰ μLearn          (🔔)  (UA) │
├──────────────────────────────┤
│ Sessions                 (h1)│
│ Run online/offline sessions  │
│ for your interest groups.    │
│ ┌──────────────────────────┐ │
│ │ 🔒 Available after your   │ │
│ │ mentor application is     │ │
│ │ approved.                 │ │
│ │ Status: In review (day 2) │ │
│ │ [View application]        │ │
│ └──────────────────────────┘ │
│ Preview (disabled, greyed):  │
│ Upcoming | All | Requests    │
└──────────────────────────────┘
```

### Components

- `MentorAccessGate` (new, in `src/features/mentor/components`): reads `deriveOnboardingState` + scopes, and renders children or the locked panel. It also turns off the page's queries (`enabled: isApproved`), which removes the 403/toast noise on Mentees, Opportunities, Sessions and Task Requests.
- `MentorAccessNotice`: the one-message-per-state copy from MENT-06, reused in dialogs.
- `PageHeader` for the h1 on all mentor pages (DS-03).
- An `OnboardingStepper` built from existing tokens (no new dependency).
- Sidebar: put the role workspace group first when it exists (change `NAV_GROUPS` order per role in `groupManagementItems`), and replace the lock styling with a badge.

**How it fixes the issues:** MENT-01 (review previewed, one journey), MENT-02/03 (workspace first, learner chrome demoted), MENT-04/06 (one gate, one message), MENT-05 (scope picker that says what it does), and the blocked-state issues on the four mentor sub-pages.

## 8. Final page assessment

- **Overall quality:** 2/5. The redirect itself works, but the mentor journey it stands for has no structure: hidden workspace, a second form, inconsistent locks.
- **Most important problems:** MENT-01, MENT-02, MENT-04, MENT-06.
- **Redesign priority:** High (onboarding → approval → workspace flow).
- **Unverified areas:** Pending, rejected, deactivated and approved states (the test account never submitted the application, and submitting is not allowed in this audit). PersonaSwitcher (hidden without grants). Register-page copy was read in source only.
