# Settings (hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/settings` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/settings/page.tsx) (server component, no feature folder) |
| Purpose | Entry point to account (password) and campus/organization settings. |
| Roles with access | Every signed-in user (`"/dashboard/settings": { roles: [] }`, [route-access.ts:59](../../src/lib/auth/route-access.ts)). Sidebar "Settings" item in the bottom section for everyone ([nav-config.ts:617-622](../../src/lib/nav-config.ts)). The "Campus" card is wrapped in `RoleGate allowedRoles={CAMPUS_SETTINGS_ROLES}` (page.tsx:48), so Company users only see "Account". |
| Roles tested in browser | Learner (desktop, tablet, mobile), Mentor, Enabler, Company (desktop). |
| Sections inspected | Header, Account card, Campus card, role gating, responsive stacking. |

## 2. Current UI analysis

- **Overall:** A clean, quiet page with two cards. It works, but it is a hub page with almost nothing behind it: one card leads to a password form, the other to a college picker. For Company users it is a hub with a single card.
- **Layout & hierarchy:** One `h1` "Settings" (page.tsx:18), two `h2` card titles. `max-w-5xl` keeps the cards readable. About 75% of the viewport below the cards is empty at 1440×900.
- **Typography & spacing:** `text-2xl` h1 built ad hoc instead of `PageHeader` (DS-03). Card text is 14–16px and readable.
- **Navigation:** The cards are not links. Only the small "Open ›" text button on the right is clickable (page.tsx:39-44, 63-68), even though the card has a border and shadow that suggest a clickable surface.
- **Component consistency:** Uses the shared `Card` and `Button variant="link"`; consistent with the sibling Organization page header style but not with `PageHeader` pages.
- **Usability:** Settings that users would look for here live elsewhere: theme is a top-bar toggle, Discord linking is `/dashboard/connect-discord`, profile editing is on the profile page, notification preferences don't exist. The hub doesn't point to any of them.

## 3. UI/UX issues (Category A)

### SET-01 · A hub page for one or two actions adds a click without adding value
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Company |

- **Current problem:** The page only routes to two single-purpose pages. For Company users the RoleGate removes "Campus", leaving a one-card page (automated headings for Company: `H1:Settings, H2:Account` only).
- **Evidence:** Screenshots `student-desktop.png` and `company-desktop.png`; results JSON headings.
- **User impact:** Every settings task costs an extra navigation step, and Company users land on a page whose only job is to show one link.
- **Why this priority:** Navigation friction on a page every role uses; not blocking.
- **Suggested improvement:** Turn `/dashboard/settings` into the real settings page (sections on one page or a left sub-nav) and render the password form and campus form inline; see §7.

![Settings hub as a Learner at 1440×900](assets/settings/student-desktop.png)

### SET-02 · Cards look clickable but only the small "Open" text is a link
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 / 390×844 · Learner |

- **Current problem:** The `Card` has a border, radius and shadow, but the link is only the `Button asChild variant="link"` with "Open ›" (page.tsx:39-44). Clicking the title, icon or description does nothing.
- **Evidence:** Screenshot: the target is a ~70×24px text link at the far right of a 500×140px card. On mobile the "Open" link is 275px away from the title.
- **User impact:** Users click the card title or icon and nothing happens; touch users need to aim at a small target (DS-09).
- **Why this priority:** Visible interaction inconsistency on a primary navigation surface.
- **Suggested improvement:** Make the whole card one `<Link>` (stretched-link pattern: `relative` card + `after:absolute after:inset-0` on the link) with a `focus-visible` ring on the card, and keep the chevron as a visual cue only.

### SET-03 · Naming doesn't match the destination
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Subtitle says "Manage your account and organization details" (page.tsx:20), the card says "Campus — Change your campus details" (page.tsx:56-58), and the destination calls itself "Change Organization" (see [SET-ORG-03](page-settings-organization.md)). The Account card says only "Change your password", so "Account" over-promises.
- **Evidence:** Screenshot text.
- **User impact:** Small but avoidable confusion, especially for Mentors who don't think of themselves as having a "campus".
- **Why this priority:** Cosmetic copy inconsistency.
- **Suggested improvement:** Name the cards by what they do: "Password" and "College & department" (or "Campus" everywhere, including the destination's h1 and tab title).

### SET-04 · Settings users expect are scattered across the app and not linked here
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All roles |

- **Current problem:** Theme lives in the top bar, Discord connection at `/dashboard/connect-discord` (only linked from a home banner, [connect-banner.tsx:61](../../src/components/dashboard/connect-banner.tsx)), profile edit on the profile page, and there are no notification preferences. None of these is reachable from Settings.
- **Evidence:** `grep` for links: `connect-discord` is linked only from `connect-banner.tsx`; nav-config has no settings children.
- **User impact:** A user who dismissed the banner has no obvious way back to "Connect Discord"; users who look for preferences under Settings find only a password form.
- **Why this priority:** Poor information organisation of account-level features.
- **Suggested improvement:** Add sections or link rows for "Profile", "Connected accounts (Discord)", "Appearance (theme)" and later "Notifications". See §7.

### SET-05 · Ad-hoc header instead of PageHeader
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** Hand-built `h1` + `p` (page.tsx:17-22) rather than the shared `PageHeader` (DS-03).
- **Evidence:** Source.
- **User impact:** Small spacing/size drift from pages that use `PageHeader`.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `PageHeader title="Settings" description="…"`.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `GET /api/v1/dashboard/company/profile/` → 400 for Learner/Mentor/Enabler (DS-23); Mentor also gets `400 mentor/status/` and `403 mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Two cards side by side; large empty area below. Fine. |
| Tablet 768×1024 | Two columns stay (`sm:grid-cols-2`); readable. No clipping found by the automated check. |
| Mobile 390×844 | Cards stack. "Change your campus details." wraps to two lines next to the "Open" link; the link is the only tap target (SET-02). |

![Settings at 390px](assets/settings/student-mobile.png)

Recommendation: whole-card links with 44px minimum height on touch.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SET-A1 | Card surface not focusable/clickable; only the small link is | page.tsx:39-44 | Medium | Stretched link + card focus ring |
| SET-A2 | Link has `aria-label="Open account settings"` overriding visible text "Open" — acceptable (label contains intent), but the visible word doesn't match the name for speech users ("click Open account…") | page.tsx:39, 63 | Low | Use visible text "Open account settings" visually hidden suffix, or drop `aria-label` and make the card title the link text |
| SET-A3 | Brand-blue active sidebar item contrast | DS-18 | Medium | See DS-18 |

## 7. Redesign recommendations

**Why:** The hub adds a step and hides related settings. A single settings page with sections is simpler and gives Discord, theme and profile a home.

**Proposed IA:** `/dashboard/settings` with sections: Profile (link to edit), Password, College & department (hidden for Company), Connected accounts (Discord status + action), Appearance (theme). Deep links via `#password`, `#campus`, etc.; keep `/settings/account` and `/settings/organization` as redirects.

```text
Desktop
┌ Settings ─────────────────────────────────────────────┐
│ ┌──────────────┐  ┌──────────────────────────────────┐ │
│ │ Profile      │  │ Password                          │ │
│ │ Password   ◀ │  │ Current password  [__________] 👁 │ │
│ │ Campus       │  │ New password      [__________] 👁 │ │
│ │ Connected    │  │  • 8+ characters  • differs       │ │
│ │ Appearance   │  │ Confirm           [__________] 👁 │ │
│ └──────────────┘  │                    [Update password]│ │
│                   └──────────────────────────────────┘ │
└────────────────────────────────────────────────────────┘

Mobile: section list (full-width rows, 56px, chevron) → section page with back link.
```

**Components:** `PageHeader`, a vertical `Tabs`/nav list (or anchor list), existing `Form`/`FormField`/`FormLabel`, `Card` per section.

**Fixes:** SET-01, SET-02, SET-04, and gives SET-ACC issues a better host.

## 8. Final page assessment

- **Overall quality:** 3/5 — tidy and accessible enough, but a thin hub that adds clicks and hides related settings.
- **Most important problems:** SET-01, SET-02, SET-04.
- **Redesign priority:** Medium.
- **Unverified areas:** Dark mode and keyboard focus on the card links were not checked in the browser.
