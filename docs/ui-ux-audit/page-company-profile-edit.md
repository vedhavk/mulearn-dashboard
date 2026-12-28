# Edit company profile

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/profile/edit` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/profile/edit/page.tsx) · [profile-edit-client.tsx](../../src/app/(dashboard)/dashboard/company/profile/edit/profile-edit-client.tsx) · [profile-stepper.tsx](../../src/features/company-profile/components/profile-stepper.tsx) · [steps/](../../src/features/company-profile/components/steps/step-basic-info.tsx) · [schemas/index.ts](../../src/features/company-profile/schemas/index.ts) · [company-profile.api.ts](../../src/features/company-profile/api/company-profile.api.ts) · shared [stepper-header.tsx](../../src/components/stepper-header.tsx) |
| Purpose | The owner edits company details in 5 steps (Basic Info → Contact → Legal → Culture → Review & Save). For pending or rejected companies, saving **re-submits the registration** (`updateCompanyRegistration`, api:17-32). |
| Roles with access | **Company role only** (proxy, [route-access.ts:293-295](../../src/lib/auth/route-access.ts)) plus `can.editProfile` ([company-access.ts:131](../../src/lib/auth/company-access.ts)). Learner, Mentor and Enabler are **redirected to `/dashboard`** (results JSON), whereas sibling company pages show a lock screen (DS-24). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile, plus "Next" clicked on step 1 (navigation only, nothing saved). Compared with the registration wizard screenshots `assets/auth-register/company-wizard-step1…5.png`. |
| Sections inspected | Header (icon-only back, h1, subtitle), stepper header, step 1 fields and validation, footer (Cancel / Next). Steps 2–5 by source. |

## 2. Current UI analysis

- **Overall:** A reasonable stepper with a shared `StepperHeader`, a clear step card and inline field errors. But it is a **second, divergent model** of the company registration: different steps, different field widgets, stricter validation and missing fields compared with the 5-step registration wizard. For a pending company it can't fix what verification most likely needs (the document link), and it may refuse to move past step 1 because of data the wizard accepted.
- **Layout & hierarchy:** One h1 "Edit Company Profile" (`text-xl sm:text-2xl`, ad-hoc header instead of `PageHeader`, DS-03), then the stepper, then a card with an h2 per step ("Basic Information"). The footer has Cancel (ghost) and Next/Back/Save.
- **Typography & spacing:** Field labels are `<p class="text-sm font-medium">` (17 across the steps), not `<label>`.
- **Navigation:** The back arrow and Cancel both go to `/dashboard/profile` (personal profile) (profile-edit-client.tsx:38-40, profile-stepper.tsx:96). There's no entry point from the company sidebar or overview. It's reached from the lock-overlay CTA, the profile page header, or a `COMPANY_REJECTED` notification.
- **Component consistency:** A native `<select>` for Company Size (step-basic-info.tsx:91-105) next to shadcn `Input`. The wizard uses a styled Select for the same field.
- **Usability:** The subtitle says "Update your company information across 4 sections" (:47) above a 5-step stepper.

**Registration wizard vs edit form:**

| Registration wizard ([step1](assets/auth-register/company-wizard-step1.png)–[step5](assets/auth-register/company-wizard-step5.png)) | Edit form | Gap |
|---|---|---|
| 1 Basic Info: Name*, Description*, Short pitch, Company email, Website, LinkedIn | 1 Basic Info: Name*, Description*, Industry, Size, Founded year, Location · 2 Contact: Email, Website, LinkedIn | **Short pitch missing** in edit. The contact fields moved to their own step. |
| 2 Legal Info: Legal name, Reg. number, Tax ID, **Registration document link*** with guidance on how to share | 3 Legal: the same three fields plus "Verification Document URL" **disabled, "cannot be changed"** | It was renamed, and it can't be corrected while pending. |
| 3 Details: Industry (**select**), Size (select), Founded year (**no min**), Location (free text), **Country → State → District** cascades | Industry (**free text**), Size (native select), Founded year (**≥ 1800**), Location (free text) | Structured industry and geography are lost, and the validation is stricter. |
| 4 Culture | 4 Culture: remote policy, culture text, tech stack, perks | ≈ the same |
| 5 Media: **Logo link**, **Workplace photos** (up to 6) | — | **Cannot edit the logo or photos after registration.** |
| "Complete Registration" | 5 Review & Save → "Save Profile" (pending) / "Resubmit Company Registration" (rejected) | A pending company re-submits without being told so. |

## 3. UI/UX issues (Category A)

### CO-PROF-01 · The edit form diverges from the registration wizard: fields missing, widgets changed, steps renamed
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed (screenshots) · Source-verified (schema) | 1440×900 · Company |

- **Current problem:** See the table above. `profileEditSchema` (schemas/index.ts:19-118) has no `short_pitch`, logo, workplace photos, country, state or district. Industry becomes free text. The step names differ ("Legal Info" vs "Legal", "Details" vs part of "Basic Info", "Media" vs nothing).
- **Evidence:** [company-wizard-step3.png](assets/auth-register/company-wizard-step3.png) vs [company-desktop.png](assets/company-profile-edit/company-desktop.png).
- **User impact:** Companies can't update their logo or photos (shown on job posts) or their location, and structured data entered at signup gets overwritten by free text. Users who learned one form meet a different one.
- **Why this priority:** It blocks the "update my company" task for key fields.
- **Suggested improvement:** One shared `CompanyProfileForm` schema and field set, used by both the wizard and edit. Edit renders it as a sectioned single page (see §7).

![Edit company profile at 1440px, step 1](assets/company-profile-edit/company-desktop.png)

### CO-PROF-02 · Pending companies are sent here to "Update Company Registration" but can't change the verification document
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | all · Company (pending / rejected) |

- **Current problem:** The lock overlay CTA (company-status-guard.tsx:99-104) and the rejected-notification link land here. "Verification Document URL" is `disabled` with "Document URL (cannot be changed)" (step-legal.tsx:61-74), and `updateCompanyProfile` strips `verification_document_url` from the payload (api:14-15).
- **Evidence:** Source.
- **User impact:** A company rejected for a bad document link, or one with a private Drive link, cannot fix the one thing reviewers need.
- **Why this priority:** It blocks the recovery task for pending and rejected companies.
- **Suggested improvement:** Allow editing the document link while `status ∈ {pending, rejected}`, with the wizard's guidance text ("set sharing to 'Anyone with the link can view'"). Lock it only after verification.

### CO-PROF-03 · Field labels are not associated with their inputs
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company |

- **Current problem:** Labels are `<p>` elements (step-basic-info.tsx:41-43, :63, :82, :89, :109, …). The automated check reports **6 unlabeled controls on step 1** (Company Name, Description, Industry, Size, Founded Year, Location). The required asterisk is visual only.
- **Evidence:** results-company.json `company-profile-edit.unlabeled`.
- **User impact:** Screen-reader users hear "edit text" with only the placeholder (or nothing, for filled fields). Clicking a label doesn't focus its field.
- **Why this priority:** Unlabeled primary inputs (rubric: critical a11y).
- **Suggested improvement:** Use `Label htmlFor` + `id`, or the shadcn `FormField`/`FormLabel` pattern already used by the job stepper. Add `aria-required` and `aria-describedby` for the errors.

### CO-PROF-04 · Stepper clipped at tablet and mobile
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 768×1024, 390×844 · Company |

- **Current problem:** At 768 px the 5th step ("Review & Save") is cut off at the right edge (DS-16). At 390 px the compact chip strip shows "1 Basic Info · 2 Contact · 3 Legal · 4 Culture · 5 Re…", clipped with a hidden scrollbar (DS-01). The shared `StepperHeader` switches layouts at `sm` (stepper-header.tsx:51, :135).
- **Evidence:** [company-tablet.png](assets/company-profile-edit/company-tablet.png) and [company-mobile.png](assets/company-profile-edit/company-mobile.png). The automated `wide` results flag elements ending at x = 866 at tablet.
- **User impact:** Users can't see where the form ends.
- **Why this priority:** A clipped layout on a primary form.
- **Suggested improvement:** Raise the compact breakpoint to `lg`, and on mobile show only "Step 1 of 5 · Basic Info" plus the progress bar (drop the chip strip). This also fixes [CO-JOB-N-01](page-company-jobs-create.md).

![Edit company profile at 768px: step 5 clipped](assets/company-profile-edit/company-tablet.png)

### CO-PROF-05 · Back and Cancel leave the company workspace, and the back arrow is unnamed
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** Both go to `/dashboard/profile` (the personal profile page). The back arrow is an icon-only link with no name (automated: `a /dashboard/profile` unnamed).
- **Evidence:** results-company.json `unnamed`. Source profile-edit-client.tsx:32-41, profile-stepper.tsx:92-100.
- **User impact:** Users who came from the Jobs lock overlay end up somewhere unexpected. Screen-reader users hear "link".
- **Why this priority:** Navigation friction plus an unnamed control.
- **Suggested improvement:** Return to the referring company page (or the company overview). Add `aria-label="Back"`.

### CO-PROF-06 · Saving silently re-submits the registration, and the copy says "4 sections"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified (save) · Confirmed (copy) | all · Company (pending) |

- **Current problem:** For `pending`, the last button says "Save Profile" (profile-stepper.tsx:129-131), but the API path re-submits the registration (api:17-32). Only `rejected` says "Resubmit". The subtitle says "4 sections" with 5 steps (:47).
- **Evidence:** Screenshot (subtitle). Source.
- **User impact:** The owner doesn't know whether saving restarts the review or changes their queue position.
- **Why this priority:** An unclear consequence of a primary action.
- **Suggested improvement:** For pending, label the button "Save and update registration" with a note: "Your changes go to the verification team." Fix the subtitle, or drop it.

### CO-PROF-07 · Not reachable from the company workspace navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** No sidebar row or overview card links here. Links exist only in the lock overlay, the profile page header and notifications (grep `company/profile/edit`).
- **Evidence:** Source.
- **User impact:** A verified company that wants to update its logo or description has to know to go via the personal Profile page.
- **Why this priority:** Navigation and IA.
- **Suggested improvement:** Add "Company profile" under "Company settings" ([company.md §7](page-company.md)).

## 4. Functional bugs (Category B)

### CO-PROF-B1 · A founded year accepted at registration blocks the edit form at step 1
- **Status:** Confirmed (1440×900 · Company) · **Priority:** High
- **Steps to reproduce:** 1. Register a company with Founded Year "10" (the wizard schema is `founded_year: z.number().optional()`, register.schema.ts:148, so it's accepted, [company-wizard-step3.png](assets/auth-register/company-wizard-step3.png)). 2. Open Edit Company Profile. 3. Click **Next**.
- **Expected:** Either the wizard rejects an implausible year, or edit lets the user continue.
- **Actual:** Step 1 shows "Must be 1800 or later" (schemas/index.ts:42-48) and the stepper won't advance. "Going forward validates all intermediate steps" (use-profile-stepper.ts:110-112), so the user can't jump to Legal or Culture either. The user came to change something else and is forced to fix a field they may not recognise.
- ![Edit profile after Next: "Must be 1800 or later" under Founded Year](assets/company-profile-edit/company-desktop-next-blocked.png)

### CO-PROF-B2 · Pending and rejected companies can't clear an optional field
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. As a pending company, open edit. 2. Empty an optional field (e.g. Website). 3. Save.
- **Expected:** The website is removed.
- **Actual:** For `pending`/`rejected`, `updateCompanyProfile` drops every `undefined`/`null`/`""` value before sending (company-profile.api.ts:17-23), so the old value stays. A success toast still appears.
- Screenshot: n/a (not saved, per the audit rules).

_Backend observations_: no failing calls on this route.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fits. A 2-column grid for the secondary fields. |
| Tablet 768×1024 | Stepper step 5 clipped (CO-PROF-04). Placeholder and value truncated in the 2-column fields ("e.g. Software, FinTech, EdTe…", "UX Audit Test Company (ficti…"). |
| Mobile 390×844 | A compact chip strip, clipped. Single-column fields. The footer stays in flow (not sticky), so on long steps Next is far below. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-PROF-A1 | 6 inputs without labels (CO-PROF-03). | results `unlabeled` | High | `Label htmlFor` / `FormLabel`. |
| CO-PROF-A2 | Unnamed icon-only back link. | results `unnamed` | Medium | `aria-label`. |
| CO-PROF-A3 | Errors aren't linked to fields (`<p class="text-destructive">` without `aria-describedby`). | step-basic-info.tsx:51-53 | Medium | `aria-invalid` + `aria-describedby`. |
| CO-PROF-A4 | The stepper uses `ariaLabel="Company profile edit progress"` (profile-stepper.tsx:78). Good. Clickable steps. | source | — | — |
| CO-PROF-A5 | "Next" is white on brand blue (DS-18). | Screenshot | Medium | Use the darker brand token. |

## 7. Redesign recommendations

**Why:** A 5-step wizard is right for first-time registration but wrong for editing. Users come to change one field. Today they must walk the steps, can be blocked by validation in steps they didn't touch, and can't reach media or the verification document.

**Proposed IA:** a single **Company profile** page under "Company settings" with a read-only view and per-section editing. It uses the same schema as the registration wizard.

```text
Company settings › Company profile
┌──────────────────────────────────────────────────────────────────────┐
│ [logo] Acme Labs                                   ● Pending review   │
│        acme.example · Kochi, Kerala, India          [View public page]│
├──────────────────────────────────────────────────────────────────────┤
│ ⏳ Your registration is with our team. Changes below are sent to the  │
│    reviewer automatically.                                            │
├───────────────┬──────────────────────────────────────────────────────┤
│ Sections      │ Basic info                                    [Edit] │
│ • Basic info  │  Name, description, short pitch                      │
│ • Contact     ├──────────────────────────────────────────────────────┤
│ • Location    │ Verification            ⚠ needs attention     [Edit] │
│ • Verification│  Registration document link · Legal name · Tax ID    │
│ • Culture     ├──────────────────────────────────────────────────────┤
│ • Media       │ Media                                         [Edit] │
│               │  Logo ▢  Workplace photos ▢▢▢ (3 of 6)               │
└───────────────┴──────────────────────────────────────────────────────┘
Edit opens the section inline (or in a Sheet) with Save / Cancel per section;
validation errors only ever concern the section being saved.
```

```text
Mobile (390)
┌───────────────────────────┐
│ [logo] Acme Labs          │
│ ● Pending review          │
│ ⏳ Changes go to reviewer │
├───────────────────────────┤
│ Basic info          ›     │
│ Contact             ›     │
│ Location            ›     │
│ Verification   ⚠    ›     │
│ Culture             ›     │
│ Media               ›     │
└───────────────────────────┘
(each row opens a full-screen Sheet with that section's form)
```

**Components:** one `companyProfileSchema` shared with `register.schema.ts`. `Form`/`FormField`/`FormLabel` (labels). The wizard's `Combobox` for industry and country/state/district. The `VerificationBanner`. Per-section `Sheet` on mobile.
**Fixes:** CO-PROF-01 (one field set), 02 (verification editable while pending), 03 (labels), 04 (no stepper to clip), 05/07 (lives in company settings), 06 (explicit "sent to reviewer" copy), B1 (section-scoped validation, plus the same min-year rule in the wizard), B2 (send explicit `null` for cleared fields).

## 8. Final page assessment

- **Overall quality:** 2/5. A tidy stepper with the wrong model for editing, a divergent schema and unlabeled fields.
- **Most important problems:** CO-PROF-B1, CO-PROF-02, CO-PROF-01, CO-PROF-03, CO-PROF-04.
- **Redesign priority:** High (major redesign: a single sectioned profile page sharing the wizard schema).
- **Unverified areas:** Steps 2–5 in the browser (navigation was blocked by B1), the save outcome (not saved, per the rules), the verified-company save path (`PATCH company/profile`).
