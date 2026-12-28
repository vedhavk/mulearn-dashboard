# Organization Transfer & Merge

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/organizations/transfer` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/organizations/transfer/page.tsx) · [transfer-view.tsx](../../src/features/organizations/components/transfer/transfer-view.tsx) · [use-transfer.ts](../../src/features/organizations/hooks/use-transfer.ts) |
| Purpose | Move all member links from one organization to another and delete the source ("Simple Transfer"), or merge all related data after a preview ("Full Merge"). Both are irreversible. |
| Roles with access | Admins ([route-access.ts:151-152](../../src/lib/auth/route-access.ts); `requireRole(ADMIN_ROLES)` in `page.tsx:12`). Card "Organization Transfer — Handle ownership transfers between organizations." in Organization Hub ([management-sections.ts:249-255](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Simple Transfer / Full Merge tabs, transfer form + warning, merge setup form, merge preview table, irreversibility checkbox, execute button. |

## 2. Current UI analysis

- **Overall:** The most dangerous page in Management is the least guided. "Simple Transfer" permanently deletes an organization from two free-text codes with one click — no lookup, no preview, no confirmation. "Full Merge" has a preview and a checkbox but asks for a UUID nobody can see in the UI, and the preview speaks database internals.
- **Layout & hierarchy:** Title → two tabs → a card per flow, centred `max-w-4xl`.
- **Typography & spacing:** `CardTitle` (`div`) titles, no `h1` (DS-03). Warning blocks are clear in colour but contain raw Markdown.
- **Navigation:** No back link to Organization Hub; tab not in URL.
- **Component consistency:** Uses shadcn `Tabs`, `Table`, `Checkbox`; does not use `ConfirmDialog` or the `Combobox` org picker used in organization verification ([verify-action-dialog.tsx:156-172](../../src/features/organizations/components/verify/verify-action-dialog.tsx)).
- **Usability:** Choosing between the two tabs requires knowing the backend's data model.

## 3. UI/UX issues (Category A)

### MGT-ORG-XFER-01 · "Transfer & Delete Source" runs immediately from two free-text codes
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** The Simple Transfer form has two `Input`s for codes (`transfer-view.tsx:131-157`) and a submit that calls the API directly (`:95-103`, `:160-169`). No lookup to confirm the codes resolve to the intended organizations, no member counts, no confirmation dialog — although the card itself says the source "will be permanently deleted … cannot be undone" (`:117-126`).
- **Evidence:** Code above.
- **User impact:** A typo (e.g. `MITS-KL` vs `MITS-TVM`, the page's own placeholders) deletes the wrong organization and moves its members irreversibly.
- **Why this priority:** Irreversible data loss on an unguarded primary action.
- **Suggested improvement:** Replace both inputs with the org `Combobox` (search by name/code, showing type, district and member count); show a summary "Move 214 members from A to B, then delete A"; require a `ConfirmDialog` where the admin types the source code to enable "Transfer and delete".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-02 · Full Merge needs the destination's UUID, which the UI never shows
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** Source is entered as a code but destination as a UUID (`:361-383`, placeholder `d4e5f6a7-…`). The Organizations List shows titles and codes only ([organizations-view.tsx:66-75](../../src/features/organizations/components/organizations-view.tsx)). The preview then refers to "the destination organization" without naming it (`:244-247`).
- **Evidence:** Code above.
- **User impact:** Admins cannot complete the flow without database or devtools access, and can't verify the target in the preview.
- **Why this priority:** Blocks the task.
- **Suggested improvement:** Same org `Combobox` for both sides; preview header "Merge **A (CODE)** into **B (CODE)**" with both names.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-03 · Raw Markdown asterisks in the critical warnings
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** JSX strings contain `**permanently deleted**` (`:122-123`) and `**{previewData.source_org}**` (`:245`); React renders the asterisks literally.
- **Evidence:** Code above.
- **User impact:** The most important words in the warning look broken, reducing trust and emphasis.
- **Why this priority:** Visible defect in safety copy.
- **Suggested improvement:** `<strong>permanently deleted</strong>`, `<strong>{source_org}</strong>`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-04 · Developer jargon throughout (model names, OneToOne, Repoint)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Transfers all UserOrganizationLink records" (`:112-113`); preview columns "Model / Field Name / Affected Count / Action" with values like `UserOrganizationLink` / `org_id` in monospace and actions "Delete Conflicted" / "Repoint/Update" (`:258-289`); "Conflicted OneToOne fields will be deleted" (`:303-305`).
- **Evidence:** Code above.
- **User impact:** Admins can't judge the impact ("what will learners lose?").
- **Why this priority:** Comprehension of an irreversible decision.
- **Suggested improvement:** Map models to plain labels ("Member links", "Campus leads", "Events"), show "214 members will move · 3 duplicate records will be removed", and keep technical names in a collapsible "Technical details".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-05 · Unclear choice between "Simple Transfer" and "Full Merge"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Two tabs (`:60-63`) with one-line descriptions; both delete the source, only one previews. Nothing says when to choose which. The hub card calls this "Handle ownership transfers" (see MGT-ORG-01).
- **Evidence:** Code above.
- **User impact:** Admins may pick the unguarded path for a case that needed a merge (and lose related data).
- **Why this priority:** Confusing primary decision.
- **Suggested improvement:** Single guided flow: pick source + destination → preview → choose "Move members only" or "Merge everything" with a comparison of what each keeps/deletes → confirm.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-06 · No `h1`, no back link, title differs from hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Organization Transfer & Merge" via `CardTitle` `div` (`:45-47`); metadata "Organization Transfer | Management" (`page.tsx:6`); no breadcrumb.
- **Evidence:** Code above (DS-03).
- **User impact:** Heading structure and orientation.
- **Why this priority:** Navigation/consistency.
- **Suggested improvement:** `PageHeader title="Transfer & merge organizations"` + breadcrumb.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ORG-XFER-07 · Toast-only validation; conflicting text colours; raw amber chip
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Merge inputs are `required` but empty values produce toasts (`:196-203`) (DS-15); warning text has both `text-muted-foreground` and `text-destructive/90` (`:121`, `:302`); "Repoint/Update" chip uses `bg-amber-500/10 text-amber-600` (`:283`, DS-08).
- **Evidence:** Code above.
- **User impact:** Minor.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** RHF + `FormMessage`; one text colour; `Badge variant="warning"`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ORG-XFER-B1 · Merge form keeps the deleted source code after success
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Complete a Full Merge.
- **Expected:** Form cleared (source no longer exists).
- **Actual:** `handleReset` only resets step and checkbox (`transfer-view.tsx:230-233`); `sourceCode`/`destId` stay filled, inviting a second preview of a deleted org.

### MGT-ORG-XFER-B2 · Preview table rows keyed by `field_name` only
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Preview a merge where two models share a field name (e.g. `org_id`).
- **Expected:** One row per model/field.
- **Actual:** `key={item.field_name}` (`:268`) duplicates keys; React may reuse/drop rows on re-render.
- Fix: `key={\`${item.model}.${item.field_name}\`}`.

_Backend observations_ (not investigated, not fixed): the transfer endpoint takes codes while merge takes a destination UUID + source code (`:219-222`) — inconsistent API identifiers drive the UI inconsistency in MGT-ORG-XFER-02.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Centred `max-w-4xl`, two-column code inputs. Fine. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | Inputs stack; preview table (4 columns, monospace model names) likely overflows inside `overflow-hidden` wrapper (`:256`) — content may be clipped rather than scroll. Needs verification. Footer buttons side by side with long labels ("Execute Merge & Delete Source") may wrap awkwardly. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-ORG-XFER-06 | No `h1` | `transfer-view.tsx:45` | Medium | `PageHeader` |
| MGT-ORG-XFER-07 | Toast-only validation | `:196-203` | Low | `FormMessage` |
| — | Form errors (Simple Transfer) not linked to inputs | `:138-156` | Low | `aria-describedby` |
| — | Positive: labelled inputs; checkbox has a real `<label htmlFor>` | `:132`, `:316-321` | — | Keep |

## 7. Redesign recommendations

**Why:** irreversible deletion behind free-text identifiers, a UUID the UI never exposes, and impact explained in database terms (MGT-ORG-XFER-01/02/04/05).

**Proposed IA:** one wizard, three steps, both modes sharing the same pickers and preview.

```text
Transfer & merge organizations                     Management › Organizations
Step 1  Choose organizations
  From (will be deleted)  [ Combobox: name / code ▾ ]  College · Kochi · 214 members
  Into (kept)             [ Combobox: name / code ▾ ]  College · Kochi · 1,032 members
                                                         [Preview impact →]
Step 2  Review impact
  ○ Move members only   – 214 member links move; other data is deleted with A
  ● Merge everything    – 214 members, 3 events, 2 leads move; 3 duplicates removed
  ▸ Technical details (model / field / count)
Step 3  Confirm
  ⚠ "College A (MITS-KL)" will be permanently deleted.
  Type MITS-KL to confirm  [__________]        [Cancel] [Merge and delete A]
```

**Components:** shadcn `Combobox` (org search), `Card` per step or a stepper, `RadioGroup` for mode, `Collapsible` for technical details, `ConfirmDialog`-style type-to-confirm, `PageHeader`. This removes free-text identifiers (01, 02), unifies the two tabs (05), translates impact (04) and fixes copy (03).

## 8. Final page assessment

- **Overall quality:** 2/5 — functional for someone who knows the database; unsafe and opaque for everyone else.
- **Most important problems:** MGT-ORG-XFER-01, MGT-ORG-XFER-02, MGT-ORG-XFER-04, MGT-ORG-XFER-05.
- **Redesign priority:** High (major redesign).
- **Unverified areas:** Rendered visuals, real data volumes in previews, behaviour of API errors (hooks toast them), whether the backend validates codes before deleting — not browser-tested.
