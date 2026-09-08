# Design: Resume Upload

Upload a Resume PDF and watch the Profile being built.

The visual definition of FR-02 and of the visible side of FR-04 (TC-03, TC-04). It records the design the way it was made, so a contributor can implement, review, and test the upload step from this page alone. The upload page task (#69) builds against it; the Profile page it leads to is [Design: Profile](Design-Profile). The pipeline behind the page is specified in the repository, in `docs/architecture.md` under "Resume upload and extraction", and the glossary terms used here (Uploaded Resume, Ingestion, Segment, Step, Progress, Profile) are in [CONTEXT.md](https://github.com/braydevkin/helpmegethired/blob/develop/CONTEXT.md).

## Sources

| Source | Where | Role |
| --- | --- | --- |
| Published design | https://claude.ai/code/artifact/b4d85247-29ac-4b34-90ab-8cb97726b8f6 | The design as reviewed: one screen with the idle, rejected, processing, and done states. The editable project stays with the maintainer; only published artifacts are linked here. |
| System design | `design/resume/system-design.png` | The upload flow, the services it crosses, and the Profile data, drawn by the maintainer. |
| This page and `design/resume/` | GitHub Wiki | The definition the code is held to. |

When the design changes in the tool, the change is announced on the issue that drives it (#68), this page changes with it, and the tasks that depend on the changed part are updated. The screenshots were rendered from the published design with Playwright at 1440 x 900 (desktop) and 390 x 844 (mobile), device scale 1, by loading the design, selecting a 1.8 MB file named `ana-ferreira-resume.pdf`, and capturing the states as the mock's simulated pipeline advanced.

## What the design decides

- **One page, three states.** Idle with a drop zone; processing with a file card, a pipeline list, and a Profile data checklist; done with `Review my profile`. A rejected file shows an inline error on the idle state.
- **The Candidate sees the pipeline.** The five stages name what the platform does with the file, and the checklist ticks each Profile part as it is found. This is the visible form of TC-04: the percentage and the ticks come from the backend, never from a timer.
- **Nothing depends on the browser.** The copy says `Keep this tab open`, but the definition below makes the page resume from the server after a reload or on another device.
- **The Profile page is the exit.** `Review my profile` goes to [Design: Profile](Design-Profile); `Upload a different PDF` starts over.

## System design

![System design: the upload flow from the browser through the API, Redis, the worker, RustFS, and PostgreSQL, with the Profile data](design/resume/system-design.png)

The walkthrough below reads the diagram box by box.

The maintainer's system design fixes the flow behind the screen. Read left to right:

| Box | What it is | Where it lands |
| --- | --- | --- |
| User is logged, First access (YES) → Upload PDF | A signed-in Candidate with no Profile lands on the upload step. | The journey opens on this page until a Profile exists (#69) |
| First access (NO) → Dashboard → User Edit Resume → Update Resume → Upload PDF | A Candidate with a Profile re-uploads from the Profile page; the new Ingestion replaces what the previous resume Ingestion wrote. | `Re-upload PDF` on [Design: Profile](Design-Profile) (#70), replace by source Ingestion |
| Create a presigned URL (`POST /uploads`), validate type, size and format | The API records the Uploaded Resume and answers a presigned URL; the browser sends the bytes to object storage directly. | `POST /resumes` and the browser `PUT` (#69, Uploaded Resume task) |
| API Nest → Redis (BullMQ) → Worker (BL deterministic) | The API queues a job; a separate worker reads the PDF and applies the rule-based parser. No LLM in this phase. | The worker service and the two queues (queue and extraction tasks) |
| Store job status → Postgres | The Uploaded Resume status and the Ingestion Progress are rows the page polls. | `GET /resumes/:id` (#69) |
| Get PDF to apply BL → RustFS (Object Store) | The worker streams the PDF from the bucket, extracts the text, and deletes the file. | Extraction task |
| Store in profile entity → Postgres | Each Segment saves one Profile part. | Profile entities task |
| Return complete status | The page reaches `done` and offers the Profile page. | #69 |
| Profile Data panel | First name, last name, e-mail, phone, GitHub, LinkedIn, years of experience, Experiences (company, skills, position), Projects, Certifications, Languages. | See open point 4: identity fields stay on the Account, the rest are Profile parts, plus Education |

## Flow

```
/journey (step 1: résumé)
┌──────────────────┐ pick file  ┌──────────────────┐ PUT ok + complete ┌──────────────────┐ Ingestion done ┌──────────────────┐
│ Idle             │ ─────────▶ │ Processing 0–25% │ ────────────────▶ │ Processing 25–99%│ ─────────────▶ │ Done 100%        │ ──▶ Profile page
│ drop zone, tips  │            │ uploading        │                   │ queued, reading, │                │ Review my profile│
└──────────────────┘            └──────────────────┘                   │ building         │                └──────────────────┘
        ▲ rejected file (inline error)      │ PUT failed                └──────────────────┘                        │
        │                                   ▼                                    │ error code                       │ Upload a different PDF
        └───────────────────────────── Idle + retry ◀────────────────── Failed (error copy) ◀───────────────────────┘
```

The page never trusts itself about where the file is. After the `PUT`, the server action confirms with the API, and from then on every state on screen is what `GET /resumes/:id` answers.

## Screens

Copy is quoted verbatim. Implementation and end-to-end tests use these strings. The header on every state shows the logo mark, `Help me get hired`, `Step 1 · Your résumé`, and the Candidate's initials in a 30px tinted circle.

### 1. Idle

![Upload, idle](design/resume/01-upload-idle.png)

| Element | Value |
| --- | --- |
| Eyebrow | `FIRST THINGS FIRST` |
| Title | `Upload your résumé` |
| Lead | `We read it once and build your profile automatically — name, contacts, experience, skills, projects and languages. You can edit everything afterwards.` (see open point 4) |
| Drop zone | 2px dashed border, 18px radius, 52px 32px padding; a 60px tinted square with `↑`; `Drop your PDF here, or browse files`; `PDF only · up to 10 MB · one file` (see open point 1) |
| Input | `type="file"`, `accept="application/pdf"`, visually hidden, the whole zone is its label; hover turns the border `brand` and the background `surface-tint` |
| Tip cards | Three cards: `Text-based PDFs work best` / `Scans and screenshots lose data we can't recover.`; `Keep your links in` / `GitHub and LinkedIn URLs let us enrich your profile.`; `Private by default` / `Stored encrypted; nothing is shared without you.` (see open point 3) |
| Footer line | `No résumé handy? Fill your profile by hand instead` (see open point 5) |

Drag and drop is implied by the copy; the mock only wires the file input. The implementation accepts a drop on the zone with the same rules.

### 2. Rejected file

![Upload, file rejected](design/resume/02-upload-error.png)

Checked in the browser before anything is sent. The error is a tinted red row under the drop zone with a 20px `!` mark.

| Case | Message |
| --- | --- |
| Not a PDF (type is not `application/pdf` and the name does not end in `.pdf`) | `That file is not a PDF. Export your résumé as PDF and try again.` |
| Over the limit | `That PDF is over {max} MB. Compress it or remove heavy images.` |

The server repeats both checks in `POST /resumes`, and the worker checks the bytes themselves (magic bytes, page count, encryption) because the browser cannot.

### 3. Processing

![Upload, processing](design/resume/03-upload-processing.png)

| Element | Value |
| --- | --- |
| Eyebrow | `WORKING ON IT` |
| Title | `Reading your résumé` |
| Lead | `Keep this tab open. We upload the file, queue it for processing and fill your profile as the data comes back.` |
| File card | 44 x 52 `PDF` mark on a tinted red square, the file name (ellipsis on overflow), `{size} · uploading` then `{size} · processing`, the percentage at 22px/800 in `brand`, an 8px progress bar |
| Pipeline card | `PIPELINE`, five stages, each a 22px dot with `✓` (done, filled), `•` (active, outlined) or empty (waiting), a title, and a detail line: the stage's own text while active, `Done` after, `Waiting` before |
| Profile data card | `PROFILE DATA`, `{found} of {total}` in `brand`, one row per part with a 16px dot, the label, and the value once found; rows not yet found sit at 40% opacity |
| Actions | `Cancel upload` (see open point 6), footnote `Usually takes under a minute.` |

The five stages and what drives them:

| Stage | Detail while active | Driven by |
| --- | --- | --- |
| `Uploading to secure storage` | `Direct, presigned transfer to object storage.` | The browser `PUT`, byte progress |
| `Queued for processing` | `Job registered and picked up by a worker.` | Uploaded Resume status `uploaded` |
| `Reading your résumé` | `Parsing sections, dates and contact details.` | Uploaded Resume status `processing`, no Ingestion yet |
| `Building your profile` | `Mapping experience, skills and languages.` | The Ingestion exists and its Progress is below 100 |
| `Profile saved` | `Everything stored and ready to review.` | Uploaded Resume status `done` |

The single percentage composes both records (see open point 8): the byte progress fills 0 to 25, `uploaded` is 25, `processing` before the Ingestion exists is 30, and the Ingestion Progress maps linearly onto 30 to 100.

The Profile data rows, in the mock's order: `First name`, `Last name`, `E-mail`, `Phone`, `GitHub profile`, `LinkedIn profile`, `Years of experience`, `Experience` (`4 roles`), `Skills` (`18 found`), `Projects` (`3 found`), `Certifications` (`2 found`), `Languages` (`PT, EN, ES`). Open point 4 replaces the first four with the parts the Ingestion actually writes.

### 4. Done

![Upload, done](design/resume/04-upload-done.png)

| Element | Value |
| --- | --- |
| Eyebrow | `ALL SET` |
| Title | `Your profile is ready` |
| Lead | `We pulled everything below out of your PDF. Check it over — anything we got wrong is one click from being fixed.` |
| File card | `{size} · processed`, `100%`, bar full |
| Pipeline and Profile data | Every stage `Done`, every row found, `12 of 12` |
| Primary button | `Review my profile` → the Profile page |
| Secondary button | `Upload a different PDF` → idle (see the Profile page for what a second upload does) |
| Footnote | `Original PDF kept in your account.` (see open point 2) |

### 5. Failed

The mock has no failed state. The worker can refuse a file after the upload succeeded, so the page needs one. Proposed default (open point 7): the processing layout with the file card at the percentage reached, the active stage marked with a red `!` dot, the title `We couldn't read that PDF`, the eyebrow `SOMETHING WENT WRONG`, a lead per error code, and the single action `Upload a different PDF`.

| Error code from `GET /resumes/:id` | Lead |
| --- | --- |
| `scanned_pdf` | `This PDF is a scan or an image. We need a text-based PDF: export it again from your editor and try once more.` |
| `encrypted_pdf` | `This PDF is password-protected. Remove the password and upload it again.` |
| `corrupt_pdf` | `This file is damaged and cannot be opened. Export it again and try once more.` |
| `too_large` | `That PDF is over 5 MB. Compress it or remove heavy images.` |
| `too_many_pages` | `This PDF has more than 20 pages. A résumé of up to 20 pages works best.` |
| `not_pdf` | `That file is not a PDF. Export your résumé as PDF and try again.` |
| `upload_incomplete` | `The upload didn't finish. Check your connection and try again.` |
| `extraction_failed` | `We couldn't read this PDF after several tries. Export it again, or try a different version.` |
| `profile_build_failed` | `We read your PDF but couldn't build your profile. Upload it again, or try a different version.` |

### Mobile

The mock has no responsive rules; the layout is a single 880px column with `auto-fit` grids, so it degrades on its own. At 390px the tip cards stack, and the pipeline and Profile data cards, which are a fixed two-column grid, need one rule (open point 9):

| Idle | Done |
| --- | --- |
| ![Idle on mobile](design/resume/01-upload-idle-mobile.png) | ![Done on mobile](design/resume/04-upload-done-mobile.png) |

## Layout

- Page: `min-height: 100vh; background: page (#F7FAF8)`, a column with the header and a centred main.
- Header: white, `padding: 18px 28px`, bottom border `card-border`, logo mark (28px, radius 9px, `brand`, `H` white 14px/800) and brand name 15px/700 on the left; step label 13px/600 `text-muted` and the initials circle on the right.
- Main: `padding: 44px 24px 64px`; the content column is `max-width: 880px` and animates with `riseIn` (opacity 0 → 1, translateY 10px → 0, 380ms, `cubic-bezier(0.22, 0.85, 0.3, 1)`).
- Cards: white, 1px `card-border`, radius 18px, `padding: 22px 24px`; tip cards radius 14px, `padding: 18px`.
- Processing grid: `minmax(0, 1.05fr) minmax(0, 1fr)`, gap 16px, 16px below the file card; actions row 24px below, gap 12px.

## Tokens

The Account tokens ([Design: Account](Design-Account)) apply: `ink`, `text-muted`, `brand`, `brand-hover`, `brand-tint`, `surface-tint`, `border`, `divider`, `focus-ring`, `error`, Manrope 400 to 800. These screens add:

### Colour

| Token | Value | Used for |
| --- | --- | --- |
| `page` | `#F7FAF8` | Page background |
| `card-border` | `#E7EDE9` | Card and header borders, tip cards |
| `text-secondary` | `#54685D` | Stage details, row values, footnotes |
| `text-disabled` | `#9AAFA3` | Waiting stage titles, unfound row labels |
| `drop-border` | `#C9DBD1` | Dashed drop zone border |
| `bar-track` | `#EDF3EF` | Progress bar track, unfound row dots |
| `error-bg` | `#FDECEA` | Rejection row background, `PDF` file mark |
| `error-border` | `#F5C6C0` | Rejection row border, `PDF` file mark border |
| `error-text` | `#8E2B20` | Rejection message |

### Type

| Role | Size | Line height | Weight | Letter spacing |
| --- | --- | --- | --- | --- |
| Title | 38px | 1.08 | 800 | -0.035em |
| Percentage | 22px | 1 | 800 | -0.03em |
| Drop zone title | 18px | 1 | 700 | -0.01em |
| Lead | 16.5px | 1.55 | 400 | 0 |
| Primary button | 16px | 1 | 700 | 0 |
| Secondary button, file name | 15.5px | 1 | 700 | 0 |
| Stage title, brand name | 15px | 1 | 700 | 0 (brand -0.01em) |
| Tip title, row label | 14.5px | 1 | 700 / 600 | 0 |
| Drop zone hint, footer line, rejection message | 14px | 1 | 400 / 600 | 0 |
| Tip body, file meta, row value, footnote | 13.5px | 1.5 | 400 / 600 | 0 |
| Eyebrow, step label, stage detail | 13px | 1.45 | 700 / 600 / 400 | 0.1em uppercase (eyebrow) |
| Card label (`PIPELINE`, `PROFILE DATA`), found count | 12.5px | 1 | 800 / 700 | 0.1em uppercase |
| Stage dot mark | 11px | 1 | 800 | 0 |
| Row dot mark | 9px | 1 | 800 | 0 |

### Controls and spacing

| Element | Value |
| --- | --- |
| Primary button | height 54px, `padding 0 28px`, radius 12px, `brand`, white 16px/700, hover `brand-hover`, active `scale(0.99)`, 140ms |
| Secondary button | height 54px, `padding 0 24px`, radius 12px, white, 1.5px `border`, hover border `brand` and `surface-tint` background |
| Drop zone | radius 18px, `padding 52px 32px`, dashed 2px `drop-border`, transitions 160ms; icon square 60px radius 18px `brand-tint`, 20px below it |
| Progress bar | height 8px, radius 999px, `bar-track`, fill `brand`, `transition: width 220ms linear`, 18px below the file row |
| Stage dot | 22px, 1.5px border, `brand` filled when done, `brand-tint` with `brand` border when active, white with `border` when waiting; rows 16px apart |
| Row dot | 16px, `brand` when found, `bar-track` otherwise; rows 11px apart, value at most 52% of the row with ellipsis |
| Rejection row | `padding 13px 16px`, radius 12px, 16px above, `!` mark 20px |
| Eyebrow to title | 10px; title to lead 12px; lead to drop zone 32px, to file card 30px; tip grid 28px below the zone, gap 14px; footer line 26px below |

## Components

Atomic design (ADR-0015). The Account atoms are reused; this is what the upload step adds. A component that turns out to belong to another stage moves there, and this table moves with it.

| Stage | Components |
| --- | --- |
| Atoms | Progress bar (8px horizontal fill variant of the Account bar), status dot (done, active, waiting, failed), file type mark (`PDF`), card label (uppercase 12.5px), inline notice (error), site header logo mark and initials avatar |
| Molecules | Drop zone (label wrapping the hidden input, icon, title, hint, drag state), tip card, file progress card (mark, name, meta, percentage, bar), pipeline stage row (dot, title, detail), profile data row (dot, label, value), screen heading (eyebrow, title, lead, reused from Account) |
| Organisms | Upload drop area (drop zone, rejection notice, tip grid, footer line), ingestion progress (file card, pipeline list, Profile data list, actions row) |
| Templates | Site template: the header with the step label and the avatar over a centred 880px column with `riseIn` |
| Pages | The résumé step of `/journey` (#69), see open point 10 for the route |

## Mapping to the product and the stack

| Design | Implementation |
| --- | --- |
| Pick a file, browser checks | `ResumeUploadSchema` from `packages/shared` (#52): content type, size limit, SHA-256 |
| `Uploading to secure storage` | Server action calls `POST /resumes`, answers the presigned URL; the browser `PUT`s the bytes to it with `Content-Type: application/pdf`; a failed `PUT` is retried from scratch |
| `Queued for processing` | Server action calls `POST /resumes/:id/complete`; the API verifies the object and queues the extraction job; `202` |
| `Reading your résumé`, `Building your profile`, `Profile saved` | Polling `GET /resumes/:id` with `If-None-Match`, backoff 1 s, 2 s, 4 s, capped at 10 s; the answer carries the Uploaded Resume status, the error code, and the Ingestion Progress |
| Profile data rows | Segment kinds saved, from the same answer |
| `Review my profile` | The Profile page ([Design: Profile](Design-Profile)) |
| `Upload a different PDF` | Idle; a new Ingestion replaces the rows written by the previous resume Ingestion; the same file (same SHA-256) answers the existing record and starts nothing |
| Resume after reload or on another device | `GET /resumes`, newest record decides the state; no browser storage |
| Second upload while an Ingestion is active | `409`, the page shows `Your previous résumé is still being read. Wait for it to finish, then try again.` |
| Vocabulary | The file is an Uploaded Resume; the run is an Ingestion of Segments; "profile" in the copy is the Profile built by the Ingestion; the person is a Candidate |

## Open points

Each has a proposed default. The task that resolves it either confirms the default or records the alternative here.

| # | Point | Proposed default | Resolved in |
| --- | --- | --- | --- |
| 1 | The drop zone hint says `up to 10 MB`; the security requirements (#52) set the limit at 5 MB and 20 pages. | `PDF only · up to 5 MB · one file`, and the rejection message uses the same number from `packages/shared`. | #69: default confirmed |
| 2 | The done footnote says `Original PDF kept in your account.`; the pipeline deletes the PDF as soon as its text is saved, and the retention rules (#51) forbid keeping raw uploads. | `We deleted the original PDF once it was read.` | #69: default confirmed |
| 3 | The third tip claims `Stored encrypted`; encryption at rest is not a decision this milestone takes. | `Private by default` / `Only you can see what we extract. Nothing is shared without you.` | #69: default confirmed |
| 4 | The lead and the Profile data list name `First name`, `Last name`, `E-mail`, `Phone` as extracted data. Those are Account Information, given at sign up and owned by the Account; the parser reads them only to find the header and never stores them in the Profile. Education is missing from the list. | Lead: `We read it once and build your profile automatically — headline, links, experience, education, skills, projects, certifications and languages. You can review everything afterwards.` Rows: `Headline`, `Summary`, `GitHub profile`, `LinkedIn profile`, `Years of experience`, `Experience`, `Education`, `Skills`, `Projects`, `Certifications`, `Languages`. | #69: default confirmed |
| 5 | `Fill your profile by hand instead` links to manual profile entry, which no requirement covers, and the journey is strictly ordered with the upload first. | Hide the line (`allowSkip` off) until a manual profile task exists. | #69: default confirmed |
| 6 | `Cancel upload` is shown during the whole processing state. A running Ingestion cannot be cancelled (one active per Account, TC-05). | Show `Cancel upload` only while the bytes are being sent; it aborts the `PUT` and leaves the record to expire. From `Queued for processing` on, show no secondary action until `done` or `failed`. | #69: default confirmed |
| 7 | No failed state. | Screen 5 above, one lead per error code. | #69: default confirmed |
| 8 | The mock drives the percentage with a timer. | Compose it from the byte progress (0 to 25), the Uploaded Resume status (25, 30), and the Ingestion Progress (30 to 100), as under screen 3. | #69: default confirmed |
| 9 | No mobile layout. | Below 720px the pipeline and Profile data cards stack, the actions wrap, and the main padding drops to 20px. | #69: default confirmed |
| 10 | The route. The journey placeholder lives at `/journey`. | `/journey` renders the current step; the upload step is `/journey/resume` and the Profile page `/journey/profile`, so the proxy can send a Candidate to the right one. | #69: `/journey` renders the current step (the résumé until the Profile page lands), `/journey/resume` is the step's route, `/journey/profile` is a placeholder until #70 |
