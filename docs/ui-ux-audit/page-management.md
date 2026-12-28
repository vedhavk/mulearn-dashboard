# Management (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/page.tsx) · [management-search.tsx](../../src/app/(dashboard)/dashboard/management/management-search.tsx) · modules from [management-items.ts](../../src/lib/management-items.ts) · searchable pages from [management-sections.ts](../../src/lib/management-sections.ts) |
| Purpose | Landing grid of the admin "modules" (User Management, Verification Portal, Task Hub, Organization Hub, Community Settings, System & Configurations, Homepage, Notifications…), with a search box that also finds the pages inside each module. |
| Roles with access | Route: `MANAGEMENT_HUB_ROLES` = Admin, Associate, Fellow, Intern Lead, Tech Team, Discord Moderator ([route-access.ts:97-99](../../src/lib/auth/route-access.ts), [roles.ts:153-160](../../src/lib/auth/roles.ts)). Sidebar entry "Management" ([nav-config.ts:554-561](../../src/lib/nav-config.ts)). Module cards are filtered per role or capability ([management-items.ts:139-148](../../src/lib/management-items.ts)): **Admin** sees all 10; **Associate / Fellow** see User Management, Organization Hub, Community Settings, System & Configurations, Homepage; **Intern Lead** sees User Management; **Tech Team** sees System & Configurations; **Discord Moderator** sees Community Settings. Users with no module are redirected to `/dashboard?unauthorized=true` ([page.tsx:100-102](../../src/app/(dashboard)/dashboard/management/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Page header, module card grid, search box (`/` shortcut, Enter-to-open, results split into Modules / Pages), section de-duplication, information architecture against the sidebar. |

## 2. Current UI analysis

- **Overall:** A tidy, responsive card grid with a useful keyboard search. The problems are in the information architecture behind it: modules overlap, the same destination is reachable under several names, and some cards lead to pages the user cannot open.
- **Layout & hierarchy:** `h1` + subtitle ([page.tsx:141-147](../../src/app/(dashboard)/dashboard/management/page.tsx)), then the search box and a `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4` grid ([management-search.tsx:118](../../src/app/(dashboard)/dashboard/management/management-search.tsx)). Pages (sections) are only shown while searching ([management-search.tsx:80](../../src/app/(dashboard)/dashboard/management/management-search.tsx)).
- **Typography & spacing:** Ad-hoc `text-3xl font-bold tracking-tight` header instead of `PageHeader` (DS-03). Card titles are `h3` with no `h2` above them unless a search is active ([page.tsx:44](../../src/app/(dashboard)/dashboard/management/page.tsx), [management-search.tsx:113-117](../../src/app/(dashboard)/dashboard/management/management-search.tsx)). The module list line on page results is `text-[11px]` ([page.tsx:85](../../src/app/(dashboard)/dashboard/management/page.tsx), DS-04).
- **Navigation:** Root of the admin area; sub-hubs link back with "Back to Management". Some modules are also first-level sidebar items (see MGT-HUB-02).
- **Component consistency:** Module cards (`ModuleCard`, `p-6`, `h3`) differ from the cards on the sub-hubs (`p-5`, title as `<p>`, chevron footer, hover lift) — compare [page.tsx:28-58](../../src/app/(dashboard)/dashboard/management/page.tsx) with [community/page.tsx:52-84](../../src/app/(dashboard)/dashboard/management/community/page.tsx).
- **Usability:** Search is good (title matches rank first, Enter opens the top result, Esc clears). Module naming and grouping make it hard to predict where a page lives.

## 3. UI/UX issues (Category A)

### MGT-HUB-01 · Same destination listed under several modules and names
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Section de-duplication is by `href` ([page.tsx:118-127](../../src/app/(dashboard)/dashboard/management/page.tsx)). The unified Role Verification page has three different hrefs: "Role Verification" in Verification Portal → `/role-verification` ([management-sections.ts:100-108](../../src/lib/management-sections.ts)), "Role Verification" in User Management → `?tab=enabler` ([management-sections.ts:89-96](../../src/lib/management-sections.ts)), and "Organization Verification" in Organization Hub → `?tab=college` ([management-sections.ts:257-264](../../src/lib/management-sections.ts)). "Task Verification" is listed in both the Verification Portal and the Task Hub ([management-sections.ts:118-125](../../src/lib/management-sections.ts), [161-168](../../src/lib/management-sections.ts)).
- **Evidence:** Searching "verification" returns two cards both titled "Role Verification" with different descriptions, plus "Organization Verification", all opening the same page.
- **User impact:** Admins can't tell whether these are different queues. It also suggests that verification is spread across modules when it was merged into one page.
- **Why this priority:** Poor information organisation on the main admin entry point.
- **Suggested improvement:** Keep verification only under **Verification Portal**: one "Role Verification" entry, plus one search alias per tab ("Mentor / Enabler / College / Company verification" → `verificationTabHref(tab)`) whose subtitle says "Role Verification › College tab". Remove the Role Verification entry from `USER_MANAGEMENT_ITEMS` and the Organization Verification entry from `ORG_ITEMS`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-02 · Hub duplicates sidebar items and mixes taxonomies
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Problem Statements" and "Notifications" are hub modules ([management-items.ts:81-90](../../src/lib/management-items.ts), [126-135](../../src/lib/management-items.ts)) and also first-level sidebar items next to "Management" ([nav-config.ts:562-581](../../src/lib/nav-config.ts)). The modules are a mix of entity groups ("User Management", "Organization Hub"), workflow groups ("Verification Portal") and single destinations ("Homepage", which holds one page).
- **Evidence:** Verification of tasks/orgs/roles exists both as a workflow module and inside entity modules (MGT-HUB-01). Problem Statements sits in the hub, but other content tools such as Manage Events and Url Shortener sit only in the sidebar ([nav-config.ts:582-600](../../src/lib/nav-config.ts)).
- **User impact:** There are two navigation systems with different contents, so admins have to learn both. The doc comment says the sidebar renders an "inline hub dropdown" from the same list ([management-items.ts:7](../../src/lib/management-items.ts)), but no client code imports `MANAGEMENT_ITEMS` any more, so the two lists already drift.
- **Why this priority:** Navigation friction and poor information organisation.
- **Suggested improvement:** Use one taxonomy and make the hub the single source for the sidebar "Management" group. Proposed groups: **People** (Users, Roles, Interns), **Verification** (role/session/task queues), **Learning content** (Tasks, Achievements, Problem Statements), **Community** (Interest Groups, Channels, Discord, Locations), **Organizations** (orgs, departments, transfers, college levels), **Site & comms** (Homepage/Career Labs, Notifications), **System** (Features, Karma Vouchers, Error Log, Dynamic Types). Remove Problem Statements and Notifications from the sidebar for Admins, or remove them from the hub, but not keep both.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-03 · Inconsistent module names and descriptions that don't match their contents
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all roles |

- **Current problem:** Module names use four patterns: "… Hub" (Task Hub, Organization Hub), "… Portal", "Manage …" (Manage Achievements), and "… Settings / & Configurations". Descriptions promise pages that are elsewhere or named differently. Community Settings says "…channels, and Discord moderation" ([management-items.ts:104](../../src/lib/management-items.ts)) but its own subtitle says "…and integrations" ([community/page.tsx:42-43](../../src/app/(dashboard)/dashboard/management/community/page.tsx)). Organization Hub promises "verifications" ([management-items.ts:95](../../src/lib/management-items.ts)), but that card now opens Role Verification. User Management promises "role permissions" ([management-items.ts:50](../../src/lib/management-items.ts)), but Manage Roles has no permission editor.
- **Evidence:** See the cited lines.
- **User impact:** The descriptions don't tell users where a page lives.
- **Why this priority:** Visible inconsistency across the main admin entry point.
- **Suggested improvement:** Name every module with a plain noun phrase: "Users & Roles", "Verification", "Tasks", "Achievements", "Organizations", "Community", "System", "Homepage". Generate each description from the titles of the sections the user can see, e.g. `sections.map(s => s.title).join(", ")`, so it is always accurate.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-04 · "Open Module" affordance only appears on mouse hover; no focus style
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Mobile/keyboard · all roles |

- **Current problem:** The "Open Module →" footer is `opacity-0 … group-hover:opacity-100` ([page.tsx:50-53](../../src/app/(dashboard)/dashboard/management/page.tsx)). The card link has hover ring/shadow styles but no `focus-visible:` style ([page.tsx:30-33](../../src/app/(dashboard)/dashboard/management/page.tsx), [66-68](../../src/app/(dashboard)/dashboard/management/page.tsx)).
- **Evidence:** There are no `group-focus-visible` or `focus-visible` classes in either card.
- **User impact:** Touch and keyboard users never see the affordance. Keyboard users rely on the default outline to find the focused card.
- **Why this priority:** Accessibility and discoverability friction on the main entry point.
- **Suggested improvement:** Drop the hover-only footer (the whole card is a link), or show it permanently in `text-muted-foreground`. Add `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2` to both cards.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-05 · Search can't find Homepage / Career Labs and doesn't announce results
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** Searchable pages come from `SECTIONS_BY_MODULE` ([management-sections.ts:346-356](../../src/lib/management-sections.ts)). The Homepage module keeps its items in a local array ([homepage/page.tsx:24-32](../../src/app/(dashboard)/dashboard/management/homepage/page.tsx)), so "career" or "hiring" returns nothing. The result count isn't announced (no `aria-live`), and nothing shows which result Enter will open ([management-search.tsx:83](../../src/app/(dashboard)/dashboard/management/management-search.tsx), [95](../../src/app/(dashboard)/dashboard/management/management-search.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins searching for Career Labs conclude it doesn't exist. Screen-reader users get no feedback while typing.
- **Why this priority:** It breaks the hub's main shortcut for some pages.
- **Suggested improvement:** Move `HOMEPAGE_ITEMS` into `management-sections.ts` and register it in `SECTIONS_BY_MODULE`. Add `<p aria-live="polite" className="sr-only">{results.length} results</p>`. Highlight the first result card (`ring-2 ring-primary`) with a "↵ to open" hint.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-06 · Heading levels skip from h1 to h3
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · screen-reader users |

- **Current problem:** Card titles are `h3` ([page.tsx:44](../../src/app/(dashboard)/dashboard/management/page.tsx), [79](../../src/app/(dashboard)/dashboard/management/page.tsx)). The "Modules" `h2` only renders while searching ([management-search.tsx:113-117](../../src/app/(dashboard)/dashboard/management/management-search.tsx)).
- **Evidence:** The default view is h1 → h3.
- **User impact:** Heading navigation is slightly confusing.
- **Why this priority:** Minor semantic problem.
- **Suggested improvement:** Always render the "Modules" `h2` (`sr-only` when not searching), or make the card titles `h2`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-HUB-07 · Module colours carry no meaning
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** The icon tiles reuse chart tokens arbitrarily: `chart-1` twice, `chart-2` twice, `chart-3` twice, `chart-5` twice ([management-items.ts:52-123](../../src/lib/management-items.ts)). The sub-hub cards use status tokens (`warning`, `success`, `destructive`) decoratively ([management-sections.ts:70-78](../../src/lib/management-sections.ts), [300-307](../../src/lib/management-sections.ts)), so Discord Moderation is "red" and Manage Users is "orange".
- **Evidence:** See the cited lines (related to DS-08 and DS-13).
- **User impact:** The status colours read as warnings or errors.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use one neutral tile (`bg-muted text-foreground`) for every card. Keep `destructive` and `warning` for status only.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-HUB-B1 · "User Management" card shown to Associates and Fellows leads to an "unauthorized" bounce
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in as an Associate or Fellow. 2. Open Management. 3. Click "User Management".
- **Expected:** The card is shown only to roles that can open at least one page inside it.
- **Actual:** The card is visible to `USER_MANAGEMENT_HUB_ROLES` (Admin, Associate, Intern Lead, Fellow; [management-items.ts:53](../../src/lib/management-items.ts), [roles.ts:127-132](../../src/lib/auth/roles.ts)). Every section inside needs Admin or Intern Lead ([management-sections.ts:64-97](../../src/lib/management-sections.ts)), so the sub-hub redirects back to `/dashboard/management?unauthorized=true` ([user-management/page.tsx:17-23](../../src/app/(dashboard)/dashboard/management/user-management/page.tsx)) and shows an error toast.
- Fix: in `getVisibleManagementItems`, also require `SECTIONS_BY_MODULE[item.path]` (when present) to contain at least one section the user can open. Alternatively, remove Associate and Fellow from `USER_MANAGEMENT_HUB_ROLES`.

_Backend observations_ (not investigated, not fixed): none — the page makes no API calls.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column grid. An Admin's 10 cards fit in 3 rows. |
| Tablet 768×1024 | 2 columns, so 5 rows of tall `p-6` cards. Acceptable. |
| Mobile 390×844 | 1 column. Each module card is about 170 px tall (12×12 icon, title, 2-line description, hidden footer), so an Admin scrolls about 1,700 px. The search box helps but sits above a long list. |

Recommended: below `sm`, render the modules as a compact list (`flex items-center gap-3 p-3`, icon 8×8, title + one-line description) and remove the empty `mt-4` footer.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-HUB-04 | Hover-only affordance, no focus-visible ring | [page.tsx:30-53](../../src/app/(dashboard)/dashboard/management/page.tsx) | Medium | Permanent affordance + `focus-visible:ring-2` |
| MGT-HUB-05 | Search results not announced | [management-search.tsx:105-138](../../src/app/(dashboard)/dashboard/management/management-search.tsx) | Medium | `aria-live="polite"` result count |
| MGT-HUB-06 | h1 → h3 skip | [page.tsx:44](../../src/app/(dashboard)/dashboard/management/page.tsx) | Low | Always-present `h2` |
| — | 11px module line | [page.tsx:85](../../src/app/(dashboard)/dashboard/management/page.tsx) | Low | `text-xs` (DS-04) |
| — | Search input is labelled | `aria-label` at [management-search.tsx:99](../../src/app/(dashboard)/dashboard/management/management-search.tsx) | — | No change needed |

## 7. Redesign recommendations

The page doesn't need a visual redesign, but its **information architecture** does. Group modules by what admins manage, show every section inline, and drop the extra sub-hub click:

```text
Management                                   [ / Jump to a page…        ]
───────────────────────────────────────────────────────────────────────────
PEOPLE                 VERIFICATION            LEARNING CONTENT
 Users                  Role verification (4)   Tasks
 Roles                  Session verification    Achievements
 Interns                Task verification       Problem statements
COMMUNITY              ORGANIZATIONS           SITE & SYSTEM
 Interest groups        Organizations           Homepage › Career Labs
 Channels               Departments · Transfers Notifications
 Discord moderation     College levels          Features · Karma vouchers
 Locations                                      Error log · Dynamic types
```

- Build the page from one `MANAGEMENT_GROUPS` config (group → sections with roles). Hide a group when the user can open none of its sections, which fixes MGT-HUB-B1, MGT-SYS-01 and MGT-COMM-01.
- Each section is a single link row (icon + title + optional pending count badge). A section appears once (fixes MGT-HUB-01).
- Retire the sub-hub pages (`/community`, `/user-management`, `/system`, `/homepage`) or redirect them to `/dashboard/management#group`.
- Generate the sidebar "Management" group from the same config (fixes MGT-HUB-02).

## 8. Final page assessment

- **Overall quality:** 3.5/5 — the page looks clean and the search is good, but the module structure is confusing and duplicates the sidebar.
- **Most important problems:** MGT-HUB-B1, MGT-HUB-01, MGT-HUB-02, MGT-HUB-05.
- **Redesign priority:** Medium (information architecture only).
- **Unverified areas:** Rendered visuals, real per-role card counts against live role data, the behaviour of the unauthorized toast after the redirect, and the behaviour of API errors (none are expected; the page is server-rendered from static config). Nothing was browser-tested.
