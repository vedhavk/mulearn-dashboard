# Bulk Issue Achievements

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-achievements/bulk-issue` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-achievements/bulk-issue/page.tsx) · [bulk-issue-panel.tsx](../../src/features/achievements/components/bulk-issue-panel.tsx) · shared [combobox.tsx](../../src/components/ui/combobox.tsx), [file-upload.tsx](../../src/components/ui/file-upload.tsx) |
| Purpose | Upload an Excel sheet of `muid` + `achievement_id` rows to issue achievements to many users, then review successes/failures. |
| Roles with access | Admin only: prefix match on `/dashboard/management/manage-achievements` → `ADMIN_ROLES` ([route-access.ts:133-135](../../src/lib/auth/route-access.ts)) plus `requireRole(ADMIN_ROLES)` ([page.tsx:12](../../src/app/(dashboard)/dashboard/management/manage-achievements/bulk-issue/page.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Step 1 achievement-ID lookup (combobox, copy ID, reset), Step 2 template download + file upload, footer Cancel / Issue Achievements, results summary (3 stat cards) and failed-rows table. |

## 2. Current UI analysis

- **Overall:** A clear two-step layout with a template download and a useful failed-rows breakdown. The core workflow, though, asks admins to copy UUIDs by hand into a spreadsheet, and the results header always looks like success.
- **Layout & hierarchy:** `h2` + subtitle ([bulk-issue-panel.tsx:145-152](../../src/features/achievements/components/bulk-issue-panel.tsx)), separator, "1. Look up Achievement IDs" (157-237), "2. Upload Spreadsheet" (240-280), separator, right-aligned footer (285-311), then results (314-432).
- **Typography & spacing:** No `h1` (DS-03); ID shown at `text-[11px]` (line 193, DS-04).
- **Navigation:** The only page in the module with a way back — a footer "Cancel" link to the hub (line 292), but labelled as if cancelling a form.
- **Component consistency:** Buttons hand-styled `rounded-full`, `h-9`, `bg-brand-blue … text-white` (lines 258, 290, 299) instead of the default `Button` variants used elsewhere (DS-08). Hub card says "CSV" while this page accepts Excel only (MGT-ACH-05).
- **Usability:** Submit disabled while pending (49, 298) and the result resets when a new file is chosen (78-80) — good.

## 3. UI/UX issues (Category A)

### MGT-ACH-BULK-01 · No page `h1`; the only way back is a footer "Cancel"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Title is `<h2>` ([bulk-issue-panel.tsx:146](../../src/features/achievements/components/bulk-issue-panel.tsx)). The only navigation is "Cancel" at the bottom (line 292), which stays labelled "Cancel" even after a completed import.
- **Evidence:** cited lines; MGT-ACH-01/02.
- **User impact:** No page heading; after a run, "Cancel" reads as if it would undo the import.
- **Why this priority:** Navigation clarity.
- **Suggested improvement:** Module tab shell (MGT-ACH-01); if kept, rename to "Back to achievements" and place a `ChevronLeft` back link above the title.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-BULK-02 · Workflow makes admins copy UUIDs into the sheet by hand
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Step 1 exists only so admins can look up an achievement, click "Copy ID" and paste a UUID into every row of their spreadsheet ([bulk-issue-panel.tsx:157-237, 247-248](../../src/features/achievements/components/bulk-issue-panel.tsx)). The lookup has no effect on the upload itself.
- **Evidence:** cited lines; `handleSubmit` sends only the file (83-92).
- **User impact:** The common case — "give achievement X to these 200 MuIDs" — requires pasting a 36-character UUID 200 times; one bad paste becomes a failed row.
- **Why this priority:** Confusing, error-prone primary workflow (not blocking: it works).
- **Suggested improvement:** Make Step 1 "Choose achievement (optional)": if chosen, the sheet needs only a `muid` column and the page applies the chosen ID to every row (client-side or via an extra form field — Needs backend check). Otherwise keep the two-column format. Rename Step 1 accordingly and show the ID only in a "Copy ID" tooltip.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-BULK-03 · Results header shows a green check even when every row failed
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Import Results Summary" always has a `CheckCircle2 text-success` icon ([bulk-issue-panel.tsx:318-320](../../src/features/achievements/components/bulk-issue-panel.tsx)). "Eligibility Granted" (360) is unexplained jargon next to "Successfully Issued". Failed rows can be read on screen but not downloaded (406-430).
- **Evidence:** cited lines.
- **User impact:** A run with 0 successes still reads as success at a glance; admins can't hand a fix-list back to whoever prepared the sheet.
- **Why this priority:** Misleading outcome on the page's result.
- **Suggested improvement:** Icon/colour by outcome (all OK → success, some failed → warning `AlertTriangle`, none issued → destructive). Add a one-line explanation under "Eligibility granted" (e.g. "users made eligible to claim; no VC issued yet" — confirm wording with backend). Add "Download failed rows (.csv)".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-BULK-04 · Achievement lookup combobox has no label or ARIA
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The `Combobox` is rendered with a placeholder only ([bulk-issue-panel.tsx:170-177](../../src/features/achievements/components/bulk-issue-panel.tsx)). The shared `Combobox` itself is an `Input` plus a hand-rolled `div` list with no `role="combobox"`/`listbox`/`option` or `aria-expanded` ([combobox.tsx:110-180](../../src/components/ui/combobox.tsx)).
- **Evidence:** cited lines.
- **User impact:** Screen-reader users hear an unnamed text field and get no list announcement.
- **Why this priority:** Unlabelled input in a primary step (Step 1 is optional, so not High).
- **Suggested improvement:** Add `<Label htmlFor>` "Achievement"; fix the shared `Combobox` once (Command + Popover) so every page benefits.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-BULK-05 · File errors only as toasts; submit disabled without a reason
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Oversized file → `toast.error("File size exceeds 10MB limit")` and the file is dropped ([bulk-issue-panel.tsx:72-75](../../src/features/achievements/components/bulk-issue-panel.tsx)); the 10 MB limit isn't stated near the upload (277). "Issue Achievements" is disabled until a file is chosen (298) with no hint. The shared `FileUpload` remove button has no `aria-label` ([file-upload.tsx:69](../../src/components/ui/file-upload.tsx)).
- **Evidence:** cited lines (DS-15).
- **User impact:** Error disappears with the toast; first-time users don't know why the button is greyed.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Inline error under the drop zone (`role="alert"`); helper text "Excel (.xlsx, .xls), max 10 MB"; keep the button enabled and show "Choose a spreadsheet first" inline on click, or add that as helper text.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-ACH-BULK-06 · Copied ID is 11px and truncated on mobile; ad-hoc button styles
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | 390×844 · Admin |

- **Current problem:** "(ID: …)" is `text-[11px] … truncate max-w-[140px]` on mobile ([bulk-issue-panel.tsx:193-195](../../src/features/achievements/components/bulk-issue-panel.tsx)), so the admin can't verify what they're copying. Buttons use bespoke `rounded-full`/`text-white` styles (258, 290, 299) unlike every other admin page (DS-08).
- **Evidence:** cited lines (DS-04).
- **User impact:** Hard-to-read ID; visual inconsistency.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `text-xs`, show the last 8 chars (`…3f9c1a2b`) with the full ID in a tooltip; use default `Button` variants.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-ACH-BULK-B1 · Template download revokes the blob URL immediately after a detached click
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Click "Download Template" in Firefox or Safari.
- **Expected:** `achievement_bulk_import_template.xlsx` downloads.
- **Actual:** The anchor is never attached to the document and `URL.revokeObjectURL(url)` runs synchronously right after `a.click()` ([bulk-issue-panel.tsx:98-103](../../src/features/achievements/components/bulk-issue-panel.tsx)); some browsers start the download asynchronously and may get a revoked URL (works in Chromium).
- **Fix direction:** `document.body.appendChild(a)`, click, remove, and revoke in a `setTimeout(…, 0)` — or reuse the project's existing download helper if one exists.

_Backend observations_ (not investigated): none from source.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Combobox fixed `md:w-96`; step layout fine. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | Step 1 chip + Copy + Reset wrap (`flex-wrap`, line 181) — good; ID truncated (BULK-06). Template button `self-start` under the description — good. Stat cards stack (`sm:grid-cols-3`). Failed-rows table has 3 short columns, fits. Footer buttons 36px tall (DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| BULK-04 | Combobox unlabelled, no ARIA (shared component) | [combobox.tsx:110-180](../../src/components/ui/combobox.tsx) | Medium | Label + Command-based combobox |
| BULK-05 | File error toast-only; `FileUpload` remove button unlabelled | [bulk-issue-panel.tsx:72-75](../../src/features/achievements/components/bulk-issue-panel.tsx), [file-upload.tsx:69](../../src/components/ui/file-upload.tsx) | Low | Inline `role="alert"`, `aria-label` |
| — | "Copied" feedback only visual + toast | [bulk-issue-panel.tsx:207-211](../../src/features/achievements/components/bulk-issue-panel.tsx) | Low | Fine with sonner's live region; verify |
| — | Failure reasons `text-xs text-destructive` | [bulk-issue-panel.tsx:137](../../src/features/achievements/components/bulk-issue-panel.tsx) | Low | `text-sm` |

## 7. Redesign recommendations

Not needed; BULK-02 is a workflow tweak inside the existing two-step layout.

## 8. Final page assessment

- **Overall quality:** 3/5 — well structured and stateful, but the UUID copy-paste workflow and always-green results undermine it.
- **Most important problems:** MGT-ACH-BULK-02, MGT-ACH-BULK-03, MGT-ACH-BULK-04.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals; real sheet sizes; template columns; meaning of `eligibility_granted_count`; behaviour of API errors (mutation shows a toast, [use-achievement-mutations.ts:280](../../src/features/achievements/hooks/use-achievement-mutations.ts)); browser download behaviour (B1); since not browser-tested.
