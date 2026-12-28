# Teams (Manage Interns)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interns/teams` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/teams/page.tsx) · [teams-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/teams/teams-client.tsx) |
| Purpose | Admins create, edit, activate/deactivate intern teams; Intern Leads see their team and edit its description. |
| Roles with access | Admins, Intern Lead (`INTERN_MANAGEMENT_ROLES` via the manage-interns prefix, [route-access.ts:136-137](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:10`). Create / activate / "Show inactive" are admin-only (`useIsInternAdmin`, `teams-client.tsx:53`). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + "New Team", search/sort/"Show inactive" bar, team card grid, pagination, New/Edit dialog, activate/deactivate `ConfirmDialog`. |

## 2. Current UI analysis

- **Overall:** The cleanest of the intern pages: card grid, labelled form fields, a real `ConfirmDialog`, per-card pending lock. Remaining issues are header consistency, a "click then get told no" deactivate flow, and alarming red buttons.
- **Layout & hierarchy:** Header → toolbar → 1/2/3-column card grid → pagination. Each card: name, code + status chips, actions, description, counts, lead chips.
- **Typography & spacing:** `h2 text-2xl` + 40 px icon + italic tagline, same as siblings; cards `p-5 rounded-2xl`.
- **Navigation:** No back link to Manage Interns.
- **Component consistency:** Uses `ConfirmDialog`, `Badge`, `Label` properly; Edit is a `title`-only icon button; Deactivate uses the `destructive` button variant (DS-06).
- **Usability:** Intern Leads see a search + sort toolbar for what is described as "Your team" (one card).

## 3. UI/UX issues (Category A)

### MGT-INT-TEAMS-01 · Ad-hoc header (`h2`, large icon) and no way back to Manage Interns
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `<h2 className="text-2xl …"><Users className="w-10 h-10"/>Teams</h2>` with italic tagline (`teams-client.tsx:139-147`); no `h1`, no `PageHeader` (DS-03), no back link/breadcrumb.
- **Evidence:** Code above.
- **User impact:** Orientation and heading structure; users rely on browser Back.
- **Why this priority:** Navigation/consistency friction.
- **Suggested improvement:** `PageHeader title="Intern teams" action={isAdmin && <Button>New team</Button>}` plus the shared intern sub-nav (MGT-INT-02).

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-02 · Deactivate is clickable even when it can't succeed; the reason arrives as a toast
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** For an active team with members, clicking Deactivate shows `toast.error("Reassign the N members before deactivating the team.")` and does nothing (`teams-client.tsx:270-279`).
- **Evidence:** Code above.
- **User impact:** Trial-and-error; the transient toast is easy to miss and not announced reliably.
- **Why this priority:** Workflow friction on a management action.
- **Suggested improvement:** Disable the button when `member_count > 0` and show the reason persistently: a `Tooltip` on a wrapper span ("Reassign 4 members first") or helper text under the counts, with a link to Manage Interns filtered by this team.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-03 · Solid red "Deactivate" on every active card for a reversible action
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `variant={team.is_active ? "destructive" : "default"}` (`:267`) puts a filled red button on every active team, while the confirm dialog itself uses `variant="warning"` (`:410`) and describes a reversible change. The destructive variant's text colour token is undefined (DS-06).
- **Evidence:** Code above.
- **User impact:** A grid of red buttons reads as danger everywhere and draws the eye away from content; possible unreadable label colour.
- **Why this priority:** Visible inconsistency with the action's real severity.
- **Suggested improvement:** Use `variant="outline"` (or a `Switch` labelled "Active" with `aria-label="Active: {team}"`) and keep the confirm dialog as the safeguard.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-04 · Edit icon button and Sort select have no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Edit is `<Button size="icon-sm" title="Edit team">` with only an icon (`:256-263`); the sort `SelectTrigger` has no label (`:180-182`); search is placeholder-only (`:163-171`, DS-15).
- **Evidence:** Code above. (The Deactivate button, by contrast, has a good `aria-label`, `:269`.)
- **User impact:** Screen-reader users hear "button" for every card's edit action.
- **Why this priority:** Unnamed control repeated per card.
- **Suggested improvement:** `aria-label={\`Edit ${team.name}\`}` (or `RowActionButton`), `aria-label="Sort teams"`, `aria-label="Search teams"`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-05 · Form shows one error at a time, not tied to fields; spinner-only Save
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** `teamSchema` errors are reduced to the first message in a single paragraph below the form (`:113-116`, `:379-383`), not linked via `aria-describedby`; no required markers on Name/Code; Save becomes an icon-only spinner while saving (`:393`).
- **Evidence:** Code above.
- **User impact:** Users fix errors one round-trip at a time; screen readers lose the button name while pending.
- **Why this priority:** Minor form friction (labels themselves are correct).
- **Suggested improvement:** RHF + `FormMessage` per field, `*` on required fields, button text "Saving…" next to the spinner.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-06 · Intern Leads get a list toolbar for a single team
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern Lead |

- **Current problem:** For non-admins the subtitle is "Your team. You can edit its description." (`:144-146`) yet the search box and sort select still render (`:160-190`).
- **Evidence:** Code above.
- **User impact:** Pointless controls; suggests leads can browse other teams.
- **Why this priority:** Cosmetic clutter.
- **Suggested improvement:** Hide the toolbar when `!isAdmin`; render the lead's team as a single detail card with an inline "Edit description" button.

_No screenshot: page requires the Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TEAMS-07 · Status and lead chips rely on low-contrast colour; plain empty state
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Active/Inactive chips are `text-success` / `text-destructive` outline badges (`:238-252`); lead chips `text-warning` (`:302-310`) with MUID only in `title` (DS-05). Empty state is a bare "No teams found." paragraph with no action (`:215-218`, DS-11).
- **Evidence:** Code above.
- **User impact:** Hard-to-read chips; first-time admins get no guidance.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Accessible badge variants; `StateDisplay` with "Create your first team" CTA for admins.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-INT-TEAMS-B1 · Team list API errors show "No teams found."
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useManageTeams` fail.
- **Expected:** Error state with retry.
- **Actual:** Only `data`/`isLoading` are read (`teams-client.tsx:66`); the empty branch (`:215-218`) renders, telling admins there are no teams (DS-11).

_Backend observations_ (not investigated, not fixed): deactivation is refused with 409 while a team has members (comment at `:272`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column card grid, toolbar one row. Good. |
| Tablet 768×1024 | 2 columns; toolbar row with fixed `w-40` sort select. Good. |
| Mobile 390×844 | 1 column; header action and toolbar stack. Card header row (name + Edit + Deactivate) can squeeze long names (`truncate` handles it). Buttons are `sm`/`icon-sm` (< 44 px, DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-INT-TEAMS-01 | No `h1` | `teams-client.tsx:139` | Medium | `PageHeader` |
| MGT-INT-TEAMS-04 | Unnamed Edit button, sort select, search | `:256-263`, `:180`, `:163` | Medium | `aria-label`s |
| MGT-INT-TEAMS-02 | Error only as toast | `:273-277` | Medium | Persistent reason |
| MGT-INT-TEAMS-05 | Form error not linked to fields | `:379-383` | Low | `FormMessage` |
| MGT-INT-TEAMS-07 | Colour-only-ish low-contrast chips | DS-05 | Low | Accessible variants |

## 7. Redesign recommendations

Not required.

## 8. Final page assessment

- **Overall quality:** 4/5 — clear card layout and proper confirmation; small consistency and a11y gaps.
- **Most important problems:** MGT-INT-TEAMS-02, MGT-INT-TEAMS-03, MGT-INT-TEAMS-04, MGT-INT-TEAMS-B1.
- **Redesign priority:** None.
- **Unverified areas:** Rendered visuals, real data volumes (number of teams/leads per card), behaviour of API errors — not browser-tested.
