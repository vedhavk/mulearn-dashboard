# Learning Circles

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/learning-circle` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/learning-circle/page.tsx) · [learning-circle-header.tsx](../../src/app/(dashboard)/dashboard/learning-circle/learning-circle-header.tsx) · [circle-list.tsx](../../src/features/learning-circle/components/circle-list.tsx) · [circle-card.tsx](../../src/features/learning-circle/components/circle-card.tsx) · [create-circle-modal.tsx](../../src/features/learning-circle/components/create-circle-modal.tsx) · [circle.schema.ts:150-175](../../src/features/learning-circle/schemas/circle.schema.ts) |
| Purpose | Browse, join and create peer learning circles; entry to invitations. |
| Roles with access | Any signed-in user ([route-access.ts:55](../../src/lib/auth/route-access.ts)). In the sidebar for Learner/Mentor/Enabler, not for Company (still reachable). Creating requires a college on the profile. |
| Roles tested in browser | Learner (desktop/tablet/mobile); Mentor, Enabler, Company (desktop). Opened (not submitted) the Create Circle dialog at desktop and mobile; opened the circle filter; keyboard Tab trace. The one-click Join "+" was **not** pressed (it joins immediately). |
| Sections inspected | PageHeader + actions, search, All/My Circles filter, circle cards, pagination, Create dialog, no-college state. |

## 2. Current UI analysis

- **Overall:** Uses the shared `PageHeader` and real links for cards, but the cards are the most decorated in the app (category-coloured gradients, watermark icon, two blurred blobs, coloured underline bar, coloured member count) while their information is thin and partly duplicated. The Join action is a bare "+" that joins on one click.
- **Layout & hierarchy:** `h1` + description, actions right (Invites (n), Create Circle) → search (max-w-md) + filter select → 3/2/1-column card grid → "Showing 1 to 12 out of 21 entries" + Previous / Page 1 of 2 / Next.
- **Typography & spacing:** Card titles are `h4` 18px extrabold; org chip and category pill 11px (DS-04); inline `fontFamily: var(--font-inter)` on each card ([circle-card.tsx:273-276](../../src/features/learning-circle/components/circle-card.tsx)) makes them a different typeface from the page.
- **Navigation:** Cards are `<Link>`s (good); the Join button is nested inside the link.
- **Component consistency:** Page filter uses Radix `Select`; the Create dialog uses native `<select>`s; IG-scoped list uses pill filters (IG-LC-02).
- **Usability:** Users without a college (all unverified Mentors/Enablers/Companies in this test) lose both Create and Invites and get one orange sentence.

## 3. UI/UX issues (Category A)

### LC-01 · One-click "+" joins a circle: unlabelled per circle, no confirmation, nested in the card link
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** A 32px "+" button calls `joinCircle.mutate` immediately ([circle-card.tsx:259-263, 311-332](../../src/features/learning-circle/components/circle-card.tsx)). Every button has the same name "Join circle". It sits inside the card `<Link>` (266), so a `<button>` is nested in an `<a>`.
- **Evidence:** Browser: four buttons all named "Join circle"; Tab order alternates link → "Join circle" → link. A "+" icon reads as "add/bookmark", not "join".
- **User impact:** Accidental joins (or join requests) from the list; screen-reader users can't tell which circle a button joins; nested interactive content is invalid and unreliable across AT.
- **Why this priority:** Mutating action that is ambiguous and not reliably operable with AT.
- **Suggested improvement:** Text button "Join" (or "Request to join") placed outside the link (card as a `div` with a stretched title link), `aria-label="Join {circle.title}"`, toast with Undo, and show "Joined ✓" state on cards the user belongs to.

![Learning Circles desktop](assets/learning-circle/student-desktop.png)

### LC-02 · Users without a college get a non-actionable orange sentence instead of Create/Invites
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor, Enabler, Company |

- **Current problem:** `if (!hasUserOrg) return <div className="text-sm text-warning">Please link a college to your profile to create learning circles</div>` ([learning-circle-header.tsx:57-63](../../src/app/(dashboard)/dashboard/learning-circle/learning-circle-header.tsx)). It also removes the "Invites (n)" link, which has nothing to do with colleges.
- **Evidence:** Mentor and Company desktop screenshots: orange text top-right, no buttons. For a Company account "link a college" doesn't apply at all.
- **User impact:** Mentors can't see invitations sent to them; nobody is told *where* to link a college; companies get irrelevant advice.
- **Why this priority:** Blocks the create/invite tasks without a path forward.
- **Suggested improvement:** Always render "Invites (n)". Render "Create Circle" disabled with a tooltip/popover: "Add your college in Profile → Edit profile to create circles" + link. Hide Create for Company role.

![Mentor: no Create or Invites, orange hint](assets/learning-circle/mentor-desktop.png)

### LC-03 · Card footer: duplicated "0 members · No members", org names cut mid-word, colour-coded counts
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Learner |

- **Current problem:** For empty circles the footer shows "0 members" *and* the avatar slot's "No members" ([circle-card.tsx:170-182, 356-362](../../src/features/learning-circle/components/circle-card.tsx)). Org name is truncated ("St. Josephs College of Engine…", on tablet just "St"). Member count colour changes per category.
- **Evidence:** Screenshots at all three sizes.
- **User impact:** Noise; the org (key for deciding to join) is unreadable on tablet.
- **Why this priority:** Visible inconsistency and lost information.
- **Suggested improvement:** One line "0 members"; org on its own line (`line-clamp-1` with full name in `title`), or use the short code; neutral colour for counts; add meeting cadence / next meeting if available.

### LC-04 · Decorative template styling with per-category colours
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 768×1024, 390×844 · all roles |

- **Current problem:** Gradient background, watermark icon, two blurred blobs (`-right-6 -top-6`, flagged by the automated overflow check, contained by `overflow-hidden`), coloured 3px underline, hover lift ([circle-card.tsx:266-295](../../src/features/learning-circle/components/circle-card.tsx)).
- **Evidence:** Screenshots; DS-13.
- **User impact:** Busy, generic look; colour carries no stated meaning.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Neutral cards, category shown by the existing pill only.

### LC-05 · Tablet: category pills wrap to two lines and pagination wraps
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024 · Learner |

- **Current problem:** With the 240px sidebar (DS-16), "QUANTUM TECHNOLOGIES" and "PROJECT MANAGEMENT" pills wrap inside their rounded pill, pushing the "+" out of alignment; the pagination's "Next" drops to a new line under "Previous / Page 1 of 2".
- **Evidence:** Tablet screenshot.
- **User impact:** Broken-looking layout on tablet.
- **Why this priority:** Visibly broken layout at a common viewport.
- **Suggested improvement:** `whitespace-nowrap truncate max-w-[70%]` on the pill; keep pagination on one row (icon buttons on narrow widths); fix DS-16.

![Learning Circles at 768px](assets/learning-circle/student-tablet.png)

### LC-06 · Create Circle dialog: mixed controls, single-option org not preselected, generic errors
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Native `<select>`s for Interest group and Organization while the page uses Radix; Organization has one option ("SJC", the code rather than the college name) but still requires picking it; uppercase 12px labels with no required markers; title/description use `z.string().min(1)` without messages, so the error text is Zod's default; description max is 500 here but 1000 in the edit schema ([circle.schema.ts:154-174](../../src/features/learning-circle/schemas/circle.schema.ts)).
- **Evidence:** [Create dialog](assets/learning-circle/student-desktop-create-dialog.png); browser: labels are associated (`INTEREST GROUP`, `ORGANIZATION`, `CIRCLE TITLE`, `DESCRIPTION`), none `required`. Dialog fits at 390px (533px tall). Not submitted.
- **User impact:** Extra step, unclear required fields, developer-style error messages, and a 900-character description is rejected at creation (500 limit) although editing allows it later.
- **Why this priority:** Friction in the create workflow.
- **Suggested improvement:** Radix `Select` (or `Combobox` with search for 23 IGs); preselect the only organization and show its full name; "Required" markers and friendly messages ("Give your circle a title"); align description limit; show a character counter.

![Create dialog](assets/learning-circle/student-desktop-create-dialog.png)

### LC-07 · Empty state invites creation but has no Create button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Learner |

- **Current problem:** "Be the first to create a Learning Circle…" with no `action` ([circle-list.tsx:177-188](../../src/features/learning-circle/components/circle-list.tsx)). "My Circles" empty also says this instead of "You haven't joined any circles yet".
- **Evidence:** Source.
- **User impact:** Extra hunt for the header button; misleading copy on My Circles.
- **Why this priority:** Minor.
- **Suggested improvement:** Add the Create button (or "Browse all circles" on My Circles) as the state action.

## 4. Functional bugs (Category B)

### LC-B1 · Invites link hidden for users without a college
- **Status:** Confirmed (1440×900 · Mentor, Enabler, Company) · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in as the Mentor test account (no college). 2. Open `/dashboard/learning-circle`.
- **Expected:** "Invites (n)" visible (invitations don't depend on a college).
- **Actual:** Only the orange "Please link a college…" sentence; `/dashboard/learning-circle/invites` is unreachable from the UI.

### LC-B2 · Failed circle requests render as the normal empty state
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useCircles` fail.
- **Expected:** Error state with Retry (as `IgCircleList` does).
- **Actual:** `circle-list.tsx` never reads the query error; "No Learning Circles Yet — Be the first…" shows (DS-19).

### LC-B3 · Create and edit allow different description lengths
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** Compare create (max 500) and edit (max 1000) schemas.
- **Expected:** Same limit.
- **Actual:** A description edited to 900 chars could never be entered at creation; may also mismatch the backend.

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 (DS-23); Mentor `mentor/status/` 400, `mentor/tasks/ig-dropdown/` 403.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 columns; fine apart from LC-03 truncation. |
| Tablet 768×1024 | DS-16; header actions squeeze the description into 3 lines; pills wrap; org reduced to "St"; pagination wraps (LC-05). |
| Mobile 390×844 | Actions move under the header (good); 1 column; 3,162px tall; Create dialog fits. |

Screenshots: [desktop](assets/learning-circle/student-desktop.png) · [tablet](assets/learning-circle/student-tablet.png) · [mobile](assets/learning-circle/student-mobile.png) · [mobile create](assets/learning-circle/student-mobile-create-dialog.png) · [filter open](assets/learning-circle/student-desktop-filter-open.png) · [company](assets/learning-circle/company-desktop.png) · [enabler](assets/learning-circle/enabler-desktop.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| LC-A1 | `<button>` nested inside the card `<a>`; identical "Join circle" names | Browser Tab trace + labels; source 266, 311-325 | High | LC-01 |
| LC-A2 | Search input is placeholder-only | Automated `unlabeled` (all roles) | High | `aria-label="Search circles"` (as `IgCircleList` does) |
| LC-A3 | Filter `SelectTrigger` has no accessible name beyond its value | [circle-list.tsx:165-168](../../src/features/learning-circle/components/circle-list.tsx) | Medium | `aria-label="Filter circles"` |
| LC-A4 | Card titles are `h4` directly under the `h1` | Automated headings | Low | `h2`/`h3` |
| LC-A5 | 11px org/category text; coloured count text on pastel gradients | Source 351-358; DS-04/DS-05 | Medium | ≥ 12px, neutral text |
| LC-A6 | Focus is visible on links and buttons | Browser trace: ring present on all | — | Keep |
| LC-A7 | No-college warning `text-warning` orange on white | Mentor screenshot; DS-05 | Medium | Use an `Alert` with sufficient contrast |

## 7. Redesign recommendations

**Why:** The list must let a learner judge a circle (topic, college, size, activity, am I in it) and join deliberately.

```text
Desktop
┌────────────────────────────────────────────────────────────────┐
│ Learning Circles (h1)                 [Invites 0] [+ Create]   │
│ Search circles…   [All] [Not joined] [Joined] [Pending]        │
├─────────────────────┬─────────────────────┬────────────────────┤
│ AI                  │ DevOps     Joined ✓ │ Web Dev  Requested │
│ Test Learning Circle│ sj                  │ web d              │
│ SJCET · 0 members   │ SJCET · 1 member    │ SJCET · 1 member   │
│ Next: Sat 7 pm      │ No meetings yet     │                    │
│ [Join]   Open →     │          Open →     │          Open →    │
└─────────────────────┴─────────────────────┴────────────────────┘
No college:  [+ Create] (disabled)  ⓘ Add your college in Profile to create circles → Edit profile
```

Mobile: same cards stacked, filter pills horizontally scrollable with a fade edge, Invites/Create as a two-button row.

**Components:** neutral `Card`, `Badge` category, text `Button` Join outside the link, shared filter bar from `IgCircleList`, `Tooltip`/`Alert` for the no-college state, Radix `Select`/`Combobox` in the dialog.
**Fixes:** LC-01/02/03/04/05/06/07, LC-A1/A2/A3.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — functional list with real links, undermined by an ambiguous one-click join, a broken no-college state and noisy cards.
- **Most important problems:** LC-01, LC-02, LC-B1, LC-05, LC-06.
- **Redesign priority:** Medium.
- **Unverified areas:** Join and Create were not submitted; "My Circles" view, page 2 and the error state were not exercised in the browser.
