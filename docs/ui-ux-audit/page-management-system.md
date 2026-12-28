# System & Configurations (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/system` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/system/page.tsx) · cards from `SYSTEM_ITEMS` in [management-sections.ts](../../src/lib/management-sections.ts) · hub card copy in [management-items.ts](../../src/lib/management-items.ts) |
| Purpose | Landing grid that links to the system-level settings pages (Features, Karma Voucher, Error Log, Dynamic Type). |
| Roles with access | Route: `SYSTEM_CONFIG_HUB_ROLES` = Admin, Associate, Fellow, Tech Team ([route-access.ts:112](../../src/lib/auth/route-access.ts), [roles.ts](../../src/lib/auth/roles.ts)). Cards are then filtered per role ([page.tsx:16-18](../../src/app/(dashboard)/dashboard/management/system/page.tsx)): **Admin** sees all 4; **Fellow** sees Features + Karma Voucher; **Associate** sees Features only; **Tech Team** sees Error Log only. Reached from the Management hub card "System & Configurations" ([management-items.ts:111-116](../../src/lib/management-items.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, page header, card grid, empty-set redirect. |

## 2. Current UI analysis

- **Overall:** A simple, clean card grid that works, but for three of the four roles that can open it, it is a one- or two-card page that adds a click without helping anyone choose.
- **Layout & hierarchy:** Back link → `h1` + subtitle → responsive grid `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` ([page.tsx:47](../../src/app/(dashboard)/dashboard/management/system/page.tsx)). One `h1`. The hierarchy is clear.
- **Typography & spacing:** Ad-hoc header `text-3xl font-bold tracking-tight` ([page.tsx:38](../../src/app/(dashboard)/dashboard/management/system/page.tsx)) instead of the shared `PageHeader` (`text-2xl`), see DS-03. Card descriptions are `text-xs` muted.
- **Navigation:** It has a "Back to Management" text link ([page.tsx:28-35](../../src/app/(dashboard)/dashboard/management/system/page.tsx)), but no breadcrumb trail.
- **Component consistency:** The card markup is copy-pasted between this hub and the Task Hub ([tasks/page.tsx:41-77](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)) rather than shared as a component. The Features card icon uses the raw palette `bg-emerald-500/15 text-emerald-500` ([management-sections.ts:316](../../src/lib/management-sections.ts)), while every sibling card uses a token (`bg-warning/15`, `bg-destructive/15`, `bg-brand-blue/15`).
- **Usability:** The copy is inconsistent: the subtitle, the metadata and the parent hub card each describe the module differently, and none of them mentions Features, which is the only card some roles get.

## 3. UI/UX issues (Category A)

### MGT-SYS-01 · Hub shows a single card to Associates and Tech Team (needless click)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Associate, Tech Team |

- **Current problem:** After filtering ([page.tsx:16-18](../../src/app/(dashboard)/dashboard/management/system/page.tsx)), Associates see only "Features" and Tech Team sees only "Error Log" (`SYSTEM_ITEMS` roles, [management-sections.ts:310-345](../../src/lib/management-sections.ts)). The page only redirects when the list is empty ([page.tsx:20-22](../../src/app/(dashboard)/dashboard/management/system/page.tsx)).
- **Evidence:** A Tech Team member's path is Management → System & Configurations → a grid with one card → Error Log, which is three clicks to reach one page.
- **User impact:** One extra click and an almost empty screen every time. The page looks broken ("is something missing?").
- **Why this priority:** Navigation friction on a recurring path, not a blocker.
- **Suggested improvement:** When `visibleItems.length === 1`, call `redirect(visibleItems[0].href)`. Better still, link the Management hub card straight to that page for such roles, so the hub level disappears for them.

_No screenshot: page requires the Admin / Associate / Fellow / Tech Team role, which could not be tested (see README › Limitations)._

### MGT-SYS-02 · Module described three different ways; Features never mentioned
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all roles |

- **Current problem:** The subtitle says "Manage point distribution, error reports, and dynamic categories." ([page.tsx:42](../../src/app/(dashboard)/dashboard/management/system/page.tsx)). The metadata says "Configure point distribution, system diagnostics, and types." ([page.tsx:11](../../src/app/(dashboard)/dashboard/management/system/page.tsx)). The parent hub card says "Manage karma point vouchers, error log reports, and dynamic types." ([management-items.ts:113](../../src/lib/management-items.ts)). None of them mentions Features, which is the first card and the only one Associates get.
- **Evidence:** See the lines above. "Point distribution" and "dynamic categories" don't match the card names "Karma Voucher" and "Dynamic Type".
- **User impact:** Admins can't predict where a setting lives. Associates read a description of things they cannot open.
- **Why this priority:** Visible inconsistency and poor information scent.
- **Suggested improvement:** Use one string in all three places: "Feature toggles, karma vouchers, error logs and dynamic types." Better still, generate the subtitle from `visibleItems.map(i => i.title)` so it lists only what this user can open.

_No screenshot: page requires the Admin / Associate / Fellow / Tech Team role, which could not be tested (see README › Limitations)._

### MGT-SYS-03 · Cards have no visible keyboard-focus style
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Needs further verification | Desktop · keyboard users |

- **Current problem:** The card `Link` defines hover styles (`hover:-translate-y-0.5 hover:shadow-md hover:ring-1`) but no `focus-visible:` style ([page.tsx:52](../../src/app/(dashboard)/dashboard/management/system/page.tsx)). Focus relies on the browser default outline, which the global `outline-ring/50` base rule may soften ([globals.css:168](../../src/app/globals.css)).
- **Evidence:** There is no `focus-visible` class in the card's className.
- **User impact:** Keyboard users may not see which card is focused.
- **Why this priority:** Accessibility friction. It isn't confirmed to be invisible because the page was not rendered.
- **Suggested improvement:** Add `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2` to the card link, and reuse the same class in the shared card component (see MGT-SYS-04).

_No screenshot: page requires the Admin / Associate / Fellow / Tech Team role, which could not be tested (see README › Limitations)._

### MGT-SYS-04 · Hub header and card grid are duplicated markup instead of shared components
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** The back link, `h1` header and card markup ([page.tsx:26-80](../../src/app/(dashboard)/dashboard/management/system/page.tsx)) are copied in the Task Hub ([tasks/page.tsx:18-80](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)) and in the Features page header. The `h1` is `text-3xl tracking-tight`, not `PageHeader`'s `text-2xl` (DS-03).
- **Evidence:** The JSX in the cited files is identical.
- **User impact:** Hub headers already differ from feature pages in size. Future edits will drift further.
- **Why this priority:** Cosmetic and maintenance cost.
- **Suggested improvement:** Extract a `ModuleHub` (back link + `PageHeader` + `SectionCardGrid`) and use it for all module hubs.

_No screenshot: page requires the Admin / Associate / Fellow / Tech Team role, which could not be tested (see README › Limitations)._

### MGT-SYS-05 · Features card icon bypasses tokens
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** `iconBg: "bg-emerald-500/15 text-emerald-500"` ([management-sections.ts:316](../../src/lib/management-sections.ts)) is the only raw palette colour in `SYSTEM_ITEMS` (DS-08). `emerald-500` on its own 15% tint is low-contrast for the glyph.
- **Evidence:** The other cards use `bg-warning/15 text-warning`, `bg-destructive/15 text-destructive` and `bg-brand-blue/15 text-brand-blue`.
- **User impact:** The green differs slightly from the `--success` green used elsewhere.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `bg-success/15 text-success` or `bg-brand-purple/15 text-brand-purple`.

_No screenshot: page requires the Admin / Associate / Fellow / Tech Team role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found. The empty-list redirect to `/dashboard/management?unauthorized=true` ([page.tsx:20-22](../../src/app/(dashboard)/dashboard/management/system/page.tsx)) is handled by `UnauthorizedHandler` in the dashboard layout. Every role allowed by route-access has at least one card, so in practice the redirect never fires.

_Backend observations_ (not investigated, not fixed): none. The page makes no API calls.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Three-column grid. With 1–2 cards (Associate, Tech Team, Fellow), most of the row is empty (MGT-SYS-01). |
| Tablet 768×1024 | Two-column grid. Fine. |
| Mobile 390×844 | Single column with full-width cards. The whole card is the tap target, so touch size is fine. |

Recommended: collapse the hub for single-card roles (MGT-SYS-01).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-SYS-03 | No visible focus style on card links | [page.tsx:52](../../src/app/(dashboard)/dashboard/management/system/page.tsx) | Medium | `focus-visible:ring-2 ring-ring ring-offset-2` |
| — | Hover lift animation ignores reduced motion | `hover:-translate-y-0.5 transition-all` [page.tsx:52](../../src/app/(dashboard)/dashboard/management/system/page.tsx), see DS-02 | Low | `motion-safe:hover:-translate-y-0.5` |
| — | Card titles are `<p>`, not headings, so screen-reader users can't jump between cards by heading | [page.tsx:65](../../src/app/(dashboard)/dashboard/management/system/page.tsx) | Low | Render titles as `h2` (styled the same) |

## 7. Redesign recommendations

Not needed. Apply MGT-SYS-01 (skip the hub for single-card roles) and MGT-SYS-04 (shared hub component).

## 8. Final page assessment

- **Overall quality:** 3.5/5. A clean, responsive grid, but it adds a click for most roles and its copy doesn't match its content.
- **Most important problems:** MGT-SYS-01, MGT-SYS-02, MGT-SYS-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals and the focus outline, real role mixes (users holding several roles), behaviour of API errors (none on this page). Not browser-tested.
