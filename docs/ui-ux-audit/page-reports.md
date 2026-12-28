# Reports (Event Report Generator)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/reports` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/reports/page.tsx) · [event-report-client.tsx](../../src/app/(dashboard)/dashboard/reports/event-report-client.tsx) (219 lines, no feature folder, no API) |
| Purpose | Type a title and free text, preview it on A4 pages and print/save as PDF. |
| Roles with access | **No route-access entry → any signed-in user** (Learner, Mentor, Enabler, Company all reached it). Historically a commented-out management nav item "Event Report" for `ASSOCIATE_MANAGEMENT_ROLES`, deleted in commit `c53a2e34`. Only other entry: the Learner page tour ([student.ts:397](../../src/features/tour/steps/pages/student.ts)). |
| Roles tested in browser | Learner (desktop, tablet, mobile; typed sample text; print-media emulation), Mentor, Enabler, Company (desktop). |
| Sections inspected | Header with Download PDF, "Report Details" form, A4 preview pages, print output. |

## 2. Current UI analysis

- **Overall:** A tiny client-only text-to-print tool presented as a product feature. It isn't connected to events, saves nothing, and its "PDF" includes the whole dashboard chrome.
- **Layout & hierarchy:** `h1` "Event Report Generator", then `h2` "Report Details", `h2` "EVENT REPORT", `h2` report title (three h2s, the preview's headings mixed into the page outline).
- **Typography & spacing:** Preview uses `text-3xl uppercase tracking-wider` and `prose`; form inputs are raw `<input>`/`<textarea>` with their own classes instead of the shared `Input`/`Textarea`.
- **Navigation:** Orphaned (no nav, no links).
- **Component consistency:** Two identical-action buttons, raw form controls, A4 sheet with `shadow-xl`.
- **Usability:** No event selection, no fields beyond title/body, no autosave, date always "today".

## 3. UI/UX issues (Category A)

### RPT-01 · Two buttons do the same thing, and neither "downloads" a PDF
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner |

- **Current problem:** "Download PDF" (header) and "Generate PDF" (form) both call `window.print()` (event-report-client.tsx:12-14, 91-98, 147-149).
- **Evidence:** Screenshot shows both; source.
- **User impact:** Users expect a file download and instead get the browser print dialog, where they must know to choose "Save as PDF".
- **Why this priority:** Visible inconsistency and mismatched expectations on the main action.
- **Suggested improvement:** One button "Print / Save as PDF" with helper text, or generate a real PDF (e.g. `@react-pdf/renderer` or server-side) and keep "Download PDF".

### RPT-02 · Not connected to events at all
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** Only a free-text title and body (lines 9-10, 113-146). Date is always `new Date().toLocaleDateString()` (line 190). No event picker, no venue/organiser/attendance, no photos.
- **Evidence:** Source; screenshot.
- **User impact:** Campus leads have to retype everything the platform already knows about the event, and can't date a report for a past event.
- **Why this priority:** Poor fit for its stated purpose.
- **Suggested improvement:** Start from "Choose an event" (from Manage Events), prefill title, date, venue, organiser and attendee count; editable summary/outcomes sections; optional photo upload.

### RPT-03 · Everything typed is lost on refresh or navigation
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All |

- **Current problem:** State is two `useState` strings (lines 9-10); no persistence, no `beforeunload` warning.
- **Evidence:** Source.
- **User impact:** A long report disappears if the tab reloads, the session refreshes or the user clicks a sidebar link.
- **Why this priority:** Data loss in the page's only workflow.
- **Suggested improvement:** Autosave a draft to `localStorage` (keyed by event) or the backend, show "Draft saved", and warn on leave when dirty.

### RPT-04 · Mobile preview is an 1100px empty sheet with a misaligned footer
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Learner |

- **Current problem:** Each preview page is `minHeight: 297mm` (line 163) and `p-6` on small screens, but the footer is `absolute left-[20mm] right-[20mm] bottom-[20mm]` (line 208).
- **Evidence:** Mobile screenshot: ~1000px of blank white under "Untitled Report"; "Page 1 of 1" rule is indented differently from the content.
- **User impact:** Long pointless scroll on phones; looks broken.
- **Why this priority:** Readability/scroll-length issue on mobile.
- **Suggested improvement:** On small screens show the preview scaled (`transform: scale()` to fit width) or hide it behind a "Preview" toggle; match footer inset to padding.

![Reports at 390px](assets/reports/student-mobile.png)

### RPT-05 · Open to every role although it was a management tool
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Mentor, Enabler, Company |

- **Current problem:** No `route-access` entry; the deleted nav item was limited to `ASSOCIATE_MANAGEMENT_ROLES`.
- **Evidence:** All four roles reached the page (results JSON, final URL unchanged).
- **User impact:** Learners and companies find an "Event Report Generator" with μLearn branding they can print with any content (brand misuse risk is small but real).
- **Why this priority:** Role-appropriateness / IA.
- **Suggested improvement:** Decide the audience (event organisers) and add a route rule; link it from Manage Events → event detail ("Create report").

### RPT-06 · Preview markup pollutes the page outline; raw form controls
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Preview uses `h2` for "EVENT REPORT" and the title (lines 168, 186), repeated per page; logo `alt="Logo"`; raw `<input>`/`<textarea>` (lines 121-145) and `resize-none` on a 16-row textarea.
- **Evidence:** Automated headings: `H1, H2 Report Details, H2 EVENT REPORT, H2 Untitled Report`.
- **User impact:** Confusing heading navigation; inconsistent focus styles vs shared inputs.
- **Why this priority:** Minor.
- **Suggested improvement:** Wrap preview in `<section aria-label="Preview">` with `aria-hidden` duplicates per page, or use non-heading elements; `alt="μLearn"`; use shared `Input`/`Textarea`.

## 4. Functional bugs (Category B)

### RPT-B1 · The printed "PDF" includes the sidebar, top bar and page header
- **Status:** Confirmed (print-media emulation, 1440×900, Learner) · **Priority:** High
- **Steps to reproduce:** 1. Type a title and content. 2. Click "Download PDF" → print preview.
- **Expected:** Only the A4 report pages.
- **Actual:** Only the form column is `print:hidden` (line 104). The dashboard sidebar, top bar (with level bar and avatar) and the "Event Report Generator" header print too; no `@media print` rules exist anywhere in `globals.css` or the layout.

![Print media emulation: dashboard shell is printed](assets/reports/student-desktop-print-media.png)

### RPT-B2 · Page breaks are calculated from character counts
- **Status:** Needs further verification · **Priority:** Low
- **Actual:** `getPages` splits at 1800/3000 characters (lines 28-30) regardless of line wraps or font size, so text-heavy pages can overflow the A4 box (and the absolutely positioned footer) while short-line content leaves pages half empty.

_Backend observations_ (not investigated, not fixed): `400 company/profile/` for non-company roles (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Form left (4/12), preview right (8/12); preview sheet is narrower than its column and has a heavy shadow. |
| Tablet 768×1024 | Single column (grid switches at `lg`); preview below form, 2127px page. |
| Mobile 390×844 | Header wraps beside the Download button; huge empty preview sheet (RPT-04). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| RPT-A1 | Preview headings mixed into page outline | Automated headings | Low | Non-heading markup / labelled region |
| RPT-A2 | Logo `alt="Logo"` | line 174 | Low | `alt="μLearn"` |
| RPT-A3 | Live preview not announced; fine, but the two identical buttons have different names for the same action | lines 91-149 | Low | One button |
| RPT-A4 | Primary buttons 3.88:1 | DS-18 | Medium | DS-18 |

## 7. Redesign recommendations

**Why:** As built, the page is a notepad that prints the whole app. Its value would come from using event data the platform already has.

**Proposed IA:** Lives under Manage Events → event → "Report" tab (or a "Create report" action). Steps: event (prefilled) → summary sections → preview → export.

```text
Desktop
┌ Event report · Tech Talk on Rust (12 Dec 2026) ───── Draft saved ✓ ┐
│ ┌ Details (prefilled) ─────────┐ ┌ Preview (A4, scaled) ─────────┐ │
│ │ Event   Tech Talk on Rust ▾  │ │ EVENT REPORT          μLearn   │ │
│ │ Date    12 Dec 2026          │ │ Tech Talk on Rust               │ │
│ │ Venue   CET Seminar Hall     │ │ 12 Dec 2026 · CET · 84 attended │ │
│ │ Attended 84 (from RSVPs)     │ │ Summary …                       │ │
│ │ Summary   [rich text      ]  │ │ Outcomes …                      │ │
│ │ Outcomes  [rich text      ]  │ │ [photos]                        │ │
│ │ Photos    [+ Add]            │ │                                 │ │
│ └──────────────────────────────┘ └─────────────────────────────────┘ │
│                                   [Save as PDF]                    │
└─────────────────────────────────────────────────────────────────────┘
Mobile: Details form; "Preview" opens a full-screen sheet; export button sticky at bottom.
```

**Components:** `PageHeader`, event `Combobox`, `Form` fields, a print stylesheet (`@media print { body * { visibility:hidden } .report, .report * { visibility:visible } }`) or real PDF generation, autosave hook.

**Fixes:** RPT-01–RPT-05, RPT-B1.

## 8. Final page assessment

- **Overall quality:** 1.5/5 — a demo-grade tool: no data, no saving, and the export prints the app shell.
- **Most important problems:** RPT-B1, RPT-03, RPT-02, RPT-05.
- **Redesign priority:** High (or remove the route until it is part of event management).
- **Unverified areas:** Real browser print dialog output (emulated print media only), dark-mode printing.
