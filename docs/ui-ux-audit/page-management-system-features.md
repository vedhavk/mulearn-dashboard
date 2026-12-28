# Features (System & Configurations)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/system/features` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx) · [features-client.tsx](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx) · [grit-meter-item.tsx](../../src/features/grit-meter/components/grit-meter-item.tsx) · [app-version-item.tsx](../../src/features/app-version/components/app-version-item.tsx) |
| Purpose | Turn platform-wide features on or off (Grit Meter), and for Admins, set the mobile app's latest/minimum versions and store links. |
| Roles with access | `MANAGEMENT_ROLES` = Admin, Associate, Fellow ([route-access.ts:115](../../src/lib/auth/route-access.ts), [page.tsx:15](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx)). The "Mobile app" category is Admin-only ([features-client.tsx:28-37](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx), tested in `page.test.tsx`). Reached via the System & Configurations hub card "Features". |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link + header, Gamification category (Grit Meter toggle), Mobile app category (version form). |

## 2. Current UI analysis

- **Overall:** It is small and mostly well built. The app-version form is the best-labelled form in this batch, with per-field help, `aria-describedby`, inline errors, Discard/Save and dirty tracking. The Grit Meter row is the weak part: its switch has no accessible name, a single tap changes a platform-wide setting, and a load error looks like "Disabled".
- **Layout & hierarchy:** Back link → `h1` → category cards with a header strip and divided rows. The categories use `h3` directly under the `h1` ([features-client.tsx:67](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx)).
- **Typography & spacing:** The ad-hoc `text-3xl tracking-tight` `h1` ([page.tsx:29](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx)) differs from `PageHeader` (DS-03). Category titles are `text-sm`, row titles `text-sm`, help `text-xs`. The type is small but readable.
- **Navigation:** It has a "Back to System & Configurations" link ([page.tsx:19-26](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx)). Good.
- **Component consistency:** It uses the shared `Switch`, `Badge`, `Spinner`, `QueryErrorState`, `Input` and `Label` components. Colours bypass tokens: `bg-purple-500/15 text-purple-600` ([features-client.tsx:19](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx)) and the emerald badge and icon ([grit-meter-item.tsx:29,42](../../src/features/grit-meter/components/grit-meter-item.tsx)), see DS-08.
- **Usability:** The subtitle "Configure system feature flags, status, and toggles" ([page.tsx:31](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx)) promises a flag console, but non-Admins get exactly one toggle.

## 3. UI/UX issues (Category A)

### MGT-SYS-FEAT-01 · Grit Meter switch has no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** `<Switch checked onCheckedChange disabled />` has no `id`/`<Label htmlFor>`, `aria-label` or `aria-labelledby` ([grit-meter-item.tsx:59-63](../../src/features/grit-meter/components/grit-meter-item.tsx)). The "Grit Meter" text is a sibling `<span>` ([grit-meter-item.tsx:34](../../src/features/grit-meter/components/grit-meter-item.tsx)) and isn't linked to the switch.
- **Evidence:** A screen reader announces "switch, off" with no name.
- **User impact:** Screen-reader users cannot tell what the only control on the page does.
- **Why this priority:** Critical a11y: the primary control is unlabelled.
- **Suggested improvement:** Give the title `id="grit-meter-label"` and the description `id="grit-meter-desc"`, then set `aria-labelledby="grit-meter-label" aria-describedby="grit-meter-desc"` on the `Switch`. Alternatively, wrap the title in `<Label htmlFor="grit-meter-switch">`.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

### MGT-SYS-FEAT-02 · Platform-wide toggle flips instantly on one click
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** `onCheckedChange={handleToggle}` calls `toggleMutation.mutate(checked)` immediately ([grit-meter-item.tsx:22-24,61](../../src/features/grit-meter/components/grit-meter-item.tsx)). The feature controls "daily activity tracking, HP decay, and level floor protection" for every learner.
- **Evidence:** The switch has no `ConfirmDialog` or undo.
- **User impact:** A stray click, or a mis-tap on mobile, starts or stops HP decay for the whole platform.
- **Why this priority:** A high-impact action without a safeguard, causing workflow risk rather than a blocked task.
- **Suggested improvement:** Wrap the change in the shared `ConfirmDialog`: "Turn off Grit Meter for all learners? Daily HP decay and level floor protection stop until you turn it back on." The success toast should state the new state.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

### MGT-SYS-FEAT-03 · Load error shown as "Disabled" (no error state)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin, Associate, Fellow |

- **Current problem:** Only `isLoading` is read ([grit-meter-item.tsx:16](../../src/features/grit-meter/components/grit-meter-item.tsx)). On error, `isEnabled = data?.enabled ?? false` and the badge says "Disabled" ([grit-meter-item.tsx:19,46](../../src/features/grit-meter/components/grit-meter-item.tsx)). The app-version item next to it correctly uses `QueryErrorState` ([app-version-item.tsx:89-94](../../src/features/app-version/components/app-version-item.tsx)). See DS-11. The functional effect is described in MGT-SYS-FEAT-B1.
- **Evidence:** See the lines above.
- **User impact:** Admins see a false status.
- **Why this priority:** Misleading status on a primary control.
- **Suggested improvement:** On `isError`, replace the badge and switch with `<InlineErrorFallback message="Couldn't load Grit Meter status" onRetry={refetch} />` and keep the switch disabled.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

### MGT-SYS-FEAT-04 · Page copy overstates scope; one-item page for non-Admins
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Associate, Fellow |

- **Current problem:** The subtitle says "Configure system feature flags, status, and toggles." ([page.tsx:31](../../src/app/(dashboard)/dashboard/management/system/features/page.tsx)) and the hub card says "Manage system feature flags and toggles." ([management-sections.ts:313](../../src/lib/management-sections.ts)). Associates and Fellows get a single switch in a "Gamification" category.
- **Evidence:** `FeaturesClient` renders only `GritMeterItem` for non-Admins ([features-client.tsx:17-26](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx)).
- **User impact:** Users expect a list of flags and wonder whether some failed to load.
- **Why this priority:** Copy and expectation mismatch only.
- **Suggested improvement:** Change the subtitle to "Turn platform features on or off and manage mobile app updates." (Admin) or "Turn platform features on or off." (others), chosen with `isAdmin`.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

### MGT-SYS-FEAT-05 · Label and switch far apart on wide screens
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop 1440 · all |

- **Current problem:** The page container is full width (`w-full`, [features-client.tsx:16](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx)) and the row is `flex justify-between` ([grit-meter-item.tsx:27](../../src/features/grit-meter/components/grit-meter-item.tsx)). On a 1440 px screen the switch sits ~1000 px from its label.
- **Evidence:** No `max-w-*` on the page or category.
- **User impact:** Harder to tie the control to its label, especially when zoomed.
- **Why this priority:** Readability and cosmetic.
- **Suggested improvement:** Wrap the content in `max-w-3xl`. The app-version grid also reads better at that width.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

### MGT-SYS-FEAT-06 · Raw palette colours and low-contrast "Enabled" badge
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · all |

- **Current problem:** The "Enabled" badge is `text-emerald-600` on `bg-emerald-500/15` ([grit-meter-item.tsx:42](../../src/features/grit-meter/components/grit-meter-item.tsx)). The category icon uses `bg-purple-500/15 text-purple-600` ([features-client.tsx:19](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx)). This is the same tint-on-tint contrast problem as DS-05, plus token bypass (DS-08).
- **Evidence:** See the lines above.
- **User impact:** The status text is close to the 4.5:1 limit, and the colours don't follow the theme.
- **Why this priority:** Cosmetic or contrast-adjacent. The text label still carries the meaning.
- **Suggested improvement:** Use `Badge variant="success"`-style tokens (`bg-success/15 text-success-foreground`, or a darker success text token), and `bg-brand-purple/15 text-brand-purple` for the icon.

_No screenshot: page requires the Admin / Associate / Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-SYS-FEAT-B1 · After a failed status fetch, the switch stays enabled and shows "off"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make the Grit Meter status request fail (network or 5xx) while the feature is actually ON. 2. Open Features.
- **Expected:** An error state with retry, and the switch disabled.
- **Actual:** `isLoading` becomes false, `isEnabled` falls back to `false`, the badge reads "Disabled", and the switch is interactive ([grit-meter-item.tsx:16-19,62](../../src/features/grit-meter/components/grit-meter-item.tsx)). Clicking it sends `mutate(true)` for a feature that is already on. A user who believes it is off can't trust what they see.

_Backend observations_ (not investigated, not fixed): `useToggleGritMeter` shows a generic "Failed to update Grit Meter feature status." toast on error (`src/features/grit-meter/hooks`). The backend's error reason is not surfaced.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Full-width rows, so the switch is far from its label (MGT-SYS-FEAT-05). The app-version grid `sm:grid-cols-[15rem_1fr_1fr]` is well proportioned. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | The Grit Meter row keeps the icon, text and switch on one line. The text wraps and the switch stays reachable. App-version fields stack correctly: version fields go two-up (Android/iOS) with visible platform labels, and the store link goes full width ([app-version-item.tsx:176-184](../../src/features/app-version/components/app-version-item.tsx)). The switch hit area is small (DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-SYS-FEAT-01 | Switch has no accessible name | [grit-meter-item.tsx:59-63](../../src/features/grit-meter/components/grit-meter-item.tsx) | High | `aria-labelledby`/`aria-describedby` |
| — | Heading levels skip from `h1` to `h3` | [features-client.tsx:67](../../src/app/(dashboard)/dashboard/management/system/features/features-client.tsx) | Low | Use `h2` for category titles |
| — | Loading spinners have no text alternative | [grit-meter-item.tsx:36,58](../../src/features/grit-meter/components/grit-meter-item.tsx) | Low | Add `aria-label="Loading"` / `role="status"` (if `Spinner` does not already) |
| — | App-version form labelling is correct (sr-only platform + field label, help and error via `aria-describedby`) | [app-version-item.tsx:201-226](../../src/features/app-version/components/app-version-item.tsx) | — | Use it as the model for the other forms |

## 7. Redesign recommendations

Not needed. Fix MGT-SYS-FEAT-01/02/03 inside `GritMeterItem`. When more toggles arrive, extract a `FeatureToggleRow` (labelled switch + confirm + error state) so each new flag gets these right by default.

## 8. Final page assessment

- **Overall quality:** 3.5/5. A good form for app versions, but the platform-wide toggle is unlabelled, unconfirmed and can show a false status.
- **Most important problems:** MGT-SYS-FEAT-01, MGT-SYS-FEAT-02, MGT-SYS-FEAT-B1 / MGT-SYS-FEAT-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals and the actual badge contrast, whether `Spinner` exposes a status role, behaviour of API errors (status fetch, toggle, app-version save), the concurrent-admin merge logic in `AppVersionForm` ([app-version-item.tsx:127-142](../../src/features/app-version/components/app-version-item.tsx)). Not browser-tested.
