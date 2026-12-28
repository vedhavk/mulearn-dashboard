# Collaboration invites (incoming)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/collaborations/incoming` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/collaborations/incoming/page.tsx) · [incoming-collaborations-client.tsx](../../src/features/company-jobs/components/collaborations/incoming-collaborations-client.tsx) · [use-company-collaborations.ts](../../src/features/company-jobs/hooks/use-company-collaborations.ts) |
| Purpose | Campus and IG leads accept or decline companies' collaboration invites, and claim open posts for a campus or IG they lead. |
| Roles with access | Campus Lead, or any `"{code} IGLead"` role (`/dashboard/collaborations` prefix, [route-access.ts:259-262](../../src/lib/auth/route-access.ts)). Sidebar "Collaboration Invites" ([nav-config.ts:497-505](../../src/lib/nav-config.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Invitations list (Accept/Decline), Open posts list (Claim), Decline dialog (optional reason), Claim dialog (target select). |

## 2. Current UI analysis

- **Overall:** One of the cleaner pages audited. It has one h1 with a decorative icon marked `aria-hidden` (:85-88), `section aria-labelledby` + `h2` per list (:95-102, :152-159), labelled dialog fields (`Label htmlFor`, :205, :258), per-row pending state (`busy(id)`, :71-72) and clear toasts (use-company-collaborations.ts:99-105). The gaps are information depth, missing loading and error states, and no history.
- **Layout & hierarchy:** h1 → h2 "Invitations" / "Open posts". The cards are `li` elements in a `ul`. Good.
- **Typography & spacing:** `space-y-8`/`space-y-3`. The meta line is `text-xs` (:37). An ad-hoc header (`text-3xl` + icon) instead of `PageHeader` (DS-03).
- **Navigation:** The sidebar label "Collaboration Invites" (title case) vs the h1/tab "Collaboration invites" (sentence case) is a trivial difference. There is a company-side sibling page, "Collaborations" (`/dashboard/company/collaborations`).
- **Component consistency:** A native `<select>` in the Claim dialog (:259-274) instead of the shadcn `Select`. Empty states are ad-hoc dashed boxes (:106-114, :165-167) instead of `StateDisplay` (DS-11).
- **Usability:** Accept takes one click and commits immediately, while Decline asks for confirmation. Descriptions are clamped to 3 lines with no way to read the rest.

## 3. UI/UX issues (Category A)

### COLLAB-IN-01 · Leads can't read the full invite or see who it's for before accepting
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | 1440×900 · Campus Lead |

- **Current problem:** `PostCard` shows company · type · date, the title, and the description with `line-clamp-3` (:37-46). There is no "View details" option, so the rest of the description can't be read. The card ignores `target_type`/`target_org_id` (jobs.types.ts:741-742), so a user who leads a campus *and* an IG can't tell which one the invite is addressed to. `company_logo` and `event_id` are also unused.
- **Evidence:** See lines.
- **User impact:** The primary decision on this page, accepting a commitment on behalf of a campus or IG, is made on partial information.
- **Why this priority:** It confuses the page's primary workflow, and accepting can't be undone from this page.
- **Suggested improvement:** Add a "For: <Campus/IG name>" chip to each card and a "Details" button that opens a `Sheet`/`Dialog` with the full description, company logo and name, linked event, and Accept/Decline in its footer. Alternatively, make the clamp expandable ("Show more").

_No screenshot: page requires the Campus Lead or IG Lead role, which could not be tested (see README › Limitations)._

### COLLAB-IN-02 · Accept commits in one click, with no confirmation and no undo
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Campus Lead |

- **Current problem:** Accept calls `respond.mutate({ accept: true })` directly (:126-128) and the company is notified straight away (toast, use-company-collaborations.ts:104). Decline, the less binding action, gets a dialog (:192-243). Accept and Decline sit side by side as `size="sm"` buttons (:123-142, DS-09).
- **Evidence:** See lines.
- **User impact:** An accidental tap on mobile commits the campus to a partnership, and the invite then disappears from the list.
- **Why this priority:** An inconsistent pattern for a commitment the lead can't easily undo. It doesn't block the task.
- **Suggested improvement:** Accept from the details sheet (COLLAB-IN-01), or show a short `ConfirmDialog` ("Accept on behalf of <Campus>? <Company> will be notified."). Keep Decline's reason dialog.

_No screenshot: page requires the Campus Lead or IG Lead role, which could not be tested (see README › Limitations)._

### COLLAB-IN-03 · Open posts show "No open posts right now" while loading, and failures look empty
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Campus Lead |

- **Current problem:** The Open posts section never checks `discover.isLoading` (:164). During the first fetch it shows the empty message, then flips to the list. Neither query reads `isError`: Invitations show "No invitations waiting for you." on failure (:105-114), and Open posts show "No open posts right now." (:164-167).
- **Evidence:** See lines. DS-11.
- **User impact:** Leads see "nothing waiting" when the API is down, which is exactly when they might miss a time-sensitive invite.
- **Why this priority:** A misleading state on the page's main data.
- **Suggested improvement:** Add a skeleton for `discover.isLoading`. If `isError`, render `InlineErrorFallback` with `refetch` for each section. Use `StateDisplay variant="empty"` for real empties.

_No screenshot: page requires the Campus Lead or IG Lead role, which could not be tested (see README › Limitations)._

### COLLAB-IN-04 · Only the first 20 open posts; no history of answered invites
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · IG Lead |

- **Current problem:** `useDiscoverCollaborations({ page: 1, perPage: 20 })` (:60) with no pagination control. Answered invites drop out after `invalidateQueries` (use-company-collaborations.ts:106), and nothing on the page lists previously accepted or declined collaborations (`status`, `responded_by_name`, `responded_at` exist in the type, jobs.types.ts:744-747).
- **Evidence:** See lines.
- **User impact:** Posts after the 20th are unreachable. Co-leads can't see that a colleague already accepted something, or why it was declined.
- **Why this priority:** Workflow gap and poor information organisation.
- **Suggested improvement:** Add a "Load more" button or `Pagination` under Open posts. Add a third section or tab, "Responded", listing status chip + responded by/at + reason.

_No screenshot: page requires the Campus Lead or IG Lead role, which could not be tested (see README › Limitations)._

### COLLAB-IN-05 · Native `<select>` and ad-hoc header and empty states
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Campus Lead |

- **Current problem:** The Claim dialog uses a raw `<select className="h-10 … rounded-xl">` (:259-274). The header and empty states are hand-rolled.
- **Evidence:** See lines. DS-03, DS-11.
- **User impact:** The control looks different from other selects, especially in dark mode on some OSes.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the shadcn `Select` (or `RadioGroup` when there are 3 targets or fewer, so all options are visible), plus `PageHeader` and `StateDisplay`.

_No screenshot: page requires the Campus Lead or IG Lead role, which could not be tested (see README › Limitations)._

### COLLAB-IN-06 · "Open posts" pops in late for IG leads
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · IG Lead |

- **Current problem:** The whole Open posts section renders only when `targets.length > 0` (:151). `useLeadTargets` resolves asynchronously, so the section appears after the first paint and shifts content.
- **Evidence:** See line.
- **User impact:** Layout shift, and a lead may scroll past before it appears.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Render the section with a skeleton while targets load, and hide it only when targets have resolved to empty.

_No screenshot: page requires the IG Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### COLLAB-IN-B1 · Busy state blocks only the row being answered, not other rows in parallel
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Click Accept on invite A. 2. While it is pending, click Accept on invite B.
- **Expected:** Both requests complete.
- **Actual:** One `useMutation` instance is shared (:61), and `busy(id)` compares against `respond.variables?.id` (:71-72). Firing B overwrites `variables`, so A's buttons re-enable mid-request and A can be submitted twice. Both requests still run, since react-query doesn't cancel the first.

_Backend observations_ (not investigated, not fixed): none.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Cards are text on the left and actions on the right (`sm:flex-row`, :35). Fine. |
| Tablet 768×1024 | Same as desktop. Fine. |
| Mobile 390×844 | Cards stack: text, then the action row (`flex-col`, :35). The `h-8` Accept/Decline buttons sit next to each other with an 8px gap, so a mis-tap is likely (COLLAB-IN-02, DS-09). The dialogs are `sm:max-w-md`, which is fine. The h1 at `text-3xl` with an `h-8` icon may wrap to 2 lines. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| COLLAB-IN-A1 | Accept/Decline buttons don't name the invite (all rows say "Accept") | :123-142 | Medium | `aria-label={\`Accept ${post.title}\`}` or `aria-describedby` → title id |
| COLLAB-IN-A2 | Loading skeleton isn't announced | :103-104 | Low | `aria-busy` on the section |
| — | Good: `aria-labelledby` sections, `aria-hidden` icons, labelled dialog inputs | :95-102, :205, :258 | — | Use as reference |
| — | Touch targets `size="sm"` (DS-09) | | Low | `size="default"` on mobile |

## 7. Redesign recommendations

Not needed. Add a details sheet and a "Responded" history (COLLAB-IN-01, 04):

```text
Collaboration invites
Invitations (2)      Open posts (14)      Responded (9)       ← Tabs
┌ ACME · Co-host event · 3 Dec          For: GEC Thrissur ┐
│ Build-a-thon 2027                                        │
│ We'd like to co-host a 24h build event… [Show more]      │
│                                 [Decline]  [Review & accept] │
└──────────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 3.5/5. Semantically good and simple, but decisions are made on truncated information, loading and error states are wrong, and there is no history.
- **Most important problems:** COLLAB-IN-01, COLLAB-IN-03, COLLAB-IN-02, COLLAB-IN-04.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real data volumes; how the page behaves when the API errors; what `useIncomingCollaborations` returns (pending only, or all statuses).
