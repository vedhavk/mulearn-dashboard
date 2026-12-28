# Changelog

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/changelog` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/changelog/page.tsx) (renders the repo's [CHANGELOG.md](../../CHANGELOG.md) with `react-markdown`, `force-static`) |
| Purpose | Show what changed in each dashboard release. |
| Roles with access | All authenticated roles; not in the sidebar — reached from the 9px version badge ("v5.8.1", `title="View changelog"`, 16px tall) in the sidebar footer ([version-badge.tsx:13](../../src/components/ui/version-badge.tsx)) and the "What's new" dialog. |
| Roles tested in browser | Learner (desktop/tablet/mobile); Mentor, Enabler, Company (desktop screenshots, identical). |
| Sections inspected | Hero (h1, intro, donate button), version sections (h2 + PATCH/MINOR h3 + entries), back-to-top button. |

## 2. Current UI analysis

- **Overall:** A developer changelog (changesets output: PR number, commit SHA, contributor handle, technical summary) dropped into the user dashboard with a marketing hero. Typographically tidy, but long, undated and written for maintainers and admins.
- **Layout & hierarchy:** Centred `max-w-4xl` column with `py-20` (page.tsx:84) — unlike every other dashboard page, which is left-aligned under a `PageHeader`. h1 "Changelog" 48px, version h2s ("v5.8.1"), uppercase h3 "PATCH CHANGES"/"MINOR CHANGES" (:30-41). 43 versions in one scroll.
- **Typography & spacing:** Entries `text-sm leading-relaxed`; commit SHAs as small mono `code` chips (:66-73).
- **Navigation:** No table of contents, no version jump, no anchors on version headings; one "Back to the top ↑" button at the very end (:124-131).
- **Component consistency:** Proper heading hierarchy (h1 → h2 → h3) — good; markdown sanitised with `rehype-sanitize` (:116) — good.
- **Usability:** Hard to answer "what's new for me since last time?".

## 3. UI/UX issues (Category A)

### CHLOG-01 · Developer/admin release notes shown to every user
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner (identical for all roles) |

- **Current problem:** Entries read like "#675 `e4ae7a4` Thanks @awindsr! - **Mobile app versions** — Admins set the latest and minimum version and the store link … under System → Features." Most recent entries describe admin-only features (notifications management, mobile app versions, achievement bulk issue, campus tools).
- **Evidence:** Desktop screenshot.
- **User impact:** Learners/companies can't find changes that affect them; PR numbers, SHAs and handles are noise to them.
- **Why this priority:** Content/audience mismatch on the whole page.
- **Suggested improvement:** Tag entries by audience (learner / mentor / company / admin) in the changeset and filter by the viewer's roles; hide PR/SHA/handle behind a "Technical details" toggle or link to GitHub releases instead.

![Changelog at 1440px](assets/changelog/student-desktop.png)

### CHLOG-02 · One 15,000px scroll with no dates, TOC or jump
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 and 390×844 · Learner |

- **Current problem:** All 43 versions render on one page; desktop height 15,140px, tablet 19,247px, mobile ~23,000px. Versions have no release date and no anchor; the only navigation aid is a back-to-top button after the last entry.
- **Evidence:** Automated `scrollHeight` values; screenshots.
- **User impact:** Users can't tell how recent a change is or jump to a version; mobile users face ~27 screens of scrolling.
- **Why this priority:** Navigation/readability friction across the page.
- **Suggested improvement:** Add dates to version headings, a sticky version list on desktop (`lg:` sidebar) or a version `Select` on mobile, show the latest 5 versions with "Show older", and id-anchors on h2s.

![Changelog at 390px](assets/changelog/student-mobile.png)

### CHLOG-03 · "Give us some support!" is a vague donate link
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** The only CTA (primary blue) links to `https://mulearn.org/donate` in a new tab (:97-107) with no indication of destination or new tab.
- **Evidence:** Screenshot.
- **User impact:** Users expect feedback/support; they land on a donation page in a new tab.
- **Why this priority:** Copy/expectation mismatch.
- **Suggested improvement:** "Donate to μLearn ↗" (secondary style), and a separate "Send feedback" action if feedback is what the intro asks for ("Thanks everyone for your feedback!").

### CHLOG-04 · Semver jargon and tiny targets
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Section labels "PATCH CHANGES"/"MINOR CHANGES"; PR links and commit SHAs are ~18px-tall targets (automated `small`: `#681 33x18`, `cbe1a05 60x18`).
- **Evidence:** Automated results; screenshot.
- **User impact:** Meaningless labels for non-developers; hard-to-tap links on mobile (DS-09).
- **Why this priority:** Cosmetic/minor.
- **Suggested improvement:** "Improvements" / "Fixes"; drop SHA links from the user view.

### CHLOG-05 · Layout differs from every other page
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Centred column, 48px h1, `py-20` top padding (page.tsx:84-89) vs the left-aligned `PageHeader` used elsewhere.
- **Evidence:** Screenshot (h1 starts ~170px from the top of the card).
- **User impact:** Feels like a different site.
- **Why this priority:** Cosmetic consistency.
- **Suggested improvement:** `PageHeader title="What's new"` and a `max-w-3xl` content column aligned left.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 /api/v1/dashboard/company/profile/` on a fully static page (DS-23); Mentor: `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Readable column; 15,140px. |
| Tablet 768×1024 | Same; 19,247px. |
| Mobile 390×844 | Text reflows well; ~23,000px; no TOC (CHLOG-02). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CHLOG-A1 | Small link targets (PR/SHA) | automated `small` list | Low | Larger hit areas or remove. |
| CHLOG-A2 | New-tab link without warning | donate button (:101-103) | Low | "↗" + `aria-label` "(opens in new tab)". |
| CHLOG-A3 | `prose-none` paragraphs rendered `inline` inside list items (:52) | page.tsx:52 | Low | Fine visually; ensure multi-paragraph entries keep breaks. |
| — | Correct h1/h2/h3 structure — good | automated headings | — | Keep. |

## 7. Redesign recommendations

Turn it into user-facing release notes:

```text
Desktop
┌ What's new ──────────────────────────────────────────────────────┐
│ Updates to the μLearn dashboard            [For: Learners ▾]      │
│ ┌ Versions ┐ ┌──────────────────────────────────────────────────┐ │
│ │ 5.8.1    │ │ v5.8.1 · <release date>                          │ │
│ │ 5.8.0    │ │ Improvements                                      │ │
│ │ 5.7.1    │ │ • Profile photos are now round, matching the app  │ │
│ │ …        │ │ Fixes                                             │ │
│ │          │ │ • …                       [Technical details ▸]   │ │
│ └──────────┘ └──────────────────────────────────────────────────┘ │
│                         [ Show older versions ]                   │
└──────────────────────────────────────────────────────────────────┘
Mobile: version Select at the top instead of the left list.
```

- **Components:** `PageHeader`, `Select` (audience, version), sticky nav list, `Collapsible` for technical details.
- **Fixes:** CHLOG-01 (audience), CHLOG-02 (dates, TOC, paging), CHLOG-03/04/05 (copy and consistency).
- **Source change needed:** dates and audience tags must come from the changeset entries (the page only renders CHANGELOG.md).

## 8. Final page assessment

- **Overall quality:** 2.5/5 — clean rendering and headings, wrong audience and no navigation for a 15,000px document.
- **Most important problems:** CHLOG-01, CHLOG-02.
- **Redesign priority:** Medium.
- **Unverified areas:** How users reach the page beyond the "View changelog" link (What's new dialog behaviour); dark mode.
