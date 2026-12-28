# Talent Pool

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/talent-pool` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/talent-pool/page.tsx) · [talent-pool-client.tsx](../../src/app/(dashboard)/dashboard/talent-pool/talent-pool-client.tsx) (861 lines) · [company-access-gate.tsx](../../src/features/company-jobs/components/company-access-gate.tsx) · [company-access-states.tsx](../../src/features/company-jobs/components/company-access-states.tsx) · [company-status-guard.tsx](../../src/features/company-jobs/components/company-status-guard.tsx) |
| Purpose | Companies discover learners (by karma, level, IG, achievements), shortlist them and view insights. |
| Roles with access | Route open to all signed-in users; `CompanyAccessGate capability="viewTalentPool"` (page.tsx:12) shows a lock screen to non-company users. Sidebar item shown to company actors ([nav-config.ts:358-368](../../src/lib/nav-config.ts)) and rendered **locked** until the company is verified (`isCompanyFeatureItem`, nav-config.ts:175-177). |
| Roles tested in browser | Learner (desktop, tablet, mobile), Mentor, Enabler (desktop) → lock screen. Company (unverified) desktop + tablet → real page; Filters menu, Shortlisted and Insights tabs opened. |
| Sections inspected | Lock screen; header, tabs, search, Filters dropdown, error states, sidebar item state. |

## 2. Current UI analysis

- **Overall:** Two very different experiences, neither of which tells the user what to do next. Non-company users get a generic lock screen. The unverified company gets the full page, then three "Failed to load …" errors.
- **Layout & hierarchy:** Company view: one `h1` "Talent Pool" + description, tabs, toolbar, results area. Lock screen: `h2` only (h1 count 0).
- **Typography & spacing:** Filter menu items `text-xs`; badge counts `text-[10px]`; shortlist card labels `text-[10px]` uppercase (client.tsx:452) (DS-04).
- **Navigation:** For the company account the sidebar shows Talent Pool with a lock icon, yet clicking it opens the page; the active state is unreadable (TP-02).
- **Component consistency:** The lock screen and `CompanyStatusGuard` pending screen are shared components, but this page uses only the first.
- **Usability:** Sort is inside "Filters"; every filter choice closes the menu; the achievement filter placeholder says "Achievement UUID".

## 3. UI/UX issues (Category A)

### TP-01 · Unverified company sees only "Failed to load…" with no explanation
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024 · Company (unverified) |

- **Current problem:** `CompanyAccessGate` checks the actor's role but not company verification (company-access-gate.tsx:31-49). Company job pages wrap content in `CompanyStatusGuard` (e.g. company-jobs-client.tsx:61), which shows a pending/rejected explanation; Talent Pool does not. The API returns 400 and every tab shows a generic error.
- **Evidence:** `company-desktop.png` ("Failed to load learners. Please try again."), `company-desktop-insights.png` ("Failed to load insights…"); failing calls `400 company/mulearners/` and `400 company/mulearners/shortlist/` in results JSON.
- **User impact:** A new company owner's most valuable feature looks broken; "try again" can't succeed until verification; they don't learn that verification is pending or how long it takes.
- **Why this priority:** Blocks the task with a misleading message.
- **Suggested improvement:** Wrap `TalentPoolPageClient` in `CompanyStatusGuard` (same as jobs), and map a 400/403 "company not verified" response to that state in the hook.

![Talent Pool as an unverified Company at 1440px](assets/talent-pool/company-desktop.png)

### TP-02 · Sidebar marks the item "locked", but it opens; active locked item is unreadable
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** The item shows a lock icon (company feature not verified) but still navigates. When active, it renders near-white text (`lab(98)`) on brand blue at `opacity: 0.7` (computed in browser).
- **Evidence:** Screenshot: the active "Talent Pool" pill is a pale blue bar with invisible text. Other company items (Job Management, Task Management) are also locked.
- **User impact:** Mixed signals (locked vs usable) and the current-page indicator can't be read.
- **Why this priority:** Visible inconsistency + contrast failure in global navigation.
- **Suggested improvement:** Either make locked items non-navigable with a tooltip ("Available after your company is verified") or let them open the pending-state page (TP-01) — but then drop opacity on the active state so text is legible.

### TP-03 · Lock screen for non-company users is generic and has no h1
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Mentor, Enabler |

- **Current problem:** "You're not part of a company on muLearn" (company-access-states.tsx:61) — "muLearn" spelling (DS-24); `h2` only, no page title; doesn't say what Talent Pool is; the only action is "Back to dashboard".
- **Evidence:** `student-desktop.png`; automated `h1: 0`.
- **User impact:** Learners who follow a shared link don't know what they're missing or whether they could get access; screen readers find no page heading.
- **Why this priority:** Poor explanation of a permission state.
- **Suggested improvement:** h1 "Talent Pool", one sentence on what it is ("Companies use Talent Pool to find μLearners"), and role-appropriate actions: "Register your company" for anyone, pending invitations (already supported via `CompanyInvitationsPanel`) for invitees. Spell "μLearn".

![Talent Pool lock screen for a Learner](assets/talent-pool/student-desktop.png)

### TP-04 · Error states have no Retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** Three hand-built error cards say "Please try again" with no button (client.tsx:377-388, 493-503, 773-783).
- **Evidence:** Screenshots.
- **User impact:** Users must reload the whole page.
- **Why this priority:** Friction; inconsistent with `StateDisplay` errors elsewhere (DS-11).
- **Suggested improvement:** `StateDisplay variant="error" action={<Button onClick={refetch}>Retry</Button>}`.

### TP-05 · Filters menu: sort mixed in, closes after every choice, jargon placeholder
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** "Sort By" radio group lives inside the "Filters" dropdown (client.tsx:156-171); each selection calls `setOpen(false)` (e.g. line 161, 302) so setting three filters needs three openings; Karma Min/Max are placeholder-only; the achievements select placeholder is "Achievement UUID" (line 310).
- **Evidence:** `company-desktop-filters-open.png`; source.
- **User impact:** Tedious multi-filter workflow; recruiters see developer jargon.
- **Why this priority:** Workflow friction in the core discovery task.
- **Suggested improvement:** Move sort to its own `Select`; render filters as a side panel or a Popover with "Apply / Clear"; labels "Min karma"/"Max karma"; placeholder "Any achievement".

![Filters menu open](assets/talent-pool/company-desktop-filters-open.png)

### TP-06 · Search unlabeled; clear button unnamed
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024 · Company |

- **Current problem:** `Input id="talent-search"` placeholder-only (client.tsx:720-728); clear `Button size="icon"` with only an `X` (lines 731-739).
- **Evidence:** Automated `unlabeled: input[text] ph="Search by name or MUID…"`.
- **User impact:** Unlabeled primary input for screen-reader users.
- **Why this priority:** Rubric: unlabeled primary input.
- **Suggested improvement:** `aria-label="Search learners by name or µID"`, `aria-label="Clear search"`.

## 4. Functional bugs (Category B)

No functional bugs found in the frontend (the errors are the backend refusing an unverified company; the UX problem is TP-01).

_Backend observations_ (not investigated, not fixed): Company: `400 /api/v1/dashboard/company/mulearners/?sortBy=-karma&page=1…` and `400 /company/mulearners/shortlist/`. Learner/Mentor/Enabler: `400 company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Company: toolbar fits; error card full width. Learner: centred lock screen. |
| Tablet 768×1024 | Company: toolbar fits (search + Filters); sidebar shows locked company items. No clipping detected. |
| Mobile 390×844 | Learner lock screen fine. Company not tested on mobile. |

![Talent Pool at 768px, Company](assets/talent-pool/company-tablet.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| TP-A1 | Search unlabeled, clear unnamed | Automated | High | `aria-label`s |
| TP-A2 | Lock screen has no h1 | Automated h1=0 | Medium | h1 |
| TP-A3 | Active locked sidebar item: white text on blue at 70% opacity | Computed style | Medium | Remove opacity on active |
| TP-A4 | Karma Min/Max placeholder-only | client.tsx:177,190 | Medium | Labels |
| TP-A5 | 10px badge/labels | client.tsx:133, 452, 688 | Low | DS-04 |

## 7. Redesign recommendations

Not a layout redesign; the fix is state design:

```text
Unverified company                       Non-company user
┌ Talent Pool ─────────────────────┐     ┌ Talent Pool ───────────────────────┐
│ ⏳ Your company is being verified │     │ 🔒 For company accounts             │
│ Talent Pool unlocks once our team │     │ Companies use Talent Pool to find   │
│ approves "Acme Ltd" (usually 2–3  │     │ μLearners by karma, level and IG.   │
│ working days).                    │     │ [Register a company] [Back]         │
│ [View company profile] [Contact]  │     │ Pending invitations (if any)        │
└───────────────────────────────────┘     └─────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2.5/5 — the page itself is reasonable, but both tested access states fail to explain themselves.
- **Most important problems:** TP-01, TP-06, TP-02, TP-05.
- **Redesign priority:** Medium (state design).
- **Unverified areas:** The real learner grid, shortlist and insights with data (requires a verified company); mobile company view; Export in Insights.
