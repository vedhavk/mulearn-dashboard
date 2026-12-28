# Organization Hub

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/page.tsx) · [management-sections.ts](../../src/lib/management-sections.ts) (`ORG_ITEMS`) · [management-items.ts](../../src/lib/management-items.ts) |
| Purpose | Hub linking to organization tools: Manage Organizations, Affiliation, Departments, Transfer, Verification. |
| Roles with access | `MANAGEMENT_ROLES` = Admins, Associate, Fellow ([route-access.ts:145-146](../../src/lib/auth/route-access.ts), [roles.ts](../../src/lib/auth/roles.ts)). Cards are filtered per role ([management-sections.ts:225-263](../../src/lib/management-sections.ts)): Admin sees 5; Fellow sees Affiliation + Departments; Associate sees Affiliation only. Card "Organization Hub" on the Management landing ([management-items.ts:93-96](../../src/lib/management-items.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid. |

## 2. Current UI analysis

- **Overall:** Same hub template as the Verification Portal (identical markup). Works, but card copy doesn't match what the destination pages do, and for non-admins the hub is a one- or two-card detour.
- **Layout & hierarchy:** Back link → `h1 text-3xl` + description → card grid.
- **Typography & spacing:** As Verification Portal (DS-03: `text-3xl` vs `PageHeader` `text-2xl`).
- **Navigation:** Back link to Management present; none of the five destination pages links back here.
- **Component consistency:** Copy-pasted hub markup (see MGT-VER §7).
- **Usability:** Fine for Admin; Associates must click through a hub with a single card.

## 3. UI/UX issues (Category A)

### MGT-ORG-01 · Card descriptions don't match the destination pages (and understate a destructive tool)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Fellow / Associate |

- **Current problem:** In `ORG_ITEMS` ([management-sections.ts:225-263](../../src/lib/management-sections.ts)): "Organization Affiliation — Manage user affiliations with organizations." but the page manages university affiliations for colleges (affiliation `page.tsx:8`, `affiliation-view.tsx:146-148`); "Organization Departments — Manage organizational departments and structure." but the page manages a flat list of academic department names; "Organization Transfer — Handle ownership transfers between organizations." but the page transfers user links/merges orgs and **permanently deletes** the source (transfer `page.tsx:8`); "Organization Verification" opens the "Role Verification" page's "College" tab.
- **Evidence:** Code above.
- **User impact:** Admins pick the wrong tool, and the destructive nature of Transfer isn't signalled before entering.
- **Why this priority:** Misleading navigation copy; one item is destructive.
- **Suggested improvement:** "University affiliations — Universities colleges are affiliated to."; "Departments — Academic department names offered at registration."; "Transfer & merge — Move members to another organization and delete the source. Irreversible." with a `destructive` icon tile; "Organization requests — Review new organizations submitted by users."

_No screenshot: page requires the Admin, Fellow or Associate role, which could not be tested (see README › Limitations)._

### MGT-ORG-02 · Single-card hub for Associates (two cards for Fellows)
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Associate / Fellow |

- **Current problem:** Associates pass `visibleItems.length > 0` with only "Organization Affiliation" visible (`page.tsx:18-24`), so they land on a hub with one card.
- **Evidence:** Code above + roles in `ORG_ITEMS`.
- **User impact:** An extra click every time.
- **Why this priority:** Minor friction.
- **Suggested improvement:** If `visibleItems.length === 1`, `redirect(visibleItems[0].href)`; or link the Management landing card straight to the single destination for that role.

_No screenshot: page requires the Associate or Fellow role, which could not be tested (see README › Limitations)._

### MGT-ORG-03 · Verification card uses a red (destructive) tile; same hub a11y gaps as Verification Portal
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** "Organization Verification" uses `bg-destructive/15 text-destructive` with a `CheckCircle` (`management-sections.ts:262`) while the actually destructive Transfer card is purple (`:254`). Card titles are `<p>` not headings, no explicit `focus-visible` style, hover translate without reduced motion (`page.tsx:57-70`, DS-02, DS-05).
- **Evidence:** Code above.
- **User impact:** Colour meaning is inverted; weaker keyboard/screen-reader navigation.
- **Why this priority:** Cosmetic/minor a11y.
- **Suggested improvement:** Swap colours (Transfer → destructive, Verification → success/brand); apply the MGT-VER-03 fixes in the shared hub component.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `route-access.ts` still lists `/dashboard/management/verify-organizations` and `/dashboard/management/organization-transfer` (`:163`, `:220`), but no pages exist at those paths.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 + 2 cards. |
| Tablet 768×1024 | 2 + 2 + 1. |
| Mobile 390×844 | Single column, full-width link cards. Good. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-03 | Card titles not headings; no focus-visible style; motion | `page.tsx:57-70` | Low | Shared hub fixes |

## 7. Redesign recommendations

None beyond the shared `ManagementHub` extraction described in [page-management-verification.md](page-management-verification.md) §7.

## 8. Final page assessment

- **Overall quality:** 3.5/5 — tidy hub; copy and colour semantics need correcting.
- **Most important problems:** MGT-ORG-01, MGT-ORG-03.
- **Redesign priority:** None.
- **Unverified areas:** Rendered visuals, per-role card sets in a live session, behaviour of API errors (none on this page) — not browser-tested.
