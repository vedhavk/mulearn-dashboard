# Manage Companies (legacy redirect)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-companies` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-companies/page.tsx) (server `redirect`) → [role-verification-client.tsx](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx) "Company" tab → [manage-companies-table.tsx](../../src/features/manage-companies/components/manage-companies-table.tsx) |
| Purpose | Old URL for company verification and lifecycle (approve / reject / deactivate / reactivate companies). Since 2026-09-25 it redirects to `/dashboard/management/role-verification?tab=company` ([page.tsx:4-7](../../src/app/(dashboard)/dashboard/management/manage-companies/page.tsx)). |
| Roles with access | `ADMIN_ROLES` = Admin, for both the legacy route ([route-access.ts:211-213](../../src/lib/auth/route-access.ts)) and the destination ([route-access.ts:127-129](../../src/lib/auth/route-access.ts)). The stub page itself has no `requireRole` and relies on the middleware and the destination's check. |
| Roles tested in browser | None (source review only) |
| Sections inspected | The redirect, inbound links still using the old URL, and how the destination presents company management (queue tabs, status tabs, sponsorship block, table actions). The destination page as a whole is covered by the Role Verification page doc. |

## 2. Current UI analysis

- **Overall:** There is no UI at this route. The UX question is whether admins can still find "companies" after the merge. The answer is partly: the capability now sits behind the label "Role Verification", although part of it (deactivate/reactivate verified companies) isn't verification at all.
- **Layout & hierarchy (destination):** `h1` "Role Verification" → queue tabs Mentor / Enabler / College / Company ([role-verification-client.tsx:30-62](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx)) → in the Company tab, a pending IG-sponsorship block, then status `Tabs`, then `TableTop`, then the table ([manage-companies-table.tsx:362-400](../../src/features/manage-companies/components/manage-companies-table.tsx)).
- **Typography & spacing:** The destination `h1` is `text-2xl md:text-3xl` (DS-03).
- **Navigation:** The redirect keeps old bookmarks working (good). Notification deep links still point to the old URL.
- **Component consistency:** The queue tabs are hand-built underline buttons with `role="tab"`. The status tabs are shadcn `Tabs` pills, so there are two different tab styles stacked on one screen.
- **Usability:** Row actions use `RowActionButton` with labels and tooltips (good).

## 3. UI/UX issues (Category A)

### MGT-COMP-01 · Company management can't be found under a "company" name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** No hub card, search entry or sidebar item is labelled "Companies". The only routes are "Role Verification" (Verification Portal / User Management) and its Company tab ([management-sections.ts:89-108](../../src/lib/management-sections.ts)). Yet the Company tab also handles lifecycle actions on verified companies: Deactivate / Reactivate ([manage-companies-table.tsx:189-206](../../src/features/manage-companies/components/manage-companies-table.tsx)).
- **Evidence:** Searching "compan" on `/dashboard/management` matches only the Role Verification description "…organization and company requests" ([management-sections.ts:104](../../src/lib/management-sections.ts)).
- **User impact:** Admins who need to deactivate a company won't think of looking under "verification".
- **Why this priority:** Poor information scent for a real admin task.
- **Suggested improvement:** Add a search alias in `VERIFICATION_ITEMS` (or the Organizations group): `{ title: "Companies", description: "Verify, deactivate or reactivate company accounts.", href: verificationTabHref("company") }`. Longer term, move the lifecycle of verified companies to an Organizations › Companies list and keep only pending requests in verification.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMP-02 · Old URL still used by notification links (extra redirect hop)
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** `notification-href.ts` still returns `/dashboard/management/manage-companies` ([notification-href.ts:53](../../src/features/notification/lib/notification-href.ts)).
- **Evidence:** See the cited line. Its test asserts the old value ([notification-href.test.ts:58](../../src/features/notification/lib/notification-href.test.ts)).
- **User impact:** One extra server redirect per click, and the stub can never be deleted.
- **Why this priority:** Minor delay and maintenance cost.
- **Suggested improvement:** Return `verificationTabHref("company")` from `notification-href.ts` and update its test. Keep the stub only for external bookmarks.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMP-03 · Three stacked control levels before the company table
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Users pass queue tabs (underline), then a pending sponsorships card (shown when not empty), then status tabs (pills), then the search toolbar before reaching the table ([role-verification-client.tsx:40-72](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx), [manage-companies-table.tsx:362-397](../../src/features/manage-companies/components/manage-companies-table.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** Admins have to parse two tab rows in different styles. On mobile the table starts well below the fold.
- **Why this priority:** Visible inconsistency and readability friction.
- **Suggested improvement:** Replace the status pill tabs with a `Select` ("Status: Pending ▾") inside the toolbar row next to search, so only one tab row remains. Collapse the sponsorship block into a dismissible banner ("3 IG sponsorship requests · Review").

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-COMP-04 · Queue tabs lack keyboard tab pattern and panel naming
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · keyboard / screen-reader users |

- **Current problem:** The `role="tab"` buttons have `aria-selected` but no `aria-controls` or `id`. There is no arrow-key handling, every tab stays in the Tab order, and the panel is an unnamed `role="tabpanel"` ([role-verification-client.tsx:45-65](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx)).
- **Evidence:** See the cited lines.
- **User impact:** The tab pattern is half-implemented for assistive technology.
- **Why this priority:** Minor accessibility. The tablist is at least labelled.
- **Suggested improvement:** Use shadcn `Tabs` with `value={activeTab}` and `onValueChange={selectTab}`. The URL-driven state still works, and Radix adds the roving tabindex and `aria-controls`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found. The redirect target `company` is a valid tab ([tabs.ts:10-15](../../src/features/role-verification/lib/tabs.ts)).

_Backend observations_ (not investigated, not fixed): none recorded.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Redirect only. The destination's company table has 7 columns, including the actions column (`w-36`). |
| Tablet 768×1024 | The queue tabs scroll horizontally (`overflow-x-auto no-scrollbar`, no affordance, DS-01). |
| Mobile 390×844 | Two tab rows plus the toolbar push the table below the fold (MGT-COMP-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-COMP-04 | Partial tab pattern | [role-verification-client.tsx:40-65](../../src/app/(dashboard)/dashboard/management/role-verification/role-verification-client.tsx) | Low | shadcn `Tabs` |
| — | Row actions labelled with tooltips | [row-action-button.tsx:50-68](../../src/components/dashboard/table/row-action-button.tsx) | — | No change needed |

## 7. Redesign recommendations

None for the stub. See MGT-COMP-01 for where company management should live.

## 8. Final page assessment

- **Overall quality:** 3/5 — the redirect works, but the feature it points to is hard to find by name and buried under stacked tab rows.
- **Most important problems:** MGT-COMP-01, MGT-COMP-03.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals of the destination, real company volumes, and the behaviour of API errors in the company table. The destination page is covered in depth by the Role Verification doc. Nothing was browser-tested.
