# Intern My Team

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/team` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/team/page.tsx) · [my-team-client.tsx](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx) · `useMyTeamMembers` in [use-intern.ts:430-436](../../src/features/intern/hooks/use-intern.ts) |
| Purpose | Shows the members of the intern's team (name, MUID, lead badge) with search and pagination. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached from the "My Team" home tile ([active-quests.tsx:53-62](../../src/features/intern/components/active-quests.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back button, header (team name + code + member count), search, member grid, loading/error/empty states, pagination. |

## 2. Current UI analysis

- **Overall:** A small, mostly sound page. It keeps previous data while searching (`keepPreviousData`, [use-intern.ts:434](../../src/features/intern/hooks/use-intern.ts)) and uses the shared `Pagination`. The problems are consistency ones: a Back button no sibling has, plain-text states, and member cards that do nothing.
- **Layout & hierarchy:** Back button → `InternPageHeader` whose `h1` is the team name plus a code badge, with the member count on the right ([my-team-client.tsx:33-59](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)) → search → `sm:grid-cols-2` member cards → pagination.
- **Typography & spacing:** Search is `h-12` with `pl-12` (70), taller than the `h-10` search fields on Tasks and Activity Log.
- **Navigation:** This is the **only** intern sub-page with a Back link (34-38). The sidebar shows nothing active (see INT-HOME-01).
- **Component consistency:** The error and empty states are plain `<p>` elements (78-87), not `StateDisplay`. `Link` wraps `Button` (34-38).
- **Usability:** Members cannot be opened. The leaderboard podium links to `/profile/{muid}`, but these cards do not.

## 3. UI/UX issues (Category A)

### INT-TEAM-01 · Back button exists only here, and is a link wrapped around a button
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** `<Link href="/dashboard/intern"><Button>← Back</Button></Link>` ([my-team-client.tsx:34-38](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)). No other intern sub-page has a back affordance.
- **Evidence:** Compare Leave, Tasks, Timesheet, Leaderboard and Monthly Review: none render a back link.
- **User impact:** Inconsistent navigation, plus two tab stops for one action and invalid HTML (button inside link).
- **Why this priority:** A visible navigation inconsistency across the section.
- **Suggested improvement:** Remove it once the intern sidebar group exists (INT-HOME-01). Or add a shared breadcrumb "Intern › My team" to `InternPageHeader` (eyebrow slot) for every sub-page. If a back link stays, use `<Button asChild variant="ghost"><Link …>Intern dashboard</Link></Button>`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TEAM-02 · Plain-text error and empty states, with no retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The error is a red centred `<p>` with the API message (78-83). The empty state is "No members found." (84-87), whether or not a search is active ([my-team-client.tsx](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)).
- **Evidence:** See DS-11. Tasks on the same section uses `StateDisplay`.
- **User impact:** No retry on failure. An intern with no team assigned sees "No members found" with no explanation of what to do.
- **Why this priority:** Inconsistent and unhelpful states.
- **Suggested improvement:** Error → `StateDisplay variant="error"` with `onRetry={refetch}`. Empty with search → `StateDisplay variant="no-results"`. Empty without search → "You're not on a team yet. Your intern lead assigns teams."

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TEAM-03 · Page heading carries a code badge and no description
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** The `h1` content is `{team.name}` plus a `Badge` with `team.code` inside the heading element ([my-team-client.tsx:43-52](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)), and there is no `description`. While data loads, the heading says "My Team" and then changes to the team name.
- **Evidence:** Lines cited.
- **User impact:** Screen readers read the heading as "Web Dev WD-01". The title shifts after load.
- **Why this priority:** Minor.
- **Suggested improvement:** `eyebrow="My team"`, `title={team.name}`, `description={`Team code ${team.code} · ${count} members`}`. Remove the right-hand count slot.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TEAM-04 · Member cards are dead ends
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Cards are static `div`s ([my-team-client.tsx:94-123](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)). The leaderboard links interns to `/profile/{muid}` ([intern-leaderboard-client.tsx:186](../../src/app/(dashboard)/dashboard/intern/leaderboard/intern-leaderboard-client.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Interns cannot look up a teammate's profile or skills from their own team page.
- **Why this priority:** A missed convenience.
- **Suggested improvement:** Wrap each card in `Link href={/profile/${encodeURIComponent(m.muid)}}` with a focus ring and hover border.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TEAM-05 · Lead badge relies on warning-colour text; initials logic
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** The "Lead" badge is `text-warning border-warning/30` ([my-team-client.tsx:116-121](../../src/app/(dashboard)/dashboard/intern/team/my-team-client.tsx)) (see DS-05). The avatar fallback takes the first two characters of the full name ("PR" for "Priya Raman", 104), not initials, unlike other avatars (e.g. [intern-header.tsx:136-142](../../src/features/intern/components/intern-header.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Low-contrast badge, and initials that differ from the rest of the app.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the neutral `Badge variant="secondary"` with the Crown icon. Compute initials from word starts, as the intern header does.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): Admins have route access but presumably no intern team. What `intern/my-team` returns for them was not checked.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 2-column member grid. The search is capped at `max-w-xl`. Fine. |
| Tablet 768×1024 | Same 2 columns. Fine. |
| Mobile 390×844 | 1 column. Names truncate without a tooltip (108). The pagination block stacks. Fine overall. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-TEAM-01 | `Link` wrapping `Button` | my-team-client.tsx:34-38 | Medium | `Button asChild` |
| A11Y-a | Search input placeholder-only | 63-71 | Medium | `aria-label="Search team members"` (DS-15) |
| A11Y-b | Results not announced after search | 89-125 | Low | `aria-live="polite"` count ("6 members") |
| INT-TEAM-05 | Warning-colour Lead badge | 116-121 | Low | See DS-05 |

## 7. Redesign recommendations

None needed.

## 8. Final page assessment

- **Overall quality:** 3.5/5. Simple and functional, with inconsistent navigation and state handling.
- **Most important problems:** INT-TEAM-01, INT-TEAM-02.
- **Redesign priority:** None.
- **Unverified areas:** Rendered visuals; real data volumes (large teams); behaviour on API errors; behaviour for Admins and for interns without a team. Not browser-tested.
