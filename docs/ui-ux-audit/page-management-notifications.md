# Notifications management (announcements & push)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

_No screenshot of the page itself: it is capability-gated and every test account (Learner, Mentor, Enabler, Company) was redirected to `/dashboard`. Findings are from source; the redirect is Confirmed._

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/notifications` (tabs via `?tab=push|delivery|activity|settings|access`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/notifications/page.tsx) · [notifications-client.tsx](../../src/app/(dashboard)/dashboard/management/notifications/notifications-client.tsx) · [manage-tabs.ts](../../src/features/notification/lib/manage-tabs.ts) · [announcements-panel.tsx](../../src/features/notification/components/manage/announcements-panel.tsx) · [activity-log-card.tsx](../../src/features/notification/components/manage/activity-log-card.tsx) · [push-panels.tsx](../../src/features/push/components/push-panels.tsx) · `CapabilityAccessCard` (features/dynamic-type) |
| Purpose | Admins and delegated staff publish in-app announcements and mobile push campaigns, check delivery, read the activity log, adjust engine settings (admin) and grant access (admin). |
| Roles with access | `requireCapability(CAPABILITIES.PUSH_NOTIFICATIONS)` in the server page (page.tsx:19) — Admins or users granted the capability; route-access lists `roles: []` ([route-access.ts:118-120](../../src/lib/auth/route-access.ts)). Sidebar "Notifications" under Management → Platform via `capabilityPage` ([nav-config.ts:573-580](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Learner, Mentor, Enabler, Company → all redirected to `/dashboard` (results JSON). Page content: source review only. |
| Sections inspected | PageHeader, tab list and URL state, panel composition, admin-only Access tab, unauthorised redirect. |

## 2. Current UI analysis

- **Overall:** One of the best-structured management pages in the codebase: shared `PageHeader`, tabs whose state lives in the URL (links and Back work), an `aria-label` on the tab list, labelled filters in the announcements panel (`aria-label="Status"`, `"Search announcements"`, `"Created by"`, `"More actions"`) and confirm dialogs for destructive actions.
- **Layout & hierarchy:** `PageHeader` (h1 "Notifications") + description; line-variant tabs with icons; one mounted panel at a time.
- **Typography & spacing:** No micro (`text-[9–11px]`) classes in the client, announcements panel or activity log.
- **Navigation:** Sidebar item for capability holders; tab deep links via `notificationManageTabHref`.
- **Component consistency:** Good. Uses shared Tabs, PageHeader, CapabilityAccessCard.
- **Usability:** Main risks are on small screens (hidden horizontal tab scroll) and in how unauthorised users are bounced.

## 3. UI/UX issues (Category A)

### MGT-NOTIF-01 · Unauthorised users are silently redirected
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Mentor, Enabler, Company |

- **Current problem:** `requireCapability` redirects to `/dashboard?unauthorized=true` (lib/auth/server.ts:186-197). Other restricted pages render a lock screen instead (DS-24).
- **Evidence:** Results JSON: final URL `/dashboard` for all four roles.
- **User impact:** Someone sent a link by an admin (e.g. before access was granted) lands on the home page with at most a toast and no explanation of who can grant "Notifications" access.
- **Why this priority:** Permission state poorly communicated; shared pattern.
- **Suggested improvement:** Render a lock state: "Notifications is limited to Admins and people they add. Ask an Admin to grant you access." (DS-24 recommendation).

### MGT-NOTIF-02 · Tabs scroll sideways on phones with no visible affordance
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 390×844 · capability holder |

- **Current problem:** The tab strip is `overflow-x-auto … [scrollbar-width:none]` (notifications-client.tsx:76-77) holding 5–6 tabs with icons ("Announcements", "Push campaigns", "Delivery", "Activity log", "Settings", "Access").
- **Evidence:** Source; the comment acknowledges the sideways scroll.
- **User impact:** On phones the last tabs (Settings / Access) are off-screen with nothing indicating more exist (DS-01).
- **Why this priority:** Hidden navigation on mobile.
- **Suggested improvement:** Add edge fade masks and `scrollIntoView` for the active tab, or switch to a `Select` under `sm`.

### MGT-NOTIF-03 · Settings tab is shown to non-admins as a read-only panel
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | Capability holder (non-admin) |

- **Current problem:** Only "access" is admin-only (manage-tabs.ts:34); "settings" renders `PushSettingsPanel canEdit={false}` for delegated users (client.tsx:113-115).
- **Evidence:** Source; not checked whether the panel explains why fields are disabled.
- **User impact:** Delegated staff may see disabled controls with no reason.
- **Why this priority:** Minor.
- **Suggested improvement:** Show a short note "Only Admins can change these settings" at the top of the panel when `canEdit` is false.

### MGT-NOTIF-04 · "Notifications" name collides with the personal notifications bell
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Admin / capability holder |

- **Current problem:** Sidebar item and h1 are "Notifications" (nav-config.ts:575-577, client.tsx:71); the top-bar bell is also "Notifications" for the user's own inbox.
- **Evidence:** Source.
- **User impact:** Admins searching for their own notifications may open the broadcast tool (and vice versa).
- **Why this priority:** Cosmetic naming.
- **Suggested improvement:** "Announcements & push" (or "Broadcasts") for the management page.

## 4. Functional bugs (Category B)

No functional bugs found in source.

- _Needs further verification:_ `push-panels.tsx` has no `isError` handling (0 occurrences); if its child panels don't handle errors either, failed loads will look empty (DS-19).

_Backend observations_ (not investigated, not fixed): for the redirected roles, the home page's usual calls (`400 company/profile/`, Mentor `400 mentor/status/` etc., DS-23).

## 5. Responsiveness

| Viewport | Findings (source) |
|---|---|
| Desktop 1440×900 | Tabs fit in one row; panels full width. |
| Tablet 768×1024 | Likely fits; with the 240px sidebar (DS-16) the 6 tabs may overflow into the hidden-scroll strip. Needs further verification. |
| Mobile 390×844 | Tab strip scrolls sideways with no scrollbar (MGT-NOTIF-02). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-NOTIF-A1 | Hidden horizontal scroll on tab list | client.tsx:76-77 | Medium | Fade edges / Select on mobile |
| MGT-NOTIF-A2 | Redirect with no on-page explanation | server.ts:192-194 | Medium | Lock screen |
| — | Positive: tab list `aria-label="Notification tools"`, labelled filters and row actions | client.tsx:81, announcements-panel.tsx:230-297 | — | Reuse as reference pattern |

## 7. Redesign recommendations

None. This page is a good reference for URL-synced tabs and labelled toolbars that other management pages (e.g. Campus Manage) should copy.

## 8. Final page assessment

- **Overall quality:** 4/5 (source estimate) — solid structure and a11y basics; small-screen tabs and the redirect pattern are the main gaps.
- **Most important problems:** MGT-NOTIF-01, MGT-NOTIF-02.
- **Redesign priority:** None.
- **Unverified areas:** All rendering (no test account holds the capability): announcement/push forms, delivery charts, activity log, settings, access management, mobile layout.
