# Campus Manage (Campus Dashboard)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/campus/manage` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/campus/manage/page.tsx) · [campus-manage-dashboard.tsx](../../src/features/campus-manage/components/campus-manage-dashboard.tsx) (2675 lines) · [student-levels-card.tsx](../../src/features/campus-manage/components/student-levels-card.tsx) · [transfer-lead-dialog.tsx](../../src/features/campus-manage/components/transfer-lead-dialog.tsx) |
| Purpose | Campus leads / enablers monitor campus karma and members, manage students, events, execom, IG chapters, link verification and social links. |
| Roles with access | `route-access.ts:69-71`: Campus Lead, Lead Enabler, Enabler. Sidebar "Campus" under "Campus & Regions" for `CAMPUS_MANAGEMENT_ROLES` ([nav-config.ts:509-516](../../src/lib/nav-config.ts)). Learner, Mentor and Company are redirected to `/dashboard` (DS-24). |
| Roles tested in browser | Enabler (desktop, tablet, mobile; Transfer Lead dialog opened; tabs clicked). The Enabler test account has **no campus**: every campus API returns 400. |
| Sections inspected | Title, "1. Dashboard Overview" hero + KPI cards + Karma Trend, "2. Students / Leaderboard" toolbar + table, Analytics/Events/Execom/IG Chapters/Link Verification tabs, Social Presence card, Transfer dialog. |

## 2. Current UI analysis

- **Overall:** A very long, dense "everything" page. For an Enabler without a campus it renders a full dashboard of dashes and zeros with live Transfer buttons, which is the worst way to say "you have no campus".
- **Layout & hierarchy:** No `h1` — "Campus Dashboard" is a `CardTitle` div (line 916). Section titles are numbered like a document ("1. Dashboard Overview", "2. Students / Leaderboard") but the third block (tabs + Social Presence) has no title or number. Desktop page 2313px, mobile 3696px.
- **Typography & spacing:** Heavy use of 9–11px uppercase `tracking-widest` labels (`text-[9px]` at lines 1780-1845, 2113-2119, 2584; `text-[10px]`/`[11px]` throughout) — DS-04. KPI labels "7-DAY KARMA" etc. are 10px uppercase.
- **Navigation:** Five tabs below the table; on tablet/mobile the tab row is clipped with hidden scrollbar (DS-01).
- **Component consistency:** Gradient + grid-pattern hero with a big monogram ("C") (DS-13); native `<select>` pills styled ad hoc (line 396-399) next to shadcn `Select`s; three KPI icon colours.
- **Usability:** All filters and tabs are present even when there is nothing to filter; Transfer actions are offered when no lead exists.

## 3. UI/UX issues (Category A)

### CAMP-M-01 · No-campus state shows a fake dashboard of dashes and zeros
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Enabler |

- **Current problem:** When `campus-details`, `student-details`, `events`, `execom`, … all fail (400), the overview falls back to `"-"`, `0` and the letter "C" (lines 958-980), Lead "-", Enabler "Not assigned", and the Transfer buttons stay enabled. Errors are not distinguished from "no data" (DS-19).
- **Evidence:** `enabler-desktop.png`; results JSON fails: `400 campus/campus-details/`, `400 campus/student-details/`, `400 campus/events/`, `400 campus/execom/`…
- **User impact:** An Enabler can't tell whether their campus is empty, broken or not assigned, and may try to "transfer" a lead of nothing.
- **Why this priority:** Misleading primary state that blocks every task on the page.
- **Suggested improvement:** Detect "no campus linked" (or any overview error) and render one state: "You're not linked to a campus yet — ask your Lead Enabler / contact support" (+ link to Settings → Campus). Show a real error state with Retry for 5xx.

![Campus Manage as an Enabler without a campus](assets/campus-manage/enabler-desktop.png)

### CAMP-M-02 · No h1; numbered document-style sections
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Enabler |

- **Current problem:** `CardTitle` "Campus Dashboard" (line 916) is a div; section titles are h2 with "1." / "2." prefixes (lines 922, 1155); the rest of the page is unlabelled.
- **Evidence:** Automated `h1: 0`, headings `H2:1. Dashboard Overview, H3:-, H2:2. Students / Leaderboard, H4:No Data…` (note "H3: -" — the campus name heading is a dash).
- **User impact:** No page heading for AT; numbered sections imply a sequence that doesn't exist.
- **Why this priority:** Structural a11y + hierarchy (DS-03).
- **Suggested improvement:** `PageHeader` with the campus name as h1 ("CET Trivandrum · Campus dashboard"), unnumbered h2s ("Overview", "Students", "Activity").

### CAMP-M-03 · Transfer Campus Lead dialog: wrong copy for Enablers, destructive button always enabled
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Enabler |

- **Current problem:** The dialog says "This action removes your current campus lead role." to an Enabler who isn't the lead; the red "Transfer" button is enabled before any member is selected; Transfer is offered when Lead is "-".
- **Evidence:** `enabler-desktop-transfer-dialog.png`.
- **User impact:** Confusing and alarming copy for a high-impact action; users can press Transfer without a target (presumably erroring).
- **Why this priority:** Unclear high-impact workflow.
- **Suggested improvement:** Role-specific copy ("Assign a new campus lead. The current lead, X, will lose the role."), disable the confirm until a member is chosen, hide Transfer when there's no campus.

![Transfer Campus Lead dialog](assets/campus-manage/enabler-desktop-transfer-dialog.png)

### CAMP-M-04 · One very long page for six jobs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | All viewports · Enabler |

- **Current problem:** Overview, students table, five-tab workspace and social card stacked in one 2675-line component; 2313px desktop / 3696px mobile with no data.
- **Evidence:** Results `scrollHeight`; screenshots.
- **User impact:** Leads scroll past the KPI hero to reach the student table or Execom management every time; nothing is deep-linkable.
- **Why this priority:** Information organisation / navigation friction.
- **Suggested improvement:** Top-level tabs with URL state: Overview · Students · Events · Execom · IG chapters · Link verification · Settings (social links). See §7.

### CAMP-M-05 · Micro uppercase labels everywhere
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Enabler |

- **Current problem:** KPI labels, filter pills ("INTEREST GROUP", "ALL CLUSTERS", "STATUS: ALL" at `text-[11px]` uppercase), card titles ("KARMA BY CLUSTER" `text-[11px] font-black text-muted-foreground/70`), Social Presence copy at `text-[10px] text-muted-foreground/40` (line 2539).
- **Evidence:** Screenshot; source counts (≥40 `text-[9–11px]` usages in the file).
- **User impact:** Hard to read, especially the 40%-opacity helper text; shouting uppercase everywhere flattens hierarchy (DS-04).
- **Why this priority:** Readability across the whole page.
- **Suggested improvement:** 12–14px sentence-case labels using tokens; remove opacity-based greys.

### CAMP-M-06 · Filters unlabeled (native selects + search)
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | All viewports · Enabler |

- **Current problem:** Three native `<select>`s and the student search have no label (results `unlabeled`: `input ph="Search students..."`, 3× `select`); browser probe found `aria-label` "none" on all three selects.
- **Evidence:** Automated results; probe.
- **User impact:** Screen-reader users hear "combo box" ×3 with the current value only ("STATUS: ALL").
- **Why this priority:** Unlabeled primary filters/inputs.
- **Suggested improvement:** `aria-label` ("Interest group", "Cluster", "Alumni status", "Search students") or visible labels.

### CAMP-M-07 · Tab row clipped on tablet and mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024, 390×844 · Enabler |

- **Current problem:** Five tabs in a horizontally scrolling `TabsList` with hidden scrollbar (DS-01).
- **Evidence:** Tablet screenshot ends at "Link Ve…", mobile at "IG Ch…".
- **User impact:** Link Verification (the tab with a pending-count badge) is invisible unless the user guesses to swipe.
- **Why this priority:** Hidden navigation on touch devices.
- **Suggested improvement:** Wrap tabs or use a `Select` on small screens; show fade edges.

![Campus Manage at 768px: tabs clipped](assets/campus-manage/enabler-tablet.png)

### CAMP-M-08 · Decorative hero (gradient, grid pattern, monogram)
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Enabler |

- **Current problem:** Teal→sky→violet gradient + 25px grid pattern + backdrop blur + gradient monogram tile (lines 942-958).
- **Evidence:** Screenshot.
- **User impact:** Generic "AI-template" look; the monogram shows "C" when the campus is unknown (DS-13).
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Plain card with campus name, code, zone, lead/enabler and two KPI numbers.

### CAMP-M-09 · Students-by-level chart contradicts "Total members 0"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Needs further verification | 1440×900 · Enabler |

- **Current problem:** KPIs say 0 total/active members while "Students by level" draws a bar to 25 at level 1.
- **Evidence:** Desktop screenshot bottom.
- **User impact:** Users can't trust the numbers.
- **Why this priority:** Data credibility on a reporting page.
- **Suggested improvement:** Confirm which endpoint feeds the chart (`useStudentLevels`) and whether it is scoped to the user's campus; hide charts when the campus can't be resolved (CAMP-M-01).

## 4. Functional bugs (Category B)

### CAMP-M-B1 · Request failures render as zeros and "No data"
- **Status:** Confirmed (1440×900, Enabler) · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in as an Enabler not linked to a campus. 2. Open `/dashboard/campus/manage`.
- **Expected:** An error or "no campus" message.
- **Actual:** All sections show 0 / "-" / "No students found." / "No activity recorded this period" while every campus endpoint returns 400 (DS-19).

_Backend observations_ (not investigated, not fixed): `400 campus/campus-details/`, `400 campus/student-details/?pageIndex=1`, `400 campus/events/?pageIndex=1`, `400 campus/events/distribution/`, `400 campus/execom/`, `400 campus/execom/roles/`, `400 campus/ig-chapters/`, a 403 on one more call, and `400 company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 5 KPI cards in a row; filters right-aligned; 2313px tall. |
| Tablet 768×1024 | KPI cards 3+2 with labels wrapping ("TOTAL / MEMBERS"); tabs clipped (CAMP-M-07); 3471px. |
| Mobile 390×844 | KPI 2-column, last card alone; filters wrap to 2 rows; tabs clipped; 3696px. |

![Campus Manage at 390px](assets/campus-manage/enabler-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CAMP-M-A1 | No h1 | Automated | Medium | `PageHeader` |
| CAMP-M-A2 | 3 native selects + search unlabeled | Automated + probe | High | Labels |
| CAMP-M-A3 | 9–11px text, 40–70% opacity greys | Source/screenshot | Medium | DS-04 |
| CAMP-M-A4 | Hidden horizontal scroll on tabs | Screenshots | Medium | DS-01 |
| CAMP-M-A5 | Campus name heading renders "-" | Automated `H3:-` | Low | Don't render empty headings |

## 7. Redesign recommendations

**Why:** Too many jobs on one scroll, decorative hero, micro type, and no handling for the most basic state (no campus).

**Proposed IA:** Header with campus identity → URL-synced tabs; Overview is the default; each tab owns its toolbar.

```text
Desktop
┌ CET Trivandrum · Campus dashboard        Lead: A. Kumar  [Change lead] ┐
│ Code CET · Zone South · Enabler: Not assigned [Assign]                 │
│ [Overview] [Students] [Events] [Execom] [IG chapters] [Links (3)] [Social]│
│ ─ Overview ─────────────────────────────────────────────────────────── │
│ Karma total 12,400 · Rank #14 · 7-day +320 · 30-day +1,900             │
│ Members 210 (active 84) · IG chapters 6                                │
│ ┌ Karma trend (weekly) ──────────────┐ ┌ Students by level ─────────┐ │
│ └────────────────────────────────────┘ └────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘

No campus:
┌ Campus dashboard ──────────────────────────────────────────┐
│ You're not linked to a campus yet.                          │
│ Ask your Lead Enabler to add you, or set your campus in      │
│ Settings → Campus.   [Go to Settings]                        │
└─────────────────────────────────────────────────────────────┘

Mobile: header stacks; tabs become a Select ("Section: Overview ▾"); KPIs as a 2-column list.
```

**Components:** `PageHeader`, URL-synced `Tabs` (pattern from management/notifications), `StateDisplay` for no-campus/error, shared `Table` with labelled filters, `Card` without gradients. Split the 2675-line component per tab.

**Fixes:** CAMP-M-01, -02, -04, -05, -06, -07, -08, CAMP-M-B1.

## 8. Final page assessment

- **Overall quality:** 2/5 — feature-rich but overwhelming, decorative, hard to read, and misleading when the user has no campus.
- **Most important problems:** CAMP-M-01, CAMP-M-06, CAMP-M-04, CAMP-M-03.
- **Redesign priority:** High.
- **Unverified areas:** Every populated state (no campus data for the test Enabler): student table, events, execom, IG chapters, link verification, social links; Campus Lead / Lead Enabler roles not tested.
