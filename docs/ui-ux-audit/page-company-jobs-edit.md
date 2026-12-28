# Company job edit

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/jobs/[jobId]/edit` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/jobs/[jobId]/edit/page.tsx) · [job-edit-client.tsx](../../src/app/(dashboard)/dashboard/company/jobs/[jobId]/edit/job-edit-client.tsx) (112 lines) · [job-stepper.tsx](../../src/features/company-jobs/components/job-stepper/job-stepper.tsx) · [step-rules.tsx](../../src/features/company-jobs/components/job-stepper/step-rules.tsx) |
| Purpose | Edit an existing job with the same 4-step stepper used for creation (Basic Info → Requirements → Eligibility Rules → Review). |
| Roles with access | Company actors, wrapped in `CompanyStatusGuard` (:53). |
| Roles tested in browser | None (source review only). There's no job ID. See [Create job](page-company-jobs-create.md) for the same stepper rendered in the browser. |
| Sections inspected | Loading, error, header (icon-only back + h1 "Edit Job" + "Update "<title>""), stepper (by source). |

## 2. Current UI analysis

- **Overall:** It reuses the create stepper, which is good for consistency. The Eligibility Rules step, however, behaves differently in edit mode without telling the user (CO-JOB-E-B1).
- **Layout & hierarchy:** One h1 "Edit Job" (:91) with a subtitle quoting the job title. Good.
- **Typography & spacing:** Same as Create.
- **Navigation:** An icon-only back button (:81-88) and Cancel both go to the job detail page. That's deterministic.
- **Component consistency:** The error state uses a different copy and layout from detail ("Unable to load job / Please try again later / Go Back", :60-76) and has no retry.
- **Usability:** See the bug.

## 3. UI/UX issues (Category A)

### CO-JOB-E-01 · Icon-only back button without an accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** `<Button variant="ghost" size="sm"><ArrowLeft/></Button>` has no `aria-label` (:81-88). The same pattern on Create job is browser-confirmed as unnamed (results-company.json, `company-jobs-create`).
- **Evidence:** Source.
- **User impact:** Screen-reader users hear "button" with no purpose.
- **Why this priority:** An unnamed control on a primary navigation path.
- **Suggested improvement:** `aria-label="Back to job"`, or a visible text label like the detail page's "Back to Jobs".

### CO-JOB-E-02 · The error state has no retry and generic copy
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all · Company |

- **Current problem:** "Unable to load job — Please try again later." with only "Go Back" (:60-76). The detail page says "Job not found" for the same failure.
- **Evidence:** Source.
- **User impact:** Inconsistent messaging and an extra navigation step to retry.
- **Why this priority:** A rare path.
- **Suggested improvement:** Use one shared `JobLoadError` with retry for both the detail and edit pages.

## 4. Functional bugs (Category B)

### CO-JOB-E-B1 · Eligibility-rule changes made in the edit stepper are silently discarded
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Open `/dashboard/company/jobs/<id>/edit` for an editable job (verified company). 2. Go to step 3, "Eligibility Rules", then add or delete a rule (`StepRules` → `handleAddRule`/`handleDeleteRule`, job-stepper.tsx:97-103). 3. Finish with "Update Job".
- **Expected:** The rule changes are saved, as the step's copy promises: "Rules added here will be saved after the job is created" (step-rules.tsx:37).
- **Actual:** `EditJobPageClient.handleSubmit(values, _rules)` ignores the rules argument and sends only `buildUpdateJobPayload(values)` (job-edit-client.tsx:37-48). The detail page has its own rule add/delete (`useCreateJobRule`/`useDeleteJobRule`), but the edit stepper never calls them. Review shows the edited rules, and then they're lost.
- Screenshot: n/a (requires a verified company with a job).

_Backend observations_: not applicable (not loaded).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Not rendered. |
| Tablet 768×1024 | Not rendered. The same stepper as Create, which is clipped at 768 px (step 4 cut off; [create tablet](assets/company-jobs-create/company-tablet.png), DS-16). Expect the same. |
| Mobile 390×844 | Not rendered. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-JOB-E-A1 | Unnamed icon-only back button (CO-JOB-E-01). | :81-88 | Medium | `aria-label`. |
| CO-JOB-E-A2 | Stepper form fields use `FormLabel` (step-basic-info.tsx:64+). OK. | source | — | — |

## 7. Redesign recommendations

Not needed. In edit mode, either hide the Rules step and point users to the detail page's rules section, or persist rule diffs on submit.

## 8. Final page assessment

- **Overall quality:** 3/5 (source). Consistent reuse, but data loss in the rules step.
- **Most important problems:** CO-JOB-E-B1, CO-JOB-E-01.
- **Redesign priority:** None.
- **Unverified areas:** Everything in the browser (no job and an unverified company). The B1 reproduction needs a verified company.
