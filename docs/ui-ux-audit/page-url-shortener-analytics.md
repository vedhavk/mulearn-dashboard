# URL Analytics

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/url-shortener/[id]/analytics` (template audited) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/url-shortener/[id]/analytics/page.tsx) · [analytics-view.tsx](../../src/features/url-shortener/components/analytics-view.tsx) · breakdown components in [src/features/url-shortener/components](../../src/features/url-shortener/components) (`clicks-chart.tsx`, `ip-breakdown.tsx`, …) |
| Purpose | Shows click analytics for one short link: totals, timeline, and geo/tech/traffic breakdowns. |
| Roles with access | Inherits the `/dashboard/url-shortener` prefix: `MANAGEMENT_ROLES` = Admins, Associate, Fellow ([route-access.ts:236-238](../../src/lib/auth/route-access.ts)). Reached from the TrendingUp icon on the list. No nav entry. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back and Refresh row, title, URL strip (copy/open), 5 KPI pills, zero-clicks banner, Click Timeline, 3 tabbed breakdown panels (Geo, Tech, Traffic), loading, error, empty and invalid-ID states. |

## 2. Current UI analysis

- **Overall:** A tidy analytics layout with proper loading, error and empty states, which is better than most pages audited. The problems are micro type, ad-hoc tab controls, one meaningless chart, and the display of raw visitor IP addresses.
- **Layout & hierarchy:** One h1 (link title, or "Link Analytics", analytics-view.tsx:367-369). Panel titles are `span`s (:461) and the breakdown tabs have no headings, so h1 is the only heading on the page.
- **Typography & spacing:** `text-[11px]` for KPI labels, both URL strips and the clicks badge (:192, :376, :393, :465), see DS-04. The URLs, the most important text here, are the smallest text on the page.
- **Navigation:** "← URL Shortener" back link (:341-350), hidden to an icon on mobile. The tab title "URL Analytics" (page.tsx:5) vs the h1 (link title) is fine.
- **Component consistency:** Custom `TabBar` (:110-155): Buttons on desktop, a `Select` on mobile, instead of the project's `Tabs`. Custom `EmptyState` (:200-223) instead of `StateDisplay`. `min-h-screen bg-background` wrapper (:336) inside the dashboard card.
- **Usability:** Refresh with feedback toasts is good. There is no date-range control: the timeline is always `all_time` (:471).

## 3. UI/UX issues (Category A)

### URL-AN-01 · The link URLs and KPI labels are 11px
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** The short URL and destination URL are `font-mono text-[11px]` and truncated (analytics-view.tsx:376, :393). KPI labels and the clicks badge are also `text-[11px]` (:192, :465).
- **Evidence:** DS-04.
- **User impact:** The thing users came to identify, which link this is, is the hardest text to read, and the long URL is cut off with no way to see it in full (no `title` and no expand).
- **Why this priority:** Readability of key information.
- **Suggested improvement:** `text-sm` mono for the short URL and `text-sm text-muted-foreground` for the destination, with a `title={long_url}` tooltip plus an "Open destination ↗" link. KPI labels at `text-xs`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-AN-02 · The "Distribution" tab is a single bar of the total
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 1440×900 · Associate |

- **Current problem:** Traffic panel › "Distribution" renders `ClicksChart total={total_clicks}` (analytics-view.tsx:514, :519). That component draws one horizontal bar, `[{ name: "Clicks", value: total }]` (clicks-chart.tsx:25-26).
- **Evidence:** See lines.
- **User impact:** A whole tab for one number that is already shown twice (KPI pill and timeline badge).
- **Why this priority:** Clutter, not a blocker.
- **Suggested improvement:** Remove the tab. If a distribution view is wanted, show clicks by weekday or hour from `time_based_data`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-AN-03 · Raw visitor IP addresses are shown to every manager
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** The Traffic panel › "IP Address" tab lists each visitor IP with click counts (analytics-view.tsx:513, :518; ip-breakdown.tsx:34-42). It is visible to every Admin, Associate and Fellow.
- **Evidence:** See lines.
- **User impact:** IP addresses are personal data. Showing them in full adds little insight for link owners and creates a privacy exposure. This is flagged as a UX and product concern, not a legal assessment.
- **Why this priority:** Poor information choice with privacy risk. It doesn't block the task.
- **Suggested improvement:** Replace it with "Unique visitors" (count of distinct IPs) as a KPI, or mask the last octet (`203.0.113.x`). Keep the raw IP list Admin-only if it is truly needed.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-AN-04 · Custom tab bar has no tab semantics
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** On desktop, `TabBar` is plain `Button`s switching `variant` (analytics-view.tsx:140-151), with no `role="tablist"/"tab"`, no `aria-selected`/`aria-pressed`, and no arrow keys. On mobile it is a `Select` with no label (:124-136). The panel has no heading, so a screen-reader user doesn't know which panel is "Geo", "Tech" or "Traffic".
- **Evidence:** See lines.
- **User impact:** Assistive technology can't tell which view is active.
- **Why this priority:** An a11y gap on the main interactions.
- **Suggested improvement:** Use the shared `Tabs`/`TabsList`/`TabsTrigger` (Radix gives the roles and arrow keys). Give each panel a visible title ("Location", "Technology", "Traffic") as an `h2`.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-AN-05 · No date range, and the timeline is always all-time
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 1440×900 · Associate |

- **Current problem:** Only `time_based_data.all_time` is plotted (analytics-view.tsx:471-474). There is no 7d/30d/all selector.
- **Evidence:** See line. Whether the API returns other buckets wasn't checked.
- **User impact:** For a link that has been live for months, recent campaign spikes are flattened. Users can't answer "how did last week's post do?".
- **Why this priority:** Missing a core analytics workflow.
- **Suggested improvement:** Add a `ToggleGroup` (7 days / 30 days / All time) in the timeline header and filter `all_time` client-side if the API has no buckets.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

### URL-AN-06 · Back link loses its text on mobile and is a Link wrapped around a Button
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 390×844 · Associate |

- **Current problem:** `<Link aria-label="Back"><Button variant="link">…<span className="hidden sm:inline">URL Shortener</span></Button></Link>` (analytics-view.tsx:341-350) puts a button inside a link, giving two tab stops and invalid nesting. On mobile only the arrow shows. Refresh is also icon-only on mobile (:361) but has no `aria-label` there.
- **Evidence:** See lines.
- **User impact:** Unclear back target on phones. The mobile Refresh button has no name.
- **Why this priority:** Minor.
- **Suggested improvement:** `<Button asChild variant="ghost"><Link href="/dashboard/url-shortener"><ArrowLeft/> URL Shortener</Link></Button>`. Add `aria-label="Refresh analytics"` to Refresh.

_No screenshot: page requires the Admin/Associate/Fellow role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### URL-AN-B1 · "Retry" on the invalid-ID state refetches the same missing ID
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Reach the view with an empty `id`.
- **Expected:** A way back to the list.
- **Actual:** The "Invalid URL ID" state's only action is "Retry" → `handleRefresh` → `refetch()` for the same empty id (analytics-view.tsx:268-276), which can never succeed. It should link to `/dashboard/url-shortener`.

### URL-AN-B2 · Mobile Refresh button has no accessible name
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Below `sm`, focus the Refresh button with a screen reader.
- **Expected:** "Refresh analytics".
- **Actual:** The text is `hidden sm:inline` (analytics-view.tsx:361) and there is no `aria-label`, so it is announced as an unlabelled button.

_Backend observations_ (not investigated, not fixed): `page.tsx` types `params` as a plain object and wraps it in `Promise.resolve` (page.tsx:9-10). In Next 16, `params` is already a Promise, so this works only because `Promise.resolve` unwraps it. Typing it as `Promise<{id:string}>` and passing it straight through would be clearer.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 5 KPI pills in a row (`lg:grid-cols-5`), full-width timeline, 3 breakdown panels (`lg:grid-cols-3`). Panel tab buttons are `text-xs` in narrow columns, and three tabs per panel at about 400px may wrap. |
| Tablet 768×1024 | 4 KPI columns, so the 5th pill ("Created") wraps alone to a second row (`md:grid-cols-4`, :403). Panels stack. The tab bar becomes a `max-w-[200px]` Select (:124). |
| Mobile 390×844 | 2-column KPIs (5 pills → last one orphaned). The URL strips stack (`flex-col sm:flex-row`). The page is fine overall. The copy and open icons are 28px and 12px targets (:98, :387; DS-09). |

Recommended: use 4 KPI pills (move "Created" next to the title as meta text) so the grid divides evenly at every breakpoint.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| URL-AN-04 | Tab bar without tab roles; mobile Select unlabelled | analytics-view.tsx:124-151 | Medium | Shared `Tabs` |
| URL-AN-01 | 11px text for key info | :192, 376, 393, 465 | Medium | `text-sm`/`text-xs` |
| URL-AN-A1 | Only one heading on the page; panels have no headings | :461, :167-172 | Low | `h2` per section |
| URL-AN-A2 | Charts have no text alternative (timeline) | timeline-chart.tsx | Medium | Summary text, e.g. "Peak: 120 clicks on 3 Dec", or a data table |
| URL-AN-B2 | Icon-only Refresh on mobile | :361 | Low | `aria-label` |
| URL-AN-A3 | Open-in-new-tab icon target 12px | :387 | Low | Pad to 32px+ |

## 7. Redesign recommendations

Not needed. Targeted fixes (URL-AN-01 to 05) are enough. Suggested header compaction:

```text
← URL Shortener                                        [⟳ Refresh]
Hackathon form                                  Created 3 Dec 2026
mulearn.org/r/hack25  [Copy] [Open ↗]   → forms.gle/abc… (tooltip)
┌ Clicks 1,204 ┐┌ Unique visitors 830 ┐┌ Countries 6 ┐┌ Cities 41 ┐
┌ Click timeline ─────────────── [7d | 30d | All] ┐
└─────────────────────────────────────────────────┘
┌ Location (Tabs) ┐ ┌ Technology (Tabs) ┐ ┌ Traffic sources ┐
```

## 8. Final page assessment

- **Overall quality:** 3.5/5. Good state handling and a clear structure. Let down by micro type, a meaningless chart, ad-hoc tabs and raw IP display.
- **Most important problems:** URL-AN-01, URL-AN-03, URL-AN-04, URL-AN-05.
- **Redesign priority:** None.
- **Unverified areas:** rendered visuals; real data volumes (many countries or IPs; `max-h-64` panels scroll with hidden scrollbars, DS-01); how the page behaves when the API errors; whether the API returns non-all-time buckets.
