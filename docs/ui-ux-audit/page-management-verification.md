# Verification Portal (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/verification` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/verification/page.tsx) · [management-sections.ts](../../src/lib/management-sections.ts) (`VERIFICATION_ITEMS`) · [management-items.ts](../../src/lib/management-items.ts) |
| Purpose | Hub page linking to the verification queues: Role Verification, Session Verification, Task Verification. |
| Roles with access | Admins ([route-access.ts:103-104](../../src/lib/auth/route-access.ts)). The page itself only calls `requireAuth` and filters cards by each item's roles, redirecting to `/dashboard/management?unauthorized=true` if none are visible (`page.tsx:16-24`); all three items are `ADMIN_ROLES` ([management-sections.ts:99-124](../../src/lib/management-sections.ts)). Card "Verification Portal" on the Management landing ([management-items.ts:57-59](../../src/lib/management-items.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid. |

## 2. Current UI analysis

- **Overall:** A simple, tidy card hub. It is labelled "Centralized panel for all pending approvals & verifications" but shows no pending numbers and only three of the app's review queues, so it is an extra click rather than a dashboard.
- **Layout & hierarchy:** Back link → `h1 text-3xl` + description → 1/2/3-col grid of link cards (icon tile, title, description, chevron).
- **Typography & spacing:** `h1 text-3xl font-bold` (larger than `PageHeader`'s `text-2xl`, DS-03); card title `text-sm`, description `text-xs`.
- **Navigation:** Has a back link (good). Leaf pages it links to do not link back.
- **Component consistency:** Identical hand-written markup to the other hubs (Organization, User Management, Community, System, Task) — no shared hub component.
- **Usability:** Three cards only; the user still opens each queue to find work.

## 3. UI/UX issues (Category A)

### MGT-VER-01 · "Centralized panel for all pending approvals" shows no pending counts and misses queues
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Cards are static (`page.tsx:48-86`) and `VERIFICATION_ITEMS` lists only Role, Session and Task verification ([management-sections.ts:99-124](../../src/lib/management-sections.ts)). Other admin review queues — intern leave requests and monthly reviews (`/manage-interns/leave-reviews`, `/manage-interns/timesheets`), company IG-sponsorship requests (shown inside the Company tab) — are not reachable from here. The description promises "all pending approvals" (`page.tsx:11`, `:41`).
- **Evidence:** Code above.
- **User impact:** Admins can't see where work is waiting; some queues are only discoverable through other pages.
- **Why this priority:** Information organisation/IA friction on an entry page.
- **Suggested improvement:** Show a count chip per card ("12 pending") from the existing list endpoints' `count`, add cards for Leave reviews and Monthly reviews (Admin-visible), and sort cards by pending count. If counts are not feasible, change the copy to "Verification queues".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-VER-02 · Duplicate "Role Verification" entry points with different targets and descriptions
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** This hub's "Role Verification" opens the default Mentor tab ([management-sections.ts:103-105](../../src/lib/management-sections.ts)); the User Management hub's card with the same name opens `?tab=enabler` with a different description (`:89-95`).
- **Evidence:** Code above.
- **User impact:** Same label, different destination — erodes trust in navigation.
- **Why this priority:** Minor inconsistency (both lead to the same page).
- **Suggested improvement:** Keep a single canonical card (this hub) or make both identical.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-VER-03 · Card titles aren't headings; low-contrast icon tiles; hover-only affordances
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Card title is a `<p>` (`page.tsx:68-70`), so the grid has no heading structure under the `h1`. Icon tiles use `bg-warning/15 text-warning` / `bg-success/15 text-success` (from `iconBg`, DS-05). The card has hover lift/ring (`:57`) but no explicit `focus-visible` ring and animates `hover:-translate-y-0.5` without reduced-motion handling (DS-02).
- **Evidence:** Code above.
- **User impact:** Screen-reader users can't jump between options by heading; keyboard focus is less visible than mouse hover.
- **Why this priority:** Cosmetic/minor a11y.
- **Suggested improvement:** `<h2 className="text-sm font-semibold">` for titles; add `focus-visible:ring-2 focus-visible:ring-ring`; wrap translate in `motion-safe:`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): none.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 cards in one row (`lg:grid-cols-3`). |
| Tablet 768×1024 | 2 + 1 cards (`sm:grid-cols-2`); orphan card. |
| Mobile 390×844 | 1 column; cards are full-width links — good touch targets. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-VER-03 | Card titles not headings | `page.tsx:68-70` | Low | `h2` |
| MGT-VER-03 | No explicit focus-visible style | `:57` | Low | `focus-visible:ring-2` |
| MGT-VER-03 | Hover motion without reduced-motion | `:57`, DS-02 | Low | `motion-safe:` |

## 7. Redesign recommendations

Optional: turn the hub into a lightweight "work inbox" — one row per queue with a pending count and oldest-request age, linking to the queue. Extract the hub grid used by all six Management hubs into one `ManagementHub` component (`title`, `description`, `items`) so fixes apply everywhere.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — clean and consistent with other hubs, but it doesn't deliver the "pending approvals" overview its copy promises.
- **Most important problems:** MGT-VER-01, MGT-VER-02.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real pending volumes, behaviour of API errors (none on this page) — not browser-tested.
