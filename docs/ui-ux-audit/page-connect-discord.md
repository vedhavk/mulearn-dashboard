# Connect Discord

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/connect-discord` (also the OAuth return URL `?code=…`) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/connect-discord/page.tsx) · [connect-discord-client.tsx](../../src/app/(dashboard)/dashboard/connect-discord/connect-discord-client.tsx) · [connect-banner.tsx:61](../../src/components/dashboard/connect-banner.tsx) |
| Purpose | Link a μLearn account to Discord and get into the community server. |
| Roles with access | Every signed-in user (`roles: []`, [route-access.ts:64](../../src/lib/auth/route-access.ts)). No sidebar entry; the only in-app link is the home "Connect Discord" banner. |
| Roles tested in browser | Learner (desktop, tablet, mobile), Mentor, Enabler, Company (desktop). Not connected to Discord in any account, so only the "idle / not connected" state was seen. |
| Sections inspected | Hero card (title, copy µID, Join Community, Follow Us), Community Guidelines panel, Onboarding Flow steps; connecting / connected / failed states from source. |

## 2. Current UI analysis

- **Overall:** Looks polished on desktop, but it explains two different connection methods at once and breaks badly at tablet width.
- **Layout & hierarchy:** One `h1` "Join Community using your µID" (client.tsx:192). Heading order is h1 → h3 "Community Guidelines" → h2 "Onboarding Flow" → h4 step titles (automated headings), i.e. skipped and inverted levels.
- **Typography & spacing:** `text-4xl font-extrabold` hero; step numbers `01–04` in `text-muted-foreground/30` (decorative, ~1.5:1). Body 14px muted.
- **Navigation:** Not in the sidebar or Settings; reachable from the home banner only (SET-04).
- **Component consistency:** Hero uses `rounded-[24px]`, steps `rounded-2xl`, result states `rounded-3xl` (DS-08). Success button uses `bg-success` with white text (likely low contrast, DS-05 family).
- **Usability:** The CTA "Join Community" actually starts the Discord OAuth link (client.tsx:233-236) while the steps below describe a manual bot flow; the µID "copy" control looks like a purple link.

## 3. UI/UX issues (Category A)

### DISC-01 · Tablet: guidelines panel and step cards are clipped
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Learner |

- **Current problem:** At `md` the hero becomes a row with a fixed `w-[350px]` guidelines panel (client.tsx:269) beside the action column inside `overflow-hidden`, and the steps switch to `md:grid-cols-4` (client.tsx:313). With the 240px desktop sidebar still present (DS-16) only ~480px remain.
- **Evidence:** Results JSON `wide`: guidelines `div`, `h3`, `ul`, `li` end at x=774–806 on a 768px viewport. Screenshot: "Communi / Guideline" and every guideline line cut off; step text overflows its card ("Aaronchetta", "username@mule…"); step titles break one word per line.
- **User impact:** Tablet users can't read the guidelines and the instructions they need to finish linking.
- **Why this priority:** Clipped layout hiding instructional content.
- **Suggested improvement:** Switch the row layout and the 4-column grid at `lg`/`xl` instead of `md`, make the panel `w-full lg:w-[350px]`, and use `md:grid-cols-2 xl:grid-cols-4` for steps. Fix DS-16 globally.

![Connect Discord at 768px: guidelines and steps clipped](assets/connect-discord/student-tablet.png)

### DISC-02 · Two different connection methods are explained at once
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All roles |

- **Current problem:** "Join Community" sets `window.location.href = env.NEXT_PUBLIC_DISCORD_AUTH_URL` (client.tsx:233-236), an OAuth link that returns to this page with `?code=` and connects automatically (client.tsx:31-56). The "Onboarding Flow" below tells users to find the bot "Aaronchettan", click "Connect µID" in a DM and paste their µID (client.tsx:330-375).
- **Evidence:** Copy visible in all screenshots; handler in source.
- **User impact:** Users don't know whether to wait for OAuth or go hunting for a bot; people who do both may hit duplicate-link errors. Step 1 says "Click the Join button to launch Discord and accept our server invitation", which isn't what the button does.
- **Why this priority:** Confusing primary workflow.
- **Suggested improvement:** Pick one primary path. If OAuth is the main path: one CTA "Connect with Discord", a short "What happens next" (authorise → you're added to the server → done), and move the bot/µID method into a collapsed "Having trouble? Link manually" section with the copy-µID control inside it.

### DISC-03 · The µID copy control looks like a link and isn't labelled as "copy"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** A ghost button showing a copy icon and the user's µID in purple (client.tsx:205-218). Its accessible name is just the µID string. Step 4 says "Enter your copied µID", but copying is not a numbered step.
- **Evidence:** Screenshot: purple text next to an icon, aligned with the CTAs; reads like an email link.
- **User impact:** Users don't realise they can (or must) copy it; screen readers announce an email-like string as a button with no verb.
- **Why this priority:** Friction in the manual flow and an unclear control.
- **Suggested improvement:** Render a labelled read-only field: "Your µID" + monospace value + "Copy" button (`aria-label="Copy µID"`), and announce "Copied" via `aria-live`.

### DISC-04 · "Follow Us" (Instagram) competes with the primary action
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** An outline "Follow Us" button sits in the same row as the main CTA (client.tsx:252-264).
- **Evidence:** Screenshot.
- **User impact:** Dilutes the one thing this page exists for.
- **Why this priority:** Cosmetic/priority issue.
- **Suggested improvement:** Move social links to a footer line or remove.

### DISC-05 · Heading levels skipped and inverted; decorative step numbers
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** h1 → h3 → h2 → h4 (client.tsx:192, 271, 310, 320). Step numbers are large text at 30% opacity.
- **Evidence:** Automated headings list.
- **User impact:** Screen-reader heading navigation is confusing.
- **Why this priority:** Minor structural a11y issue.
- **Suggested improvement:** h2 "Community guidelines", h2 "How to connect", h3 per step; render steps as an `<ol>` so numbers are semantic.

### DISC-06 · Guidelines disappear on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Learner |

- **Current problem:** The guidelines panel is `hidden md:flex` (client.tsx:269).
- **Evidence:** Mobile headings omit "Community Guidelines".
- **User impact:** Phone users never see the rules (e.g. keep µID linked to receive points).
- **Why this priority:** Content parity, low impact.
- **Suggested improvement:** Show it below the steps on mobile, or as a collapsible.

### DISC-07 · Tab title mixes two different "µ/μ" characters and duplicates the suffix
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | All |

- **Current problem:** Metadata title `"Connect Discord | µLearn"` (page.tsx:7) uses the micro sign U+00B5; the root template appends " | μLearn" with Greek mu U+03BC → "Connect Discord | µLearn | μLearn" (DS-22). The body also mixes "µID"/"µLearn" (U+00B5) with "μLearn" elsewhere.
- **Evidence:** Results JSON title.
- **User impact:** Duplicate brand in tabs/bookmarks; search inside the app for "μLearn" won't match "µLearn".
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Title "Connect Discord"; standardise on U+03BC in copy (a one-off codemod).

## 4. Functional bugs (Category B)

### DISC-B1 · "Go back to Dashboard" goes to Profile
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Return from Discord OAuth with an invalid/expired `code`. 2. On "Connection Failed", click "Go back to Dashboard".
- **Expected:** `/dashboard`.
- **Actual:** `router.push("/dashboard/profile")` (client.tsx:171-176).

### DISC-B2 · External links opened without `noopener`
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** Click "Open Discord Server" or "Follow Us".
- **Expected:** New tab without access to `window.opener`.
- **Actual:** `window.open(url, "_blank")` with no features (client.tsx:123-128, 222-227, 253-258). The auto-open after success correctly sets `rel="noopener noreferrer"` (client.tsx:40-44). Use `<a href target="_blank" rel="noopener noreferrer">` (`Button asChild`) instead.

_Backend observations_ (not investigated, not fixed): `400 company/profile/` for non-company roles (DS-23); Mentor `400 mentor/status/`, `403 mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Good: hero with side panel, four steps in a row. |
| Tablet 768×1024 | Broken: side panel clipped, step cards too narrow, text overflows (DISC-01). |
| Mobile 390×844 | Stacks cleanly; guidelines hidden (DISC-06); CTAs wrap onto separate lines; 1467px tall. |

![Connect Discord at 390px](assets/connect-discord/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| DISC-A1 | Copy button name is the µID only, no verb; no live "Copied" announcement (toast only) | client.tsx:205-218 | Medium | `aria-label="Copy µID"`, `aria-live` |
| DISC-A2 | Heading order h1→h3→h2→h4 | Automated headings | Low | Fix levels, `<ol>` steps |
| DISC-A3 | "Join Community" white on brand blue 3.88:1; "Follow Us" blue on white 3.53:1 | probe.js | Medium | DS-18 |
| DISC-A4 | Result-state titles are `h2` with no `h1` in connecting/connected/failed states | client.tsx:91,113,155 | Low | Use `h1` in those states |

## 7. Redesign recommendations

**Why:** The page's job is one action, but it presents two methods, a marketing hero and a side panel that breaks on tablet.

**Proposed IA:** Status → one action → what happens next → fallback.

```text
┌ Connect Discord ─────────────────────────────────────┐
│ Status: ○ Not connected                              │
│ Link Discord to submit tasks and earn karma.         │
│ [ Connect with Discord ]                             │
│                                                      │
│ What happens next                                    │
│ 1. Authorise μLearn in Discord                       │
│ 2. You're added to the μLearn server                 │
│ 3. Your karma starts syncing                         │
│                                                      │
│ ▸ Having trouble? Link manually with the bot         │
│    Your µID [ name@mulearn ] [Copy]                  │
│    DM "Aaronchettan" → Connect µID → paste           │
│                                                      │
│ Community guidelines (3 bullets)                     │
└──────────────────────────────────────────────────────┘
Mobile: same single column.
```

**Components:** `PageHeader`, `Badge` for status, `Button` (asChild link for external URLs), `Collapsible` for the manual method, `<ol>` steps.

**Fixes:** DISC-01, DISC-02, DISC-03, DISC-05, DISC-06.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — attractive on desktop, but contradictory instructions and a broken tablet layout.
- **Most important problems:** DISC-02, DISC-01, DISC-03.
- **Redesign priority:** Medium.
- **Unverified areas:** Connected, connecting and failed states (no Discord-linked test account; OAuth not triggered); dark mode.
