# Manage Problem Statement (detail)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/manage-problem-statements/[id]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/manage-problem-statements/[id]/page.tsx) · [manage-problem-statement-detail-view.tsx](../../src/features/problem-statements/components/manage-problem-statement-detail-view.tsx) · `ProblemStatementAboutSection`, `ProblemStatementFormDialog`, badges and pagination in the same folder · [stat-card.tsx](../../src/components/ui/stat-card.tsx) |
| Purpose | Manage one problem statement: status/availability, edit, publish/unpublish, delete, at-a-glance stats, the "About" content, and the participant roster with submission links. |
| Roles with access | `ROLES.ADMIN`, `ROLES.COMPANY` (inherits the `/dashboard/manage-problem-statements` rule, [route-access.ts:265-267](../../src/lib/auth/route-access.ts)). |
| Roles tested in browser | None (source review only). No statement id was available: the Company test account is unverified and its list call returns 403. |
| Sections inspected | Back link, header (badges, h1, company, updated), action bar (Edit, Publish/Unpublish, ⋯ menu), four StatCards, About section, Participants card (filters, search, table, empty states, pagination), confirm dialogs, loading and error states. |

## 2. Current UI analysis

- **Overall:** A well-organised detail page. There is a hard-coded back link (not `router.back()`), one action bar, clear publish/unpublish confirmations with consequence copy ("Learners can now see this…"), roster filters with counts, and empty states that say what to do next ("Publish this problem statement so learners can start working on it."). It is one of the better management detail pages in the app.
- **Layout & hierarchy:** Back link → badges → h1 title → company · updated → actions (right on `lg`) → 4 stat cards → About → Participants card.
- **Typography & spacing:** h1 `text-2xl md:text-3xl`; the section title "Participants" is a `CardTitle` (div), so the page has h1 only and no h2 (DS-03).
- **Navigation:** "Back to Problem Statements" always goes to the list (good for deep links). The "View Public Page" link only appears for published statements and opens a new tab.
- **Component consistency:** Uses shadcn `Table` (not the legacy shared table), `RowActionButton`, `ConfirmDialog`, `StatCard`, `StateDisplay`. It is consistent with the list page.
- **Usability:** Main risks are the catch-all "not found" state and the roster table on small screens.

## 3. UI/UX issues (Category A)

### MPS-D-01 · Any failure is shown as "Problem statement not found"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Company / Admin |

- **Current problem:** `if (isError || !statement)` renders the 404 illustration with "Problem statement not found. It may have been deleted, or you don't have access to manage it." ([manage-problem-statement-detail-view.tsx:277-286](../../src/features/problem-statements/components/manage-problem-statement-detail-view.tsx)). A 500 or a network error gets the same message, with no Retry. A co-admin (see MPS-05) or a mentor never reaches it anyway, because they are redirected first.
- **Evidence:** Code above.
- **User impact:** A temporary failure looks like a deleted statement, and the user may recreate it.
- **Why this priority:** Misleading state (DS-19 family).
- **Suggested improvement:** Branch on status: 404 → current copy; 403 → permission or verification copy (same as MPS-02); other errors → `QueryErrorState` with Retry.

### MPS-D-02 · Participants roster table has no small-screen layout
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · Company / Admin |

- **Current problem:** Four or five columns (Learner, Status, Solution, Date, [Remove]) in a shadcn `Table`. The Date cell is `whitespace-nowrap` ("Submitted 12 Jan 2027") and the Solution cell is `max-w-64` ([:504-585](../../src/features/problem-statements/components/manage-problem-statement-detail-view.tsx)). On phones this means horizontal scrolling with a hidden scrollbar (DS-14, DS-01).
- **Evidence:** Code above.
- **User impact:** Companies reviewing submissions on mobile can't see the solution link and date together.
- **Why this priority:** Mobile friction on the page's core review task.
- **Suggested improvement:** Below `md`, render one card per participant (name + muID, status badge, solution link, date).

### MPS-D-03 · Section headings aren't headings
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** "Participants" is a `CardTitle` div (`:442`). Check the About section title too. The stat cards' titles are not headings either.
- **Evidence:** Code above.
- **User impact:** Screen-reader users can't jump between sections.
- **Why this priority:** Minor a11y and structure issue.
- **Suggested improvement:** Render the section titles as `h2` (`CardTitle asChild` or an explicit `<h2>`).

### MPS-D-04 · Decorative accent colours on stat cards
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** Trying, Submitted, Deadline and Published each use a different chart accent (`chart-2`, `chart-3`, `chart-4`, `chart-1`, [:385-430](../../src/features/problem-statements/components/manage-problem-statement-detail-view.tsx)) with tinted icon tiles. The colours carry no meaning (DS-13).
- **Evidence:** Code above.
- **User impact:** Visual noise. The Deadline card is the one that needs emphasis when the deadline is close, and colour doesn't provide it.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use one neutral accent, and use colour only for state (e.g. a warning tone when the deadline is under 3 days or has passed).

### MPS-D-05 · New-tab links without warning; repeated "Remove participant" labels
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Company / Admin |

- **Current problem:** "View Public Page" (`:363-370`) and each solution link (`:546-561`) use `target="_blank"` with no visible or SR cue beyond a small ExternalLink icon. The admin-only `RowActionButton label="Remove participant"` is identical on every row (`:573-582`).
- **Evidence:** Code above.
- **User impact:** Unexpected context switches. Screen-reader users can't tell which participant a Remove button belongs to.
- **Why this priority:** Minor a11y.
- **Suggested improvement:** Add `sr-only` "(opens in new tab)" and use `label={\`Remove ${full_name}\`}`.

## 4. Functional bugs (Category B)

No functional bugs found in source review. (The roster page-correction effect at `:198-209` and the post-removal page step at `:251-253` both guard against stranded pages. The two overlap, but the result is correct.)

_Backend observations_: none (page not loaded).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Source: header and actions side by side at `lg`; 4 stat cards in a row. |
| Tablet 768×1024 | Source: actions wrap under the title; stat cards 2×2 (`sm:grid-cols-2`); with the 240px sidebar (DS-16) the roster toolbar (tabs + 256px search) switches to a row at `sm` and may be tight. Needs further verification. |
| Mobile 390×844 | Source: stat cards stack (four ~112px cards before any content); roster table scrolls horizontally (MPS-D-02). |

Recommended: on mobile, collapse the stats into a 2×2 compact grid and move the roster above About (the roster is what companies come back for).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MPS-D-03 | No h2 for sections | :442 | Low | h2 |
| MPS-D-05 | Same "Remove participant" label per row; new-tab links unannounced | :573-582, :363-370, :546-561 | Low | Row-specific labels, sr-only cue |
| MPS-D-A1 | Roster search placeholder-only (shared SearchBar, DS-21) | :466-474 | Medium | Label |
| MPS-D-A2 | "More actions" icon button is named (good) | :355 | — | — |

## 7. Redesign recommendations

None needed. Apply the fixes above.

## 8. Final page assessment

- **Overall quality:** 4/5 (source-only). Clear hierarchy, good copy and confirmations. Error handling and mobile roster are the gaps.
- **Most important problems:** MPS-D-01, MPS-D-02.
- **Redesign priority:** None.
- **Unverified areas:** The whole page in a browser (no accessible statement id: Company account unverified, Admin role not tested). Rendering of long titles and descriptions, the About section, and the edit dialog.
