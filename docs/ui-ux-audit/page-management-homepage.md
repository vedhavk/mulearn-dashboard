# Homepage (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/homepage` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx) (cards defined locally in `HOMEPAGE_ITEMS`) · hub card in [management-items.ts:118-125](../../src/lib/management-items.ts) |
| Purpose | Landing grid for editing content on the public homepage. It currently holds one card: Career Labs. |
| Roles with access | `MANAGEMENT_ROLES` = Admin, Associate, Fellow ([page.tsx:36](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx), [route-access.ts:121-123](../../src/lib/auth/route-access.ts), [roles.ts:115-119](../../src/lib/auth/roles.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid. |

## 2. Current UI analysis

- **Overall:** A hub that contains exactly one link, so it adds a click and nothing else.
- **Layout & hierarchy:** "Back to Management" → `h1` "Homepage" + subtitle ([page.tsx:38-54](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)) → a 3-column grid with a single card ([56-90](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)).
- **Typography & spacing:** Same ad-hoc `text-3xl` header as the other sub-hubs (DS-03).
- **Navigation:** It has a back link. Career Labs links back to it ("Back to Homepage").
- **Component consistency:** The card markup is a copy of the Community / User Management / System hubs (see MGT-COMM-05). Unlike them, its items aren't in `management-sections.ts`.
- **Usability:** "Homepage" is ambiguous inside a dashboard whose own landing page is also a "home".

## 3. UI/UX issues (Category A)

### MGT-HOME-01 · One-card hub adds a needless click
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** `HOMEPAGE_ITEMS` has a single entry ([page.tsx:24-32](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)).
- **Evidence:** Management → Homepage → Career Labs, which is three clicks to the only thing the module does.
- **User impact:** Extra navigation every time, and the page looks unfinished.
- **Why this priority:** Navigation friction on a recurring path.
- **Suggested improvement:** Point the Management hub card straight at `/dashboard/management/homepage/career-labs` (and title it "Homepage · Career Labs") until a second homepage section exists. Then make this route `redirect()` there.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-HOME-02 · Homepage pages are invisible to the Management search
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The items are a local constant ([page.tsx:16-32](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)) and are missing from `SECTIONS_BY_MODULE` ([management-sections.ts:346-356](../../src/lib/management-sections.ts)), which the hub search uses.
- **Evidence:** Searching "career" or "hiring" on `/dashboard/management` returns nothing (see MGT-HUB-05).
- **User impact:** Admins can't find Career Labs by name.
- **Why this priority:** It breaks the hub's main shortcut.
- **Suggested improvement:** Move `HOMEPAGE_ITEMS` to `management-sections.ts` as `HOMEPAGE_SECTIONS` with `roles: MANAGEMENT_ROLES`, and register it under `"/dashboard/management/homepage"`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-HOME-03 · "Homepage" label is ambiguous and gives no preview
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** The module is titled "Homepage" with a `Home` icon ([management-items.ts:118-125](../../src/lib/management-items.ts)), the same metaphor as the dashboard's own home. There is no link to view the public homepage section being edited ([page.tsx:47-53](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Users may expect dashboard-home settings. Editors can't check their changes live.
- **Why this priority:** Cosmetic, plus a small workflow gap.
- **Suggested improvement:** Rename it to "Public website" (icon `Globe`) and add a header action "View homepage ↗" (`target="_blank"`).

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-HOME-04 · Card title not a heading; no focus style
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** The title is a `<p>` ([page.tsx:71-73](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)). The link has hover lift/ring but no `focus-visible` style ([page.tsx:61](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)).
- **Evidence:** See the cited lines (same pattern as MGT-COMM-04).
- **User impact:** Faint keyboard focus, and no heading structure.
- **Why this priority:** Minor accessibility.
- **Suggested improvement:** Use the shared hub card component proposed in MGT-COMM-05, with an `h2` title and a `focus-visible:ring-2`.

_No screenshot: page requires the Admin, Associate or Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): none — static page.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | One card in a 3-column grid leaves two thirds of the row empty. |
| Tablet 768×1024 | One card in a 2-column grid. |
| Mobile 390×844 | One full-width card. Fine, but pointless. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-HOME-04 | `<p>` card title, no focus-visible | [page.tsx:61-73](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx) | Low | `h2` + focus ring |
| — | Hover motion without reduced-motion handling | [page.tsx:61-65](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx) | Low | `motion-reduce:` (DS-02) |

## 7. Redesign recommendations

Remove the page as a separate level (MGT-HOME-01) and fold it into the grouped Management page ([page-management.md › Redesign](page-management.md), "Site & system" group).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — clean, but an empty level of navigation.
- **Most important problems:** MGT-HOME-01, MGT-HOME-02.
- **Redesign priority:** Low (remove the level).
- **Unverified areas:** Rendered visuals. API error behaviour doesn't apply (static page). Nothing was browser-tested.
