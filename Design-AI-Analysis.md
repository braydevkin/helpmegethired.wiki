# Design: AI Analysis

Watch the Profile become something a job description can be matched against.

The visual definition of the Profile Curation layer as the Candidate sees it: the screen reached after `Confirm profile`, which runs once per Profile and produces the Statements every later analysis reads. It records the design the way it was made, so a contributor can implement, review, and test the page from this page alone. The analysis page task (#123) and the progress component task (#122) build against it; the step before it is [Design: Profile](Design-Profile), and the setup that must be done first is [Design: Choose your AI](Design-Choose-your-AI). The terms used here (Curation, Curation Unit, Statement, Evidence, Statement review) are the glossary terms in [CONTEXT.md](https://github.com/braydevkin/helpmegethired/blob/develop/CONTEXT.md), added by #103.

## Sources

| Source | Where | Role |
| --- | --- | --- |
| Published design, page | https://claude.ai/code/artifact/c3732911-e320-4299-9b8b-622dc330a493 | The design as reviewed: the gate, running, failed, and completed states with sample data for a fictional Candidate. The editable project stays with the maintainer; only published artifacts are linked here. |
| Published design, progress | https://claude.ai/code/artifact/2fd36c4d-1464-47bb-88b4-95d105a13d71 | The progress component on its own, used while a Curation runs. |
| System design | `design/ai/system-design.png` below | The lane that produces this page, from `arch/hgh.drawio`. |
| This page and `design/ai/` | GitHub Wiki | The definition the code is held to. |

When the design changes in the tool, the change is announced on the issue that drives it (#123), this page changes with it, and the tasks that depend on the changed part are updated. The screenshots were rendered from the published design with Playwright at 1440 x 1000 (desktop) and 390 x 844 (mobile), device scale 1.

## What the design decides

- **The analysis waits for confirmation.** Curating fields the Candidate has not reviewed would anchor Statements in text that is about to be corrected, and those Statements would enter the index as if they were true. The gate says so in the Candidate's own terms.
- **Progress counts work actually saved.** The percentage is the share of Curation Units saved, never a timer. Closing the tab and coming back shows the same number.
- **The Candidate sees the unit list, not a spinner.** Each pass is named as their own history — the role and the company, the project, the look across everything, the summary — so the wait is legible.
- **Numbers that come from dates are labelled as such.** The "Counted, not guessed" panel shows what the model was given as fact, so nothing on screen is a figure the model invented.
- **Every Statement shows the line it came from.** Evidence is quoted next to the Statement, and the Candidate can reject one. Nothing rejected is used to match a job.
- **A failure loses nothing.** Everything saved before the failure stays saved and is not redone; trying again picks up where it stopped.

## Flow

```
Profile page ── Confirm profile ──▶ /journey/analysis
                                          │
        not confirmed ──▶ gate ───────────┤
                                          ├── running ──▶ completed ──▶ Paste a job description
                                          │      │
                                          │      └── Stop the analysis ──▶ stopped (saved passes kept)
                                          └── failed ──▶ Try again (resumes at the first unsaved pass)
```

## System design

![The AI Profile Analysis lane: create curation units, BullMQ, the CurationRunner, schema validation, reconciliation, pgvector embedding](design/ai/system-design.png)

The lane is the bottom section of `arch/hgh.drawio`. It reads: a completed Profile creates the Curation Units, they are queued on `profile-curation`, the worker runs the CurationRunner, LangChain calls the model with the deterministic metrics already computed, each response is schema-validated, a failure stores its reason and is retried while attempts remain, and once every unit is saved the Statements are embedded into pgvector. A new Ingestion invalidates what is there.

## Screens

Copy is quoted verbatim. Sample values are the fictional Candidate of the mock and are not part of the definition.

### Gate: the Profile is not confirmed

![The analysis gate, waiting on the Candidate to confirm their Profile](design/ai/02-analysis-gate.png)

| Element | Value |
| --- | --- |
| Header right | `Step 2 · Profile analysis` and the initials avatar |
| Eyebrow | `WAITING ON YOU` |
| Title | `Confirm your profile to start the analysis` |
| Body | `The analysis writes statements about your career based on what your profile says. If we run it before you review the extracted fields, it will describe a version of you that you are about to correct.` |
| Pending count | `{n} fields still need a decision`, from the Profile's review flags |
| Detail | `Your address is missing and one role has ambiguous dates. Fix or accept them and the analysis starts on its own.` |
| Primary | `Review and confirm profile` → the Profile page |
| Secondary | `Remind me later` |

![The gate on mobile](design/ai/02-analysis-gate-mobile.png)

### Running

![The analysis running, showing the pass list and the deterministic facts](design/ai/03-analysis-running.png)

| Element | Value |
| --- | --- |
| Eyebrow | `READING YOUR PROFILE` |
| Title | `Understanding what you have done` |
| Body | `We read your roles and projects one at a time and write down what each one proves about you. This runs once — every job you paste later reuses it.` |
| Progress title | `Pass {i} of {n}` |
| Progress meta | the title of the unit being read |
| Percentage | saved units ÷ total units, as a whole number |
| Footnote | `Safe to close this tab. Progress counts passes actually saved, so it reads the same when you come back.` |
| Unit list header | `What we are reading`, with `{saved} of {total} saved` |
| Unit list note | `One pass per role, per project, then a look across everything. Each pass is saved on its own, so nothing already done is repeated.` |
| Action | `Stop the analysis` |

Each unit row carries a mark, a title, a kind chip, a detail line and a status: `Saved`, `Reading`, `Waiting`, `Failed`. The four kinds are `Role`, `Project`, `Across all` and `Summary`, matching the Curation Unit kinds `experience`, `project`, `cross_cutting` and `synthesis`.

#### Counted, not guessed

| Row | Source |
| --- | --- |
| `Career length` | `careerDuration` in years and months, overlapping periods counted once (#108) |
| `Longest tenure` | the company with the longest total duration |
| `Roles`, `Projects`, `Certifications`, `Languages` | counts of the Profile parts |

Note: `These come straight from your dates. The analysis is given them as facts.` The model receives the full metric set, including duration per company and per Project; the panel shows these six.

#### Run details

`Based on` the Uploaded Resume's file name, `Confirmed` the confirmation time, `Passes` as `{saved} saved · {left} left`, `Reading with` the provider and the pinned model, `Search index` the index name and its dimensions.

### Failed

![The analysis stopped partway, with the reason and the try again action](design/ai/04-analysis-failed.png)

| Element | Value |
| --- | --- |
| Eyebrow | `STOPPED` |
| Title | `The analysis stopped partway` |
| Body | `Everything finished before the failure is saved and will not be redone. Trying again picks up exactly where it stopped.` |
| Progress title | `Stopped after {i} of {n} passes` |
| Progress meta | `Attempt {a} of {max}` |
| Footnote | `Nothing is lost. Your profile and your PDF are untouched.` |
| Banner title | `Pass {i} could not be completed` |
| Banner reason | the failure reason recorded on the unit row, in plain words |
| Action | `Try again` → resumes at the first unsaved unit |

The failed unit's detail line is replaced by what happened, for example `The model did not answer in time — nothing was saved for this one.`

### Completed

![The completed analysis with its Statements, each quoting the résumé line it came from](design/ai/05-analysis-complete.png)

| Element | Value |
| --- | --- |
| Eyebrow | `ANALYSIS COMPLETE` |
| Title | `We know your profile now` |
| Body | `{n} passes over your profile, each one saved with the line it came from. Review anything that reads wrong before you match your first job.` |
| Progress title | `All passes saved and indexed`, meta `Ready for job matching` |
| Footnote | `Kept until you upload a new résumé — a new PDF clears this and asks you to confirm again.` |
| Statements header | `What the analysis found`, with `{s} statements · {n} passes` |
| Statements note | `Each statement quotes the line in your résumé it came from. If a quote looks wrong to you, reject it — nothing you reject is used to match you to a job.` |
| Closing note | `Your profile is indexed. From here on, matching a job description takes seconds — we read this analysis instead of your PDF.` |
| Primary | `Paste a job description →` |
| Secondary | `Run it again`, shown only when the gating rules allow it |

Each Statement card shows its labels as chips, the Statement text, an Evidence block headed `FROM YOUR RÉSUMÉ` with the quoted span and the Experience or Project it came from, and the actions `Looks right` and `Reject`.

![The completed analysis on mobile](design/ai/05-analysis-complete-mobile.png)

## The progress component

![The analysis progress component on its own](design/ai/06-progress-component.png)

Used while a Curation runs and reusable wherever the wait is shown. It takes the progress payload and renders the percentage, `Pass {i} of {n} · {unit title}`, `{saved} of {total} saved`, and a window of five unit rows around the one being read. Its footnote is `Safe to close this tab — progress counts passes actually saved, so it reads the same when you come back.`

## Mapping to the product and the stack

| On screen | In the system |
| --- | --- |
| A pass | a Curation Unit; the kinds are one per Experience, one per Project, one cross-cutting, one synthesis |
| `Saved` / `Reading` / `Waiting` / `Failed` | the unit's status |
| The percentage | saved units ÷ total units, from `GET /profile/curation` (#117) |
| `Stop the analysis` | `POST /profile/curation/cancel` (#118) |
| `Try again` | `POST /profile/curation/retry`, which resumes at the first unsaved unit (#118) |
| `Run it again` | `POST /profile/curation/rerun`, gated, builds alongside and replaces on completion (#118) |
| `Looks right` / `Reject` | the Statement review, where rejected Statements are never retrieved (#119) |
| `Counted, not guessed` | the deterministic metrics module (#108) |
| `Reading with` | the Account's pinned provider and model (#110) |

## What is deliberately absent

The published design shows a cost figure, a per-model speed and a depth rating. None of them are built: the project has measured neither cost nor latency, and quoting a number a Candidate pays on their own card would be a promise we cannot keep. Token counts are recorded for logging and never displayed. This is decided in #102.

## Open points

1. The route for the page is `/journey/analysis` in this definition; the journey step naming is settled by #104.
2. The gate's detail line names the specific fields that need a decision. The wording per review reason is not yet fixed.
3. `Remind me later` returns to the journey; whether it also suppresses a later prompt is not decided.
4. The empty state for a Candidate whose Profile yields no Experience and no Project is not drawn.
