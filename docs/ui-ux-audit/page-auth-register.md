# Register (sign-up wizard)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared problems are referenced by ID from [shared-design-system.md](shared-design-system.md).

## 1. Page information

| | |
|---|---|
| Route | `/register` (query params `ruri`, `referral_id`, `email`, `fullName`) |
| Source | [register/page.tsx](../../src/app/(auth)/register/page.tsx) · [register-client.tsx](../../src/app/(auth)/register/register-client.tsx) · [register-form.tsx](../../src/features/auth/components/register-form.tsx) · [register-role-selection.tsx](../../src/features/auth/components/register-role-selection.tsx) · [register-role-details.tsx](../../src/features/auth/components/register-role-details.tsx) (2,000+ lines) · [combobox.tsx](../../src/components/ui/combobox.tsx) |
| Purpose | Create an account: basic info → role → role-specific details. Company signups add a 5-step company wizard. |
| Roles with access | Signed-out visitors |
| Roles tested in browser | Four fictional accounts were created through this UI: Learner, Mentor (IG/freelancer), Enabler, Company. Details steps were screenshotted for each role. |
| Sections inspected | Step 1 basic info, step 2 role cards, step 3 details for Learner, Mentor, Enabler, Company (5 sub-steps), college/department combobox, freelancer toggle, success redirect |

## 2. Current UI analysis

- **Overall:** the visual shell matches Login (split layout), but the flow is long and opaque. Learners see 3 screens, then 2 onboarding screens. Companies see 3 + 5 + 2 screens with no overall progress indicator.
- **Layout & hierarchy:** each step has a large title and a stack of fields. Step 2 uses big option cards with emoji icons (DS-12). No step shows "Step 2 of 3".
- **Typography & spacing:** consistent with Login. The company stepper labels are 11px light grey ([step3-details-company-desktop.png](assets/auth-register/step3-details-company-desktop.png)).
- **Navigation:** a Back button exists in the code (`register-role-selection.tsx:44-54`) but is an unlabeled ghost icon at the top-left of the form column. It didn't stand out in any screenshot. Upstream issue #437 ("Add a back button to the signup wizard") is effectively about this discoverability.
- **Component consistency:** the college and department pickers use the custom `Combobox`; organisation type uses a native-looking `Select`; Year of Pass is a number input with spinner arrows.
- **Usability:** several confusing choices; see issues REG-03 and REG-04.

## 3. UI/UX issues (Category A)

### REG-01 · No progress indicator across the wizard
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · all roles |

- **Current problem:** steps 1–3 have no "Step x of y". Companies get a 5-step stepper inside step 3, then 2 onboarding steps, about 10 screens with no overall map.
- **User impact:** users can't judge effort, and abandonment rises (especially for company POCs who must also find a registration-document link).
- **Why this priority:** confusing primary workflow.
- **Suggested improvement:** one persistent progress header for the whole signup ("Account · Role · Details · Interests"). Merge the company sub-steps into "Details" with a sub-counter ("Company details 2/5").

![Role selection (step 2)](assets/auth-register/step2-role-selection-desktop.png)

### REG-02 · The Back control is an unlabeled icon that's easy to miss
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 |

- **Current problem:** steps 2 and 3 render an icon-only ghost `ArrowLeft` button with no `aria-label` (automated check: unnamed button). Upstream #437 asks for a back button. One exists, but people don't see it.
- **Suggested improvement:** a text button "← Back" next to the primary action at the bottom ("Back · Continue"), with `aria-label` when icon-only. Reference #437 when fixing.

### REG-03 · "I am not a student" toggle is a confusing double negative
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** the Learner details step starts with an "I am not a student" switch (default off), then "Organization Type: College". Turning a negative switch on to say what you are is hard to parse, and the switch has no accessible name (automated check).
- **Suggested improvement:** ask positively: "I'm currently: ◉ Studying ◯ Working ◯ Neither", and drive Organization Type from it.

![Learner details](assets/auth-register/step3-details-student-desktop.png)

### REG-04 · The Mentor details step contradicts itself
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor |

- **Current problem:** "IG Mentor" is pre-selected, yet a required-looking "Company" picker still shows underneath. "Company Mentor" says "I'll select my company during setup", but the user is already in setup. A separate "Are you a FREELANCER?" switch (shouted in caps) overlaps with the IG/Company choice.
- **Evidence:** [step3-details-mentor-desktop.png](assets/auth-register/step3-details-mentor-desktop.png), [step3-mentor-freelancer-on.png](assets/auth-register/step3-mentor-freelancer-on.png).
- **User impact:** mentors don't know which option applies, and company employees may register as IG mentors or the reverse, which changes their whole workspace.
- **Why this priority:** confusing primary workflow that decides the user's role tier.
- **Suggested improvement:** one question with two cards, "I mentor independently (IG Mentor)" and "I mentor for my company (Company Mentor)". Show the Company picker only when the second is chosen. Remove the freelancer switch (freelancer = independent). Copy: "Select your company below."

### REG-05 · Company POCs face a 5-step form before they have an account
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** Basic info, Legal, Details, Culture and Media are all asked up front. Only name, description and a registration-document link are required. The rest (culture text, perks, tech stack, workplace photos) are profile-polish fields.
- **Evidence:** [company-wizard-step1.png](assets/auth-register/company-wizard-step1.png) … [company-wizard-step5.png](assets/auth-register/company-wizard-step5.png).
- **Suggested improvement:** sign up with the 3 required fields only, then show a "Complete your company profile" checklist on the company home (see [page-dashboard-home.md](page-dashboard-home.md) HOME-08).

### REG-06 · Copy errors and placeholder-only rules
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 |

- **Current problem:** "the uLearn community" (Enabler card; should be μLearn); "As a Enabler, we need…" (should be "an"); "A concise elevator pitch under 150 words" lives only in a placeholder (DS-15); the Year of Pass example "e.g., 2025" is already in the past.
- **Suggested improvement:** fix the copy. Move limits to helper text with a live counter. Use a year `Select` (current year − 1 … + 6).

### REG-07 · Emoji as role icons
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all |

- **Current problem:** 🎓 👨‍🏫 🤝 🏢 render differently per OS and don't match the lucide icons used in the app (DS-12).
- **Suggested improvement:** lucide `GraduationCap`, `Presentation`, `Handshake`, `Building2` in a 40px tinted square.

## 4. Functional bugs (Category B)

### REG-B1 · Combobox options aren't operable by keyboard or screen reader
- **Status:** Confirmed (the browser found 0 elements with `role="option"` in an open college list; selection only worked by mouse click) · **Priority:** High
- **Steps:** 1. Reach the Learner details step. 2. Tab into "Select your college", type "Engineering". 3. Try Arrow Down / Enter.
- **Expected:** arrow keys move through options; Enter selects; screen readers announce "listbox, 1 option".
- **Actual:** the list is a `div` of `button`s with no `combobox`/`listbox`/`option` roles, no `aria-expanded` and no arrow-key handling (`combobox.tsx:110-180`).
- Screenshot: [step3-college-combobox-student.png](assets/auth-register/step3-college-combobox-student.png)

### REG-B2 · No submit feedback on the last company step (possible double submission)
- **Status:** Needs further verification · **Priority:** Medium
- **Observed:** after "Complete Registration" on company step 5 the page stayed on the same form for over 2 seconds with no visible change while two requests (`/register/` then `/company/register/`) ran in sequence. A second click was possible during that window.
- **Expected:** the button shows a spinner and disables until navigation.
- **Check:** the `isLoading` prop wiring for the company path in `register-client.tsx` (`register.isPending || companyRegister.isPending`).

### REG-B3 · Page title repeats the brand
- **Status:** Confirmed · **Priority:** Low · "Create Account | μLearn | μLearn" (DS-22).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Split layout. The company step 1 is taller than the viewport (964px), so the Next button sits below the fold. |
| Tablet 768×1024 | Single column. Fine. |
| Mobile 390×844 | Single column ([anon-mobile.png](assets/auth-register/anon-mobile.png)). The role cards' long descriptions make step 2 about 1.5 screens tall. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| REG-A1 | Password and confirm-password inputs aren't linked to labels; the two visibility toggles are unnamed | Automated check | High | Same fix as LOGIN-A1/A2 |
| REG-A2 | The Combobox has no ARIA and no keyboard support | REG-B1 | High | Rebuild on `cmdk` `Command` inside `Popover` (already in the repo: `src/components/ui/command.tsx`) |
| REG-A3 | Switches ("I am not a student", "Are you a FREELANCER?") have no accessible name | Automated check: unnamed `button.peer` | High | `aria-labelledby` pointing at the visible text |
| REG-A4 | Role cards: selection is shown only by a black fill and a check icon; is `aria-pressed`/radio semantics present? | `option-card.tsx` | Medium | Use `role="radiogroup"` and `role="radio"` with `aria-checked` |
| REG-A5 | Organization Type select isn't associated with its label | Automated check | Medium | `htmlFor`/`id` |

## 7. Redesign recommendations

**Why:** the wizard asks for the wrong things at the wrong time (company polish fields, an ambiguous mentor tier) and never tells users where they are.

**Proposed flow:**
1. Account (name, email, password) → 2. "How will you use μLearn?" (4 radio cards, lucide icons) → 3. Role essentials only (Learner: studying or working + institution; Mentor: independent or company + company; Enabler: institution; Company: name, description, registration link) → 4. Interests (current onboarding).

```text
┌─────────────────────────────── Create your account ──────────────────────────────┐
│  ● Account ─── ● Role ─── ○ Details ─── ○ Interests                (Step 2 of 4) │
│                                                                                  │
│  How will you use μLearn?                                                        │
│  ◉ [🎓] Learn            Build skills, earn karma, join circles                 │
│  ◯ [👥] Mentor           Guide learners — independently or for your company     │
│  ◯ [🤝] Enable           Represent a college or organisation                    │
│  ◯ [🏢] Hire & partner   Register your company (point of contact)               │
│                                                                                  │
│  [← Back]                                                       [Continue →]     │
└──────────────────────────────────────────────────────────────────────────────────┘
(icons = lucide, not emoji)
```

## 8. Final page assessment

- **Overall quality:** 2.5/5. The visual shell is good; the flow logic and accessibility are weak.
- **Most important problems:** REG-04, REG-01, REG-B1, REG-A1.
- **Redesign priority:** Medium (flow restructure, not visuals).
- **Unverified areas:** Google sign-up (`tempToken` path), the referral (`referral_id`) path, creating a new college via "Others" (deliberately not used, to avoid creating records on the shared backend), and validation error states.
