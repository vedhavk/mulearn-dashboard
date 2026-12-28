# Interest Groups (IG management list)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/edit-ig` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/edit-ig/page.tsx) · [ig-client.tsx](../../src/features/manage-ig/components/ig-client.tsx) · [ig-grid.tsx](../../src/features/manage-ig/components/ig-grid.tsx) · [ig-card.tsx](../../src/features/manage-ig/components/ig-card.tsx) |
| Purpose | Entry point for Admins and IG Leads to pick an interest group to view or edit (cards link to `/dashboard/edit-ig/[id]`). |
| Roles with access | Admins, IG Lead, or any dynamic `"{code} IGLead"` role ([route-access.ts:91-94](../../src/lib/auth/route-access.ts)). Sidebar item "Interest Groups" in the Management › platform group ([nav-config.ts:535-551](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, error banner, client-side search, card grid, count footer. |

## 2. Current UI analysis

- **Overall:** This is the "manage" entry point, but it is written as a learner discovery page: the h1 is "Discover Interest Groups" and the intro is "Join communities that share your passion…" (ig-client.tsx:21-29). Nothing on the page says it is for editing. There are no edit affordances, no status, and no filter for "my groups".
- **Layout & hierarchy:** One h1 (ig-client.tsx:21), using an ad-hoc header with a gradient Sparkles chip (ig-client.tsx:17-19) instead of `PageHeader` (DS-03, DS-13). Card titles are `h3` (ig-card.tsx:41), so h2 is skipped.
- **Typography & spacing:** `font-black md:text-4xl` h1, which is heavier than other management pages (manage-ig-table.tsx:207 uses `text-2xl font-bold` for the same "Interest Groups" concept).
- **Navigation:** The sidebar label "Interest Groups" is shared with the learner item `/dashboard/interest-groups` and uses the same icon (DS-10). The tab title "Interest Groups" (page.tsx:5) doesn't match the h1 "Discover Interest Groups".
- **Component consistency:** Uses `StateDisplay` for empty (ig-grid.tsx:43-50), which is good, but has an ad-hoc error box (ig-client.tsx:32-41) and imports the route-level `app/loading` component as an inline loader (ig-grid.tsx:4, :38).
- **Usability:** Client-side search by name only. The cards are links (keyboard-OK), but the "View Group" cue appears only on hover (ig-card.tsx:53).

## 3. UI/UX issues (Category A)

### EDIT-IG-01 · The management page uses learner "discover/join" copy
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · IG Lead |

- **Current problem:** The h1 is "Discover Interest Groups" and the intro is "Join communities that share your passion. Connect, learn, and grow with like-minded individuals." (ig-client.tsx:21-29). This sits on a route gated to Admins and IG Leads whose purpose is editing (page.tsx:6 "Browse and manage interest groups").
- **Evidence:** It is the same tone as the learner page. The page offers no "join" action at all.
- **User impact:** IG Leads arriving from the Management sidebar can't tell whether they are on the learner page or the admin one (the two sidebar labels are identical, DS-10).
- **Why this priority:** A confusing label on a primary workflow entry point. The page works, so it isn't blocking.
- **Suggested improvement:** `PageHeader title="Manage Interest Groups" description="Pick a group to edit its details, leads and resources."` Rename the sidebar item to "Manage IGs" to break the duplicate.

_No screenshot: page requires the Admin or IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-02 · IG Leads see every group, not the ones they lead
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Needs further verification | 1440×900 · IG Lead |

- **Current problem:** The list comes from the learner hook `useInterestGroupsList()` (ig-client.tsx:4, :8) with no filter by the user's `"{code} IGLead"` roles. Every card links to its edit page (ig-card.tsx:18).
- **Evidence:** No role-based filtering in ig-client.tsx or ig-grid.tsx.
- **User impact:** An IG Lead has to search through all groups (about 40+) to find their own one or two, and can open groups they may not be allowed to edit. Whether the backend rejects those saves wasn't checked.
- **Why this priority:** Friction in the main task and possible dead ends.
- **Suggested improvement:** For non-Admins, show "Your groups" first (match `group.code` against roles ending in `" IGLead"`) and put the rest under a collapsed "All groups" section, or hide them. Show a "Lead" badge on cards the user can edit.

_No screenshot: page requires the IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-03 · An error shows the error banner and "no results" at the same time
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Admin |

- **Current problem:** When `error` is set, `groups` falls back to `[]` (ig-client.tsx:10). The ad-hoc red box renders (ig-client.tsx:32-41), and `InterestGroupsGrid` still renders `StateDisplay variant="no-results"` with "Check back later for new groups" (ig-grid.tsx:43-50). There is no retry.
- **Evidence:** Both branches render whenever `!isLoading && filteredGroups.length === 0`.
- **User impact:** Contradictory messages ("failed" and "no groups, check back later") with no way to recover except reloading.
- **Why this priority:** A misleading state on the main list (DS-11).
- **Suggested improvement:** If `error`, render only `<InlineErrorFallback onRetry={refetch} />` and skip the grid.

_No screenshot: page requires the Admin or IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-04 · Cards hide the information an editor needs, and the affordance appears only on hover
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Admin |

- **Current problem:** Each card shows category, code, name and member count (ig-card.tsx:22-43). There is no status (active/inactive), no leads, and no last-updated date. The only cue that the card is clickable ("View Group →") is `opacity-0 … group-hover:opacity-100` (ig-card.tsx:53). It never shows on touch or keyboard focus, because there is no `group-focus-visible` class.
- **Evidence:** See lines. The card also says "View Group", while the destination is the edit page.
- **User impact:** Editors can't spot inactive or incomplete groups. Touch and keyboard users get no cue.
- **Why this priority:** Poor information organisation for a management view.
- **Suggested improvement:** Add a status chip and a "Leads: n" line. Always show a "Manage →" cue, or add `group-focus-visible:opacity-100` plus permanent display below `md`. A compact list or table (as in `ManageIGTable`) would suit editors better than marketing cards.

_No screenshot: page requires the Admin or IG Lead role, which could not be tested (see README › Limitations)._

### EDIT-IG-05 · Two "Interest Groups" management screens with different designs
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Admin |

- **Current problem:** Admins also have `/dashboard/management/manage-interest-groups`, which uses `ManageIGTable`: h1 "Interest Groups", a table with status, an active toggle, edit and delete, and CSV export (manage-ig-table.tsx:203-295). This page is a separate card grid with no such controls, but its sidebar label is the same "Interest Groups".
- **Evidence:** manage-interest-groups-client.tsx:3, :17 vs ig-client.tsx.
- **User impact:** Admins have to learn two different screens for the same job, and the sidebar doesn't tell them apart.
- **Why this priority:** Visible inconsistency and duplicated IA.
- **Suggested improvement:** Make `/dashboard/edit-ig` the IG-Lead-scoped view, titled "My Interest Groups" and showing only the user's groups, and send Admins to the management table. Alternatively, reuse `ManageIGTable` here with the create and delete actions hidden for leads.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### EDIT-IG-06 · Decorative gradient icon chip and oversized heading
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Admin |

- **Current problem:** A `bg-linear-to-br from-primary/20 to-primary/10` Sparkles chip (ig-client.tsx:17-19) and an h1 at `md:text-4xl font-black` (ig-client.tsx:21).
- **Evidence:** DS-13, DS-03.
- **User impact:** Looks like a marketing page and doesn't match other management headers.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `PageHeader` with no icon chip.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found. EDIT-IG-03, the double state, is filed as UI/UX because the logic does what it says but the result is misleading.

_Backend observations_ (not investigated, not fixed): whether the IG update endpoint rejects edits by a lead of a different IG.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column card grid (`lg:grid-cols-4`, ig-grid.tsx:54). Fine. |
| Tablet 768×1024 | 2 columns (`sm:grid-cols-2`). Fine. |
| Mobile 390×844 | 1 column. The h1 scales `text-2xl` and the intro is `text-base`, which is fine. The hover-only "View Group" cue never appears (EDIT-IG-04). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| EDIT-IG-A1 | Heading skip: h1 → h3 card titles; the error box also uses h3 | ig-card.tsx:41, ig-client.tsx:34 | Low | h2 for card titles, or no heading |
| EDIT-IG-04 | Hover-only affordance, invisible on focus and touch | ig-card.tsx:53 | Medium | `group-focus-visible:opacity-100` |
| EDIT-IG-A2 | Card link's accessible name is all of its text concatenated (category, code, name, members, "View Group") | ig-card.tsx:17-56 | Low | `aria-label={\`Manage ${group.name}\`}` on the Link |
| — | Search has `aria-label="Search"` (SearchInput.tsx:26), which is OK but generic | | Low | "Search interest groups" |

## 7. Redesign recommendations

Not a full redesign. Re-scope the page as **"My Interest Groups"** for leads:

```text
┌ PageHeader: Manage Interest Groups ─────────────── [Search…] ┐
│ Pick a group to edit its details, leads and resources.       │
└──────────────────────────────────────────────────────────────┘
Your groups (2)
┌ Web Development  WD  ● Active ┐ ┌ AI  AI  ● Active ┐
│ 1,240 members · 3 leads       │ │ 980 members      │
│ Updated 12 Dec   Manage →     │ │ ...  Manage →    │
└───────────────────────────────┘ └──────────────────┘
▸ All groups (42)   (collapsed, Admin only expanded)
```

## 8. Final page assessment

- **Overall quality:** 2.5/5. Simple and keyboard-reachable, but the copy and content fit a learner page, not a management tool, and it duplicates the admin IG table.
- **Most important problems:** EDIT-IG-01, EDIT-IG-02, EDIT-IG-05, EDIT-IG-03.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real data volumes (number of groups); how the page behaves when the API errors; which groups the backend returns for an IG Lead.
