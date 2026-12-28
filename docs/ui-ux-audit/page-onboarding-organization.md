# Onboarding › Organization

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/onboarding/organization` |
| Source | [organization/page.tsx](../../src/app/(onboarding)/onboarding/organization/page.tsx) · [organization-form.tsx](../../src/features/onboarding/components/organization-form.tsx) |
| Purpose | Link the user to a college or company ("Select your college or company to connect with your community", per the page metadata). |
| Roles with access | Signed-in users (`ONBOARDING_ROUTES` in `src/proxy.ts`). Not part of the default signup path: register already collects the organisation, and the dashboard guard only enforces `/onboarding/interests`. |
| Roles tested in browser | Learner (opened directly at desktop, tablet, mobile) |
| Sections inspected | "Learner / Working Professional" choice, next/back controls |

## 2. Current UI analysis

- **Overall:** same visual template as Onboarding › Interests: eyebrow, `h1`, two option rows, floating circular Next.
- **Layout & hierarchy:** reuses the exact heading "Which one feels like you?" that the Interests domain step uses, for a different question (Learner vs Working Professional).
- **Navigation:** there's no link into this page from the product for an already-onboarded user. It's reachable by URL only. Users who skipped their organisation at signup have no obvious way back here; settings has a separate organisation page ([page-settings-organization.md](page-settings-organization.md)).
- **Usability:** asks again something the user answered at signup (role and student status).

## 3. UI/UX issues (Category A)

### ONB-O-01 · The question repeats signup and reuses another step's heading
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** "Which one feels like you? Learner / Working Professional". The account already chose "Learner" and its student status during registration, and the identical heading is used for the domain picker on the Interests page.
- **User impact:** feels like a loop and erodes trust that answers are saved.
- **Why this priority:** workflow friction and duplicated questions.
- **Suggested improvement:** if this page stays, pre-select from the saved profile and title it for what it does ("Where do you study or work?"). Better: retire it in favour of Settings › Organization and the register details step, which already cover the same data.

![Organization onboarding](assets/onboarding-organization/student-desktop.png)

### ONB-O-02 · Next is an unlabeled floating circle; Back is an unlabeled arrow
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** same as [ONB-I-01](page-onboarding-interests.md#onb-i-01--next-is-an-unlabeled-icon-floating-far-from-the-content). The disabled Next is a grey circle with no explanation; automated check: 2 unnamed buttons.
- **Suggested improvement:** labelled "Continue" button under the options, with helper text while disabled.

### ONB-O-03 · Orphan route
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | — |

- **Current problem:** no nav item, CTA or guard sends users here (grep for `/onboarding/organization` finds only route lists and this page).
- **Suggested improvement:** decide whether it's still needed. If yes, link it from the home "Next step" card when the user has no organisation. If not, delete it and its route entries.

## 4. Functional bugs (Category B)

No functional bugs found in what could be tested (selection was not submitted, to avoid changing the test account's organisation).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Centred column; Next far below the options. |
| Tablet 768×1024 | Same as desktop, narrower ([student-tablet.png](assets/onboarding-organization/student-tablet.png)). |
| Mobile 390×844 | Fits on one screen ([student-mobile.png](assets/onboarding-organization/student-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| ONB-O-A1 | Icon-only Next/Back with no names | Automated check | High | ONB-O-02 |
| ONB-O-A2 | Option rows lack radio semantics | Source | Medium | `role="radiogroup"` / `role="radio"` + `aria-checked` |

## 7. Redesign recommendations

Not worth redesigning on its own. Fold its job into the signup details step and Settings › Organization, then remove the route.

## 8. Final page assessment

- **Overall quality:** 2.5/5.
- **Most important problems:** ONB-O-02, ONB-O-01.
- **Redesign priority:** Low (consider removal).
- **Unverified areas:** later steps of this form (college/company picker), which appear only after a choice is submitted.
