# Design: Job Analysis

See how well you fit one specific job, and exactly why.

The definition of the Job Analysis as the Candidate sees it: the page reached after pasting a Job Description, where three Layers run in order and produce the Strengths and Weaknesses, the ATS Score and, when the score is low, a Rebuilt Resume. The Job Analysis page task (#209) and the Job Description page task (#208) build against it, and #207 drives this page. The step before it is [Design: AI Analysis](Design-AI-Analysis): nothing here starts until a Curation has completed.

The page starts with **How it works**, written ahead of the screens so the design is drawn against a settled system. The screens are added under [Screens](#screens) when the design is made. The terms used here (Job Description, Job Analysis, Layer, Requirement, Match, Strength, Weakness, ATS Score, Fact, Rebuilt Resume) arrive in [CONTEXT.md](https://github.com/braydevkin/helpmegethired/blob/develop/CONTEXT.md) with #194.

## Sources

This page links its sources instead of restating them. Where it and a source differ, the source wins.

| Source | Where | Role |
| --- | --- | --- |
| The decisions | #195, then the ADR it records | Layers, what they read, how the score is calculated, the re-analysis rule, history, concurrency, failures, and the alternatives rejected |
| The requirements and terms | #194, then `docs/product/requirements.md` and `CONTEXT.md` | FR-05 to FR-07, TC-05, and the glossary |
| The system design | `arch/hgh.drawio` (the Job Description lane) and `arch/job-analysis-pipeline.drawio`, exported below | How a Job Analysis runs |
| The architecture | #206, then `docs/architecture.md` | How it is built, once it is |
| The screens | #207 | Not drawn yet |

## How it works

### What the design decides

- **One Job Description, one answer.** A Job Analysis is always for one pasted Job Description. There is no "general" fit score, because a Weakness is only a fact when something specific is missing for something specific.
- **Layers, one after the other.** Requirement Match, then the ATS Score, then the Resume Builder. Each Layer saves its output before the next starts, and a Layer that fails is retried from where it stopped, never from zero (TC-06, #195).
- **The Candidate is read through their Curation only.** The Statements they reviewed and the Facts recorded when the Curation completed, never the Profile or the extracted Resume text. A Statement the Candidate rejected never supports anything (#195).
- **Every claim can be followed back.** A Requirement quotes the Job Description, a Match cites the Statement or Fact it rests on, and a Statement shows its Evidence. The chain on screen is Requirement → Match → Statement → Evidence → the Candidate's own Resume text (#203).
- **The score is counted, not judged.** The ATS Score comes from rules with no Model call: a required Requirement weighs 2, a preferred one 1, and the score is the share of that weight the Strengths cover, from 0 to 10. It measures coverage of the Job Description, not how an employer's system parses a file (#195, #138).
- **A rebuild only when it helps, and never an invented one.** Below 8 the Resume Builder writes a Rebuilt Resume where every sentence cites a Statement or a Fact. A Weakness is never claimed as a Strength, and rebuilding does not change the score (#195, #204).
- **No cache, and no pointless re-runs.** The same Job Description can be analysed again only when something the last completed analysis read has changed: the Curation, a Statement review, the Model Choice, a prompt version, or the ATS rule set version. The Candidate pays for every Model call with their own Model Key, so an identical re-run is refused with its reason (#195).
- **A past analysis stays readable.** A Job Analysis keeps copies of the Statements and Facts it cited, so it still reads correctly after a new Resume replaces the Curation it used (#195).
- **One at a time.** One active Job Analysis per Account, and none starts while an Ingestion or a Curation is running. A new upload or a Curation re-run supersedes a running Job Analysis at its next Layer boundary, keeping the Layers it completed (TC-05, #195).

### Flow

```
Job Description page ── paste ──▶ Job Description (kept as pasted, one per text per Account)
        │
        └── Analyse ──▶ refused, with its reason ──▶ stays on the Job Description page
                  │
                  └──▶ queued ──▶ running ──▶ 1. Requirement Match
                                              2. ATS Score
                                              3. Resume Builder (below 8) or skipped (8 or more)
                                                      │
                                                      └──▶ completed ──▶ Re-analyse (only when something changed)
                         │
                         ├── rate limited ──▶ paused ──▶ queued again later, nothing lost
                         ├── Cancel ──▶ cancelled at the next Layer boundary ──▶ Retry
                         ├── new upload or Curation re-run ──▶ superseded, completed Layers kept
                         └── attempts exhausted ──▶ failed, naming the Layer and why ──▶ Retry from that Layer
```

### The Layers

| Layer | Reads | Produces | Model call | Task |
| --- | --- | --- | --- | --- |
| 1. Requirement Match | The Job Description, the Statements closest to its Requirements, and the Facts | Requirements, each required or preferred and quoted from the Job Description; Matches, each citing one Statement or Fact with a reason; the Strengths and Weaknesses that follow | Yes | #203 |
| 2. ATS Score | What Requirement Match saved | The score from 0 to 10, the rule set version, and the breakdown per Requirement | No | #138 |
| 3. Resume Builder | The Requirements, the Matches, the score breakdown, the cited Statements and the Facts | A Rebuilt Resume: summary, Experiences, Projects, Skills, Education, Certifications, Languages, every sentence with its citation | Yes, only below 8 | #204 |

A Job Description with no Requirement the Model could quote fails the Job Analysis with a reason the Candidate can read, and it is not retried. Name, e-mail and phone never reach the Model: the Rebuilt Resume takes its header from the Account.

### Starting a Job Analysis

Each refusal has its own reason, and the page shows it instead of a generic error:

| Refused when | What the Candidate does |
| --- | --- |
| No Curation has completed | Finish the [AI Analysis](Design-AI-Analysis) first |
| No usable Model Key is stored | Store one on [Design: Choose your AI](Design-Choose-your-AI) |
| An Ingestion or a Curation is queued or running | Wait for it to finish |
| A Job Analysis is already queued or running | Wait for it, or cancel it |
| Nothing changed since the newest completed Job Analysis of this Job Description | Read that one; re-analysing would give the same answer at the Candidate's cost |

### States

| Job Analysis | Meaning |
| --- | --- |
| Queued | Accepted and waiting for the worker, or paused until a rate limit lifts |
| Running | A Layer is running |
| Completed | Every Layer completed or was skipped |
| Failed | A Layer ran out of attempts, or the Job Description has no Requirement |
| Cancelled | The Candidate cancelled it; its completed Layers are kept |
| Superseded | A new upload or Curation re-run replaced what it read; its completed Layers are kept |

A Layer is pending, running, completed, failed, or skipped. Only the Resume Builder is ever skipped, at a score of 8 or more.

### System design

![The Job Description lane: the queue, the Job Analysis runner, retrieval over Statements and Facts, the three Layers, citation and schema checks, reconciliation](design/system/04-job-description-lane.png)

The lane is the Job Description section of `arch/hgh.drawio`, and each box is explained on the [home page](Help-me-Get-Hired#the-job-analysis). It reads: the pasted Job Description is queued, the worker runs the Layers in order over the Statements and Facts, each response is checked for its citations and against its schema, the cited Statements and Facts are copied, and a failure stores its reason and is retried while attempts remain. Reconciliation picks up a run nobody is working on.

![The Job Analysis pipeline: frontend, API start gates, the queue and reconciliation, the worker, the three Layers, their execution cycle, and the data](design/system/05-job-analysis-pipeline.png)

`arch/job-analysis-pipeline.drawio` draws the same run in detail: the start refusals and the re-analysis rule, the runner's checkpoint per Layer, the execution cycle every Layer shares, and what is kept. Column names, route paths and refusal codes on it settle in the technical refinement of #196 to #205.

### Mapping to the tasks

| Part | Task |
| --- | --- |
| The shared schemas both apps validate against | #196 |
| Facts recorded when a Curation completes | #197 |
| Storage for Job Descriptions, Job Analyses and Layers | #198 |
| Pasting a Job Description | #199 |
| Starting a Job Analysis under the refusals above | #200 |
| Running the Layers in order and resuming | #201 |
| Settling a run nobody is working on | #202 |
| Requirement Match, ATS Score, Resume Builder | #203, #138, #204 |
| Progress, cancel, retry and re-analyse | #205 |
| The Job Description page and this page | #208, #209 |
| End to end against the fake Model | #210 |
| Downloading a Rebuilt Resume | #211, not refined yet |

## Screens

Not drawn yet. #207 draws, for desktop and mobile:

- the three Layers running, paused and failed
- superseded, cancelled, and the Resume Builder skipped
- Strengths and Weaknesses, each Match opening to its Statement and Evidence
- the ATS Score with its breakdown and the sentence saying what it measures
- the Rebuilt Resume with its citations
- re-analysis disabled with its reason

The Job Description page (the gate while no Curation has completed, pasting, and the list with each Job Description's newest status and score) gets its own page, Design: Job Description.

## Open points

1. How it works follows the #194 and #195 issue bodies; it is re-checked when they merge.
2. The page route and the progress polling interval are settled with #205 and #209.
3. The download format of a Rebuilt Resume (PDF, DOCX or both) is open in #211.
