# Community Settings (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/community` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/community/page.tsx) · cards from `COMMUNITY_ITEMS` in [management-sections.ts:267-308](../../src/lib/management-sections.ts) · hub card in [management-items.ts:100-108](../../src/lib/management-items.ts) |
| Purpose | Landing grid that links to Interest Groups, College Levels, Locations, Channels and Discord Moderation. |
| Roles with access | Route: `COMMUNITY_SETTINGS_HUB_ROLES` = Admin, Associate, Fellow, Discord Moderator ([route-access.ts:109-111](../../src/lib/auth/route-access.ts), [roles.ts:134-139](../../src/lib/auth/roles.ts)). Cards are then filtered per role ([page.tsx:18-24](../../src/app/(dashboard)/dashboard/management/community/page.tsx)): **Admin** sees all 5; **Fellow** sees Interest Groups, College Levels, Channels; **Associate** sees Channels only; **Discord Moderator** sees Discord Moderation only. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid, empty-set redirect, grouping of the five destinations. |

## 2. Current UI analysis

- **Overall:** A clean card grid. The problems are information architecture: unrelated tools are grouped together, two roles get a one-card page, and the labels don't match the destination pages.
- **Layout & hierarchy:** "Back to Management" link → `h1` + subtitle ([page.tsx:28-46](../../src/app/(dashboard)/dashboard/management/community/page.tsx)) → `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` ([page.tsx:49](../../src/app/(dashboard)/dashboard/management/community/page.tsx)). One `h1`.
- **Typography & spacing:** `text-3xl` ad-hoc `h1` (DS-03). Card titles are `<p className="text-sm font-semibold">`, not headings ([page.tsx:66-68](../../src/app/(dashboard)/dashboard/management/community/page.tsx)).
- **Navigation:** It has a back link but no breadcrumb. Destination pages don't link back here (e.g. MGT-CHAN-05).
- **Component consistency:** The card markup is copy-pasted in the User Management, Homepage and System hubs, and differs from the main hub's `ModuleCard` (see MGT-HUB, Component consistency).
- **Usability:** Labels and descriptions don't match what the destinations do (see MGT-COMM-02).

## 3. UI/UX issues (Category A)

### MGT-COMM-01 · Associates and Discord Moderators get a one-card hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Associate, Discord Moderator |

- **Current problem:** After filtering, Associates see only "Channels" (`MANAGEMENT_ROLES`) and Discord Moderators see only "Discord Moderation" ([management-sections.ts:292-307](../../src/lib/management-sections.ts)). The page redirects only when the list is empty ([page.tsx:22-24](../../src/app/(dashboard)/dashboard/management/community/page.tsx)).
- **Evidence:** A Discord Moderator's path is sidebar Management → Community Settings → one card → Discord Moderation. That is three clicks, and their entire Management hub is this one tool.
- **User impact:** Extra clicks every visit, and the screen looks almost empty.
- **Why this priority:** Navigation friction on a recurring path.
- **Suggested improvement:** `if (visibleItems.length === 1) redirect(visibleItems[0].href)`. For Discord Moderators, add a direct sidebar item "Discord Moderation" (`DISCORD_MODERATION_ROLES`).

_No screenshot: page requires the Associate or Discord Moderator role, which could not be tested (see README › Limitations)._

### MGT-COMM-02 · Labels and descriptions don't match the destination pages
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all roles |

- **Current problem:** The subtitle says "…channels, and integrations." ([page.tsx:42-43](../../src/app/(dashboard)/dashboard/management/community/page.tsx)), but the hub card says "…channels, and Discord moderation." ([management-items.ts:104](../../src/lib/management-items.ts)). Card titles differ from page titles: "Locations" → "Location Management", "College Levels" → "Community: College Levels". "Discord Moderation – Moderate and manage Discord integration." ([management-sections.ts:302](../../src/lib/management-sections.ts)) opens a read-only leaderboard and log with no moderation actions, whose eyebrow reads "System Management" ([discord-moderation-page.tsx:49-52](../../src/features/discord-moderation/components/discord-moderation-page.tsx)). "College Levels – Manage educational levels and institutions." opens a read-only report (MGT-CLVL-01). "Channels – Configure communication channels." is really a registry of Discord channel IDs.
- **Evidence:** See the cited lines.
- **User impact:** Users can't predict what a card opens, and the page they land on names a different section.
- **Why this priority:** Visible inconsistency and poor information scent.
- **Suggested improvement:** Make each card title equal to its destination `h1`. Rewrite the descriptions to say what the page does: "Discord channels – Channel IDs the bot posts to", "Discord moderation – Moderator leaderboard and karma-approval log", "College levels report – Growth per college". Use one subtitle string for the hub and its card.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMM-03 · Grouping mixes community, geography and college analytics
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Community Settings" holds interest groups (community), Discord channels and moderation (integrations), locations (country/state/zone/district reference data) and a college growth report ([management-sections.ts:267-308](../../src/lib/management-sections.ts)). College data otherwise lives under the Organization Hub ([management-sections.ts:224-265](../../src/lib/management-sections.ts)). The sidebar also has its own "Interest Groups" entries (DS-10).
- **Evidence:** See the cited lines.
- **User impact:** Admins look for "Locations" under Organizations or System, and for "College Levels" under Organizations.
- **Why this priority:** Poor information organisation.
- **Suggested improvement:** Community = Interest Groups, Discord Channels, Discord Moderation. Move College Levels to Organizations. Move Locations to a "Reference data" group in System (or Organizations). See the IA proposal in [page-management.md › Redesign](page-management.md).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMM-04 · Card titles are not headings; no focus style
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** Titles are `<p>` ([page.tsx:66-68](../../src/app/(dashboard)/dashboard/management/community/page.tsx)). The link has hover lift/ring but no `focus-visible` style, and the hover `-translate-y-0.5` / icon `scale-105` motion ignores reduced-motion settings ([page.tsx:54](../../src/app/(dashboard)/dashboard/management/community/page.tsx), [62](../../src/app/(dashboard)/dashboard/management/community/page.tsx); DS-02).
- **Evidence:** See the cited lines.
- **User impact:** Screen-reader heading navigation skips the cards. The keyboard focus is faint.
- **Why this priority:** Minor accessibility.
- **Suggested improvement:** Use `<h2 className="text-sm font-semibold">`, add `focus-visible:ring-2 focus-visible:ring-ring`, and add `motion-reduce:transform-none`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMM-05 · Hub markup duplicated across four sub-hubs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** The back link, header and card markup ([page.tsx:28-84](../../src/app/(dashboard)/dashboard/management/community/page.tsx)) are repeated in [user-management/page.tsx:28-80](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx), [homepage/page.tsx:38-90](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx) and `system/page.tsx`, while the main hub uses a different card.
- **Evidence:** The JSX is identical across the cited files.
- **User impact:** The two card styles already differ (p-5 vs p-6, chevron vs "Open Module"), and they will drift further.
- **Why this priority:** Cosmetic and maintenance cost.
- **Suggested improvement:** Extract a `ModuleHub({ title, description, items })` component that uses `PageHeader` + a shared `SectionCard`, or retire the sub-hubs (see MGT-HUB redesign).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): none — the page is static server-rendered config.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 columns. An Admin's 5 cards leave one gap in the second row. |
| Tablet 768×1024 | 2 columns. Fine. |
| Mobile 390×844 | 1 column of roughly 150 px cards. The decorative chevron row adds height without information. |

Recommended: on mobile, use compact list rows (icon + title + description, chevron inline right).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-COMM-04 | Card titles not headings; no focus-visible | [page.tsx:54-68](../../src/app/(dashboard)/dashboard/management/community/page.tsx) | Low | `h2` + focus ring |
| MGT-COMM-04 | Hover motion without reduced-motion opt-out | [page.tsx:54](../../src/app/(dashboard)/dashboard/management/community/page.tsx) | Low | `motion-reduce:` variants (DS-02) |
| — | Back link has visible text | [page.tsx:30-36](../../src/app/(dashboard)/dashboard/management/community/page.tsx) | — | No change needed |

## 7. Redesign recommendations

No standalone redesign. Fold this hub into the grouped Management page proposed in [page-management.md › Redesign](page-management.md). That removes the one-card hubs (MGT-COMM-01) and the mixed grouping (MGT-COMM-03).

## 8. Final page assessment

- **Overall quality:** 3/5 — visually fine, but the grouping is weak and the labels don't match their pages.
- **Most important problems:** MGT-COMM-01, MGT-COMM-02, MGT-COMM-03.
- **Redesign priority:** Low (handled by the hub IA change).
- **Unverified areas:** Rendered visuals and the per-role card sets against real role assignments. API error behaviour doesn't apply here (no API calls). Nothing was browser-tested.
