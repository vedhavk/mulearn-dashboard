# Interest Groups (Discover)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/interest-groups` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/interest-groups/page.tsx) · [interest-groups-client.tsx](../../src/features/interest-groups/components/interest-groups-client.tsx) · [interest-groups-grid.tsx](../../src/features/interest-groups/components/interest-groups-grid.tsx) · [interest-group-card.tsx](../../src/features/interest-groups/components/interest-group-card.tsx) |
| Purpose | Browse all interest groups (IGs) and open one. |
| Roles with access | Public, also signed out ([public-routes.ts:16-22](../../src/lib/auth/public-routes.ts)); `roles: []` in [route-access.ts:56](../../src/lib/auth/route-access.ts). Sidebar "Interest Groups" for all roles. |
| Roles tested in browser | Anonymous and Learner (desktop/tablet/mobile); Mentor, Enabler, Company (desktop). Identical for all roles. |
| Sections inspected | PageHeader, search, 23-card grid, result count. |

## 2. Current UI analysis

- **Overall:** A clean `PageHeader` + search + grid, but each card shows only a name, a code chip and a category, wrapped in pastel gradients, a giant watermark letter and a glass bar. Nothing tells the user what a group is, how big it is, or whether they are in it, and there is no way to join from here.
- **Layout & hierarchy:** `h1` "Discover Interest Groups" → full-width search → 4/2/1-column grid of `aspect-[8/5]` cards → "Showing 23 of 23 interest groups".
- **Typography & spacing:** Card title `text-xl` bold; category `text-[11px]` uppercase grey (DS-04); code chip mixes case as stored.
- **Navigation:** Cards navigate with `router.push` from a `<button>`.
- **Component consistency:** Uses shared `PageHeader` and `StateDisplay` (good). Gradient set and card recipe are unique to this page and the search cards (DS-08, DS-13).
- **Usability:** The page copy says "Join communities", but joining is only possible from Profile › "Your Interest Groups" › pencil.

## 3. UI/UX issues (Category A)

### IG-01 · No way to join a group, and no sign of which groups you're in
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** Cards have no membership state or join action; the detail page has none either (see IG-D-01). The only join path is the profile's IG edit modal. The feature folder contains no join mutation (only "Join Meeting").
- **Evidence:** Learner screenshots; `grep -i join src/features/interest-groups` finds no IG join.
- **User impact:** The primary task promised by the header ("Join communities…") can't be done here; learners who joined via profile can't find "their" groups.
- **Why this priority:** Blocks/confuses the primary workflow.
- **Suggested improvement:** Add a "Your groups" row at the top (from the profile's IG list) and a "Join"/"Joined ✓" toggle on each card and on the detail hero, using the same mutation as the profile IG modal (keep the max-IG limit message).

![Interest Groups desktop](assets/interest-groups/student-desktop.png)

### IG-02 · Mobile cards are ~240px tall for three words each; 5.8k px of scrolling
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner, Anonymous |

- **Current problem:** `aspect-[8/5]` at full width ([interest-group-card.tsx:30](../../src/features/interest-groups/components/interest-group-card.tsx)) gives ~240px cards that contain a name, code and category, with ~150px of empty gradient.
- **Evidence:** `scrollHeight` 5,838 at 390px; only ~3 groups per screen.
- **User impact:** Browsing 23 groups takes 7 screens; comparing is hard.
- **Why this priority:** Poor density on mobile.
- **Suggested improvement:** On mobile use compact rows (icon, name, category, members, Join) ~64px tall, or a 2-column grid with `aspect-auto`.

![Interest Groups at 390px](assets/interest-groups/student-mobile.png)

### IG-03 · Cards carry no useful information (no description, member count, activity)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Only name, code, category. The detail API has members/about, and the list could show at least a one-line summary and member count.
- **Evidence:** Screenshot; card source lines 41-82.
- **User impact:** Users must open each group to learn what it is.
- **Why this priority:** Information organisation on a discovery page.
- **Suggested improvement:** Add a 2-line description, "N members", and the next office hour if available; drop the decorative watermark.

### IG-04 · The letter monogram appears twice and reads as part of the category ("C  CREATIVE")
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** `firstLetter` of the *name* is used both as an 8rem watermark and, when there is no icon, in the 32px chip directly before the *category* text ([interest-group-card.tsx:23, 36-38, 59-75](../../src/features/interest-groups/components/interest-group-card.tsx)).
- **Evidence:** "Civil → C CREATIVE", "Ui Ux → U CREATIVE", "Devops → D CODER".
- **User impact:** Looks like a category code; adds noise.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the IG icon or a category icon; remove the watermark letter.

### IG-05 · Template look: pastel gradients by index, glass bars, decorative watermark
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · all roles |

- **Current problem:** Gradients are assigned by position, not meaning ("gradient variations", grid line 6); glassmorphic bar, `hover:-translate-y-1.5` + `shadow-2xl`.
- **Evidence:** Screenshot; DS-13.
- **User impact:** Generic "AI-template" feel; colour implies categories that don't exist.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Neutral card surface; if colour is used, map it to category (Coder/Creative/Maker/Manager) and show a legend.

### IG-06 · Inconsistent casing of codes and names ("cm", "dop", "qt", "genai", "Sport", "Ui Ux")
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Codes are rendered as stored; most are uppercase, some lowercase or title-case; names like "Ui Ux", "Devops", "Internet Of Things (IOT) And Robotics".
- **Evidence:** Screenshot.
- **User impact:** Looks unpolished.
- **Why this priority:** Cosmetic; data-driven.
- **Suggested improvement:** `uppercase` on the code chip; ask content owners to fix display names (UI/UX, DevOps).

### IG-07 · Cards are buttons that navigate (no link semantics) and contain a heading
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · all roles |

- **Current problem:** `<button onClick={() => router.push(...)}>` wrapping an `h3` and a fake "View Group ↗" pill ([interest-group-card.tsx:27-84](../../src/features/interest-groups/components/interest-group-card.tsx)). This is keyboard-operable (an improvement over the DS-17 pattern) but still can't be opened in a new tab, has no prefetch, and a heading inside a button is invalid content. The ↗ icon suggests an external link.
- **Evidence:** Source.
- **User impact:** No middle-click/new-tab; screen readers announce the whole card text as one button name.
- **Why this priority:** Navigation semantics (DS-17 variant).
- **Suggested improvement:** `<Link>` as the card root (or stretched link on the title), `ArrowRight` instead of `ArrowUpRight`.

### IG-08 · Search matches names only; no category filter
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all roles |

- **Current problem:** `group.name.toLowerCase().includes(...)` ([interest-groups-grid.tsx:29-34](../../src/features/interest-groups/components/interest-groups-grid.tsx)); typing "DS", "coder" or "AI/ML" finds nothing useful.
- **Evidence:** Source.
- **User impact:** Users who know a code or category can't filter.
- **Why this priority:** Minor workflow friction with 23 items.
- **Suggested improvement:** Match name, code and category; add category chips (All / Coder / Creative / Maker / Manager).

## 4. Functional bugs (Category B)

### IG-B1 · On load failure the error banner and the empty state show together
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Make `useInterestGroupsList` fail.
- **Expected:** Only an error state with Retry.
- **Actual:** Red "Failed to load interest groups" banner ([interest-groups-client.tsx:29-38](../../src/features/interest-groups/components/interest-groups-client.tsx)) *and* the grid's "no results / Check back later for new groups" `StateDisplay` (grid lines 60-68, `groups=[]`). No retry button.

_Backend observations_ (not investigated, not fixed): `company/profile/` 400 (DS-23); Mentor `mentor/status/` 400, `mentor/tasks/ig-dropdown/` 403.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4 columns; fine. |
| Tablet 768×1024 | DS-16 sidebar; 2 columns; 2,352px tall. |
| Mobile 390×844 | 1 column of ~240px cards; 5,838px tall (IG-02). |

Screenshots: [desktop](assets/interest-groups/student-desktop.png) · [tablet](assets/interest-groups/student-tablet.png) · [mobile](assets/interest-groups/student-mobile.png) · [anon](assets/interest-groups/anon-desktop.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| IG-A1 | Button with heading inside; long concatenated accessible name ("Civil CIV C CREATIVE View Group") | Source 27-84 | Medium | Link root, `aria-label="{name} interest group"` or stretched title link |
| IG-A2 | Category label 11px muted on translucent glass | Source line 73 | Medium | ≥ 12px, solid background (DS-04) |
| IG-A3 | Hover lift / scale with `motion-reduce` guard on card only; gradient hero `scale-105` | Source 30-35 | Low | Fine; keep guard everywhere (DS-02) |
| IG-A4 | Search is provided by `SearchInput`; verify it has a label | Not flagged by automated check | Low | — |

## 7. Redesign recommendations

**Why:** A discovery page should help decide which group to join and let you join it.

```text
Desktop
┌──────────────────────────────────────────────────────────────┐
│ Interest Groups (h1)                        Search name/code │
│ [All] [Coder] [Creative] [Maker] [Manager]                   │
├──────────────────────────────────────────────────────────────┤
│ Your groups (2):  [Web Development ✓] [Data Science ✓]       │
├───────────────────────┬───────────────────────┬──────────────┤
│ ◼ Civil        CIV    │ ◼ Comics       CM     │ ◼ UI/UX  …   │
│ Creative · 2 members  │ Creative · 14 members │              │
│ Structural, BIM, CAD… │ Storytelling, art…    │              │
│ [Join]        Open →  │ [Joined ✓]   Open →   │              │
└───────────────────────┴───────────────────────┴──────────────┘
Mobile: one row per group
┌───────────────────────────┐
│ ◼ Civil · CIV     [Join]  │
│   Creative · 2 members    │
├───────────────────────────┤
│ ◼ Comics · CM   [Joined✓] │
└───────────────────────────┘
```

**Components:** shadcn `Card` with neutral surface, `Badge` for category, `ToggleGroup` for category filter, `Button` Join (reusing the profile IG mutation, with the IG limit), `<Link>` card titles.
**Fixes:** IG-01/02/03/04/05/07/08.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — tidy shell, but decorative cards with no information and no join path.
- **Most important problems:** IG-01, IG-02, IG-03, IG-07.
- **Redesign priority:** Medium.
- **Unverified areas:** Loading skeleton and error state not observed; keyboard focus ring on cards assumed from `focus-visible:ring-2` in source.
