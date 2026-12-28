# Achievement Rules

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/rules` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/rules/page.tsx) · [rules-table.tsx](../../src/features/achievements/components/rules-table.tsx) · [rule-form-dialog.tsx](../../src/features/achievements/components/rule-form-dialog.tsx) · [rule-form-fields.tsx](../../src/features/achievements/components/rule-form-fields.tsx) |
| Purpose | List, create, edit, view and activate/deactivate the rules that auto-unlock achievements. |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-achievements/rules/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, search + Create Rule, rules table (achievement, rule type, conditions, version, status, actions), rule detail dialog, create/edit dialog (6 typed rule forms + custom key/value), activate/deactivate confirmation. |

## 2. Current UI analysis

- **Overall:** Capable and mostly well-labelled (typed fields use `FormLabel`/`FormDescription`/`FormMessage`), but the table speaks in machine values — snake_case rule types and truncated UUIDs — and one rule type asks admins to paste a raw Skill UUID.
- **Layout & hierarchy:** `h2` "Rules" + subtitle ([rules-table.tsx:245-250](../../src/features/achievements/components/rules-table.tsx)), toolbar row (search left, Create Rule right, lines 252-267), table inside a `Card` (269-295).
- **Typography & spacing:** No `h1` (DS-03). Conditions cell is `text-xs font-mono` (line 131), small for the column that matters most.
- **Navigation:** No back link/breadcrumb (MGT-ACH-02).
- **Component consistency:** Create button lives in the toolbar here but in the header on the List page; this table sits in a `Card`, the List table does not. Status badge uses `variant="success"` — the low-contrast tinted-text pattern (DS-05).
- **Usability:** Labelled icon actions (`sr-only` + tooltip) — good. An unnecessary confirmation on Activate (MGT-ACH-RULES-05).

## 3. UI/UX issues (Category A)

### MGT-ACH-RULES-01 · No page `h1`, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Page renders only `<RulesTable />` ([page.tsx:13-17](../../src/app/(dashboard)/dashboard/management/manage-achievements/rules/page.tsx)); title is `<h2>` ([rules-table.tsx:246](../../src/features/achievements/components/rules-table.tsx)); no back link. Admins usually go Rules → Simulate to test a rule, which is two navigations via the hub.
- **Evidence:** cited lines; see MGT-ACH-01/02.
- **User impact:** Lost place; no page heading for assistive tech.
- **Why this priority:** Navigation friction on a core workflow.
- **Suggested improvement:** Module tab shell from MGT-ACH-01; at minimum a `PageHeader` with back link, plus a "Test in Simulate" link in the rule detail dialog.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-02 · Rule type and conditions shown as machine values
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Rule type badge prints the raw key (`ig_karma`, `task_completion`) ([rules-table.tsx:127](../../src/features/achievements/components/rules-table.tsx)) although the form has human labels (`RULE_TYPES[].label`, [rule-form-dialog.tsx:498-501](../../src/features/achievements/components/rule-form-dialog.tsx)). Conditions show the first 8 chars of a UUID — "IG karma ≥ 500 (3f9c1a2b…)" ([rules-table.tsx:45-54](../../src/features/achievements/components/rules-table.tsx)) — instead of the interest-group / skill name. Unknown types fall back to the first 60 chars of raw JSON (line 65).
- **Evidence:** cited lines.
- **User impact:** Admins can't tell which IG or skill a rule targets without opening the detail dialog, which also shows only the full UUID (lines 341-355).
- **Why this priority:** Poor information organisation in the page's main table.
- **Suggested improvement:** Map `rule_type` through the same `RULE_TYPES` labels ("IG karma", "Task completion"). Resolve `ig_id` via the already-loaded `useInterestGroupsList` and render "Web Dev IG · ≥ 500 karma". For skills, show the skill name (needs a lookup; see RULES-03).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-03 · "Skill" rules require pasting a raw UUID
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The Skill rule form has `FormLabel` "Skill ID" with placeholder "UUID of the skill" ([rule-form-fields.tsx:114-117](../../src/features/achievements/components/rule-form-fields.tsx)), while the IG rule gets a proper picker ([rule-form-fields.tsx:46-60](../../src/features/achievements/components/rule-form-fields.tsx)). Only a non-empty check is done ([rule-form-dialog.tsx:293-296](../../src/features/achievements/components/rule-form-dialog.tsx)).
- **Evidence:** cited lines.
- **User impact:** Admins must find a UUID elsewhere; a typo creates a rule that never fires, with no feedback.
- **Why this priority:** Error-prone primary input in a configuration workflow.
- **Suggested improvement:** Replace with the shared `Combobox` fed by the skills list (Manage Skills already loads it); store the id, show the name.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-04 · Custom-rule editor: placeholder-only inputs, unlabelled delete, button inside a label
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Each condition row is two `Input`s with placeholders "key"/"value" only and a `<button>` containing only a `Trash2` icon, no `aria-label` ([rule-form-fields.tsx:415-439](../../src/features/achievements/components/rule-form-fields.tsx)). The "+ Add field" `<button>` is nested inside a `<Label>` (lines 400-408), so the label's accessible name becomes "Conditions + Add field" and clicking the word "Conditions" triggers the button. "Custom Rule Type Name" is a `<Label>` without `htmlFor` (391-396). The error for an empty custom name is set on `rule_type` ([rule-form-dialog.tsx:260-264](../../src/features/achievements/components/rule-form-dialog.tsx)) so it appears under the Rule Type select, not the empty field. Values are type-coerced silently ("1" → number, "true" → boolean, lines 384-401) with no hint.
- **Evidence:** cited lines (DS-15).
- **User impact:** Screen-reader users can't identify inputs or delete buttons; sighted users get errors in the wrong place and surprising types.
- **Why this priority:** Unlabelled controls in a form.
- **Suggested improvement:** `aria-label="Condition {n} key"` / `"Condition {n} value"`, `aria-label="Remove condition {n}"` on a `Button variant="ghost" size="icon"`; move "+ Add field" out of the `Label` as a `Button variant="link" size="sm"`; add `htmlFor`; set the error on a dedicated field; add helper text "Numbers and true/false are saved as such."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-05 · Activating a rule needs a confirmation it doesn't need
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Both Activate and Deactivate open `ConfirmDialog` ([rules-table.tsx:375-396](../../src/features/achievements/components/rules-table.tsx)). Activation is the expected, reversible action.
- **Evidence:** cited lines.
- **User impact:** One extra click per activation.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Activate immediately with a success toast that offers "Undo"; keep the confirmation for Deactivate (it stops future unlocks).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-06 · Search unlabelled; toolbar doesn't wrap on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 390×844 · Admin |

- **Current problem:** Search `Input` has only a placeholder ([rules-table.tsx:253-258](../../src/features/achievements/components/rules-table.tsx)). The toolbar is `flex items-center justify-between` without `flex-wrap` (line 252), so at 390px the "Search rules by achievement or type..." field is squeezed next to "Create Rule" and the placeholder truncates.
- **Evidence:** cited lines.
- **User impact:** Unnamed field for screen readers; cramped toolbar.
- **Why this priority:** Cosmetic / minor a11y.
- **Suggested improvement:** `aria-label="Search rules"`; `flex flex-col-reverse gap-3 sm:flex-row` with Create full-width on mobile (match the List page). Add a Status filter (All / Active / Inactive).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-07 · Failed load looks like "no rules"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Only `data`/`isLoading` read from `useRules()` ([rules-table.tsx:73](../../src/features/achievements/components/rules-table.tsx)); errors fall through to "No data to display" (DS-11).
- **Evidence:** cited line.
- **User impact:** Admin may re-create rules that already exist, producing duplicates.
- **Why this priority:** Misleading state on primary data.
- **Suggested improvement:** `InlineErrorFallback` with Retry on `isError`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-RULES-08 · Detail dialog leads with a raw UUID; locked achievement field unexplained
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The detail dialog's subtitle is the rule's UUID in mono ([rules-table.tsx:314-316](../../src/features/achievements/components/rules-table.tsx)); all values render `font-mono` (line 362). In the edit form the Achievement select is `disabled` with no hint why ([rule-form-dialog.tsx:448](../../src/features/achievements/components/rule-form-dialog.tsx)).
- **Evidence:** cited lines.
- **User impact:** Visual noise; admins wonder why they can't re-point a rule.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Move the ID to a small "Copy rule ID" button at the bottom; use mono only for IDs. Add `FormDescription` "A rule can't be moved to another achievement; create a new rule instead."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-RULES-B1 · "Achievement" column sort button does nothing
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Open Rules. 2. Click the ⇅ icon next to "Achievement".
- **Expected:** Rows sort by achievement name.
- **Actual:** The column is declared `isSortable: true` ([rules-table.tsx:34](../../src/features/achievements/components/rules-table.tsx)) so `THead` renders a sort button, but `onIconClick={() => {}}` (line 286) — a dead control.
- **Fix direction:** Implement sorting like `achievements-table.tsx` or set `isSortable: false`.

_Backend observations_ (not investigated): none from source.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fits. |
| Tablet 768×1024 | `min-w-[800px]` inside `Card` padding forces horizontal scroll with hidden scrollbar (DS-01, [rules-table.tsx:271-272](../../src/features/achievements/components/rules-table.tsx)). |
| Mobile 390×844 | Cramped toolbar (RULES-06); 6 columns + 3 icon actions in an 800px table, actions off-screen (DS-14). Recommend row cards: achievement name + status chip; "IG karma · Web Dev ≥ 500" below; `⋯` menu with View / Edit / Activate-Deactivate. Detail dialog has `max-h-[80vh] overflow-y-auto` (good); `dt w-28` labels are fine. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| RULES-04 | Custom condition inputs/delete unlabelled; button inside label | [rule-form-fields.tsx:400-439](../../src/features/achievements/components/rule-form-fields.tsx) | Medium | `aria-label`s, move button |
| RULES-06 | Search unlabelled | [rules-table.tsx:253](../../src/features/achievements/components/rules-table.tsx) | Low | `aria-label` |
| — | Status "Active" badge uses tinted success text (DS-05) | [rules-table.tsx:143](../../src/features/achievements/components/rules-table.tsx) | Medium | Darker text token |
| — | Icon actions have `sr-only` labels + tooltips | [rules-table.tsx:159-236](../../src/features/achievements/components/rules-table.tsx) | — | Good |

## 7. Redesign recommendations

Not needed; apply the module shell (hub doc §7) and human-readable conditions (RULES-02).

## 8. Final page assessment

- **Overall quality:** 3/5 — complete feature set, but machine-centric display and a UUID input make rule authoring error-prone.
- **Most important problems:** MGT-ACH-RULES-02, MGT-ACH-RULES-03, MGT-ACH-RULES-04, MGT-ACH-RULES-07.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real number of rules; the `RULE_TYPES` labels' wording; behaviour of API errors; since not browser-tested.
