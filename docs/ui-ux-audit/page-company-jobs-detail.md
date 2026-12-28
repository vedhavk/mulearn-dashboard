# Company job detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/jobs/[jobId]` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/jobs/[jobId]/page.tsx) · [job-detail-client.tsx](../../src/app/(dashboard)/dashboard/company/jobs/[jobId]/job-detail-client.tsx) · [job-detail-view.tsx](../../src/features/company-jobs/components/job-detail-view.tsx) (395 lines) · [applicants-section.tsx](../../src/features/company-jobs/components/applicants-section.tsx) · [job-delete-dialog.tsx](../../src/features/company-jobs/components/job-delete-dialog.tsx) |
| Purpose | One job: header with status, Publish/Close/Reopen, Edit, Delete; a details grid; description and skills; eligibility rules; applicants. |
| Roles with access | Company actors, wrapped in `CompanyStatusGuard` (job-detail-client.tsx:77). |
| Roles tested in browser | None (source review only). The unverified test company has no jobs, so no job ID exists. With any ID, the page would show the same "Feature Locked" overlay as [Jobs](page-company-jobs.md). |
| Sections inspected | Loading, error, header actions, details grid, rules, applicants (all by source). |

## 2. Current UI analysis

- **Overall:** A conventional detail page: "Back to Jobs" text button, header card with h1 = job title and a status pill, a 4-column details grid with uppercase micro-labels, h2 sections for description, skills, eligibility rules and applicants. Its structure is sound.
- **Layout & hierarchy:** One h1 (job title, :120) and h2 sections (:268, :282, :330, applicants-section.tsx:207). Good.
- **Typography & spacing:** Detail labels are `text-xs uppercase tracking-wider` (:190-195), and the status pill is `text-xs`.
- **Navigation:** "Back to Jobs" uses `router.push('/dashboard/company/jobs')` (job-detail-client.tsx:34-36), which is deterministic and avoids the `router.back()` problem noted in DS-NOTES. There's no breadcrumb.
- **Component consistency:** The header actions are all `outline` `size="sm"`: Publish/Close, Edit and Delete (red text). Delete has the same visual weight as Edit.
- **Usability:** Every load error is reported as "Job not found" (CO-JOB-D-01).

## 3. UI/UX issues (Category A)

### CO-JOB-D-01 · Every error is reported as "Job not found … doesn't exist or has been deleted"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** Any `isError` from `useJobDetail` renders "Job not found / The job you're looking for doesn't exist or has been deleted." (job-detail-client.tsx:79-97). That includes 403 (co-admin without access), 5xx and network failures. There's no retry.
- **Evidence:** Source.
- **User impact:** During an outage users believe their job was deleted, which may prompt them to recreate it.
- **Why this priority:** A misleading state, but rare.
- **Suggested improvement:** Branch on status: 404 → "not found"; 403 → "You don't have access to this job"; other → "Couldn't load this job. [Try again]".

### CO-JOB-D-02 · Delete has the same weight as Edit, and the header can overflow with long titles
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | all · Company |

- **Current problem:** Delete is an outline button beside Edit (:177-186). It is protected by `JobDeleteDialog`. The h1 and status pill sit in `flex items-center gap-3` with no `flex-wrap` or `break-words` (:119-131), so a long unbroken title can push the pill off-screen on mobile.
- **Evidence:** Source.
- **User impact:** Accidental-click risk is low thanks to the dialog. The layout risk applies to long titles.
- **Why this priority:** Cosmetic, with a guarded destructive action.
- **Suggested improvement:** Move Delete into a "More ⋯" `DropdownMenu`. Add `flex-wrap` and `break-words` to the title row.

### CO-JOB-D-03 · Micro-labels and a long single-column page
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | 390×844 · Company |

- **Current problem:** Detail labels are 12 px uppercase (DS-04-adjacent). Rules and applicants stack under the description, so on mobile the applicants (the main reason to open a job) end up at the bottom.
- **Evidence:** Source only. Not rendered.
- **User impact:** Recruiters scroll past static details to reach the applicants.
- **Why this priority:** Unverified density concern.
- **Suggested improvement:** Use tabs "Overview · Applicants (n) · Rules", with Applicants as the default once a job has applicants.

## 4. Functional bugs (Category B)

No functional bugs found (source review).

_Backend observations_: not applicable (not loaded).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Not rendered. A 4-column details grid by source (`lg:grid-cols-4`). |
| Tablet 768×1024 | Not rendered. A 2-column grid. The full sidebar may squeeze the header actions (DS-16). |
| Mobile 390×844 | Not rendered. The header actions wrap (`flex-wrap`). Title overflow risk (CO-JOB-D-02). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-JOB-D-A1 | The status pill colour carries meaning. The label text is present, but the coloured text on its tint is likely low contrast (DS-05). | :123-130 | Low | Use darker text tokens. |
| CO-JOB-D-A2 | Decorative icons (`Briefcase`, `MapPin`) without `aria-hidden`. | :133, :197 | Low | Add `aria-hidden`. |
| CO-JOB-D-A3 | The error state has an h2 but no h1. | job-detail-client.tsx:88 | Low | Use an h1 in error states. |

## 7. Redesign recommendations

Not needed beyond the tabs suggestion in CO-JOB-D-03.

## 8. Final page assessment

- **Overall quality:** 3.5/5 (source). Sound structure, with weak error differentiation.
- **Most important problems:** CO-JOB-D-01.
- **Redesign priority:** None.
- **Unverified areas:** The whole page in the browser (no job ID and an unverified company). Applicant rows, shortlisting and status changes.
