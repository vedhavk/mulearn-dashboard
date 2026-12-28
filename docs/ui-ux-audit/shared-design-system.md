# Shared design system & app shell audit

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> This document holds every problem that appears on **more than one page**. Page documents reference these by ID (`DS-xx`) and describe only how the problem shows up there.
> It continues upstream epic [#549 "Adopt the design system"](https://github.com/gtech-mulearn/mulearn-dashboard/issues/549) and checks screens against that epic's accessibility baseline (`docs/architecture/07-ui-and-design-system.md` on the `docs/architecture` branch). The issue itself was not modified.

## 1. Scope

| | |
|---|---|
| Covers | Design tokens (`src/app/globals.css`), the app shell (`src/app/(dashboard)/layout.tsx`, `src/components/dashboard/app-sidebar.tsx`, `app-topbar.tsx`), shared UI primitives (`src/components/ui/*`), the shared table kit (`src/components/dashboard/table/*`), overlays (tour, What's new, toasts) |
| Roles tested in browser | Signed-out visitor, Learner, Mentor (unverified), Enabler (pending), Company (pending) |
| Method | Source inspection + Playwright at 1440×900, 768×1024, 390×844 (and 1280×800 spot checks) + computed contrast + keyboard Tab traces + codebase-wide grep statistics |

## 2. Summary

The dashboard has a reasonable foundation (Radix and shadcn primitives, a token file, a shared `PageHeader`, `StateDisplay` and error fallbacks), but **adoption is low and the tokens are bypassed**. As a result, every module looks slightly different. Each one picks its own header, card radius, shadow, chip colours and state handling. The patterns that most make the product look "AI-generated" are the pastel gradient cards with giant monogram letters, emoji icons, decorative blurred blobs and coloured glow shadows. The most serious shared problems are accessibility ones: brand-blue and status colours fail contrast, the custom combobox and clickable cards aren't keyboard-operable, scrollbars are hidden everywhere, and the tablet layout clips toolbars.

| Priority | Count |
|---|---|
| High | 12 (DS-01, DS-05, DS-09, DS-14, DS-16, DS-17, DS-18, DS-19, DS-25, DS-26, DS-30, DS-37) |
| Medium | 19 |
| Low | 7 |

## 3. Codebase statistics (evidence for DS-03, DS-04, DS-08, DS-13)

Measured with ripgrep over `src/**/*.tsx` on 2026-12-28:

| Signal | Count |
|---|---|
| Distinct `h1` class combinations | 15+ (top: `text-3xl font-bold tracking-tight` ×11, `text-2xl font-bold tracking-tight text-foreground` ×9, `text-2xl font-bold text-foreground` ×9) |
| Pages using shared `PageHeader` | ~27 of ~130 dashboard pages |
| Arbitrary font sizes | `text-[11px]` ×127, `text-[10px]` ×108, `text-[13px]` ×85, `text-[12px]` ×35, `text-[9px]` ×14, `text-[9.5px]` ×2 |
| Radius utilities | `rounded-xl` 677, `rounded-full` 576, `rounded-2xl` 328, `rounded-lg` 279, `rounded-md` 173, `rounded-3xl` 52, plus `rounded-[2rem]`, `[20px]`, `[22px]`, `[24px]` |
| Shadow recipes | 7 Tailwind sizes + 30 one-off arbitrary shadows (coloured glows such as `rgba(46,133,254,0.25)`, `rgba(16,185,129,0.3)`) |
| Raw colours | 188 hex literals (108 distinct) + 334 raw Tailwind palette classes (`bg-emerald-50`, `text-violet-600`, …) bypassing tokens |
| Gradients | 52 `bg-gradient-to-*` / `bg-linear-to-*` + `src/lib/card-gradients.ts` |
| Reduced-motion handling | 3 files out of the whole app; none in `globals.css` |

## 4. Shared issues

### DS-01 · Scrollbars are hidden app-wide
| Priority | Status | Where |
|---|---|---|
| High | Confirmed | Every page; most visible in the sidebar, tables and dashboard cards |

- **Problem:** `globals.css` sets `* { scrollbar-width: none; -ms-overflow-style: none }` and `::-webkit-scrollbar { display: none }`.
- **Evidence:** on the Company home the sidebar's company items are cut off below a half-visible "OPERATIONS" label, with no sign the nav scrolls ([company-desktop.png](assets/dashboard-home/company-desktop.png)). The Enabler "Circle Health" list is cut mid-row ([enabler-desktop-enabler-view.png](assets/dashboard-home/enabler-desktop-enabler-view.png)). Wide tables scroll horizontally with no visible bar.
- **Impact:** users don't discover content, and mouse users without trackpads can't scroll horizontally.
- **Fix:** delete the global rule. Where a hidden scrollbar is truly wanted (chip rails), use a `.scrollbar-none` utility *and* a fade-edge affordance. Use Radix `ScrollArea` (already installed) for the sidebar and card lists.

### DS-02 · No reduced-motion support; global smooth scrolling
| Priority | Status | Where |
|---|---|---|
| Medium | Source-verified | `globals.css` (keyframes `floatY`, `rocks`, `ufoFloat`, `twinkle`, `scroll-left/right` marquees, `lc-*`, `shimmer`), hover-lift cards, tours |

- **Fix:** wrap decorative animations in `@media (prefers-reduced-motion: no-preference)`, set `scroll-behavior: auto` under `reduce`, and use Tailwind `motion-safe:` on hover lifts. This is required by the project's own baseline ("animations respect prefers-reduced-motion").

### DS-03 · The heading scale is broken and page titles are inconsistent
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | ~100 pages |

- **Problem:** the base layer gives `h1`–`h4` a fixed `line-height: 41px` (so an `h4` is 14px text on 41px lines), then every page overrides sizes differently (15+ `h1` styles). Many pages have **no `h1`** because the title is a shadcn `CardTitle` (which renders a `div`; e.g. `url-shortener-view.tsx:119`, `channel-page.tsx:198`, `roles-table.tsx:185`, `affiliation-view.tsx:143`) or an `h2`. The crawl found `h1=0` on the Mentor home, company Mentors and Tasks, public profile, μJourney user view, the 404 page and the forgot/reset password pages on mobile. Card titles on dashboards are bold `div`s, so outlines jump `h1` → `h3`.
- **Fix:** one type scale in tokens (Display 32/40, H1 24/32, H2 18/28, H3 16/24, Body 14/20, Caption 12/16). The base layer sets line-heights proportionally. Every page renders `PageHeader` (which owns the single `h1`). `CardTitle` becomes `h2` by default with an `asChild` escape.

### DS-04 · Micro type below 12px
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Sidebar footer (9px copyright and version), top-bar XP counter "0/20" (9px), chips (11px), calendar weekday labels (11px), company stepper labels, table meta |

- **Evidence:** the browser probe on the Learner home counted 20 visible text nodes under 12px. The codebase has 250+ uses of `text-[9px]`/`[10px]`/`[11px]`.
- **Fix:** 12px minimum for any text, 14px for chips and interactive labels. Remove the 9/9.5/10px sizes from the codebase.

### DS-05 · Status and category chips fail contrast
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (computed) | `.ig-*`, `.app-status-*` utilities in `globals.css`; pending-verification banners; IG category chips; event category chips |

- **Measured ratios** (text colour on its own tint over `#fefefe`): warning chip 2.04:1, success chip 2.42:1, chart-4 (amber) chip 1.86:1, chart-3 (teal) chip 2.14:1, warning banner 2.11:1. Required: 4.5:1.
- **Fix:** add paired tokens per status: `--status-warning-bg: #fffbeb; --status-warning-fg: #92400e` (≈7:1), and likewise success `#065f46` on `#ecfdf5`, danger `#991b1b` on `#fef2f2`, info `#1e40af` on `#eff6ff`. Chips use the `-fg` token for text and the hue only for a 6px dot or border. Never use a chart colour as text.

### DS-06 · The destructive button references an undefined colour token
| Priority | Status | Where |
|---|---|---|
| Medium | Source-verified | `src/components/ui/button.tsx:15` (`text-mulearn-whitish`); every `variant="destructive"` button |

- **Problem:** `mulearn-whitish` isn't defined in `globals.css` or the Tailwind theme, so the class does nothing and the text colour is inherited. The sidebar Logout happens to inherit white, but any destructive button inside dark-text containers renders dark text on red. White on `#f44336` is only 3.68:1 anyway.
- **Fix:** `text-white` (or a `--destructive-foreground` token, which already exists but is unused) and a darker red (`#d32f2f`, 4.98:1 with white).

### DS-07 · Landmarks: `<main>` wraps the header and sidebar; no skip link
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Every dashboard page |

- **Evidence:** probe on `/dashboard`: `mains: 2` (nested), `mainContainsHeader: true`, `skipLink: false`. Source: `src/app/(dashboard)/layout.tsx` wraps `AppTopbar`, `AppSidebar` and content in `<main>`, and `DashboardContent` adds another. Some pages add a third (`events-client.tsx:190`, `projects-listing-page.tsx:104`).
- **Fix:** `<div>` as the outer wrapper → `<header>` (top bar) + `<nav aria-label="Main">` (sidebar) + a single `<main id="content">`. Add a "Skip to content" link as the first focusable element.

### DS-08 · Tokens bypassed: radius, shadow and colour sprawl
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | App-wide (see §3) |

- **Visible effect:** Login uses a gradient pill button and the dashboard a flat black one. Forgot password has a bordered card and Login doesn't. Problem Statements uses white bordered cards, Search and Interest Groups use pastel gradient cards, and the home uses white cards with tinted icon squares. Company tiles use uppercase tracking labels; learner tiles don't.
- **Fix:** define a 3-step radius scale (`sm 6px` inputs/chips, `md 10px` buttons, `lg 16px` cards), 2 elevations (`shadow-sm` resting, `shadow-md` overlays), and status/brand tokens (DS-05, DS-18). Add a Biome lint rule or grep check in CI that bans raw hex values and Tailwind palette classes in `src/features/**`.

### DS-09 · Touch targets below 44px on mobile
| Priority | Status | Where |
|---|---|---|
| High | Confirmed | `Button` sizes `sm` (32px) and `default` (36px), `icon` 36px, `icon-sm` 32px; text links ("View all", "Browse", "Full board", "Forgot password?") 16–20px tall |

- **Fix:** on `pointer: coarse`, make `default` 44px and `icon` 44px (or add hit-area padding). Text links in cards get `py-2`.

### DS-10 · Sidebar information architecture and states
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | All roles |

- **Problems found:**
  1. Duplicate labels across sections: "Interest Groups" (learner + management), "Problem Statements" (learner + company/admin), "Weekly Twitches" (learner + management). Some share the same icon.
  2. `BookOpen` is used for Learning Circle, Problem Statements and the admin Problem Statements row, so in the collapsed sidebar two adjacent items look identical ([desktop-sidebar-collapsed.png](assets/shared/desktop-sidebar-collapsed.png)).
  3. Typo "Url Shortner" (`nav-config.ts`).
  4. Logout appears twice (a full-width red button in the sidebar and in the avatar menu), and is the most prominent element in the sidebar. Both open an extra "Are you sure?" dialog.
  5. **Signed-out visitors see "Settings" and the red "Logout" button** in the sidebar on public pages ([search/anon-desktop.png](assets/search/anon-desktop.png)).
  6. Footer text at 9px (version, copyright); group labels 11px at 70% opacity.
  7. Active state matches exact URLs only (`app-sidebar.tsx:93-97`), so nested routes (`/settings/organization`, `/edit-ig/[id]`, `/intern/*`) highlight nothing.
- **Fix:** rename to disambiguate ("Interest Groups" vs "Manage IGs"; "Problem Statements" vs "Manage statements"), give each item a unique icon (`CircleDot` / `Users2` for circles, `Lightbulb` for statements), and fix the typo. Move Logout into the avatar menu only (no confirmation; logout is cheap to undo by logging in). Hide account items when signed out. Use prefix matching for the active state. Minimum 12px labels.

![Mobile navigation drawer](assets/shared/mobile-nav-drawer.png)

### DS-11 · Loading, empty and error states differ by page
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Home (skeletons that look like content), company pages (locked chips + sentence + icon), tables ("No data to display"), management (plain text) |

- **Fix:** use `StateDisplay` for every empty and no-access state, `SectionErrorFallback` / `InlineErrorFallback` for errors, and skeletons only where layout is known. One "locked / pending verification" component (see DS-24).

### DS-12 · Emoji used as icons
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed | Register role cards (🎓👨‍🏫🤝🏢), onboarding (✨📋💻🛠️📊🎨🎯💼), mentor tier cards |

- **Fix:** lucide icons in a 40px tinted square (the pattern already used on home cards).

### DS-13 · Decorative gradients, monograms and glows (the "template" look)
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Search (Learners/Mentors), Interest Groups list, IG detail (blurred blobs past the viewport), Learning Circle (blobs at `-right-6 -top-6`), home calendar circles, coloured rgba glow shadows |

- **Fix:** reserve colour for meaning (status, category dot, brand primary). Replace gradient cards with white `Card` + 1px border; replace monograms with real avatars or 40px initials. Remove blobs. Problem Statements is the in-repo reference for a calm card list.

![Search in dark mode: saturated gradient cards](assets/shared/desktop-dark-search.png)

### DS-14 · Data tables have no mobile pattern and inconsistent toolbars
| Priority | Status | Where |
|---|---|---|
| High | Source-verified (admin tables), Confirmed (company/mentor tables where reachable) | `src/components/dashboard/table/*`, intern and management tables |

- **Problems:** horizontal scroll with hidden scrollbars (DS-01); up to 19 columns (`management/tasks/list`); toolbar order varies (search left or right, filters above or beside); row actions are icon-only with the same label on every row (`Table.tsx:221-275`).
- **Fix:** under 768px, render each row as a two-line card (primary cell + status on line 1, two meta cells on line 2, actions in a `⋯` menu labelled "Actions for {row}"). Fixed toolbar order: search → filters → spacer → primary action.

### DS-15 · Form labelling and error feedback
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed (auth, onboarding, mentor application), Source-verified (admin forms) | ~162 `<Label>` without `htmlFor`; `<p>` used as captions (`ig-form-dialog.tsx:500`, weekly-twitches forms); rules only in placeholders ("min 50 characters"); many mutations report errors only as toasts |

- **Evidence:** the automated check found unlabeled password inputs on Login and Register, an unlabeled Organization Type select, and unlabeled search inputs on μJourney, Events, Leaderboard, Learning Circle and Weekly Twitches.
- **Fix:** always use `FormField` → `FormLabel` → `FormControl` (wires `id`/`htmlFor`/`aria-describedby`); helper text and counters below inputs; field errors via `FormMessage`, with a toast only for non-field errors. This matches the project baseline ("errors are announced next to the field").

### DS-16 · Tablet keeps the full desktop sidebar
| Priority | Status | Where |
|---|---|---|
| High | Confirmed | 768×1024 on every page; toolbars clip on Events, Jobs, Projects, Weekly Twitches, Connect Discord |

- **Evidence:** at 768px the sidebar stays expanded at 240px (31% of the width). On Events the filter dropdown is cut at the right edge and the remaining filters are unreachable; the automated check found toolbar elements extending to x=1188 on a 768px viewport, inside containers that clip ([events/student-tablet.png](assets/events/student-tablet.png)).
- **Fix:** collapse to the icon rail at 768–1279px by default (the `collapsible="icon"` mode already exists; [desktop-sidebar-collapsed.png](assets/shared/desktop-sidebar-collapsed.png)), and let toolbars wrap (`flex-wrap`) instead of overflowing.

![Events at 768px: filter clipped by the expanded sidebar](assets/events/student-tablet.png)

### DS-17 · Clickable cards aren't links
| Priority | Status | Where |
|---|---|---|
| High | Confirmed | Interest Group cards, Event cards, Project cards, Learning-circle cards, intern task cards (source) |

- **Evidence:** three different non-link patterns, none of which is a real link:
  - IG cards are a `<button>` calling `router.push` with an `h3` inside (`interest-group-card.tsx:27-84`). Keyboard-operable, but there's no link semantics or new tab.
  - Event cards are an `<article>` with a full-card overlay `<button>`, named "View event details" on every card.
  - Project cards are `role="button" tabIndex=0`: the accessible name is the whole card's text, and the card contains nested buttons (two upvote buttons).
  - Learning-circle cards are a `<Link>` with a "+" join button nested inside it (`circle-card.tsx:311-332`).
  - The automated check found no `<a href>` to the detail route on the IG and Events lists.
- **Impact:** no middle-click or open-in-new-tab, identical names in screen-reader link and button lists, and nested interactive controls that some assistive tech can't reach.
- **Fix:** wrap the card title in `<Link>` with a stretched-link overlay (`after:absolute after:inset-0`) so the whole card is clickable but only one tab stop exists. Secondary buttons inside get `relative z-10`.

### DS-18 · The brand blue fails contrast
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (computed in browser) | Active nav item, auth primary buttons, home CTAs, outline buttons, calendar "today", search tab pill, pagination "Next" |

- **Measured:** white on `#2e85fe` = **3.88:1**; `#2e85fe` text on white = **3.53:1** (needs 4.5:1 for 14px text).
- **Fix:** introduce `--brand: #1d6fe0` (4.6:1 with white) for fills and text, keep `#2e85fe` for large decorative areas only. Decide once whether primary buttons are brand blue or black (today both exist).

### DS-19 · Failed requests render as the normal empty state
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (Mentor pages with 403s, Company pages with 400s), Source-verified (management) | `src/app/providers.tsx:17-36` (QueryClient without error handling); `Table.tsx:303-307` ("No data to display"); hooks that ignore `isError` |

- **Impact:** an unverified mentor or company sees "nothing here" instead of "available after approval", and admins see "no data" when the API is down, which risks wrong decisions.
- **Fix:** every list reads `isError` and renders `InlineErrorFallback` with a retry. Map 403 to "You don't have access yet" with a reason. Add a global `onError` to `QueryCache` for logging.

### DS-20 · Interruptive first-visit tours and release notes
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Home (16-step tour + "What's new 5.8.1" dialog right after signup), every section's own 3-step tour on first visit (e.g. Interest Groups) |

- **Problems:** release notes are shown to brand-new accounts; dismissal is stored in cookies (`mulearn-whats-new`, `mulearn-tour`), so it returns on every new browser; tour buttons show no focus ring (HOME-B1); the tour blocks every click until skipped.
- **Fix:** see [page-dashboard-home.md](page-dashboard-home.md) HOME-10: no What's new for new accounts, a short home tour, per-page hints inside empty states, dismissal stored on the user.

### DS-21 · Shared table controls lack names and state
| Priority | Status | Where |
|---|---|---|
| Medium | Source-verified | `Thead.tsx:43-51` (icon-only sort buttons, no `aria-label`, no `aria-sort`, no direction icon); `SearchBar.tsx:76-86` (placeholder-only input, owns its state so parents can't clear it); `TableTop.tsx:109-117` (Rows-per-page label not linked); `Table.tsx:305-311` (pagination hidden when the current page is empty, stranding users); legacy `Modal.tsx:46-56` (no pending state, no try/catch, generic "Delete?" copy) |

- **Fix:** sort buttons `aria-label="Sort by {column}"` with `aria-sort` on `th`; controlled `SearchBar`; always render pagination when `total > 0`; replace `Modal` with `ConfirmDialog`, which names the item and disables while pending.

### DS-22 · Page titles repeat the brand
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed | 18 pages incl. Login, Register, Forgot/Reset password, Onboarding, Dashboard home ("Dashboard \| μLearn \| μLearn") |

- **Cause:** `src/app/layout.tsx` sets `title.template: "%s | μLearn"` and those pages already include " | μLearn" in their `title`.
- **Fix:** remove the suffix from page metadata.

### DS-23 · Every page fires failing role-irrelevant requests
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed (network) | All pages: `400 GET /api/v1/dashboard/company/profile/` for non-company users. Mentor sessions: `400 /mentor/status/`, `403 /mentor/tasks/ig-dropdown/` on every page. |

- **Fix:** gate these hooks on role (`enabled:`) at their call sites. Backend side: not investigated.

### DS-24 · Two different permission / pending patterns
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Restricted routes in `route-access.ts` redirect to `/dashboard` with a toast ("You don't have permission to access that page.", [unauthorized-redirect-toast.png](assets/shared/unauthorized-redirect-toast.png)). Company routes render a lock screen ("You're not part of a company on **muLearn**"). Sidebar items for unverified mentors and companies show a lock icon, while pages inside show locked chips or raw errors. |

- **Inside the company workspace alone there are six treatments for "pending verification"** (table in [page-company.md](page-company.md) CO-02):
  - Only `/dashboard` and the 4 job routes (`CompanyStatusGuard`) state the reason.
  - Admin, Collaborations and Feedback say "couldn't load" + **Try again**, offering a retry for a 400/403 that will never succeed.
  - Analytics says "contact an administrator".
  - IG Sponsorship shows "You must be the company owner" to the owner.
  - Event Templates and IG Requests show the normal empty state (DS-19).
  - Mentors and Tasks replace the whole page with a red box (DS-32).
  - Create buttons stay enabled throughout.
- **Mentors get blockers only inside create dialogs, worded four ways:** "Available after mentor approval" (a tooltip that only appears when the sidebar is collapsed), "active mentor grant", "Contact your admin to get assigned" (the wrong next step for a pending mentor) and "No linked IGs — link one from your profile" ([mentor-sessions/mentor-desktop-new-dialog.png](assets/mentor-sessions/mentor-desktop-new-dialog.png), [mentor-task-requests/mentor-desktop-submit-dialog.png](assets/mentor-task-requests/mentor-desktop-submit-dialog.png)).
- **Fix:** one `AccessState` component with three variants (no access / pending approval / feature locked) explaining why and what to do next, used by both the proxy redirect target and in-page gates. Show it *instead of* the page body, disable primary CTAs with the same reason, and never offer "Try again" for 400/403. Fix the "muLearn" spelling. `CompanyStatusGuard` is the closest existing piece to extend.

### DS-25 · The shared Combobox isn't accessible
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (register: 0 `role="option"` elements in the open list; mouse-only selection) | `src/components/ui/combobox.tsx:110-180`; used on Register, Settings › Organization, management forms. Three more hand-rolled user-search dropdowns copy the pattern, with a 150ms `onBlur` that closes the list when tabbing (`simulation-panel.tsx`, `issue-revoke-panel.tsx`, `audit-logs-table.tsx`). |

- **Fix:** rebuild on `Popover` + `Command` (cmdk is already a dependency and provides `role="combobox"`/`listbox`/`option`, arrow keys and Escape). Replace the three hand-rolled user pickers with one `UserSearchCombobox`.

### DS-26 · Sidebar locks are cosmetic and mean two different things
| Priority | Status | Where |
|---|---|---|
| High | Confirmed | Mentor (unverified) and Company (pending) sidebars; `app-sidebar.tsx:178-194` |

- **Problem:**
  - Locked **mentor** rows are `aria-disabled` spans: not focusable, and the reason only appears as a tooltip when the sidebar is collapsed.
  - Locked **company** rows are still `<Link>`s, shown only with a lock icon and `opacity-70`, so screen readers get no locked state.
  - Neither has a matching page gate. Mentor Sessions and Task Requests open fully, with active "Create" buttons, from the URL, Home cards or profile links. The pending Company account reached Manage Problem Statements with an active "New Problem Statement" button.
  - A row that is both locked and active is unreadable (muted text on 70%-opacity brand blue).
- **Evidence:** [mentor-sessions/mentor-desktop-sidebar-locked.png](assets/mentor-sessions/mentor-desktop-sidebar-locked.png), [mentor-sessions/mentor-desktop.png](assets/mentor-sessions/mentor-desktop.png), [manage-problem-statements/company-desktop.png](assets/manage-problem-statements/company-desktop.png).
- **Fix:** the page is the gate (DS-24 `AccessState`). Sidebar rows stay focusable links with `aria-describedby` → "Available after approval", plus a visible "Pending" chip instead of a lone lock icon.

### DS-27 · The role workspace is buried at the bottom of the sidebar
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Mentor ("Mentoring"), Company and Enabler groups |

- **Evidence:** at 1440×900 the Mentoring label sits at y=668 and the fixed sidebar footer starts at about y=676, so a mentor's own tools are invisible without scrolling, and the scrollbar is hidden (DS-01). At 768px the active item is cut in half ([mentor-mentees/mentor-tablet.png](assets/mentor-mentees/mentor-tablet.png), [manage-problem-statements/company-tablet.png](assets/manage-problem-statements/company-tablet.png)).
- **Fix:** order groups by role. The primary role's workspace comes directly under Home, and learner items collapse into a "Learn" group for non-learner roles.

### DS-28 · A permanent Connect-Discord bar overlays content
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | `src/components/dashboard/connect-banner.tsx`; Profile, μJourney |

- **Problem:**
  - The bar is fixed to the bottom with no close button.
  - It covers a stat card on mobile, "Profile Settings" on desktop and the μJourney empty-state text.
  - Its copy "Link your accounts to continue" implies a block that doesn't exist.
  - It also shows to signed-out visitors (`user.data` undefined is treated as not connected) and to pending companies.
- **Evidence:** [profile/student-mobile.png](assets/profile/student-mobile.png), [mujourney/student-mobile-become-expert.png](assets/mujourney/student-mobile-become-expert.png), [mujourney/anon-desktop.png](assets/mujourney/anon-desktop.png).
- **Fix:** an inline, dismissible card on Home and Profile only ("Connect Discord to earn karma for community activity · Connect · Not now"). Show it only to signed-in learners.

### DS-29 · Status labels and numbers the user can't trust
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Learning circles, μJourney, campus detail, leaderboard, home, company admin |

- **Hard-coded or wrong state:**
  - "Active" is hard-coded on circle detail (`circle-detail.tsx:157-162`).
  - Meetings show "Live Now" 4 days after ending (`meeting-detail-view.tsx:124-155`).
  - Not-started μJourney tasks say "pending" (`TaskList.tsx:49-53`).
  - Meeting status uses two encodings (colour bar vs badge).
- **Zero data treated as data:**
  - "Rank #1" with 0 karma, and ties shown as ranks 1/2.
  - All-zero bar charts drawn as 7 flat bars.
  - Home "My Circles: 0" sits above a list of circles.
  - Company admin KPIs show 0 / 0 / "5 of 5 seats" computed from a failed query.
  - Campus rank differs between the campus page and the Leaderboard.
- **Missing prerequisite shown as a zero-filled dashboard:**
  - An Enabler with no campus gets Campus Manage full of "-", 0 and a "C" monogram, with Transfer buttons enabled ([page-campus-manage.md](page-campus-manage.md)).
  - A learner with no Interest Group gets the full Sessions request form with Submit enabled.
- **Fix:** derive every status from data (start/end vs now). Add a "prerequisite missing" state ("Link a campus to see analytics · How to link"). Treat "no data" as its own state (hide ranks below a threshold; show a "No activity yet" chart placeholder). Never compute tiles from an errored query.

### DS-30 · One-click mutations on icon buttons with identical names
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (LC join, invites), Source-verified (sessions, task requests, management tables) | `circle-card.tsx:311-332` ("+" join nested in a `<Link>`, named "Join circle" on every card); `pending-invites.tsx:146-176` (✓/✕ named by `title` only, 32px); `sessions-page.tsx:136-227` (6 icon buttons named only by tooltip); `task-requests-page.tsx:673-707`; `Table.tsx:221-275` ("Edit"/"Delete" on every row) |

- **Impact:** joining or rejecting happens on a mis-tap with no confirm or undo. Screen-reader users hear "Join circle, Join circle, Join circle…". Disabled icon buttons show no tooltip, so there's no reason given.
- **Fix:** `aria-label` including the item ("Join React Kochi circle", "Accept invite from …"). Use text buttons for joins and accept/reject on cards. Add an undo toast for reversible actions and a `ConfirmDialog` for irreversible ones. Never nest buttons in links.

### DS-31 · Fixed-ratio cards and mismatched breakpoints break at tablet width
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed at 768px on 4 pages | `CampusSearchCard` (`aspect-8/5`), `UserSearchCard` (`aspect-square`), `ProjectCard` (`aspect-[8/7]`), event hero (`md:aspect-[4/1]`); `EventMobileBar` (`fixed … lg:hidden`) |

- **Problem:** content is absolutely positioned inside fixed aspect ratios, so chips overlap the campus title, project footers are cut off and the event title overlaps the back button. The "mobile" fixed CTA bar switches at `lg` while the sidebar appears at `md`, so at 768px it renders under the open sidebar. Fixed card heights also make mobile pages very long (IG list 5,838px, IG detail 5,225px, μJourney 4,993px at 390px wide).
- **Evidence:** [search-campuses/student-tablet.png](assets/search-campuses/student-tablet.png), [events-detail/student-tablet.png](assets/events-detail/student-tablet.png).
- **Fix:** cards size to content (`min-h` instead of `aspect-*`); one breakpoint contract (`md` = sidebar visible = desktop chrome); compact list rows on mobile.

### DS-32 · Error branches drop the page header; entity errors all look like "not found"
| Priority | Status | Where |
|---|---|---|
| Medium | Confirmed | Company Mentors (`:72`) and Tasks (`:106`) replace the page with a red box (`h1=0`); public profile shows "not found or private" for every error; μJourney user shows a red "Failed to load journey" + raw "Private Profile" for a private journey; the LC invite link shows "Invalid or Expired" after a 10s spinner for a 500; circle detail spins forever on failure; job and problem-statement detail show "not found / deleted" for 403 and 5xx |

- **Fix:** render `PageHeader` first, then the state. Distinguish private (explain and offer the owner a link to the privacy setting), not found (404 state), no access (DS-24) and server error (retry). Don't retry 4xx responses in react-query.

### DS-33 · Learner-only UI is shown to every role
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed | Top-bar XP/level bar (`GameProgressBar`, "lvl1 0/20") for Mentor and Company; Problem Statements "Participating" tab and solver CTAs, Leaderboard, μJourney links for Company |

- **Fix:** gate learner gamification on the learner role; the company sidebar gets only company items plus shared discovery.

### DS-34 · Small inconsistencies that add up
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed | App-wide |

- Four back-link styles: ghost `router.back()` button, 13px "‹ Back" text, outlined "Back to Circles" pill, "Back to Circle" pill.
- Two "μ" characters: "µVerse" uses the micro sign U+00B5 and "μJourney" uses Greek mu U+03BC (`nav-config.ts:266` vs `:343`). The codebase mixes them (~40 lines micro sign, ~61 lines Greek mu), so a tab can read "Connect Discord | µLearn | μLearn".
- Search clear buttons are icon-only and unnamed (`jobs-page-client.tsx:257-266`, `talent-pool-client.tsx:731-739`).
- "Sessions" means four things: learner requests (`/sessions`), mentor sessions, admin session verification and IG office hours.
- Half-retired routes are still live and still have learner tour steps: Courses (removed from nav in `3cdbb26c`), Jobs (nav and quick action commented out, but job notifications still link there), Sessions (nav commented out, no access rule) and Reports (nav item deleted in `c53a2e34`, no access rule, open to all roles).
- Mixed dates: "11/16/2026" (`toLocaleDateString()`) vs "Nov 16, 2026" (date-fns).
- Naming drift: one feature is called "Job Management", "Manage Jobs & Gigs", "Jobs" and "Company Jobs"; Task Requests is also "My Tasks"; "Manage Events" sits under Management, not Company.
- Inline `fontFamily: var(--font-inter)` overrides in the learning-circle feature (`circle-card.tsx:273`, `pending-invites.tsx:41-46`, `invite-link-view.tsx:100`).
- Detail pages have static titles ("Event Details", "Campus Details", "Problem Statement") instead of `generateMetadata` with the item name.
- URL state: Search, Projects and Leaderboard sync filters to the URL; Events, Problem Statements and Weekly Twitches don't. Project details and the PS preview are modal-only (not shareable).
- `StateDisplay` default copy ("Nothing here. Yet. Curiosity doesn't always find answers…") is left on ~16 of 55 `no-results` uses. The 404 "broken moon" art is reused for permission states.
- Orphan routes with no nav entry or link: `/dashboard/company`, `/dashboard/mentor/opportunities`, `/dashboard/learning-circle/invites` (its only link is hidden from users without a college).
- Search toolbars don't wrap on mobile (`office-hours-cards`, `gys-cards` squeeze the input to "Search sessi").
- Registration and edit forms validate differently (`register.schema.ts:148` founded year has no minimum; the edit form requires ≥ 1800, so saved data blocks the edit stepper; see [page-company-profile-edit.md](page-company-profile-edit.md)).

### DS-35 · Theme-blind surfaces in dark mode
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed (dark mode forced) | Projects cards hard-coded dark; event hero and card scrim use `bg-foreground`, so they become pale blocks in dark mode; logo tagline nearly invisible |

- **Evidence:** [events-detail/student-desktop-dark.png](assets/events-detail/student-desktop-dark.png).
- **Fix:** use `bg-card` / `bg-black/60` overlays, not `foreground`; test every new surface in both themes.

### DS-36 · Wasteful requests that also multiply error toasts
| Priority | Status | Where |
|---|---|---|
| Low | Confirmed (network) | Opportunities and Task Requests fire 4 parallel list queries (one per tab), so a 403 gives 4 stacked toasts; typing "react" in Opportunities search sent 20 requests (no debounce); company Tasks fires 6 requests for tab counts and skeletons the page on every tab change |

- **Evidence:** [mentor-opportunities/mentor-desktop-search-toasts.png](assets/mentor-opportunities/mentor-desktop-search-toasts.png).
- **Fix:** one query with a status filter plus a counts endpoint (backend observation), a 300ms debounce on search inputs and `placeholderData: keepPreviousData` on tab changes.

### DS-37 · The `ghost` Button variant makes icons invisible
| Priority | Status | Where |
|---|---|---|
| High | Confirmed (courses overlay), Source-verified (other uses) | `src/components/ui/button.tsx:20-21`; 195 `variant="ghost"` uses, ~74 with `size="icon*"` |

- **Problem:** `ghost` is `text-transparent bg-linear-to-r … bg-clip-text` (gradient text). Lucide icons draw with `currentColor`, so they're invisible unless the caller adds its own `text-*` class. In the browser, the Courses "Read More" overlay close button computes `color: rgba(0,0,0,0)`, and no X is visible on desktop or mobile ([courses/student-desktop-read-more-overlay.png](assets/courses/student-desktop-read-more-overlay.png)). The file's own comment already recommends `plain` for icon buttons.
- **Fix:** make `ghost` a plain quiet button (`text-foreground hover:bg-muted`) and move the gradient text to a separate `gradient-text` variant for the few marketing CTAs that want it. Then audit the icon-only ghost buttons.

### DS-38 · Breakpoints hide features instead of reflowing them
| Priority | Status | Where |
|---|---|---|
| Medium | Source-verified (manage-event detail), Confirmed (connect-discord, campus tabs) | Manage Event detail: Publishing, Analytics and History panels are in a `hidden lg:block` column, and the Panels trigger and sheet are `sm:hidden`, so at 640–1023px they can't be reached; Connect Discord guidelines are `hidden md:flex` (gone on mobile); Campus and Notifications tabs scroll sideways with a hidden scrollbar (DS-01) |

- **Fix:** every feature reachable at every width. Side columns stack under the main content below `lg`; tab lists wrap or become a select on mobile.

## 5. Shell checks that passed

- The mobile navigation drawer opens as a Radix dialog with a close button and focus trap ([mobile-nav-drawer.png](assets/shared/mobile-nav-drawer.png)).
- The Notifications bell has an accessible name ("Notifications"); the avatar button is labelled "Account menu" ([desktop-account-menu.png](assets/shared/desktop-account-menu.png), [desktop-notifications.png](assets/shared/desktop-notifications.png)).
- Unauthorized redirects explain themselves with a toast.
- Dark mode is broadly supported. Issue seen: the logo's "a GTech Initiative" tagline nearly disappears on the dark top bar ([desktop-dark-search.png](assets/shared/desktop-dark-search.png)).
- The 404 page has a friendly message and a way home ([not-found.png](assets/shared/not-found.png)), but its title is an `h2` with no `h1` (DS-03).

## 6. Proposed common standards (input for epic #549)

| Area | Standard |
|---|---|
| Colour | Neutral surfaces; one brand blue `#1d6fe0` for primary actions and links; status pairs (bg/fg) from DS-05; chart palette only in charts |
| Type | Scale from DS-03; 12px minimum; sentence case for headings and buttons; one display font for `h1` only |
| Spacing | 4px grid; page padding 24px desktop / 16px mobile; card padding 20px desktop / 16px mobile; 24px between sections |
| Radius / elevation | 6 / 10 / 16px; `shadow-sm` resting, `shadow-md` overlays; no coloured glows |
| Page template | `PageHeader` (h1, description, primary action) → optional tabs → toolbar (search · filters · spacer · action) → content → pagination |
| Cards | White, 1px border, 16px radius, title `h2` 16px semibold, optional "View all →" link; the whole card is a stretched link if it navigates (DS-17) |
| Lists vs tables | Tables for ≥ 4 comparable attributes on desktop; two-line row cards under 768px |
| States | `StateDisplay` (empty / no results / no access / pending), `InlineErrorFallback` with retry, skeletons only for known layouts |
| Forms | `FormField` everywhere; helper text below; inline errors; primary button bottom-right (bottom full-width on mobile); destructive actions via `ConfirmDialog` naming the item |
| Icons | lucide only, 16/20px, unique per nav item, `aria-hidden` when decorative; no emoji |
| Motion | `motion-safe:` for anything decorative; 150–200ms transitions |
| Shell | `<header>` + `<nav>` + one `<main>`; skip link; icon-rail sidebar 768–1279px; Logout in the avatar menu only |

## 7. Unverified areas

Admin-only primitives (bulk-import dialogs, achievement simulators, the 1,431-line IG form dialog) were reviewed from source only. Verified Mentor and Company states, and the Campus Lead, IG Lead, Intern and Admin roles, couldn't be logged in (see README › Limitations).
