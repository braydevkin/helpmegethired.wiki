# Design: Profile

Review the Profile built from the Resume.

The visual definition of FR-04 as the Candidate sees it: the Profile page shown when the Ingestion finishes and reached again from the journey. It records the design the way it was made, so a contributor can implement, review, and test the page from this page alone. The Profile page task (#70) builds against it; the upload step that leads here is [Design: Resume Upload](Design-Resume-Upload). The Profile parts named here (Basic Profile, Experience, Education, Project, Skill, Language, Certification) are the glossary terms in [CONTEXT.md](https://github.com/braydevkin/helpmegethired/blob/develop/CONTEXT.md).

## Sources

| Source | Where | Role |
| --- | --- | --- |
| Published design | https://claude.ai/code/artifact/39094efd-4961-432d-84b8-f24eca08e326 | The design as reviewed: one screen with sample data for a fictional Candidate. The editable project stays with the maintainer; only published artifacts are linked here. |
| System design | `design/resume/system-design.png` on [Design: Resume Upload](Design-Resume-Upload) | The flow that produces this page and the Profile data it lists. |
| This page and `design/resume/` | GitHub Wiki | The definition the code is held to. |

When the design changes in the tool, the change is announced on the issue that drives it (#68), this page changes with it, and the tasks that depend on the changed part are updated. The screenshots were rendered from the published design with Playwright at 1440 x 1000 (desktop) and 390 x 844 (mobile), device scale 1.

## What the design decides

- **The Profile is reviewed, not typed.** The page shows what the Ingestion extracted and asks the Candidate to confirm it. Every value on screen comes from a Profile part or from the Account.
- **What needs a second look is called out.** A notice at the top of the main column counts the fields extracted with low confidence and names them, and the affected entries say so in place.
- **Two actions at the top.** `Re-upload PDF` goes back to the upload step; `Confirm profile` accepts the Profile and moves the journey on.
- **A sidebar of facts, a main column of history.** Completeness, contact, languages, and certifications on the left; stats, the review notice, experience, projects, and skills on the right.

## Flow

```
Upload step ── Review my profile ──▶ /journey/profile ── Confirm profile ──▶ next journey step (LinkedIn URL, FR-03)
                                            │
                                            └── Re-upload PDF ──▶ upload step (a new Ingestion replaces the previous resume's rows)
```

## Screen

![Profile page](design/resume/05-profile.png)

Copy is quoted verbatim. Sample values are the fictional Candidate of the mock and are not part of the definition.

### Header and title block

| Element | Value |
| --- | --- |
| Header right | `Extracted from {file name}` (the Uploaded Resume's file name) and the initials avatar |
| Eyebrow | `YOUR PROFILE` |
| Title | `{name} {last name}` from the Account Information |
| Headline | `{headline} · {years} years of experience`; headline from the Basic Profile, years derived from the Experiences |
| Secondary button | `Re-upload PDF` → the upload step |
| Primary button | `Confirm profile` → confirms the Profile and completes the step (see open point 3) |

### Sidebar (left column, 300px)

| Card | Content |
| --- | --- |
| `COMPLETENESS` | Percentage at 20px/800 in `brand`, an 8px bar, and the hint `Add your address and a summary line to reach 100% and unlock better role matching.` The rule is open point 4. |
| `CONTACT` | Rows `E-mail`, `Phone`, `GitHub`, `LinkedIn`, `Address`, each a 12.5px label over a 14.5px value; links in `brand`; a missing optional value reads `Not found in your PDF` in warning text. `Edit contact` button below (see open point 5). |
| `LANGUAGES` | One row per Language: name 14.5px/700 on the left, level 13px/600 `text-secondary` on the right (`Native`, `Fluent (C1)`, `Conversational`). |
| `CERTIFICATIONS` | One entry per Certification: name 14.5px/700, then `{issuer} · {year}` 13px/600 `text-secondary`. |

Where the contact values come from is decided by the pipeline: e-mail, phone, and address are Account Information; GitHub and LinkedIn are the Basic Profile's URLs. The parser never writes name, e-mail, or phone into the Profile.

### Main column

| Block | Content |
| --- | --- |
| Stat tiles | Four tiles, `auto-fit` at 150px: `{n}` 28px/800 in `brand-deep` over a 13px/700 label: `Years of experience` (derived), `Roles` (Experiences count), `Skills` (Skills count), `Projects` (Projects count). |
| Review notice | Tinted yellow card with a 22px `!` mark: `{n} fields need your eyes` and a detail line naming them, in the mock `Your address was not found, and the dates on “Freelance Developer” look ambiguous. Everything else was extracted with high confidence.` Shown only when at least one field was recognized with low confidence (see open point 6). |
| `About you` | Not in the mock; added by #178 (see open point 5). A `profile-section` card with the `Summary` label over its value, `Not found in your PDF` when there is none, and `Corrected by you` on the right once the Candidate has corrected it. `Correct this` opens the headline, summary, LinkedIn and GitHub fields in place; the headline and the two addresses stay read in the header and the sidebar. |
| `Experience` | Heading with `{n} roles · {first year} — present` on the right. One timeline entry per Experience: a 10px `brand` dot with a 2px `card-border` line below it; position 16.5px/800 with the period on the right (`2022 — present`); company 14.5px/600 in `brand`; the description 14.5px/1.55; then one chip per skill. The mock's fourth entry ends with `Dates need confirming — the PDF lists only years.`, which is how a low confidence period reads in place. While the Profile is not confirmed, each entry ends with `Correct this role` and `Remove`, and the card ends with `Add a role`; a corrected entry carries a `Corrected by you` badge (#178). |
| `Projects` | Grid `auto-fit` at 240px of cards with a 14px radius and `project-bg`: name 15.5px/800, description 13.5px/1.5, then `{stack}` 12.5px/700 joined with ` · `. |
| `Skills` | Heading with `{n} extracted` on the right. Groups with an uppercase 12.5px/800 name (`LANGUAGES & RUNTIMES`, `FRAMEWORKS & DATA`, `INFRASTRUCTURE`) and a chip per Skill. Groups come from the technology dictionary's categories (see open point 7). |
| Education | Not in the mock. See open point 1. |

### Mobile

The mock has no responsive rules. At 390px the two-column grid keeps its 300px sidebar and overflows. The proposed default (open point 8) stacks the columns:

![Profile page on mobile](design/resume/05-profile-mobile.png)

## Layout

- Page: `min-height: 100vh; background: page`, header as on the upload step with `Extracted from {file}` in place of the step label.
- Main: `padding: 36px 24px 72px`; the content column is `max-width: 1060px` with `riseIn` at 360ms.
- Title block: `flex-wrap: wrap; align-items: flex-end; justify-content: space-between; gap: 18px`, 26px below; the buttons sit in a 10px gap.
- Grid: `minmax(0, 300px) minmax(0, 1fr)`, gap 18px, `align-items: start`; sidebar cards 16px apart, main blocks 18px apart.
- Cards: white, 1px `card-border`, radius 18px, `padding: 22px 24px` (sidebar) or `24px` (main); stat tiles radius 16px, `padding: 18px 20px`; project cards radius 14px, `padding: 18px`.
- Timeline entry: grid `12px minmax(0, 1fr)`, gap 16px, entries 22px apart.

## Tokens

The Account tokens and the upload step tokens ([Design: Resume Upload](Design-Resume-Upload)) apply. This screen adds:

### Colour

| Token | Value | Used for |
| --- | --- | --- |
| `text-label` | `#33473C` | Headline, descriptions (already in the Account tokens) |
| `chip-bg` | `#F0F6F2` | Skill chips |
| `chip-border` | `#DDE9E2` | Skill chips |
| `chip-text` | `#2C4438` | Skill chips |
| `project-bg` | `#FCFDFC` | Project cards |
| `warning-bg` | `#FFF8E6` | Review notice |
| `warning-border` | `#F0DFB0` | Review notice |
| `warning` | `#9C6B08` | Review notice mark |
| `warning-title` | `#4A3306` | Review notice title |
| `warning-text` | `#6B4A08` | Review notice detail |
| `warning-value` | `#8A5A05` | `Not found in your PDF` |

### Type

| Role | Size | Line height | Weight | Letter spacing |
| --- | --- | --- | --- | --- |
| Title | 38px | 1.06 | 800 | -0.035em |
| Stat value | 28px | 1 | 800 | -0.04em |
| Completeness value | 20px | 1 | 800 | -0.03em |
| Section heading (`Experience`, `Projects`, `Skills`) | 19px | 1 | 800 | -0.02em |
| Headline | 17px | 1 | 600 | 0 |
| Position | 16.5px | 1 | 800 | -0.015em |
| Project name | 15.5px | 1 | 800 | -0.015em |
| Contact value, language name, certification name, company, description, review title | 14.5px | 1.35 to 1.55 | 600 / 700 / 800 | 0 |
| Header buttons | 14.5px | 1 | 700 | 0 |
| Edit contact button | 14px | 1 | 700 | 0 |
| Project description, completeness hint, review detail | 13.5px | 1.5 | 400 | 0 |
| Period, level, certification meta, section meta, stat label, skill chip | 13px | 1 | 600 / 700 | 0 |
| Card labels, group names, contact labels, experience chips, project stack | 12.5px | 1 | 700 / 800 | 0.1em uppercase (labels), 0.08em (groups) |

### Controls and spacing

| Element | Value |
| --- | --- |
| Primary button (header) | height 46px, `padding 0 22px`, radius 11px, `brand`, white 14.5px/700, hover `brand-hover`, active `scale(0.99)` |
| Secondary button (header) | height 46px, `padding 0 20px`, radius 11px, white, 1.5px `border`, hover border `brand` and `surface-tint` |
| Edit contact | full width, height 42px, radius 11px, secondary style, 20px above |
| Completeness bar | height 8px, radius 999px, `bar-track`, fill `brand`, margins 14px above and below |
| Skill chip | `padding 7px 12px` (6px 11px inside an experience), radius 999px, `chip-bg`, 1px `chip-border`, `chip-text`, gap 8px |
| Review notice | `padding 18px 20px`, radius 16px, gap 12px, `!` mark 22px |
| Timeline dot | 10px `brand`, line 2px `card-border` from 6px below the dot |
| Eyebrow to title | 10px; title to headline 8px; heading to first entry 20px; sidebar rows 14px apart, language rows 12px |

## Components

Atomic design (ADR-0015). Reuses the Account and upload step atoms. A component that turns out to belong to another stage moves there, and this table moves with it.

| Stage | Components |
| --- | --- |
| Atoms | Chip (skill), stat tile, card label, warning notice, timeline marker, small primary and secondary buttons (46px and 42px variants), text area (#178) |
| Molecules | Completeness card, contact row (label over value, missing state), language row, certification entry, experience entry (marker, position, period, company, description, chips), project card, skill group (name and chips), review notice (mark, title, detail), profile heading (eyebrow, name, headline, actions) |
| Organisms | Profile sidebar (completeness, contact, languages, certifications), stats row, experience timeline, education list (open point 1), projects grid, skills groups, Basic Profile card (`About you` and its correction form, #178) |
| Templates | Site template with a two-column 1060px content grid that stacks below 900px |
| Pages | `/journey/profile` (#70) |

As built by #70, three of those names cover more than one place on the screen:

| Named above | Built as | Why |
| --- | --- | --- |
| Experience entry, education list entry | One `timeline-entry` molecule (marker, title, period, subtitle, and whatever the section adds below) | Both are the same timeline shape; the section, not the entry, decides what hangs under it |
| The heading of `Experience`, `Projects`, and `Skills` | One `profile-section` molecule (card, heading, and the count on the right) | The three main-column cards differ only in what they list |
| The two header buttons | A `profile-actions` molecule | `Confirm profile` posts and needs the pending, failed, and confirmed states beside `Re-upload PDF` |

The 42px secondary button is not built: it exists only for `Edit contact`, which open point 5 hides.

The corrections of #178 compose those stages in the page, `/journey/profile`: the Experience correction form and the timeline with its controls, and the one editing state the step shares, so that a single correction is open at a time and `Confirm profile` waits for it.

## Mapping to the product and the stack

| Design | Implementation |
| --- | --- |
| Whole page | `GET /profile` answering `ProfileSchema` from `packages/shared`: Basic Profile, Experiences, Education, Projects, Skills, Languages, Certifications, the source Uploaded Resume, and the review flags |
| Name, e-mail, phone, address | `GET /auth/account`, the Account Information |
| GitHub, LinkedIn | Basic Profile URLs |
| Years of experience, `{first year} — present` | Derived on read from the Experiences with the overlap merge; never stored |
| Review notice, `Dates need confirming` | The confidence recorded on each Segment's recognized output; cleared by `Confirm profile` |
| `Confirm profile` | `POST /profile/confirm`: clears the review flags and completes the journey step (open point 3) |
| `Correct this`, `Correct this role`, `Add a role`, `Remove` | `PUT /profile/parts/basic-profile`, `PUT`, `POST` and `DELETE` on `/profile/parts/experiences`, each validated by the part's schema in `packages/shared` before it is sent (#177, #178) |
| `Re-upload PDF` | The upload step; the next Ingestion replaces the rows of the previous resume Ingestion and never touches rows from another source |
| Skill groups | The category of each entry in the technology dictionary of the parser |
| Vocabulary | The person is a Candidate; the page shows the Profile (Basic Profile, Experiences, Education, Projects, Skills, Languages, Certifications) plus the Account Information; "extracted" means recognized by the Ingestion |

## Open points

Each has a proposed default. The task that resolves it either confirms the default or records the alternative here.

| # | Point | Proposed default | Resolved in |
| --- | --- | --- | --- |
| 1 | Education is a Profile part but the mock has no Education section. | An `Education` card in the main column between `Experience` and `Projects`, in the timeline style: degree as the title, institution in `brand`, period on the right. A fifth stat tile is not added. | #70: default confirmed — the `Education` card sits between `Experience` and `Projects` in the timeline style, the degree and the field of study joined with ` · ` as the title, the institution below it in `brand`, the period on the right; no fifth stat tile |
| 2 | `Not found in your PDF` under `Address`. The address is optional Account Information typed at sign up, not read from the PDF. | `Not given yet` for a missing address; `Not found in your PDF` stays for GitHub and LinkedIn. | #70: default confirmed — `Not given yet` covers every missing piece of Account Information, so a missing phone reads it too; `Not found in your PDF` stays for GitHub and LinkedIn |
| 3 | What `Confirm profile` does. | `POST /profile/confirm` clears the review flags, records the confirmation time on the Profile, and marks the journey step complete so the LinkedIn step opens. Confirming again is a no-op. | #70: default confirmed — `POST /profile/confirm` records the confirmation and clears the flags. A confirmed Profile shows `Profile confirmed · the LinkedIn step is next` where the button was and keeps `Re-upload PDF`; `/journey` renders the review until the LinkedIn step (FR-03) lands with its own task |
| 4 | The completeness rule. | One point each, over eight: headline, summary, LinkedIn URL, GitHub URL, at least one Experience, at least one Education, at least three Skills, at least one Language. The hint names the missing ones, the two first in the mock's wording. | #70: default confirmed — the eight points, rounded to a whole percentage; a Profile with all of them reads `Nothing is missing — your Profile has everything the analysis looks for.` |
| 5 | `Edit contact` and in-place editing. No requirement covers editing in this milestone. | Hide `Edit contact` until the Account information edit task exists; Experiences, Projects, and Skills are read-only on this page. | #70: default confirmed — `Edit contact` is not rendered, and Experiences, Education, Projects and Skills are read-only. #178: the Profile half is resolved — the Basic Profile and the Experiences are corrected in place until the Profile is confirmed, through the `About you` card and the timeline's own controls; one correction is open at a time and `Confirm profile` waits for it; a confirmed Profile says `Your Profile takes no more corrections: the analysis reads it as you confirmed it.` beside `Profile confirmed`. `Edit contact` stays hidden, and Education, Projects, Skills, Languages and Certifications follow in #179 |
| 6 | The review notice wording is a hand-written sentence in the mock. | `{n} fields need your eyes` (`1 field needs your eyes`), then one clause per flagged field joined with commas: `the dates on “{position}” look ambiguous`, `the company on “{position}” could not be split from the title`, `the degree on “{institution}” is unclear`; ending with `Everything else was extracted with high confidence.` | #70: default confirmed, with two clauses the Segments can also raise: `your {field} needs a second look` for a Basic Profile field, and `the {field} in your PDF is not the one on your account` for a header the Account disagrees with. In place, the flagged entry ends with `Dates need confirming — the PDF lists only years.` in `warning-value` |
| 7 | Skill group names. | From the technology dictionary categories: `Languages & runtimes`, `Frameworks & data`, `Infrastructure`, `Other`; empty groups are not rendered. | Parser dictionary task: the four categories; #70: default confirmed — the groups keep the dictionary's own order and an empty one is not rendered |
| 8 | No mobile layout. | Below 900px the grid becomes one column, the sidebar cards first, the header buttons wrap under the headline, and the main padding drops to 20px. | #70: default confirmed |
| 9 | The header says `Extracted from {file}` even after a confirm. | Keep it: it names the Uploaded Resume the Profile came from, which is what a re-upload replaces. | #70: default confirmed |
