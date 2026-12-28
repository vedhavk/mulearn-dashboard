# Interest Group Detail

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/interest-groups/[id]` (tested with the "Civil" group) |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/interest-groups/[id]/page.tsx) · [interest-group-detail-client.tsx](../../src/features/interest-groups/components/interest-group-detail-client.tsx) (702 lines) · [ig-sponsor-and-projects.tsx](../../src/features/interest-groups/components/ig-sponsor-and-projects.tsx) · [ig-learning-circles.tsx](../../src/features/learning-circle/components/ig-learning-circles.tsx) |
| Purpose | Everything about one IG: about text, learning circles, prerequisites, careers, blogs, people to follow, mentors, office hours, leads, partners and impact projects. |
| Roles with access | Public (signed-out visitors see it without the circles block, [page.tsx:26-35](../../src/app/(dashboard)/dashboard/interest-groups/[id]/page.tsx)). |
| Roles tested in browser | Learner (desktop, tablet, mobile). |
| Sections inspected | Back button, hero (icon, category, code, name, members, status), About, Learning Circles, Prerequisites, Career Opportunities, Top Blogs, Quick Links / Office hours, help note, Impact projects. |

## 2. Current UI analysis

- **Overall:** Lots of content, but no primary action. The hero states "2 Members · Active" and stops; the About section is a single wall of run-on text (~1,400px on desktop, ~2,500px on mobile) that pushes every other section below the fold.
- **Layout & hierarchy:** Ghost back button → dark hero (`h1` up to `text-6xl`) → 8/4 grid: main column of `h2` sections, sidebar of `h3` cards (Quick Links, help note, Impact projects).
- **Typography & spacing:** Main sections `h2 text-2xl` with icon tiles; sidebar headings `h3 text-lg` except "Impact projects", which is larger and styled differently.
- **Navigation:** "Back to Interest Groups" uses `router.back()`.
- **Component consistency:** Hero stats get `hover:scale-105` although not interactive; status colours borrowed from application statuses (`app-status-*`, `ig-status-cancelled`, lines 110-114).
- **Usability:** The useful "doing" content (office hours, circles, mentors) is buried under the About essay, especially on mobile.

## 3. UI/UX issues (Category A)

### IG-D-01 · No Join / Leave action on the group page
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Learner |

- **Current problem:** The hero shows member count and status only ([interest-group-detail-client.tsx:143-222](../../src/features/interest-groups/components/interest-group-detail-client.tsx)); nothing indicates whether the viewer is a member or lets them join.
- **Evidence:** Desktop and mobile screenshots.
- **User impact:** The natural place to join a community has no way to do it; users must find Profile › Your Interest Groups › pencil.
- **Why this priority:** Primary workflow missing.
- **Suggested improvement:** Primary "Join group" button in the hero (→ "Joined ✓ · Leave" menu when member). Signed-out: "Sign in to join".

![IG detail desktop](assets/interest-groups-detail/student-desktop.png)

### IG-D-02 · About is a wall of flattened text that buries every other section
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Learner |

- **Current problem:** The about content (with its sub-headings "What This Community Offers", "Key Areas of Learning", lists of tools) renders as plain paragraphs with list items run together ("…Structural Engineering & Design Construction Management BIM, CAD & Industry Software Surveying…"). `MarkdownRenderer` (lines 239-242) gets text without Markdown structure. No collapse.
- **Evidence:** About alone is ~1,400px tall on desktop and fills the whole first 2,600px of the mobile screenshot; page height 5,225px at 390px.
- **User impact:** Unreadable; Learning Circles, Prerequisites and office hours are far below.
- **Why this priority:** Readability and information order on the main content.
- **Suggested improvement:** Show the first ~4 lines with "Read more"; ask content owners for Markdown (headings, bullet lists) or render line breaks; move "Key areas" into chips.

![IG detail at 390px: About fills the screen](assets/interest-groups-detail/student-mobile.png)

### IG-D-03 · On mobile, office hours and quick links come after all main sections
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844, 768×1024 · Learner |

- **Current problem:** Sidebar column (`lg:col-span-4`, line 420) follows the main column in the DOM, so on mobile/tablet "Quick Links · Office hours Sat 8:00–9:00pm" appears after About, Circles, Prerequisites, Careers and Blogs.
- **Evidence:** Heading order (automated): About → Learning Circles → Prerequisites → Career Opportunities → Top Blogs → Quick Links → Impact projects. Not visible within the 2,600px mobile screenshot.
- **User impact:** The most actionable information (when to show up) needs ~4 screens of scrolling.
- **Why this priority:** Information organisation on mobile.
- **Suggested improvement:** On mobile place a compact "Next office hour" card directly under the hero.

### IG-D-04 · Hero: failed cover image, decorative blobs, stat chips that react like buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 768×1024 · Learner |

- **Current problem:** The cover image request fails (400 from `/_next/image`) leaving a broken-image glyph in the top-left corner of the hero; two blurred 24rem circles (lines 155-156); member/status chips have `hover:scale-105` (190, 205). "Active · Current Status" adds little.
- **Evidence:** Small broken-image icon at the hero's top-left in desktop and tablet screenshots. The automated "wide" flag for the blur circle is contained by `overflow-hidden` (no page overflow).
- **User impact:** Looks unfinished; hover motion suggests interactivity.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Hide the `Image` on error; remove blob decorations; remove hover scale from static stats; show status only when not "Active".

### IG-D-05 · Back button uses browser history
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · any |

- **Current problem:** `onClick={() => router.back()}` labelled "Back to Interest Groups" (lines 83, 133-141).
- **Evidence:** Source; also noted in shared notes.
- **User impact:** From a shared link or a new tab, "Back to Interest Groups" leaves the app or goes elsewhere.
- **Why this priority:** Broken navigation for deep links.
- **Suggested improvement:** `<Link href="/dashboard/interest-groups">`.

### IG-D-06 · Inconsistent section headings and a help note with no contact
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Sidebar mixes `h3` cards ("Quick Links") with a big `h2` "Impact projects" in a different style; "Need help or have questions? Reach out to the leads or think tank members." (line 690) has no link or names; the empty circles block is a bare sentence with no "Create a circle" action.
- **Evidence:** Desktop screenshot.
- **User impact:** Uneven hierarchy; dead-end help copy.
- **Why this priority:** Cosmetic/copy.
- **Suggested improvement:** One section-card component for all blocks; link the help note to Community Leads (or Discord channel); add "Start a circle in Civil" in the empty circles state for users with a college.

## 4. Functional bugs (Category B)

### IG-D-B1 · Cover image fails to load and leaves a broken-image glyph
- **Status:** Confirmed (1440×900, 768×1024, 390×844 · Learner) · **Priority:** Low
- **Steps to reproduce:** 1. Open the Civil IG detail.
- **Expected:** Cover image, or no image.
- **Actual:** `/_next/image?url=…media-dev.mulearn.org…` returns 400; broken icon visible at the hero corner. Root cause (image domain/optimiser config vs. missing media) not investigated.

_Backend observations_ (not investigated, not fixed): image optimiser 400 for the cover URL; `company/profile/` 400 (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | About ~1,400px; sidebar short and mostly empty beside it. 3,275px tall. |
| Tablet 768×1024 | DS-16; sidebar moves below everything (IG-D-03); 4,563px tall. |
| Mobile 390×844 | Hero compact and fine; About fills ~2,500px; 5,225px tall. |

Screenshots: [desktop](assets/interest-groups-detail/student-desktop.png) · [tablet](assets/interest-groups-detail/student-tablet.png) · [mobile](assets/interest-groups-detail/student-mobile.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| IG-D-A1 | Back button has an `aria-label` identical to its text (harmless) but is a history action | Source 133-141 | Low | Make it a link |
| IG-D-A2 | Heading levels: sidebar uses `h3` without an `h2` parent; "Impact projects" `h2` styled differently | Automated headings | Low | Consistent `h2` per section |
| IG-D-A3 | White text on hero over an image at 30% opacity; contrast depends on image | Source 144-152 | Medium | Solid overlay ≥ 60% |
| IG-D-A4 | Office-hours status pills borrow low-contrast status classes | Source 110-114, DS-05 | Low | Proper status tokens |
| IG-D-A5 | Hover scale on static chips without reduced-motion guard | Source 190, 205 | Low | DS-02 |

## 7. Redesign recommendations

**Why:** The page should answer "Is this for me? → Join → What happens next (office hours, circles, mentors)?". Today it answers only the first, slowly.

```text
Desktop
┌───────────────────────────────────────────────────────────────┐
│ ← Interest Groups                                             │
│ [icon] Civil  CIV · Creative                 [ Join group ]   │
│ 2 members · Office hours Sat 8–9 pm · 0 circles               │
├──────────────────────────────────────────┬────────────────────┤
│ About (4 lines…)  Read more              │ Next office hour   │
│ Key areas: [Structural] [BIM] [GIS] …     │ Sat 8:00 pm [Join] │
│ Learning circles      See all · Start one │ Leads / Mentors    │
│ Prerequisites · Careers · Blogs (tabs)    │ Impact projects    │
└──────────────────────────────────────────┴────────────────────┘
Mobile
┌──────────────────────────┐
│ ← Civil  CIV  [Join]     │
│ 2 members · Sat 8–9 pm   │
│ Next office hour  [Join] │
│ About (4 lines) more ▾   │
│ Circles · Start one      │
│ [Prereq][Careers][Blogs] │
└──────────────────────────┘
```

**Components:** `PageHeader`-style hero without blobs, `Button` Join, `Collapsible` for About, `Badge` chips for key areas, `Tabs` for Prerequisites/Careers/Blogs, one `SectionCard`.
**Fixes:** IG-D-01/02/03/04/06.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — content-rich but action-less and hard to read.
- **Most important problems:** IG-D-01, IG-D-02, IG-D-03.
- **Redesign priority:** Medium.
- **Unverified areas:** Mentors, People to Follow, Community Leads, partners and office-hours session list were not present for this group; signed-out view not captured for detail.
