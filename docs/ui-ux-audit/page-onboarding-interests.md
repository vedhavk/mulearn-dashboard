# Onboarding › Interests ("Choose your path")

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/onboarding/interests` (may carry `?mentor_tier=IG_MENTOR`) |
| Source | [interests/page.tsx](../../src/app/(onboarding)/onboarding/interests/page.tsx) · [interests-client.tsx](../../src/app/(onboarding)/onboarding/interests/interests-client.tsx) · [interest-selector.tsx](../../src/features/onboarding/components/interest-selector.tsx) · [pathway-quiz.tsx](../../src/features/onboarding/components/pathway-quiz.tsx) · [(dashboard)/onboarding-guard.tsx](../../src/app/(dashboard)/onboarding-guard.tsx) |
| Purpose | Collect interest domains (Coder / Maker / Manager / Creative) and end goals, either picked directly or through the "PathFinder Quiz". The dashboard guard sends every non-company user without `user_domains` here. |
| Roles with access | Signed-in users. Company accounts are exempt from the guard but can still open the URL. |
| Roles tested in browser | Learner, Mentor and Enabler (each completed "I know what I want"); Company (opened the URL) |
| Sections inspected | Mode choice, domain step, goal step, next/back controls, success toast, redirect |

## 2. Current UI analysis

- **Overall:** a clean, centred, single-question-per-screen flow. Visually close to Login, which is good.
- **Layout & hierarchy:** the eyebrow "Lets bring out the true YOU", a two-line `h1`, option rows, and a lone circular arrow button pinned near the bottom of the viewport.
- **Typography & spacing:** fine. Options are 64px tall rows, good touch targets.
- **Navigation:** the back arrow is an unlabeled icon at the top-left. "Next" is an unlabeled icon-only circle far from the options (about 400px below the last option on desktop).
- **Component consistency:** the selected state is a full black row with a white check, which differs from the register role cards (black fill too, but different radius and padding) and from dashboard selection patterns (DS-08).
- **Usability:** the copy implies a single choice ("Which **one** feels like you?") but multiple selection is allowed. Four of the six goals share the same 🎯 emoji.

## 3. UI/UX issues (Category A)

### ONB-I-01 · "Next" is an unlabeled icon floating far from the content
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** the only way forward is a 56px black circle with an arrow, positioned near the bottom of the viewport, with no text and no accessible name (automated check: unnamed). It shows the shadow-ring artifact described in upstream #361.
- **User impact:** users miss it, especially on tall screens; screen-reader users hear "button".
- **Why this priority:** the primary action of a mandatory step is hard to find and unnamed.
- **Suggested improvement:** a full-width "Continue" button directly under the options (disabled with helper text "Pick at least one" until valid), with the same treatment on every onboarding step. Reference #361 for the shadow fix.

![Domain step with selections](assets/onboarding-interests/student-desktop-step1-selected.png)

### ONB-I-02 · The copy says "one" but the step is multi-select
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 |

- **Current problem:** "Which one feels like you?" while three rows can be selected at once.
- **Suggested improvement:** "What do you enjoy? Pick all that apply." Render checkbox semantics (`role="checkbox"`, `aria-checked`).

### ONB-I-03 · Learner goals are asked of Mentors and Enablers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor, Enabler |

- **Current problem:** mentors are asked "What's your long-term tech goal? Job / Higher Education / Gig Works…". The guard requires domains for every non-company role, so mentors must answer learner questions to reach their workspace.
- **Evidence:** [mentor-desktop-step2-selected.png](assets/onboarding-interests/mentor-desktop-step2-selected.png).
- **Suggested improvement:** for mentors, ask "Which areas can you mentor in?" (maps to IGs, and could pre-fill the mentor application's Preferred IGs) and skip end goals. For enablers, skip this flow or ask about the campus's focus areas.

![Mentor answering learner goals](assets/onboarding-interests/mentor-desktop-step2-selected.png)

### ONB-I-04 · Placeholder-looking emoji and an eyebrow typo
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 |

- **Current problem:** 🎯 is reused for Job, R&D, Gig Works, Higher Education and Social Impact. ✨ and 📋 stand in for the mode choice (DS-12). The eyebrow reads "Lets bring out the true YOU" (missing apostrophe; shouty "YOU").
- **Suggested improvement:** a distinct lucide icon per goal (`Briefcase`, `FlaskConical`, `Rocket`, `Laptop`, `GraduationCap`, `HeartHandshake`). Eyebrow: "Let's personalise μLearn for you".

### ONB-I-05 · No progress indicator, and onboarding is disconnected from signup
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | all |

- **Current problem:** after 3 signup screens, users get 2–3 more screens here with no "step x of y", on a different layout (no split brand panel).
- **Suggested improvement:** carry the signup progress header through ("Interests · Step 4 of 4"); see [page-auth-register.md](page-auth-register.md) §7.

### ONB-I-06 · Company accounts can open the learner onboarding
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** `/onboarding/interests` renders the full learner flow for a Company account ([company-desktop.png](assets/onboarding-interests/company-desktop.png)). The guard exempts companies but the page doesn't redirect them.
- **Suggested improvement:** redirect Company accounts to `/dashboard`.

## 4. Functional bugs (Category B)

### ONB-I-B1 · The first-screen Back button can lead back into signup
- **Status:** Needs further verification · **Priority:** Medium
- **Source:** with no mode selected, Back calls `router.back()` (`interests-client.tsx:113-119`). Straight after registration the previous history entry is `/register`. The proxy then bounces signed-in users from auth routes, and the guard returns them here, giving a loop or a flash.
- **Expected:** the first screen has no Back, or Back goes to a sensible place (sign out / switch account).
- **To verify:** register a fresh account, then press the arrow on "How would you like to discover your path?".

### ONB-I-B2 · Page title repeats the brand
- **Status:** Confirmed · **Priority:** Low · "Choose Your Path | μLearn | μLearn" (DS-22).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Content is 512px wide and centred; the Next circle is far below it (ONB-I-01). |
| Tablet 768×1024 | Not captured separately for this route. The layout is a single centred column (source), expected fine. |
| Mobile 390×844 | First view fits ([student-mobile-first-view.png](assets/onboarding-interests/student-mobile-first-view.png)). The goal step (6 options + circle) needs scrolling, so the fixed-position circle can overlap the last option (Needs further verification). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| ONB-I-A1 | Next and Back buttons are icon-only with no names | Automated check: 2 unnamed buttons | High | `aria-label="Continue"` / `"Back"`, or visible text |
| ONB-I-A2 | Option rows don't expose selected state | Source (`interest-selector.tsx`) | Medium | `role="checkbox"` + `aria-checked` inside a `role="group"` with the question as label |
| ONB-I-A3 | The success toast is the only confirmation ("Interests saved!") before redirect | Source | Low | Fine if the toast region is `aria-live` (sonner is), keep it |

## 7. Redesign recommendations

Keep the single-question format. Move the primary action under the options and label it. Role-specific question sets: Learner (domains + goals), Mentor (mentoring areas → IGs), Enabler (skip). Add the shared progress header. No full redesign needed.

## 8. Final page assessment

- **Overall quality:** 3/5. Pleasant visually; the hidden primary action and role-blind questions are the problems.
- **Most important problems:** ONB-I-01, ONB-I-03, ONB-I-A1.
- **Redesign priority:** Low.
- **Unverified areas:** the PathFinder Quiz branch (not taken), ONB-I-B1 loop, mobile overlap of the fixed Next button.
