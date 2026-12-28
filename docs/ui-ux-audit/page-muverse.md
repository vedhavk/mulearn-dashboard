# μVerse (MuVerse)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/muverse` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/muverse/page.tsx) · [muverse-client.tsx](../../src/app/(dashboard)/dashboard/muverse/muverse-client.tsx) · nav item [nav-config.ts:341-347](../../src/lib/nav-config.ts) |
| Purpose | "Coming soon" placeholder for a future feature. |
| Roles with access | All authenticated roles (sidebar `section: "main"`, no role restriction). |
| Roles tested in browser | Learner (desktop/tablet/mobile); Mentor, Enabler, Company (desktop screenshots, identical). |
| Sections inspected | Title, message, "Back to Home" button, background texture. |

## 2. Current UI analysis

- **Overall:** A centred coming-soon splash in the main navigation. It is well-composed visually but gives the user nothing to do except leave.
- **Layout & hierarchy:** `min-h-[calc(100vh-4rem)]` centred column (muverse-client.tsx:10-14): h1 "MuVerse" (clamp 3–5.5rem), one sentence, a large rounded "Back to Home" button.
- **Typography & spacing:** "Verse" in brand purple with a blue text underline (:24-34); body `text-muted-foreground`.
- **Navigation:** Occupies a primary sidebar slot ("µVerse", rocket icon) between Leaderboard and Settings.
- **Component consistency:** Uses `Button asChild` + `Link` (good). Inline styles and an SVG noise background (`SCANLINE_SVG`, :6, :12) unique to this page.
- **Usability:** Single exit action; no explanation of what MuVerse will be or when.

## 3. UI/UX issues (Category A)

### MUV-01 · A dead-end placeholder occupies a primary nav slot
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · all roles |

- **Current problem:** The sidebar lists "µVerse" as a main item (nav-config.ts:341-347) for every role, and the page only says "coming soon" with "Back to Home".
- **Evidence:** Screenshots for Learner/Mentor/Enabler/Company.
- **User impact:** Users who click it learn nothing and lose a click; one of ~12 main items is unusable.
- **Why this priority:** Navigation/IA friction for every user.
- **Suggested improvement:** Hide the nav item until launch (feature flag), or move it to a "Coming soon" footer entry. If it stays, explain what it is and offer "Notify me".

![μVerse at 1440px](assets/muverse/student-desktop.png)

### MUV-02 · Three spellings, one of them with the wrong "μ" character
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Sidebar "µVerse" uses U+00B5 MICRO SIGN (bytes `C2 B5`), while "μJourney" uses U+03BC GREEK SMALL LETTER MU (bytes `CE BC`) (nav-config.ts:266 vs :343). The h1 says "MuVerse", the browser tab "Muverse | μLearn" (page.tsx:5).
- **Evidence:** Byte dump of nav-config.ts; screenshot + `document.title`.
- **User impact:** Inconsistent branding; screen readers may announce "micro Verse"; search/filter for "μVerse" won't match.
- **Why this priority:** Cosmetic, brand consistency.
- **Suggested improvement:** Use U+03BC everywhere ("μVerse") and the same form in h1 and metadata.

### MUV-03 · Underlined "Verse" looks like a link
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** `textDecoration: "underline"` with a blue underline on non-interactive text (:27-30).
- **Evidence:** Screenshot.
- **User impact:** Users try to click it.
- **Why this priority:** Cosmetic affordance issue.
- **Suggested improvement:** Remove the underline or replace with a non-text decorative bar.

### MUV-04 · No content: what is MuVerse, when, how to follow
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Copy is "A whole new dimension of the μLearn experience is being crafted. MuVerse is coming soon." (:44-45).
- **Evidence:** Screenshot.
- **User impact:** Marketing copy without information.
- **Why this priority:** Low impact.
- **Suggested improvement:** 2–3 bullets on what it will offer, an expected timeframe if known, and a link to the announcement channel.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` (DS-23); Mentor: `400 /mentor/status/`, `403 /mentor/tasks/ig-dropdown/` on a static page.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Centred, fine. |
| Tablet 768×1024 | Centred, fine. |
| Mobile 390×844 | Fine; the capture shows a red/blue colour fringe on "Mu" — likely the fade-in animation caught mid-frame. |

![μVerse at 390px](assets/muverse/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MUV-A1 | Fade-in animations without reduced-motion handling | `animate-fade-in*` classes (:17, 39, 49), DS-02 | Low | `motion-safe:`. |
| MUV-A2 | Micro sign in nav label | MUV-02 | Low | Use U+03BC. |
| MUV-A3 | Hover `scale-105` on the button | :54 | Low | `motion-safe:`. |

## 7. Redesign recommendations

Prefer removing the nav item until launch. If it must stay:

```text
┌──────────────── μVerse ────────────────┐
│ Coming <timeframe, if known>            │
│ • <what it offers, point 1>             │
│ • <what it offers, point 2>             │
│ [ Notify me ]   [ Back to dashboard ]   │
└─────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2/5 — polished splash, but a dead end in primary navigation.
- **Most important problems:** MUV-01, MUV-02.
- **Redesign priority:** Low (hide the nav item).
- **Unverified areas:** Dark mode; whether a feature flag exists to hide it.
