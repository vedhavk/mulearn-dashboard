# My Profile

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/profile` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/profile/page.tsx) · [profile-client.tsx](../../src/app/(dashboard)/dashboard/profile/profile-client.tsx) · [profile-header.tsx](../../src/features/profile/components/profile-header.tsx) · [profile-stats.tsx](../../src/features/profile/components/profile-stats.tsx) · [profile-tabs.tsx](../../src/features/profile/components/profile-tabs.tsx) · [profile-settings.tsx](../../src/features/profile/components/profile-settings.tsx) · [activity-heatmap.tsx](../../src/features/profile/components/activity-heatmap.tsx) · [connect-banner.tsx](../../src/components/dashboard/connect-banner.tsx) · company branch: `CompanyPublicView` in `features/company-jobs` |
| Purpose | The signed-in user's own profile: identity banner, karma/rank/level/grit stats, tabs (details, karma history, Mu Voyage, achievements, badges, projects), privacy toggles, socials and roles. Company accounts get a company profile instead. |
| Roles with access | Any signed-in user (`"/dashboard/profile": { roles: [] }`, [route-access.ts:53](../../src/lib/auth/route-access.ts)). Sidebar "Profile". |
| Roles tested in browser | Learner, Mentor (unverified), Enabler, Company (unverified) — desktop; Learner + Mentor tablet/mobile; Company tablet. |
| Sections inspected | Banner + actions, stat cards, tabs (Basic Details, Karma History, Mu Voyage opened), Quick actions, Profile settings toggles, Connect with me, Roles, Activity heatmap, Karma distribution, Connect-Discord banner; company variant (completeness bar, quick actions, stats, about, open roles). |

## 2. Current UI analysis

- **Overall:** A rich, illustrated profile that looks finished on desktop, but a brand-new account gets contradictory numbers (rank #3 and grit 100 "On Fire" with 0 karma), a fixed "Complete your setup" bar covers content, and on mobile the main content (tabs) is pushed below all sidebar cards.
- **Layout & hierarchy:** Illustrated banner (h1 = name) → 4 stat cards → 2/3 tabs column + 1/3 sidebar (Quick actions, Profile settings, Connect with me, Roles). On mobile the DOM puts the sidebar *before* the tabs ([profile-client.tsx:305-319](../../src/app/(dashboard)/dashboard/profile/profile-client.tsx)).
- **Typography & spacing:** Stat cards are ~210px tall for one number each; uppercase letter-spaced card labels ("TOTAL KARMA", "QUICK ACTIONS", "KARMA DISTRIBUTION") mix with title-case headings ("Profile Settings", "Activity Overview"). Headings jump h1 → h3 (DS-03).
- **Navigation:** Sidebar "Profile" active. The tab strip is a row of `Button`s with no tab semantics.
- **Component consistency:** Four separate edit affordances (cover pencil, "Edit Profile", IG pencil, socials pencil). Uses its own tab strip rather than the shadcn `Tabs` used elsewhere.
- **Usability:** Privacy toggles are clear in text but unlabeled for assistive tech; "Mu Voyage" is µJourney under a different name.

## 3. UI/UX issues (Category A)

### PROF-01 · Fixed "Complete your setup" bar covers profile content and cannot be dismissed
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Learner, Mentor, Company |

- **Current problem:** `ConnectAccountsBanner` is `fixed inset-x-0 bottom-4 z-50` with no close button, shown on `/dashboard/profile` whenever `exist_in_guild !== true` and `company == null` ([connect-banner.tsx:24-47](../../src/components/dashboard/connect-banner.tsx)). On mobile it is a ~140px card over the bottom of the viewport.
- **Evidence:** In every profile screenshot the bar sits over content: on desktop it covers the "Profile Settings" heading, on tablet/mobile it hides the "Current Level" stat card (only a blurred outline shows through). The unverified Company account also gets it (its `company` field is null until approved), on top of the "About" card. Copy says "Link your accounts to continue" although nothing is blocked.
- **User impact:** Every user without Discord loses ~15% of the mobile viewport on this page permanently; the copy implies a hard block that does not exist; company users are asked to join Discord, which is a learner action.
- **Why this priority:** Content is hidden on mobile for most new users, and the bar cannot be removed.
- **Suggested improvement:** Make it an inline, dismissible `Alert` at the top of the content ("Connect Discord to earn karma for tasks" + "Connect" + "Not now"), remember dismissal, and hide it for Company/Enabler roles. If it stays floating, add `pb-32` to the page so it never covers the last content.

![Profile at 390px: setup bar hides the Current Level card](assets/profile/student-mobile.png)

### PROF-02 · On mobile, the tabs and activity are pushed below every sidebar card
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844, 768×1024 · Learner, Mentor |

- **Current problem:** The sidebar column is first in the DOM and only reordered at `lg` (`lg:order-2`, [profile-client.tsx:307](../../src/app/(dashboard)/dashboard/profile/profile-client.tsx)).
- **Evidence:** At 390px the order is banner → 4 tall stat cards → Quick actions → Profile settings → Connect with me → Roles → *then* tabs at ~1850px; the tab strip itself is cut off at "Mu Voyage" with no scroll cue (DS-01). Page height 2605px.
- **User impact:** The profile's main content (interest groups, karma history, achievements) needs ~3 screens of scrolling; settings toggles are what a visitor of their own profile sees first.
- **Why this priority:** Poor information order on the most-used viewport.
- **Suggested improvement:** Order on mobile: banner → compact 2×2 stats → tabs → sidebar cards. Move privacy toggles into Settings or a collapsed "Profile settings" disclosure.

### PROF-03 · Name (the page h1) truncates to "UX Audi…" on tablet
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 768×1024 · Learner |

- **Current problem:** The `h1` has `truncate` and shares a row with Share/Edit buttons ([profile-header.tsx:273](../../src/features/profile/components/profile-header.tsx)).
- **Evidence:** Tablet screenshot shows "UX Audi…" with the college chip, MUID and "Private" pill stacked under it and overlapping the illustration.
- **User impact:** Users cannot see their own name on tablet; long names are cut on every viewport.
- **Why this priority:** Primary identity text clipped.
- **Suggested improvement:** Allow two lines (`line-clamp-2`), move Share/Edit below the identity block under `md`, and give the text a solid scrim instead of relying on `drop-shadow` over a busy illustration.

![Profile at 768px: name truncated](assets/profile/student-tablet.png)

### PROF-04 · Stats contradict each other for a new account
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Learner, Mentor |

- **Current problem:** Total karma 0, but Global rank **#3** (Learner) and Grit meter **100/100 "On Fire"** "shifts daily with activity" for an account with no activity. Mentor shows rank "#-".
- **Evidence:** Learner and Mentor desktop screenshots; Karma distribution and heatmap are empty at the same time.
- **User impact:** Gamification loses credibility; "#-" looks broken.
- **Why this priority:** Visible, confusing data presentation on the headline row.
- **Suggested improvement:** For 0 karma show rank as "Unranked — earn karma to get a rank"; for no activity show grit as "Not started" instead of a full green ring; never render "#-". Shrink stat cards to ~96px (they are ~210px for one value).

### PROF-05 · Learner gamification shown unchanged to Mentors and Enablers
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor, Enabler |

- **Current problem:** Mentor and Enabler profiles are identical to the Learner one (karma, rank, level, grit, Mu Voyage, "Complete tasks to see your breakdown!"). Mentor-specific info (verification status, sessions, IGs mentored) is absent even though the page fires `mentor/status` and `mentor/overview` (both 400).
- **Evidence:** `mentor-desktop.png`, `enabler-desktop.png`.
- **User impact:** A pending mentor sees nothing about their application; the page asks them to grind karma.
- **Why this priority:** Role-inappropriate content on a core page.
- **Suggested improvement:** Role-aware stat row: Mentor → verification status chip ("Pending review — usually 3 days"), sessions held, IGs; Enabler → campus, students supported. Keep karma as a secondary tab.

![Mentor profile: learner stats, no mentor status](assets/profile/mentor-desktop.png)

### PROF-06 · Four edit entry points and a one-item "Quick actions" card
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Cover pencil (top-right of banner, "Add cover photo"), "Edit Profile", IG pencil, socials pencil; Quick actions contains only "Account Settings", which duplicates sidebar "Settings".
- **Evidence:** Desktop screenshot.
- **User impact:** Unclear which pencil edits what; a whole card for one link.
- **Why this priority:** Cosmetic clutter.
- **Suggested improvement:** Keep "Edit Profile" as the single primary edit; label the cover control "Change cover"; drop the Quick actions card for learners (or fill it with real actions: "Share profile", "Download résumé").

### PROF-07 · Heatmap month labels overlap ("Dejan")
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 768×1024, 390×844 · Learner |

- **Current problem:** Month labels are absolutely positioned by week index ([activity-heatmap.tsx:94-98](../../src/features/profile/components/activity-heatmap.tsx)); when the window starts late in a month, "Dec" and "Jan" collide. The last label is clipped ("No").
- **Evidence:** All profile screenshots show "Dejan" and "No".
- **User impact:** Looks broken.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Skip a label when it is < 3 weeks from the previous one; clip-safe right padding.

### PROF-08 · Same feature, three names: µJourney / MuJourney / "Mu Voyage", and "lvl1 [0/1230]"
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Learner |

- **Current problem:** Sidebar "µJourney", tab title "MuJourney", profile tab "Mu Voyage"; inside the tab levels read "lvl1 [0/1230]" in brackets.
- **Evidence:** [Mu Voyage tab](assets/profile/student-desktop-mu-voyage-tab.png).
- **User impact:** Users can't tell these are the same progression.
- **Why this priority:** Copy inconsistency.
- **Suggested improvement:** Use "µJourney" everywhere; level rows "Level 1 · 0 / 1,230 karma".

![Mu Voyage tab](assets/profile/student-desktop-mu-voyage-tab.png)

### PROF-09 · Company profile: broken logo, "Post a Job" locked four times with no reason
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024 · Company (unverified) |

- **Current problem:** The logo tile shows the image's alt text ("UX Audit T…") instead of a fallback monogram. "Post a Job" appears in the banner, in Quick actions, as "Post New" and as the empty-state CTA, all with a lock icon and no explanation; the only hint is an orange line "Registrations are typically reviewed within 3 business days" under the completeness bar. "Est. 10" is ambiguous.
- **Evidence:** `company-desktop.png`.
- **User impact:** An unverified company does not learn *why* everything is locked or what to do next.
- **Why this priority:** Locked state poorly communicated on the company's home screen.
- **Suggested improvement:** One status `Alert` at top: "Your company is under review (usually 3 business days). You can complete your profile meanwhile; posting jobs unlocks after approval." Show "Post a Job" once (disabled, with tooltip). Fallback to initials when the logo fails (`onError`). Label "Est. 2010" / "Founded".

![Company profile: broken logo, repeated locked actions](assets/profile/company-desktop.png)

## 4. Functional bugs (Category B)

### PROF-B1 · Company logo renders as broken image alt text
- **Status:** Confirmed (1440×900 · Company) · **Priority:** Medium
- **Steps to reproduce:** 1. Sign in as the Company test account. 2. Open `/dashboard/profile`.
- **Expected:** Logo or initials fallback.
- **Actual:** Broken image showing wrapped alt text "UX Audit T…" in the white tile.

### PROF-B2 · Setup bar shown to company accounts awaiting approval
- **Status:** Source-verified + Confirmed (1440×900 · Company) · **Priority:** Low
- **Steps to reproduce:** 1. Company account whose registration is pending. 2. Open the profile.
- **Expected:** No Discord prompt for companies ([connect-banner.tsx:31-32](../../src/components/dashboard/connect-banner.tsx) intends this).
- **Actual:** `user.data.company` is null while pending, so the bar shows.

_Backend observations_ (not investigated, not fixed): `GET /api/v1/dashboard/company/profile/` 400 for Learner/Mentor/Enabler (DS-23); Mentor also `mentor/status/` 400, `mentor/tasks/ig-dropdown/` 403, `mentor/overview/` 400; Company `company/jobs/?page=1&per_page=50` 400.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Works; setup bar overlaps "Profile Settings" (PROF-01); heatmap labels collide (PROF-07). |
| Tablet 768×1024 | DS-16 sidebar takes 240px; h1 truncated "UX Audi…" (PROF-03); stats become 2×2; tabs strip cut at "Achievements"; setup bar covers "Current Level". |
| Mobile 390×844 | 2605px tall; sidebar cards before tabs (PROF-02); Share/Edit become unlabeled icons (A11Y below); setup bar covers a stat card; tab strip scrolls with hidden scrollbar (DS-01). |

Screenshots: [desktop](assets/profile/student-desktop.png) · [tablet](assets/profile/student-tablet.png) · [mobile](assets/profile/student-mobile.png) · [mentor mobile](assets/profile/mentor-mobile.png) · [company tablet](assets/profile/company-tablet.png).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| PROF-A1 | The three privacy `Switch`es (Public Profile, Open to Work, Open to Gigs) have no accessible name | Browser: 3 × `button[role=switch]` with no aria-label/labelledby (all roles, all viewports); [profile-settings.tsx:84-88](../../src/features/profile/components/profile-settings.tsx) | High | `aria-labelledby` pointing at the setting title id, `aria-describedby` at its description |
| PROF-A2 | Mobile Share / Edit Profile buttons are icon-only with no name | Browser 390px: 2 extra unnamed buttons; label text is `hidden sm:inline` ([profile-header.tsx:328-341](../../src/features/profile/components/profile-header.tsx)) | High | Add `aria-label="Share profile"` / `"Edit profile"` (or `sr-only` text) |
| PROF-A3 | Tab strip is plain buttons: no `role=tablist/tab`, no `aria-selected`, no arrow keys | Browser: 0 `role=tab`; [profile-tabs.tsx:39-56](../../src/features/profile/components/profile-tabs.tsx) | Medium | Use shadcn `Tabs` |
| PROF-A4 | Switches are 36×20px | Automated `small` list | Medium | 44px hit area wrapper (DS-09) |
| PROF-A5 | White name/MUID over a bright illustration relies on drop-shadow | Screenshots | Medium | Dark gradient scrim behind identity block |
| PROF-A6 | Heading order h1 → h3, card labels uppercase | Automated headings | Low | DS-03 |
| PROF-A7 | Grit "On Fire" chip green text on green tint | Screenshot | Low | DS-05 |

## 7. Redesign recommendations

Not a full redesign; restructure the order and make it role-aware.

```text
Desktop                                         Mobile
┌──────────────────────────────────────────┐    ┌───────────────────────┐
│ Banner: avatar · Name (h1, 2 lines)      │    │ Banner (name 2 lines) │
│ MUID · college · [Edit profile] [Share]  │    │ [Edit] [Share]        │
├──────────────────────────────────────────┤    ├───────────────────────┤
│ (dismissible) Connect Discord to earn…   │    │ Connect Discord (x)   │
├────────┬────────┬────────┬───────────────┤    ├──────────┬────────────┤
│Karma 0 │Unranked│Level 1 │Grit: not yet  │    │Karma 0   │Unranked    │
├────────┴────────┴────────┴───┬───────────┤    │Level 1   │Grit –      │
│ Tabs: Overview | Karma |     │ Visibility│    ├──────────┴────────────┤
│ µJourney | Achievements | …  │ (3 toggles│    │ Tabs (scroll w/ fade) │
│ ─ IGs · activity · breakdown │ Socials   │    │ Tab content           │
│                              │ Roles     │    │ Visibility ▸ (collap.)│
└──────────────────────────────┴───────────┘    │ Socials · Roles       │
                                                └───────────────────────┘
```

Role variants: Mentor stat row → "Verification: Pending", Sessions, IGs mentored; Company keeps its own layout but with one review-status alert (PROF-09).

## 8. Final page assessment

- **Overall quality:** 3/5 — polished visuals, but contradictory stats, a permanent overlay and poor mobile ordering.
- **Most important problems:** PROF-01, PROF-A1, PROF-A2, PROF-02, PROF-05, PROF-09.
- **Redesign priority:** Medium.
- **Unverified areas:** Edit Profile / IG / socials dialogs and toggling privacy were not exercised (they save data). Achievements, Badges and Projects tabs were not opened. Populated karma data could not be seen (test accounts have 0 karma).
