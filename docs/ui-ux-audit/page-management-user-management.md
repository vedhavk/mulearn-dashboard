# User Management (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/user-management` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx) · cards from `USER_MANAGEMENT_ITEMS` in [management-sections.ts:64-97](../../src/lib/management-sections.ts) · hub card in [management-items.ts:46-54](../../src/lib/management-items.ts) |
| Purpose | Landing grid that links to Manage Users, Manage Roles, Manage Interns and Role Verification. |
| Roles with access | Route: `USER_MANAGEMENT_HUB_ROLES` = Admin, Associate, Intern Lead, Fellow ([route-access.ts:100-102](../../src/lib/auth/route-access.ts), [roles.ts:127-132](../../src/lib/auth/roles.ts)). Cards are filtered per role ([page.tsx:17-19](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)): **Admin** sees all 4; **Intern Lead** sees Manage Interns only; **Associate** and **Fellow** see none and are redirected to `/dashboard/management?unauthorized=true` ([page.tsx:21-23](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid, per-role card sets, overlap with the Verification Portal. |

## 2. Current UI analysis

- **Overall:** A clean grid with a broken access model behind it. Two of the four roles allowed in get bounced, one role gets a single card, and one card duplicates another module.
- **Layout & hierarchy:** Back link → `h1` "User Management" + subtitle ([page.tsx:28-43](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)) → `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` ([45](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)). With 4 cards at `lg` there is a 3 + 1 layout.
- **Typography & spacing:** Ad-hoc `text-3xl` `h1` (DS-03). Card titles are `<p>` ([62-64](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)).
- **Navigation:** It has a back link. Destination pages don't link back (MGT-USERS, MGT-ROLES).
- **Component consistency:** The same copy-pasted hub markup as Community/Homepage/System (MGT-COMM-05).
- **Usability:** The descriptions are thin ("Manage intern accounts.") or wrong ("configure user role permissions").

## 3. UI/UX issues (Category A)

### MGT-UMHUB-01 · Intern Leads get a one-card hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern Lead |

- **Current problem:** For Intern Leads the only visible card is "Manage Interns" (`INTERN_MANAGEMENT_ROLES`, [management-sections.ts:81-88](../../src/lib/management-sections.ts)). The page redirects only when no card is visible ([page.tsx:21-23](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)).
- **Evidence:** Sidebar Management → User Management → one card → Manage Interns.
- **User impact:** Three clicks to reach the Intern Lead's only tool.
- **Why this priority:** Navigation friction on a recurring path.
- **Suggested improvement:** `if (visibleItems.length === 1) redirect(visibleItems[0].href)`. Give Intern Leads a direct sidebar item "Interns".

_No screenshot: page requires the Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-UMHUB-02 · "Role Verification" card duplicates the Verification Portal and opens only the Enabler tab
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The card "Role Verification – Verify and assign roles to users." links to `?tab=enabler` ([management-sections.ts:89-96](../../src/lib/management-sections.ts)). The Verification Portal has a card with the same title that opens the default Mentor tab ([management-sections.ts:100-108](../../src/lib/management-sections.ts)).
- **Evidence:** See the cited lines (also MGT-HUB-01).
- **User impact:** Two cards with the same name open different tabs of the same page, and the description ("assign roles") doesn't match an enabler review queue.
- **Why this priority:** Poor information organisation.
- **Suggested improvement:** Remove it from this hub. If quick access is needed, rename it "Enabler requests" with the description "Review enabler role requests."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-UMHUB-03 · Three different descriptions, and card copy that doesn't match the pages
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** The metadata says "Manage accounts, permissions, interns, and role assignments." ([page.tsx:11](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)), the subtitle says "Manage user accounts, permissions, interns, and verify roles." ([39-40](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)), and the hub card says "Manage users, role permissions, interns, and role verification." ([management-items.ts:50](../../src/lib/management-items.ts)). "Manage Users – Add, edit, and delete" ([management-sections.ts:67](../../src/lib/management-sections.ts)) promises an add action the page doesn't have (MGT-USERS-04). "Manage Roles – configure user role permissions" ([75](../../src/lib/management-sections.ts)) promises a permission editor that doesn't exist (MGT-ROLES-05).
- **Evidence:** See the cited lines.
- **User impact:** The copy misleads about what each tool can do.
- **Why this priority:** Copy inconsistency.
- **Suggested improvement:** Use one subtitle: "Find users, manage roles and interns." Card copy: "Users – Find, edit and delete accounts", "Roles – Create roles and manage members", "Interns – Manage intern accounts and assignments".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-UMHUB-04 · Status colours used as decoration on the cards
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** Manage Users uses `bg-warning/15 text-warning` and Manage Roles uses `bg-success/15 text-success` ([management-sections.ts:70](../../src/lib/management-sections.ts), [78](../../src/lib/management-sections.ts)), as icon tints with no status meaning. The warning tint on white is also low contrast (DS-05).
- **Evidence:** See the cited lines.
- **User impact:** An orange "warning" tint on the Users card suggests something needs attention.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the neutral `bg-muted text-foreground` tiles on all hub cards (see MGT-HUB-07).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-UMHUB-05 · Card titles not headings; no focus style
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** The titles are `<p>`, and the link has no `focus-visible` style ([page.tsx:50-64](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)). This is the same pattern as MGT-COMM-04.
- **Evidence:** See the cited lines.
- **User impact:** Faint focus and no heading structure.
- **Why this priority:** Minor accessibility.
- **Suggested improvement:** Use the shared hub card with an `h2` and `focus-visible:ring-2` (MGT-COMM-05).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-UMHUB-B1 · Associates and Fellows are allowed in, then bounced with "unauthorized"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in as an Associate or Fellow. 2. Open Management → User Management, or the URL directly.
- **Expected:** Either the route is denied up front (and the hub card hidden), or there is at least one card.
- **Actual:** The route and the hub card allow Associate and Fellow (`USER_MANAGEMENT_HUB_ROLES`, [roles.ts:127-132](../../src/lib/auth/roles.ts); [management-items.ts:53](../../src/lib/management-items.ts)). Every card needs Admin or Intern Lead ([management-sections.ts:64-97](../../src/lib/management-sections.ts)), so `visibleItems` is empty and the page redirects to `/dashboard/management?unauthorized=true` with an error toast ([page.tsx:17-23](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)).
- **Fix:** Remove Associate and Fellow from `USER_MANAGEMENT_HUB_ROLES`, or derive the hub roles from the union of its sections' roles so the two can't drift (also fixes MGT-HUB-B1).

_Backend observations_ (not investigated, not fixed): none — static page.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 columns, so 4 Admin cards wrap 3 + 1. Use `lg:grid-cols-4` or `lg:grid-cols-2` for an even grid. |
| Tablet 768×1024 | 2 × 2. Fine. |
| Mobile 390×844 | 1 column of about 150 px cards. Fine. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-UMHUB-05 | `<p>` titles, no focus-visible | [page.tsx:50-64](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx) | Low | `h2` + focus ring |
| — | Hover motion, no reduced-motion handling | [page.tsx:50](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx) | Low | DS-02 |
| MGT-UMHUB-04 | Warning tint low contrast | [management-sections.ts:70](../../src/lib/management-sections.ts) | Low | Neutral tiles |

## 7. Redesign recommendations

Fold this hub into the grouped Management page as a "People" group ([page-management.md › Redesign](page-management.md)): Users, Roles, Interns. Drop Role Verification from it.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — visually fine, but the access model is broken for two roles, one card is a duplicate, and the copy is inaccurate.
- **Most important problems:** MGT-UMHUB-B1, MGT-UMHUB-02, MGT-UMHUB-01.
- **Redesign priority:** Low (handled by the hub IA change).
- **Unverified areas:** Rendered visuals and the per-role behaviour against real role assignments. API error behaviour doesn't apply (static page). Nothing was browser-tested.
