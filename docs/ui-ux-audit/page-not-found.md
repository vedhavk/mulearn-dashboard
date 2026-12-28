# Not found (404)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Shared issues: [shared-design-system.md](shared-design-system.md)

## 1. Page information

| | |
|---|---|
| Routes | Any unknown URL. Three variants: `src/app/not-found.tsx` (root), `src/app/(dashboard)/not-found.tsx`, `src/app/(auth)/not-found.tsx` |
| Roles | All, including signed-out visitors |
| Component | `StateDisplay variant="not-found"` (`src/components/ui/state-display.tsx:45-52`) + a `Button` link |
| Verification | Confirmed in the browser for the root variant at 1440×900; the group variants are source-verified |
| Screenshot | ![404 page](assets/shared/not-found.png) |

## 2. Current UI analysis

A centred illustration, a bold line "Looks like you wandered off the path.", a muted sentence and one pill button. Calm, on-brand and friendly. It's one of the better-executed states in the app because it uses the shared `StateDisplay` component. The root variant renders without the app shell, so there is no sidebar, no logo and no search, only one way out.

## 3. UI/UX issues (Category A)

| ID | Issue | Priority | Status | Reason |
|---|---|---|---|---|
| NF-01 | No `h1`: the title is rendered by `StateDisplay` as an `h2`-level heading, so the page has no top-level heading ([DS-03](shared-design-system.md#ds-03--the-heading-scale-is-broken-and-page-titles-are-inconsistent)) | Low | Confirmed | Screen-reader users land on a page with no `h1` |
| NF-02 | Three variants use three different button labels: "Go Home", "Back to Home", "Back to Login" | Low | Source-verified | Minor inconsistency; one rule would be simpler |
| NF-03 | The root variant has no shell or logo: users who mistype a URL lose all navigation except one button | Low | Confirmed | It's a dead end with a single exit; a link to search or the main sections would help users recover |
| NF-04 | The primary button uses brand blue with white text (3.88:1) ([DS-18](shared-design-system.md#ds-18--the-brand-blue-fails-contrast)) | Medium | Confirmed | Fails WCAG AA for 14px text |

## 4. Functional bugs (Category B)

None found. For signed-out visitors, "Go Home" links to `/dashboard`, which the proxy redirects to `/login`. That works, but takes an extra hop.

## 5. Responsiveness

The content is a single centred column that scales down cleanly. The illustration is `max-width`-bound. No issues found.

## 6. Accessibility

- The illustration needs `alt=""` if decorative (`StateDisplay` renders it via `next/image`; confirm it isn't announced with a file-name alt text). Status: needs further verification.
- No `h1` (NF-01). The button contrast fails (NF-04).

## 7. Redesign recommendations

Keep the design. Small changes only:

```
            [illustration]
   Looks like you wandered off the path.      ← h1
   That page doesn't exist or has moved.
   [ Back to dashboard ]   Search μLearn →    ← one primary, one secondary
```

- Make `StateDisplay`'s title level configurable (`as="h1"` on full-page states).
- One label rule: "Back to dashboard" when signed in, "Back to login" otherwise.
- Use the darker brand token from DS-18.

## 8. Final assessment

- **Overall quality:** 4/5. A calm, on-brand state built on the shared component.
- **Most important problems:** NF-04, NF-03.
- **Redesign priority:** Low.
- **Unverified areas:** the dashboard and auth group variants in the browser; the illustration's alt text.
