# Problem Statements

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.
> **Recommended reference pattern** for listing pages (see "What makes it good" below). Detail page: [page-problem-statements-detail.md](page-problem-statements-detail.md).

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/problem-statements` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/problem-statements/page.tsx) · [problem-statements-client.tsx](../../src/features/problem-statements/components/problem-statements-client.tsx) · [problem-statements-filters.tsx](../../src/features/problem-statements/components/problem-statements-filters.tsx) · [problem-statement-card.tsx](../../src/features/problem-statements/components/problem-statement-card.tsx) · [problem-statements-view-toggle.tsx](../../src/features/problem-statements/components/problem-statements-view-toggle.tsx) · [problem-statement-detail-modal.tsx](../../src/features/problem-statements/components/problem-statement-detail-modal.tsx) · [problem-statements-pagination.tsx](../../src/features/problem-statements/components/problem-statements-pagination.tsx) |
| Purpose | Browse industry problem statements, filter/sort them, preview one, mark "I'm trying it" or submit a solution; track your own in "Participating". |
| Roles with access | All authenticated roles ([route-access.ts:63](../../src/lib/auth/route-access.ts)); Admin/Company additionally get "Manage statements". |
| Roles tested in browser | Learner (desktop/tablet/mobile, detail modal opened); Mentor, Enabler, Company (desktop screenshots). |
| Sections inspected | PageHeader, Browse/Participating tabs, search, category/status/sort selects, board/table toggle, cards, pagination, preview modal. |

## 2. Current UI analysis

### What makes it good (use it as the reference pattern)

1. **One clear header:** shared `PageHeader` with a single h1 and a one-line purpose ("Real-world problems from industry partners. Pick one, build a solution, and submit it."), and a role-specific action on the right ("Manage statements" for Company/Admin) instead of a separate admin page link in the body.
2. **Toolbar grammar:** search on the left, filters + sort on the right, sort marked with an icon (`⇅ Newest first`), board/table toggle with `aria-label`s ("Board view"/"Table view", view-toggle.tsx:20-24). Wraps to two clean rows on mobile instead of clipping (compare DS-16 on Events/Projects).
3. **Calm, information-first cards:** plain `bg-card` with a border (no gradients, no monograms), consistent anatomy — organisation avatar + name · status chip → title (2 lines) → description (2 lines) → skill chips with the category highlighted and "+n" overflow → footer with participants and deadline. Every card has the same height in a row.
4. **Real states:** server-side pagination with "Showing 1 to 12 out of 13 entries" and Page x of y; Browse vs Participating separated as tabs; an "Open/Closed" status on every card plus "Deadline passed / No deadline" in the footer.
5. **Preview + deep link:** the card opens a quick-look modal with the key CTAs and a "View Full Page" link to `/dashboard/problem-statements/[idOrSlug]`, so the detail is still shareable.
6. **Semantic cards:** each card is a real `<button>` (problem-statement-card.tsx:37-41) — keyboard-operable out of the box (unlike DS-17).

### Analysis

- **Overall:** The most coherent listing page in the learner area; issues are small and mostly polish.
- **Layout & hierarchy:** Header → tabs → toolbar → 3-column grid → pagination. Clear scan path.
- **Typography & spacing:** Card title `text-base font-semibold`, description `text-sm text-muted-foreground`, chips `Badge variant="secondary"`. Consistent with the design tokens.
- **Navigation:** Tabs and filters are local state only (not in the URL).
- **Component consistency:** shadcn `Tabs`, `Select`, `Badge`, `Dialog`, shared `PageHeader` throughout.
- **Usability:** Default sort mixes the 3 open statements with 10 closed ones (PS-02).

## 3. UI/UX issues (Category A)

### PS-01 · Closed statements dominate the default view
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** Default is "Any status" + "Newest first"; 10 of 13 statements are Closed, so 9 of the 12 cards on page 1 are things you can no longer join.
- **Evidence:** Desktop screenshot.
- **User impact:** Learners must scan past dead items to find work they can start.
- **Why this priority:** Workflow friction on the primary task.
- **Suggested improvement:** Default the status filter to "Open" (keep "Any status" one click away), or sort open-first; visually mute closed cards (`opacity-70`, "Closed" moved to footer).

![Problem Statements at 1440px](assets/problem-statements/student-desktop.png)

### PS-02 · Long unbroken strings are clipped mid-character
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 and 390×844 · Learner |

- **Current problem:** Description uses `line-clamp-2` (problem-statement-card.tsx:54-56) but no `break-words`, so a single long token ("tjkerbdjkvbsljbkejdbsvjk…") runs to the card edge and is cut without an ellipsis.
- **Evidence:** "test user" and "test statement" cards (seed data, but real users paste URLs and code).
- **User impact:** Looks broken with URLs or long words.
- **Why this priority:** Cosmetic robustness.
- **Suggested improvement:** Add `break-words` (or `[overflow-wrap:anywhere]`) to title and description.

### PS-03 · Company accounts see learner participation UI
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** The "Participating" tab renders for any authenticated user (problem-statements-client.tsx:208), and the preview/detail show "I'm Trying It" / "Submit Solution" regardless of role.
- **Evidence:** `company-desktop.png` shows Browse/Participating next to "Manage statements".
- **User impact:** Company users (who post problems) are offered actions meant for solvers.
- **Why this priority:** Role-appropriateness/IA confusion.
- **Suggested improvement:** For Company, replace "Participating" with "My statements" (link to manage view) and hide solver CTAs.

![Problem Statements · Company](assets/problem-statements/company-desktop.png)

### PS-04 · Preview modal: skeleton flash, CTA order, weak "View Full Page"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** The modal opens with header data then shows a skeleton while the description loads. Footer order is "Submit Solution" (outline) then "I'm Trying It" (primary), and "View Full Page" is plain unstyled text on the left.
- **Evidence:** `student-desktop-detail-modal.png`.
- **User impact:** Brief empty modal; "View Full Page" doesn't look clickable; the step order (try → submit) is reversed visually.
- **Why this priority:** Polish.
- **Suggested improvement:** Prefetch detail on card hover/focus; render "View full page →" as `Button variant="link"`; order "I'm trying it" (primary) before "Submit solution".

![Preview modal](assets/problem-statements/student-desktop-detail-modal.png)

### PS-05 · Tab, filters and page are not in the URL
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all |

- **Current problem:** `tab`, `category`, `browseStatus`, `sortBy`, `viewMode`, page are `useState` (problem-statements-client.tsx:50-57); the preview modal is not URL-addressable.
- **Evidence:** Code.
- **User impact:** Returning from the detail page resets everything to page 1/Browse.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Sync to query params as Projects and Search do.

### PS-06 · "Open" chip and Closed/"Deadline passed" double signal
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Green "Open" text on a light green tint is low-contrast (DS-05); closed cards say "Closed" top-right and "Deadline passed" bottom-right.
- **Evidence:** Screenshot.
- **User impact:** Repetition; hard-to-read status for low-vision users.
- **Why this priority:** Cosmetic/contrast.
- **Suggested improvement:** Darker success text token; for closed cards show only the footer text.

### PS-07 · Board/table toggle on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | 390×844 · Learner |

- **Current problem:** The view toggle is shown on mobile, where a table view is unlikely to be usable.
- **Evidence:** `student-mobile.png` (toggle visible); table view itself not opened on mobile.
- **User impact:** Possible horizontal-scroll table (DS-14).
- **Why this priority:** Unverified.
- **Suggested improvement:** Hide the toggle `<md` and force board view.

![Problem Statements at 390px](assets/problem-statements/student-mobile.png)

## 4. Functional bugs (Category B)

### PS-B1 · React hydration mismatch (#418) on every load
- **Status:** Confirmed (automated console capture for Learner, Mentor, Enabler and Company at desktop; Learner at tablet) · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in. 2. Open `/dashboard/problem-statements`. 3. Check the console.
- **Expected:** No errors.
- **Actual:** `PAGEERROR Minified React error #418` (text content / element mismatch). Probable cause: `isAuthenticated = typeof window !== "undefined" ? authStore.isAuthenticated() : false` (problem-statements-client.tsx:59-60) — the server renders without the Browse/Participating `Tabs` (`isAuthenticated && …`, :208) and the client renders them, so React discards the server HTML (layout shift, lost SSR benefit).
- **Fix:** Read auth in an effect/`useSyncExternalStore` with a server snapshot of `false`, or render the tabs unconditionally (all dashboard users are authenticated by the route guard).

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Mentor: `400 /mentor/status/`, `403 /mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3 columns, page 1,454px, pagination visible. |
| Tablet 768×1024 | Toolbar wraps; no clipping (automated `wide` empty). 2 columns, 2,437px. |
| Mobile 390×844 | Toolbar on 2 rows (search; selects + toggle); 1 column, 3,653px. Good. |

![Problem Statements at 768px](assets/problem-statements/student-tablet.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| PS-A1 | Search input unlabeled | automated `unlabeled: "Search by title, description or company…"` | Medium | `aria-label="Search problem statements"`. |
| PS-A2 | Whole card is a `<button>` containing an `h3`: name = full card text; headings inside buttons are flattened by AT | problem-statement-card.tsx:37-56 | Low | Make the title a button/link with a stretched hit area; keep the rest as plain content. |
| PS-A3 | Card has no explicit `focus-visible` ring (relies on browser default) | :40 | Low | Add the same ring as Search cards. |
| PS-A4 | Low-contrast "Open" chip | DS-05 | Low | Token fix. |
| — | View toggle has `aria-label`s and `title`s — good | view-toggle.tsx:20-24 | — | Reuse. |

## 7. Redesign recommendations

None needed. Use this page as the template for Projects, Events, Weekly Twitches and Search: `PageHeader` (+ role action) → optional tabs → toolbar (search left / filters+sort right, wraps on narrow widths) → plain cards with fixed anatomy → numbered pagination.

## 8. Final page assessment

- **Overall quality:** 4/5 — calm, consistent and informative; small polish items plus a hydration error.
- **Most important problems:** PS-B1, PS-01, PS-03.
- **Redesign priority:** None.
- **Unverified areas:** Participating tab contents, table view, "I'm Trying It"/submit flows (mutations), anonymous view.
