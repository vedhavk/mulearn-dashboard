# Auth callback (Google sign-in return)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`).
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/callback` |
| Source | [callback/page.tsx](../../src/app/(auth)/callback/page.tsx) · [callback-page-client.tsx](../../src/app/(auth)/callback/callback-page-client.tsx) |
| Purpose | Transitional page shown while the Google OAuth result is exchanged for a session, then redirects. |
| Roles with access | Anyone returning from Google |
| Roles tested in browser | None (needs a real Google OAuth round trip; source review only) |
| Sections inspected | Loading state |

## 2. Current UI analysis

- **Overall:** a spinner, the `h1` "Authenticating..." and "Please wait while we sign you in with Google." Minimal and appropriate.
- **Usability:** the important question is what happens when the exchange fails or hangs. The client shows no timeout or retry state in its render path (`callback-page-client.tsx`); failures are handled by redirects and toasts elsewhere.

## 3. UI/UX issues (Category A)

### CB-01 · No timeout or failure state on the page itself
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | — |

- **Current problem:** if the token exchange stalls, the user watches an endless spinner with no way out.
- **User impact:** stuck users close the tab and may not try again.
- **Why this priority:** a broken-feeling dead end on an entry path.
- **Suggested improvement:** after about 10 seconds, show "This is taking longer than usual" with "Try again" (restart Google sign-in) and "Back to login".
- _No screenshot: requires a real Google OAuth round trip, which could not be tested (see README › Limitations)._

### CB-02 · Spinner and announcements
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | — |

- **Current problem:** the spinner has no `role="status"`/`aria-live`. The `h1` helps, but the status change isn't announced.
- **Suggested improvement:** wrap the text in `role="status"` and respect `prefers-reduced-motion` for the spin (DS-02).

## 4. Functional bugs (Category B)

No functional bugs identified from source. The page title is "Authentication | μLearn" (no duplication, because this page doesn't hard-code the suffix).

## 5. Responsiveness

Source only: a centred flex column, expected to work at all widths. Not browser-verified.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CB-A1 | Status not announced | Source | Low | CB-02 |

## 7. Redesign recommendations

None needed beyond CB-01.

## 8. Final page assessment

- **Overall quality:** 3.5/5 (source).
- **Most important problems:** CB-01.
- **Redesign priority:** None.
- **Unverified areas:** everything visual. Google OAuth could not be exercised with fictional accounts.
