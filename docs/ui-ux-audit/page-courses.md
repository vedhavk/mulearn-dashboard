# Courses (Learning Hub)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/courses` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/courses/page.tsx) · [courses-client.tsx](../../src/app/(dashboard)/dashboard/courses/courses-client.tsx) · [CourseSection.tsx](../../src/features/courses/components/CourseSection.tsx) · [CourseCard.tsx](../../src/features/courses/components/CourseCard.tsx) · [useWadhwaniCourses.ts](../../src/features/courses/hooks/useWadhwaniCourses.ts) |
| Purpose | Browse partner (Wadhwani Foundation) courses, enroll on the partner site, submit completion proof for karma. |
| Roles with access | Any signed-in user (no route-access entry). **Not in the sidebar**: removed in commit `3cdbb26c` "remove courses from navigation"; no other in-app link except the Learner page-tour step ([tour/steps/pages/student.ts:283](../../src/features/tour/steps/pages/student.ts)). |
| Roles tested in browser | Learner (desktop, tablet, mobile + Read More overlay on desktop and mobile), Mentor, Enabler, Company (desktop). Enroll / Submit Proof were not clicked. |
| Sections inspected | Header, Wadhwani section, course cards, Read More overlay, loading/error/empty states (source). |

## 2. Current UI analysis

- **Overall:** A card grid of 8 courses that all look identical: the same grey book placeholder, the same two big buttons, and the most important instruction (how to actually get karma) hidden inside "Read More".
- **Layout & hierarchy:** h1 "Learning Hub", h2 "Wadhwani Foundation", course titles as `CardTitle` divs (no heading). A trailing `Separator` sits at the bottom with nothing after it (the OpenGrad section is commented out, courses-client.tsx:35-46).
- **Typography & spacing:** Card body 14px, metadata 12px, hashtags `text-[10px]` in pastel chips (DS-04, DS-05). Cards are ~690px tall on desktop.
- **Navigation:** Orphaned from the sidebar; the page title "Learning Hub" doesn't match the route name "Courses" or the tab title "Courses | μLearn | μLearn" (DS-22).
- **Component consistency:** Hand-rolled overlay instead of the shared `Dialog`; `Badge` + raw chip spans mixed.
- **Usability:** No enrolled/completed state, no search/filter, no indication which courses the learner has done.

## 3. UI/UX issues (Category A)

### CRS-01 · Course details overlay is not a dialog (focus stays behind it)
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 and 390×844 · Learner |

- **Current problem:** `CourseOverlay` is a plain `div.fixed` with a backdrop `<button>` (CourseSection.tsx:86-201): no `role="dialog"`, no `aria-modal`, no focus move, no focus trap, no focus return. Keyboard handling is a global `window` keydown listener.
- **Evidence:** Browser probe after clicking "Read More": `[role=dialog]` count 0; focus remained on the "Read More" button; eight Tab presses moved through "Enroll Now / Submit Proof / Read More" of the cards **behind** the overlay.
- **User impact:** Keyboard and screen-reader users can't reach the overlay's content or buttons in a sensible order and don't know a modal opened.
- **Why this priority:** Un-operable modal for keyboard/AT users (critical a11y).
- **Suggested improvement:** Rebuild with the shared `Dialog` (`DialogContent`, `DialogTitle`, `DialogDescription`, `DialogFooter`); keep prev/next as buttons in the footer.

![Read More overlay at 1440px: no visible close button](assets/courses/student-desktop-read-more-overlay.png)

### CRS-02 · The overlay's close button is invisible and its arrows fall off-screen on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 390×844 and 1440×900 · Learner |

- **Current problem:** The close `Button variant="ghost" size="icon" aria-label="Close"` (CourseSection.tsx:118-127) renders with computed `color: rgba(0,0,0,0)`, so the X icon is invisible. Prev/next buttons sit outside the 90vw card: on mobile "Previous course" is at x=−28 (opacity 0 but still tabbable) and "Next course" at x=383 on a 390px screen.
- **Evidence:** Both overlay screenshots show no X in the header; computed-style probe output above.
- **User impact:** On phones there's no visible way to close except tapping a thin strip of backdrop; Esc doesn't exist on touch keyboards.
- **Why this priority:** Blocks dismissing a modal on mobile.
- **Suggested improvement:** Use `Dialog` (its built-in close is visible); on mobile place prev/next inside the footer; remove the hidden-but-focusable Previous button (`disabled` instead of opacity-0).

![Read More overlay at 390px](assets/courses/student-mobile-read-more-overlay.png)

### CRS-03 · How to earn the karma is buried; "Submit Proof" is unexplained
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Learner |

- **Current problem:** The card shows "200 Karma", "Enroll Now" and "Submit Proof". The rule that you must post your completion certificate in a specific Discord channel to get karma appears only at the end of the long description inside Read More ("POW: Participants must submit their Course Completion Certificate…"). "Submit Proof" silently opens a Discord channel URL (CourseCard.tsx:16-17, 57-59).
- **Evidence:** Overlay screenshot (bold POW text at the bottom of the description); card screenshot.
- **User impact:** Learners assume karma is automatic after finishing; they click "Submit Proof" and land in Discord with no idea what to post (and fail if they haven't connected Discord).
- **Why this priority:** Confusing primary workflow (the reason learners come here is karma).
- **Suggested improvement:** Add a short "How it works" strip under the h1 (1 Enroll on Wadhwani → 2 Finish course → 3 Post your certificate in #course-proof on Discord → 4 Karma added). Rename "Submit Proof" → "Post certificate on Discord ↗" with an external-link icon and a tooltip; link to Connect Discord if not connected.

### CRS-04 · Placeholder thumbnails take a third of every card
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | All viewports · Learner |

- **Current problem:** When the sheet thumbnail is missing or is a page URL, every card shows the same 16:9 grey area with a book icon (CourseCard.tsx:68-96). All 8 cards show it.
- **Evidence:** Desktop/tablet/mobile screenshots; mobile page height 6138px (results JSON) for 8 courses.
- **User impact:** No visual differentiation, lots of scrolling, generic "template" look (DS-13).
- **Why this priority:** Density/readability problem across the page.
- **Suggested improvement:** Drop the media area when there's no real image (or use a compact 48px provider logo); move karma and duration into a single meta row. Target ≤ 280px card height.

### CRS-05 · No enrolled / completed state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Learner |

- **Current problem:** Enrollment opens the partner URL in a new tab (useWadhwaniCourses.ts:80-84) and nothing on the card changes. There is no "Enrolled", "In progress" or "Karma claimed" state.
- **Evidence:** Source; cards are rendered only from sheet data.
- **User impact:** Learners can't tell what they've already started or claimed; they may enroll twice.
- **Why this priority:** Workflow friction.
- **Suggested improvement:** Store enrollment (or read it back from Wadhwani) and show a status badge + "Continue" CTA; show "Karma awarded" when the proof task is approved.

### CRS-06 · Hashtag chips show internal codes in 10px pastel text
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Chips like `#lp24-interpersonalskills`, `#cl-entrp-mindset` at `text-[10px]` with `chipColor()` tints (CourseCard.tsx:150-160).
- **Evidence:** Screenshot.
- **User impact:** Jargon that means nothing to learners; low contrast and tiny (DS-04, DS-05). (They're probably the Discord task hashtags — useful only if explained, see CRS-03.)
- **Why this priority:** Cosmetic/readability.
- **Suggested improvement:** Hide on the card; show once in the overlay as "Use hashtag `#lp24-…` when posting your proof" with a copy button.

### CRS-07 · "Read More" link breaks the text block; truncation cuts mid-word
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** A ghost `Button` (with padding) inside `CardDescription` after a hard 120-char slice (CourseCard.tsx:26-29, 136-148) → "how to resolve conf… Read More", and the button often wraps to its own indented line.
- **Evidence:** Screenshot: "Read More" indented 20px under the text on most cards.
- **User impact:** Ragged cards; "Read More" doesn't say for which course (every one has the same name).
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `line-clamp-3` with CSS, and a `variant="link"` "Details" button with `aria-label="Details: {title}"`; or make the title open the dialog.

### CRS-08 · Page is orphaned from navigation and half-finished
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** The nav item was deliberately removed (`3cdbb26c`), yet the route, a page tour ([student.ts:283-300](../../src/features/tour/steps/pages/student.ts)) and the "Wadhwani Foundation and OpenGrad" metadata (page.tsx:6-7) remain; OpenGrad is commented out and a stray `Separator` remains (courses-client.tsx:35).
- **Evidence:** `grep` finds no link to `/dashboard/courses` outside the tour; nav-config history.
- **User impact:** Learners who bookmarked or were told about the page can still reach it, but it isn't discoverable; maintainers can't tell whether it's live.
- **Why this priority:** IA inconsistency.
- **Suggested improvement:** Decide: either restore it (as a sub-section of µJourney or Learning) or remove the route/tour and redirect. If kept, drop the OpenGrad copy and the trailing separator.

### CRS-09 · Entrance animation on the whole page
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All |

- **Current problem:** `animate-in fade-in slide-in-from-bottom-4 duration-500` on the page wrapper (courses-client.tsx:15), cards scale on hover; no reduced-motion handling (DS-02).
- **Evidence:** Source.
- **User impact:** Motion-sensitive users get page-level movement.
- **Why this priority:** Shared issue.
- **Suggested improvement:** Wrap in `motion-safe:`.

## 4. Functional bugs (Category B)

### CRS-B1 · Enrolling in one course puts every card into "Enrolling…"
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Click "Enroll Now" on any course.
- **Expected:** Only that card shows a spinner.
- **Actual:** `isEnrolling` is the single mutation's `isPending` (useWadhwaniCourses.ts:105) passed to every `CourseCard` (CourseSection.tsx:265-271), so all 8 buttons disable and show "Enrolling…". Fix: track `enrollMutation.variables` and compare to the card's id.

### CRS-B2 · Partner tab opened after an `await` may be blocked
- **Status:** Needs further verification · **Priority:** Medium
- **Steps to reproduce:** Click "Enroll Now" in a browser with popup blocking.
- **Expected:** Partner course opens.
- **Actual (expected from code):** `window.open(data.redirect_url, "_blank")` runs in `onSuccess` after token + enroll requests (useWadhwaniCourses.ts:80-84), outside the click gesture; Safari/Firefox commonly block it and there is no fallback link/toast.

### CRS-B3 · Enrollment id matched by course title
- **Status:** Source-verified · **Priority:** Low
- **Actual:** The API id map is keyed by `c.title` and looked up by `sheet.courseName` (useWadhwaniCourses.ts:42, 65); any title difference between the sheet and the API silently falls back to `sheet.courseRootId` or the sheet name.

_Backend observations_ (not investigated, not fixed): `400 company/profile/` for non-company roles (DS-23); Mentor `400 mentor/status/`, `403 mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column grid, ~690px cards; fine apart from CRS-04. |
| Tablet 768×1024 | 2 columns; cards ~1000px tall each with placeholder; 3276px page. |
| Mobile 390×844 | 1 column; 6138px page for 8 courses; overlay close invisible and arrows off-screen (CRS-02). |

![Courses at 390px](assets/courses/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CRS-A1 | Overlay has no dialog semantics / focus management | Browser probe | High | Shared `Dialog` |
| CRS-A2 | Invisible close button; hidden Previous still in tab order | Computed style | High | Visible close; `disabled` |
| CRS-A3 | Backdrop `<button>` has no name | CourseSection.tsx:89-93 | Medium | Remove (Dialog handles outside click) |
| CRS-A4 | All "Read More"/"Enroll Now"/"Submit Proof" buttons share names | CourseCard.tsx | Medium | `aria-label` with course title or `aria-describedby` title |
| CRS-A5 | Course titles are divs, not headings | `CardTitle` | Low | Render as `h3` |
| CRS-A6 | 10px pastel hashtag chips | CourseCard.tsx:155 | Low | DS-04/DS-05 |

## 7. Redesign recommendations

**Why:** The cards spend most of their space on a placeholder and two big buttons while hiding the karma rule and the learner's progress.

**Proposed IA:** How-it-works strip → filter row (provider, duration, status) → compact course list/grid with status → details in a proper dialog.

```text
Desktop
┌ Learning Hub ─────────────────────────────────────────────┐
│ Partner courses that earn karma                            │
│ ① Enroll on Wadhwani → ② Finish → ③ Post certificate on    │
│   Discord (#course-proof) → ④ Karma added   [Connect Discord]│
│ [All ▾] [Not started|In progress|Done]   [Search courses  ] │
│ ┌──────────────────────────┐ ┌──────────────────────────┐ │
│ │ Wadhwani · 4 h · 200 karma│ │ Wadhwani · 6 h · 350 karma│ │
│ │ Effective Speaking and    │ │ Interpersonal Skills      │ │
│ │ Listening Skills          │ │ Dealing with conflicts…   │ │
│ │ ● Not started             │ │ ● In progress             │ │
│ │ [Enroll ↗]  Details       │ │ [Continue ↗] Details      │ │
│ └──────────────────────────┘ └──────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
Mobile: same cards in one column (~220px each); dialog becomes a bottom sheet.
```

**Components:** `PageHeader`, a 4-step `Steps` strip, `Tabs`/segmented filter, `Card` without media, `Badge` for status, shared `Dialog`/`Sheet`.

**Fixes:** CRS-01–CRS-07 and CRS-B1.

## 8. Final page assessment

- **Overall quality:** 2/5 — looks complete, but the modal is inaccessible, the karma workflow is hidden and cards are padded with placeholders.
- **Most important problems:** CRS-01, CRS-02, CRS-03, CRS-B1.
- **Redesign priority:** Medium.
- **Unverified areas:** Enrollment and Submit Proof (external, not clicked), loading/error states, dark mode.
