# Company create job

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/jobs/create` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/jobs/create/page.tsx) · [jobs-create-client.tsx](../../src/app/(dashboard)/dashboard/company/jobs/create/jobs-create-client.tsx) · [job-stepper/](../../src/features/company-jobs/components/job-stepper/job-stepper.tsx) (stepper, 4 steps, validation summary) · [job-payload.ts](../../src/features/company-jobs/lib/job-payload.ts) |
| Purpose | A 4-step job posting form: Basic Info → Requirements → Eligibility Rules → Review & Submit. |
| Roles with access | Company actors, wrapped in `CompanyStatusGuard`. |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. The form sits under the "Feature Locked" overlay. It was not submitted. |
| Sections inspected | Overlay, blurred header (icon-only back, h1 "Create Job", "Post a new job listing in 4 easy steps"), stepper header, step 1 fields (blurred). Steps 2–4 by source. |

## 2. Current UI analysis

- **Overall:** For an unverified company the whole form is blurred behind the same overlay as [Jobs](page-company-jobs.md). It's at least honest, but the user only finds out after choosing "Create job". By source, the stepper is the strongest form in the workspace: `FormLabel`/`FormMessage` via react-hook-form, field hints, a validation summary listing invalid steps, and a clickable step header.
- **Layout & hierarchy:** h1 "Create Job" with an icon-only back arrow, a horizontal stepper (circles and labels joined by lines), a step card, and a footer with Cancel / Next.
- **Typography & spacing:** Consistent.
- **Navigation:** Cancel and back both go to `/dashboard/company/jobs`. It isn't reachable from the sidebar directly, which is fine.
- **Component consistency:** It uses the shared `StepperHeader` (`job-stepper/stepper-header.tsx` re-exports `@/components/stepper-header`), the same one as Edit Company Profile. Good. So the tablet clipping below affects both flows.
- **Usability:** The Rules step says rules "will be saved after the job is created". That's true for create (the payload includes rules, :35-37), but false in edit mode ([CO-JOB-E-B1](page-company-jobs-edit.md)).

## 3. UI/UX issues (Category A)

### CO-JOB-N-01 · The stepper header is clipped at tablet width
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024 · Company |

- **Current problem:** With the 240 px sidebar (DS-16), the 4-step header overflows: "4 Review & Submit" is cut off at the right edge. The automated `wide` result reports stepper buttons ending at x = 854 > 768.
- **Evidence:** [company-tablet.png](assets/company-jobs-create/company-tablet.png). results-company.json `company-jobs-create|tablet.wide`.
- **User impact:** Users can't see the final step or how long the form is. It's hidden today by the overlay, but verified companies will hit it.
- **Why this priority:** A clipped layout on a primary form.
- **Suggested improvement:** Below `lg`, use the shared `StepperHeader`'s compact mobile mode ("Step 1 of 5 · Basic Info" plus progress bar, visible on the profile stepper at 390 px), raising its breakpoint from `sm` to `lg`. Or collapse labels to numbers only under 900 px.

![Create job at 768px: stepper clipped at step 4 behind the lock overlay](assets/company-jobs-create/company-tablet.png)

### CO-JOB-N-02 · "Create job" is offered, then locked after navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company (unverified) |

- **Current problem:** The Jobs header's "Create job" button (blurred, but reachable from the overview cards or a direct link) leads to a page that's fully locked.
- **Evidence:** [company-desktop.png](assets/company-jobs-create/company-desktop.png).
- **User impact:** An extra click to learn something the previous page could have said.
- **Why this priority:** Friction.
- **Suggested improvement:** With the shared `VerificationBanner`, disable "Create job" everywhere while pending. Keep the guard as a fallback for direct URLs.

![Create job at 1440px: Feature Locked overlay over the blurred stepper](assets/company-jobs-create/company-desktop.png)

### CO-JOB-N-03 · The rendered form behind the overlay is live and unnamed
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (automated) · Source-verified | all · Company (unverified) |

- **Current problem:** The automated check reports an **unnamed button**, which is the icon-only back arrow (jobs-create-client.tsx:55-62, no `aria-label`), and an unlabeled `select`. The latter is most likely the Radix `Select`'s hidden native select (**Needs further verification**). Both sit inside the blurred, non-`inert` children ([CO-JOBS-03](page-company-jobs.md)).
- **Evidence:** results-company.json `company-jobs-create.unnamed/unlabeled`.
- **User impact:** Screen-reader users meet an unnamed control. The blurred form is read out even though it can't be used.
- **Why this priority:** An a11y gap on the primary form.
- **Suggested improvement:** Add `aria-label="Back to jobs"`. Make the locked children `inert`.

## 4. Functional bugs (Category B)

No functional bugs found (the form was not submitted, per the audit rules).

_Backend observations_: no failing calls on this route (results-company.json `fails: []`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The stepper fits. The overlay is centred. |
| Tablet 768×1024 | The stepper is clipped (CO-JOB-N-01). |
| Mobile 390×844 | The overlay fits ([company-mobile.png](assets/company-jobs-create/company-mobile.png)). The stepper's mobile layout can't be seen behind the overlay. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-JOB-N-A1 | Unnamed icon-only back button. | results `unnamed` | Medium | `aria-label`. |
| CO-JOB-N-A2 | Possibly an unlabeled native select (Radix hidden select?). | results `unlabeled` | Low | Verify. If it's real, link it with `FormLabel`. |
| CO-JOB-N-A3 | The step fields use `FormLabel` + `FormMessage` (step-basic-info.tsx:64-180). Good. | source | — | — |

## 7. Redesign recommendations

Not needed. Fix the shared `StepperHeader` breakpoint, which also fixes CO-PROF tablet clipping.

## 8. Final page assessment

- **Overall quality:** 3.5/5. A good form, but clipped at tablet and locked late.
- **Most important problems:** CO-JOB-N-01, CO-JOB-N-02.
- **Redesign priority:** None.
- **Unverified areas:** All four steps unlocked, validation summary behaviour, submit (not allowed).
