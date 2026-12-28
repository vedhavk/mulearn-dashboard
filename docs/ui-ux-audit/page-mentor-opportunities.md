# Mentor › Opportunities

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mentor/opportunities` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mentor/opportunities/page.tsx) · [opportunities-page.tsx](../../src/features/mentor/opportunities/components/opportunities-page.tsx) · [opportunity-form-dialog.tsx](../../src/features/mentor/opportunities/components/opportunity-form-dialog.tsx) · [use-opportunities.ts](../../src/features/mentor/opportunities/hooks/use-opportunities.ts) |
| Purpose | Let a mentor create, publish, close and archive opportunities (challenge, internship, hackathon, job) for their IG/organisation. (The route metadata says "Browse available mentoring opportunities", which is not what the page does.) |
| Roles with access | `ROLES.MENTOR` (prefix `/dashboard/mentor`). **No sidebar entry and no in-app link anywhere** (grep: only the route file and API endpoints reference the path). |
| Roles tested in browser | Mentor (unverified) at desktop, tablet, mobile; other roles redirected. |
| Sections inspected | Header, search, New Opportunity button and dialog (opened, not submitted), status tabs, empty state, error toasts, table and row actions (source), archive confirm (source). |

## 2. Current UI analysis

- **Overall:** For an unapproved mentor the page fires four list requests (one per tab). All four return 403, and the result is four stacked red toasts over the topbar plus a learner-style "Nothing here. Yet. Curiosity doesn't always find answers…" illustration. Meanwhile the primary "New Opportunity" CTA stays active.
- **Layout & hierarchy:** h1 "Opportunities" with search and CTA on the right, tabs (Published · Closed · Archived · **All** selected), then the content. There is no description of what an "opportunity" is or who sees it.
- **Typography & spacing:** Consistent with siblings (text-2xl h1, shadcn Tabs). Status and type badges show raw enums (`PUBLISHED`, `DRAFT`).
- **Navigation:** An orphan page: reachable only by typing the URL.
- **Component consistency:** `StateDisplay` with the default `no-results` copy (generic search copy) used as a workspace empty state. Errors come only as toasts, not in the page.
- **Usability:** Search triggers four requests per keystroke. The form's blockers appear only inside dropdown placeholders.

![Opportunities at 1440px: 403 → toast + "Nothing here. Yet."](assets/mentor-opportunities/mentor-desktop.png)

## 3. UI/UX issues (Category A)

### MENT-OPP-01 · Access errors shown as four stacked toasts plus a "nothing here" illustration
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Mentor (unverified) |

- **Current problem:** Each tab's query has its own `toast.error` effect ([opportunities-page.tsx:282-304](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). All four run on mount, so the user gets "Failed to load opportunities.", "…closed…", "…archived…", "…published…" stacked over the XP bar and avatar. The body shows `<StateDisplay variant="no-results">` with "Nothing here. Yet. Curiosity doesn't always find answers on the first try. Try a different path and keep exploring." (`:94-95`). The real cause, an unapproved mentor (403), is never stated.
- **Evidence:** Browser probe at 1440×900: 4 toasts with the texts above. [mentor-desktop.png](assets/mentor-opportunities/mentor-desktop.png). On mobile the toast covers the logo and menu button ([mentor-mobile.png](assets/mentor-opportunities/mentor-mobile.png)).
- **User impact:** The page contradicts itself ("failed" vs "nothing here yet"), the toasts hide the account menu, and the user doesn't know what to do.
- **Why this priority:** Confusing primary workflow, and toasts obscure global controls on mobile.
- **Suggested improvement:** Gate the page with the shared mentor locked panel ([page-mentor.md §7](page-mentor.md#7-redesign-recommendations)) and don't fire queries while unapproved. For real errors, show one in-page `QueryErrorState` with Retry, not toasts.

### MENT-OPP-02 · Orphan page: no navigation entry, and not covered by the lock rule
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | All · Mentor |

- **Current problem:** `NAV_ITEMS` has no `mentor-opportunities` entry ([nav-config.ts:381-409](../../src/lib/nav-config.ts)), no Home card links here, and no tour step references it. The Mentoring sidebar group shows Sessions, Task Requests and Mentees only.
- **Evidence:** Sidebar in [mentor-tablet.png](assets/mentor-opportunities/mentor-tablet.png). Grep for `mentor/opportunities` outside API files returns nothing.
- **User impact:** Approved mentors can't discover the feature. Unapproved mentors who find the URL get an unlocked page that fails.
- **Why this priority:** Navigation/IA gap for a whole feature.
- **Suggested improvement:** Add an "Opportunities" row to the Mentoring group (gated like its siblings), or fold it into the mentor workspace as a tab. Fix the route `description`.

### MENT-OPP-03 · "New Opportunity" stays active; blockers hidden in dropdown placeholders
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** The CTA is always enabled ([opportunities-page.tsx:331-334](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). The dialog opens a 10-field form. The only hint that it can't work is the Interest Group select placeholder "No linked IGs — link one from your profile" ([opportunity-form-dialog.tsx:303](../../src/features/mentor/opportunities/components/opportunity-form-dialog.tsx)). That is also wrong: the profile can't link IGs before approval.
- **Evidence:** [mentor-desktop-new-dialog.png](assets/mentor-opportunities/mentor-desktop-new-dialog.png).
- **User impact:** Mentors fill in a long form that will fail, or follow advice that leads nowhere (see MENT-06).
- **Why this priority:** The primary action is a dead end with misleading guidance.
- **Suggested improvement:** Disable the CTA with the `MentorAccessNotice` reason while unapproved. Show a banner at the top of the dialog when the mentor has no IG scope.

### MENT-OPP-04 · Organization dropdown lists every company on the platform
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (UI) / Needs further verification (backend) | 1440×900 · Mentor (unverified) |

- **Current problem:** The "Organization" select is filled from `useCompanies()` ([opportunity-form-dialog.tsx:149, 344-356](../../src/features/mentor/opportunities/components/opportunity-form-dialog.tsx)) and showed every company on the dev backend (nine names, including other test companies) to an unverified IG mentor with no company affiliation.
- **Evidence:** Dialog text captured in the browser probe, [mentor-desktop-new-dialog.png](assets/mentor-opportunities/mentor-desktop-new-dialog.png) (closed select).
- **User impact:** A mentor could appear able to post an opportunity on behalf of any company, which is confusing at best. Whether the backend rejects this wasn't tested (no submits allowed).
- **Why this priority:** Role-appropriateness and possible trust issue; it doesn't block anything.
- **Suggested improvement:** Limit the list to the mentor's own company scopes, or hide the field for IG/freelance mentors. Confirm the backend enforces the same rule.

### MENT-OPP-05 · Tabs: no Draft tab, default tab is last, counts are per page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor |

- **Current problem:** New opportunities are created as `DRAFT`, but the tabs are Published · Closed · Archived · All, with "All" as the default even though it is the last tab ([opportunities-page.tsx:338-351](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). The Published badge counts `published.data.length` (at most 10, the current page), not the total (`:342-346`).
- **Evidence:** Code above, plus tab strip in [mentor-desktop.png](assets/mentor-opportunities/mentor-desktop.png).
- **User impact:** Drafts, the items that need action, have no filter, and the count is wrong once there are more than 10.
- **Why this priority:** Information organisation problem on the page's main control.
- **Suggested improvement:** Tabs: All (default, first) · Drafts · Published · Closed · Archived, with server totals. Use one query filtered by the active tab instead of four parallel queries.

### MENT-OPP-06 · Raw enum labels and a trash icon for "Archive"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed (dialog) / Source-verified (table) | 1440×900 · Mentor |

- **Current problem:** The dialog shows a read-only "Status: DRAFT" field, and table badges render `o.status` / `o.type` verbatim ([opportunities-page.tsx:120-126](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). The archive action uses a `Trash2` icon in destructive red, labelled "Archive" (`:192-205`).
- **Evidence:** [mentor-desktop-new-dialog.png](assets/mentor-opportunities/mentor-desktop-new-dialog.png).
- **User impact:** Shouty labels, and a delete metaphor for a reversible action, which makes mentors hesitate.
- **Why this priority:** Cosmetic and copy issue.
- **Suggested improvement:** Map enums to sentence-case labels ("Draft", "Published"). Use the `Archive` lucide icon in a neutral colour. Drop the read-only Status field from the create form (say "Saved as draft" in the footer).

### MENT-OPP-07 · Tablet: the New Opportunity button is cut off
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Mentor |

- **Current problem:** Header layout switches to a row at `sm` (≥640px) ([opportunities-page.tsx:309-312](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). With the 240px sidebar still visible (DS-16), the 256px search plus the CTA overflow, and the button is cut at the right edge ("+ Ne…").
- **Evidence:** [mentor-tablet.png](assets/mentor-opportunities/mentor-tablet.png). Results JSON `wide: button… r=882` at 768px.
- **User impact:** The primary CTA is unreadable and partly unclickable on tablets.
- **Why this priority:** Clipped primary control.
- **Suggested improvement:** Switch to the row layout at `lg`, or let the search shrink (`min-w-0 flex-1`) and wrap the CTA below. Fixing DS-16 also helps.

## 4. Functional bugs (Category B)

### MENT-OPP-B1 · Search fires four requests per keystroke with no debounce
- **Status:** Confirmed · **Priority:** Medium
- **Steps to reproduce:** 1. Open Opportunities. 2. Type "react" into the search box.
- **Expected:** One request after typing pauses.
- **Actual:** 20 requests to `/mentor/opportunities/` (5 keystrokes × 4 tab queries). `onChange` sets `search` directly and all four `useOpportunities` calls depend on it ([opportunities-page.tsx:238-275, 317-329](../../src/features/mentor/opportunities/components/opportunities-page.tsx)).
- Screenshot: [mentor-desktop-search-toasts.png](assets/mentor-opportunities/mentor-desktop-search-toasts.png).

### MENT-OPP-B2 · Archived opportunities still show Edit and Archive
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Archive an opportunity. 2. Open the Archived tab.
- **Expected:** A Restore action (or none).
- **Actual:** Edit and Archive buttons render for every status ([opportunities-page.tsx:178-205](../../src/features/mentor/opportunities/components/opportunities-page.tsx)). Archiving an archived item is a no-op or an error.

_Backend observations_ (not investigated, not fixed): `403 /mentor/opportunities/?page=1` and `…&status=PUBLISHED|CLOSED|ARCHIVED`, `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`, `400 /company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Layout fine; toasts stack over the XP bar/avatar. |
| Tablet 768×1024 | CTA cut off (MENT-OPP-07). ![Opportunities at 768px](assets/mentor-opportunities/mentor-tablet.png) |
| Mobile 390×844 | Header stacks; search and CTA share a row, so the search placeholder is truncated to "Search opport". The toast covers the logo/menu. ![Opportunities at 390px](assets/mentor-opportunities/mentor-mobile.png) |

The table (when filled) has 4 columns + 3 icon actions, so it needs a card layout on mobile (DS-14).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MENT-OPP-A1 | Search input placeholder-only | Results JSON `unlabeled: input[search]` | Medium | Label / `aria-label` |
| MENT-OPP-A2 | Toast close buttons 19–20px | Results JSON `small: Close toast 20x20` | Low | ≥24px target (global Sonner config) |
| MENT-OPP-A3 | Error conveyed only by transient toasts, not in the page | MENT-OPP-01 | Medium | In-page error region with `role="alert"` |
| MENT-OPP-06 | Destructive red trash icon for a reversible action | source | Low | Neutral Archive icon |

## 7. Redesign recommendations

Apply the shared gate from [page-mentor.md §7](page-mentor.md#7-redesign-recommendations), and give the page a nav entry and a single-query list:

```text
Desktop (approved mentor)
┌──────────────────────────────────────────────────────────────────────────────┐
│ Opportunities                                              [+ New opportunity]│
│ Challenges, internships and jobs you post for learners in your IGs.          │
│ All 12 | Drafts 2 | Published 7 | Closed 2 | Archived 1      [🔍 Search     ] │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ Title / IG                    Type        Status      Ends       Actions  │ │
│ │ Open-source sprint · Web Dev  Challenge   ● Draft     12 Jan  [Publish] ⋯ │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2/5. A reasonable CRUD table underneath, but undiscoverable, noisy on failure, broken on tablet, and the blockers are hidden.
- **Most important problems:** MENT-OPP-01, MENT-OPP-03, MENT-OPP-07, MENT-OPP-02.
- **Redesign priority:** Medium.
- **Unverified areas:** Populated table, publish/close/archive flows and form validation (no data, no submits allowed). Whether the backend accepts any organisation from the dropdown.
