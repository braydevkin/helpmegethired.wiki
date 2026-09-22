# Help Me Get Hired

Help Me Get Hired is a community platform that helps a Candidate prepare for one specific selection process. The Candidate chooses a Model and supplies their own Model Key, builds a Profile from their Resume, and has it curated into Statements that each show the evidence behind them. They then paste a Job Description, and the platform runs a sequence of AI analyses whose reasoning stays visible: an ATS score, a rebuilt Resume when the score is low, what to learn and a study plan, a cover letter, a mock interview, and a preparation summary. Every step is teachable: the Candidate sees why a recommendation was made, not only what it is.

This page is the main documentation of the project. It publishes the system design as the maintainer draws it and walks through every part of it. The repository holds what the code is held to: the glossary ([CONTEXT.md](https://github.com/braydevkin/helpmegethired/blob/develop/CONTEXT.md)), the [product vision](https://github.com/braydevkin/helpmegethired/blob/develop/docs/product/vision.md) and [requirements](https://github.com/braydevkin/helpmegethired/blob/develop/docs/product/requirements.md), the [architecture](https://github.com/braydevkin/helpmegethired/blob/develop/docs/architecture.md), the [Architecture Decision Records](https://github.com/braydevkin/helpmegethired/blob/develop/docs/adr/README.md), the [workflow](https://github.com/braydevkin/helpmegethired/blob/develop/docs/workflow.md), and the release notes. The walkthrough below points at those documents wherever a box in a diagram is specified there, so the diagrams and the repository always say the same thing.

- [The system at a glance](#the-system-at-a-glance)
- [The Candidate journey](#the-candidate-journey)
- [Sign up and sign in](#sign-up-and-sign-in)
- [Resume upload and the Profile](#resume-upload-and-the-profile)
- [Profile analysis: the Curation](#profile-analysis-the-curation)
- [The Job Analysis](#the-job-analysis)
- [The AI pipeline](#the-ai-pipeline)
- [How the diagrams are kept current](#how-the-diagrams-are-kept-current)
- [Pages](#pages)

## The system at a glance

![System overview: backend entities and business logic, frontend flow](design/system/01-system-overview.png)

The product is two deployables and one shared package, all in one monorepo (ADR-0001):

| Box | What it is | Where it lives |
| --- | --- | --- |
| Backend | The NestJS API (ADR-0003). It stores the entities, guards every request with the Session, runs profile building, and runs the AI pipeline. | `apps/api` |
| Frontend | The Next.js app (ADR-0002). It renders the Candidate journey step by step and only shows a step when the backend reports the previous one complete. | `apps/web` |
| Shared contract | Not drawn: the Zod schemas and their inferred types that cross the HTTP boundary (ADR-0011). Both apps validate against the same schema. | `packages/shared` |

### Entities

The backend stores six entities. Each "Store" arrow in the diagram is a table in PostgreSQL (ADR-0005), reached through Kysely and created by a migration (ADR-0012). The names follow the glossary:

| Entity in the diagram | Term | What it holds | Requirement |
| --- | --- | --- | --- |
| Account | Account | The identity of a Candidate: a verified email plus the Account Information (name, last name, phone with country code, optional address). | FR-01 |
| Basic Profile | Basic Profile | The profile-level facts: headline, summary, LinkedIn URL, GitHub URL. A part of the Profile; name, e-mail, and phone belong to the Account. | FR-04 |
| Experiences | Experience | One position each in the Candidate's work history: company, role, period, description, skills. | FR-04 |
| Projects | Project | Personal or professional work the Candidate can point to: name, description, link, skills. | FR-04 |
| Job Descriptions | Job Description (not yet in the glossary; arrives with its task) | The text of the position the Candidate is preparing for, stored per Account and embedded for retrieval. | FR-05 |
| Learnings | Learning (not yet in the glossary; arrives with its task) | What the Candidate should learn, accumulated across applications, and the study plans built from them. | FR-08 |

Basic Profile, Experiences, and Projects together are the Profile. They are not typed in by the Candidate: they are built from the uploaded Resume PDF alone, read by the Candidate's Model and verified by rules, by the ingestion described under [The Candidate journey](#the-candidate-journey).

### Core and the Get arrows

The "Get" arrows show what the business logic reads. Basic Profile, Experiences, and Projects are read as the Candidate's side of every analysis. Learnings are read so a new application builds on what previous ones already found. The Job Description is marked **Core** because it is the pivot of everything below it: the two "Based on job description" labels say that no service runs in the abstract. Every analysis is for one Job Description, and the ATS score, the rebuilt Resume, the learnings, the study plan, and the cover letter are all answers to that one position.

### Business Logic (BL)

The five boxes under Business Logic are the AI services. Each one is a NestJS service wrapped as a LangChain tool (ADR-0004), and they run in a fixed order, one after the other (ADR-0009). [The AI pipeline](#the-ai-pipeline) walks through each one; this is the map:

| Service | Answers | Requirement |
| --- | --- | --- |
| Resume ATS Level | How well the Resume matches the Job Description on ATS rules, as a score from 0 to 10. | FR-07 |
| Resume Builder | A rebuilt Resume for that Job Description, only when the score is below 8. | FR-07 |
| Learning with job applications | What the Candidate should learn, from their previous applications. | FR-08 |
| Learn with A.I | A structured study plan over those learnings. | FR-08 |
| Apply Helper | A cover letter for that Job Description, delivered with the Resume and the study plan. | FR-10 |

### Frontend

The right side of the diagram is the frontend in three moves: Sign Up / Sign In, Complete Profile, Provide Job Description. Those are the three things the Candidate does; everything else the platform does for them. The full step list is the application flow below.

## The Candidate journey

![Application flow, functional requirements, technical details, sign up and sign in flows](design/system/02-application-flow.png)

### Application flow

The journey is strictly ordered. A step becomes available only when the previous one is complete, and the backend, not the frontend, decides that (TC-06). Reading the top lane of the diagram left to right, then down:

| Step | What happens | Requirement |
| --- | --- | --- |
| 1. Sign Up / Sign In | The Candidate opens a Session with their email and a One-Time Code. | FR-01 |
| 2. Choose the Model and supply the Model Key | The Candidate chooses the pinned Model and stores their own Model Key, on [Design: Choose your AI](Design-Choose-your-AI). It comes before the upload because the Candidate's Model reads the Resume, and an upload is refused while no usable key is stored. It has come before the upload since #182, as the [requirements](https://github.com/braydevkin/helpmegethired/blob/develop/docs/product/requirements.md) order it. | FR-12 |
| 3. Upload Resume PDF | The Candidate uploads a Resume as PDF and its text is extracted once and kept (TC-01). The Profile is built from that text by segment through a queue, with visible progress (TC-03, TC-04, TC-05): the Candidate's Model reads each part and rules verify what it read. Screens on [Design: Resume Upload](Design-Resume-Upload). | FR-02, FR-04 |
| 4. Confirm Profile | The Candidate reviews the Profile, corrects what the recognition got wrong, and confirms it. The review screen is on [Design: Profile](Design-Profile). | FR-04 |
| 5. Profile Curation | Starts once the Profile is confirmed and a Model Key is stored, whichever comes last (ADR-0024). The confirmed Profile is read once into Statements, each with its Evidence; see [Profile analysis: the Curation](#profile-analysis-the-curation). | FR-12 |
| 6. Profile analysis with the evidence behind it | The Candidate reads the Statements with the Evidence behind them and accepts or rejects each one. A rejected Statement is never retrieved. Screens on [Design: AI Analysis](Design-AI-Analysis). | FR-12 |
| 7. Paste Job Description | The Candidate pastes the Job Description of the position they want. It stays locked until a Curation has completed. | FR-05 |
| 8. A.I ATS | The Job Analysis of that Job Description: the Candidate's Statements and Facts are matched to its Requirements, never the Profile (TC-08), which gives the Strengths and Weaknesses, and the ATS Score follows from them by rules. Strengths and Weaknesses are per Job Description because a Weakness is only a fact when something specific is missing for something specific. See [The Job Analysis](#the-job-analysis). | FR-06, FR-07 |
| 9. A.I Resume Recommendations | Below 8, the Rebuilt Resume, where every sentence cites a Statement or a Fact. | FR-07 |
| 10. A.I Study Recommendations | The learnings and the structured study plan. | FR-08 |
| 11. A.I Mock Interview | An interview for the target role. | FR-09 |
| 12. Preparation summary with all success rates | A summary across every step with its success rates. | FR-11 |

The dashed group around steps 8 to 10 is one sequence of AI analyses started by the pasted Job Description: each step starts only after the one before it completed (TC-06). The Apply Helper (FR-10) is not a separate screen in the lane: its cover letter is produced by the pipeline between the study plan and the mock interview and delivered with the Resume and the study plan.

### Functional requirements

The blue panel lists the nine functional requirements as the maintainer wrote them. The repository's [requirements](https://github.com/braydevkin/helpmegethired/blob/develop/docs/product/requirements.md) number them FR-01 to FR-12, so the ATS score and the resume rebuild, the learnings and the study plan, the apply helper, the summary, and Profile Curation each have an identifier a task can point at. FR-03, reading LinkedIn, was removed by #104: the Profile is built from the Resume alone.

| Panel | Requirement identifiers |
| --- | --- |
| 1. Account Register | FR-01 |
| 2. Upload Resume PDF | FR-02 |
| 3. Build Profile | FR-04 |
| 4. Profile Curation | FR-12 |
| 5. Paste Job Description | FR-05 |
| 6. A.I Analysis | FR-06 |
| 7. A.I Recommendations for resume | FR-07, FR-10 |
| 8. A.I Recommendations for studies | FR-08 |
| 9. A.I Mock Interview | FR-09, FR-11 |

### Technical details

The green panel is the list of technical constraints. They are product decisions, so every implementation honours them; the repository numbers them TC-01 to TC-09, with TC-02, reading LinkedIn through an API, removed by #104, and the architecture records how each one is built:

| Panel | Constraint | How it is built |
| --- | --- | --- |
| 1. Reading files | TC-01. The Resume is a PDF whose text is extracted once and kept. | A segment processor of the ingestion reads the PDF. The Candidate's Model reads the stored text, and rules keep only what the text says (#182). |
| 2. Profile building by segment; queues, reads, recognizes, and saves | TC-03. Profile building is an Ingestion split into ordered Segments, each of which goes through three Steps: read, recognize, save. | The ingestion module and a pg-boss queue on PostgreSQL (ADR-0014). Every Step is persisted as it completes. |
| 3. If the process fails, it must resume where it left off; percentage and progress of profile building | TC-04. A failed Ingestion resumes from the last completed Step, never from zero, and the Candidate sees a percentage. | A retry walks the Segments, skips the saved ones, and runs only the Steps after the persisted status. The percentage is computed from the persisted Step count, so a fresh process answers the same number. |
| 4. It is not possible to perform multiple uploads and analyze multiple profiles | TC-05. One active Ingestion per Account, one analysis at a time. | A partial unique index on the active Ingestions of an Account enforces it in the database, and one on the active Curations does the same for Profile Curation. |
| 5. All AI analysis layers must run sequentially; the next one only runs once the previous one has been completed | TC-06. The pipeline is a sequence, and each layer persists its output before the next starts. | ADR-0009. The pipeline state is what tells the frontend which step is available. |
| 6. Before any AI analysis, we must ensure the use of RAG to optimize token consumption | TC-07. Every layer retrieves the relevant Statements first and passes only those to the LLM, never the full Profile. | pgvector embeddings of the Statements, retrieval scoped by Account, rejected Statements left out (ADR-0005, ADR-0024). |
| 7. Every AI analysis after Profile Curation reads Statements, never the Profile or the extracted text | TC-08. Statements are the only view of the Candidate a later layer gets. | ADR-0024. The extracted text stays as an auditable fallback and is never read again by a later layer. |
| 8. The Candidate supplies their own Model Key for generation; the platform embeds on its own key | TC-09. The platform holds no generation key and no balance; embeddings are its only AI spend. | ADR-0023. The key is stored per Account and chosen on [Design: Choose your AI](Design-Choose-your-AI). |

## Sign up and sign in

The two bottom lanes of the same diagram are the Account flows, FR-01. There are no passwords: a 6-digit One-Time Code, sent by email, expires 10 minutes after it is sent and is used at most once (ADR-0016).

| Lane | Steps |
| --- | --- |
| Sign Up | Email → Send code by e-mail → Create account information → Sign in → Keep Session (12h) |
| Sign In | Email → Send code by e-mail → Save session → Go to app |

The **Account Data** panel is the Account Information the Candidate gives at sign up: Name, Last name, E-mail, Phone (with country code), Address (optional). It is part of the Account, not of the Profile, and its schema lives in `packages/shared`.

The **Technical Decision** panel, "Use Next Auth + Resend (e-mail)", is ADR-0016: Auth.js runs the One-Time Code flow inside the web app and opens a database Session that expires 12 hours after sign in, and Resend delivers the email. Verifying the first code for an email is what creates the Account.

The screens, copy, tokens, and components of these flows are on [Design: Account](Design-Account).

## Resume upload and the Profile

The upload and the Profile review steps of the journey have their own design pages. The Candidate uploads a Resume PDF, watches the Profile being built, and reviews the result before the journey moves on.

| Page | What it defines |
| --- | --- |
| [Design: Resume Upload](Design-Resume-Upload) | The upload step: drop zone, the live pipeline with its percentage, the Profile data checklist, the done and failed states, and the maintainer's system design of the upload flow |
| [Design: Profile](Design-Profile) | The Profile page: completeness, contact, languages, certifications, the review notice for low confidence fields, the experience timeline, projects, and grouped skills |

Behind the pages, the file goes from the browser straight to object storage through a presigned URL, a worker reads it and splits it into Segments, the Candidate's Model reads each Segment and rules keep only what the text says, and each Segment becomes one Profile part: the Basic Profile, one Experience, one Education entry, one Project, the Skills, the Languages, the Certifications. Name, e-mail, and phone stay on the Account; they are never written into the Profile. How the pipeline is built is in the repository's architecture document, not here.

## Profile analysis: the Curation

Between the confirmed Profile and anything to do with a Job Description there is one layer that runs **once per Profile**, and everything after it reads what that layer produced.

![The AI Profile Analysis lane: create curation units, BullMQ, the CurationRunner, schema validation, reconciliation, pgvector embedding](design/ai/system-design.png)

Rule-based extraction gives the Profile structure but not meaning. A line that reads "reduced listing response time from 4s to 400ms by restructuring the queries" carries no dictionary term, yet it is the strongest evidence in the Resume. Deciding where an achievement begins and ends is a judgement, which is what the model is for. Because this runs once and its output is reused by every later analysis, it is the cheapest place in the system to spend tokens.

| Box | What it does |
| --- | --- |
| Profile confirmed and Model Key stored? | Curation starts once the Profile is confirmed and a Model Key is stored, whichever comes last (ADR-0024). Curating fields the Candidate has not reviewed would anchor Statements in text that is about to be corrected, and without a key there is no Model to read with. Otherwise there is no Curation yet, and the Job Description steps stay locked. |
| Create Curation Units | One Curation Unit per Experience, one per Project, one across everything, and one summary, all written in the transaction that completes the trigger, the confirmation or the stored key, so the work is recorded and progress has a denominator immediately. |
| BullMQ (profile-curation) | The job is added after the commit, never inside it, with the job id equal to the Curation id so every enqueue is idempotent (ADR-0020). |
| Worker (CurationRunner) | Model calls take tens of seconds and may retry, so they never run inside an HTTP request. The API process registers no processor. |
| Deterministic Logics | Career duration with overlapping periods counted once, duration per company, and the counts of the Profile parts, computed by pure functions and injected into the prompt as facts. The model judges; it never counts years. |
| Langchain (LLM and Roles) | One call per unit (ADR-0004). Units run three at a time and the summary unit runs last, because it reads what the others produced. |
| Schema Validation | Every response is validated against a Zod schema in `packages/shared` (ADR-0011) and each Statement's Evidence is resolved against the Profile. A Statement citing a line that does not exist is discarded, which is how a hallucination is caught. |
| Fail / Store the reason in DB | A timeout, a rate limit, invalid JSON and a truncated response are one event: the call produced no usable output. The reason is stored on the unit row, never on the queue. |
| Attempt is less than max? | Below the limit the job is retried and the runner resumes from the first unsaved unit. At the limit the Curation fails with a reason the Candidate can read. |
| Reconciliation | The repeatable job enqueues a queued Curation with no live job and settles one left running by a worker that died, so a Candidate is never locked out by a row nobody will ever finish. |
| All Unit Saved? / Pgvector embedding | Only when every unit is saved are the Statements embedded, scoped by Account (ADR-0005). A partial Curation never answers a Job Description query with half a Candidate. |
| New Ingestion | A new Resume supersedes the Curation and deletes its Statements and embeddings in the transaction that replaces the Profile rows. Otherwise the Profile on screen is new while retrieval still answers from the old Resume, silently. |

What is stored is the point of the layer. A **Statement** is a self-contained sentence about the Candidate that reads correctly with nothing around it, carrying **Evidence** — a pointer back to the Experience, Project, or span of text it was drawn from — plus the prompt version and the model version that produced it. The extracted text stays where it is as an auditable fallback and is never read again by a later layer.

The Candidate chooses the provider and the pinned model and supplies their own key; the platform holds no generation key and no balance. The screens are [Design: Choose your AI](Design-Choose-your-AI) and [Design: AI Analysis](Design-AI-Analysis).

## The Job Analysis

A Job Analysis is one run of the analysis of one Job Description against the Candidate's current Curation. It is made of three Layers that run strictly in order, each persisting its output before the next starts: Requirement Match, the ATS Score, and the Resume Builder. The decisions behind it are in the ADR of #195. How it reads for the Candidate is on [Design: Job Analysis](Design-Job-Analysis).

![The Job Description lane: the queue, the Job Analysis runner, retrieval over Statements and Facts, the three Layers, citation and schema checks, reconciliation](design/system/04-job-description-lane.png)

| Box | What it does |
| --- | --- |
| Job Description | The Candidate pastes the text of the position (FR-05). It is kept as pasted and never updated, and the same text pasted twice by one Account is one Job Description. It stays locked until a Curation has completed. |
| BullMQ (job-analysis) | Starting a Job Analysis records it and its three Layers in one transaction, then adds one job whose id is the Job Analysis id, after the commit (ADR-0020). One Job Analysis per Account runs at a time, and none starts while an Ingestion or a Curation is active (TC-05). |
| Worker (Job Analysis runner) | Model calls take tens of seconds and may retry, so they run on the worker, never inside an HTTP request. |
| Langchain | Orchestrates each Model call (ADR-0004) on the Candidate's own Model Key (ADR-0023). |
| Get Statements and Facts | A Job Analysis reads the Candidate through the Curation only: Statements, each with its Evidence, and Facts, recorded by code when the Curation completes (years of experience, each Education, Certification, Language and Skill). Never the Profile or the extracted text (TC-08). |
| Run the Layers in order / RAG over Statements + Facts | Before a Model call, the Statements closest to what the Layer needs are retrieved, from the current Curation only, never a rejected one, and always filtered by Account (TC-07). |
| 1. Requirement Match | The Model reads the Job Description into Requirements, each required or preferred and quoted from it, and matches them to the Statements and Facts. A Match cites the Statement or Fact it rests on; a Requirement with no Match is a Weakness, one with a Match a Strength (FR-06). |
| 2. ATS Score | A number from 0 to 10, calculated by a versioned rule set from the Strengths and Weaknesses, with no Model call: a required Requirement weighs twice a preferred one (FR-07). |
| 3. Resume Builder | Runs only when the ATS Score is below 8, otherwise it is skipped and the Job Analysis still completes. It writes a Rebuilt Resume in which every sentence cites a Statement or a Fact, and a Weakness is never claimed (FR-07). |
| Citation check / Schema Validation | Every response is validated against a Zod schema in `packages/shared` (ADR-0011), and anything citing a Statement or Fact the Layer was not given is dropped, which is how a hallucination is caught. |
| Copy the cited Statements and Facts / Store each Layer output | Each Layer persists its output with a copy of every Statement and Fact it cites, so a Job Analysis stays readable after a new Resume replaces the Curation it read. |
| Fail / Store the reason in DB / Attempt is less than max? | A failed Layer is retried and the runner resumes at the first unfinished Layer, never from zero. At the limit the Job Analysis fails with a reason the Candidate can read. |
| Reconciliation | The existing repeatable job re-enqueues a queued Job Analysis with no live job and settles one left running by a worker that died. |

There is no cache of earlier answers. A Job Analysis of the same Job Description is allowed again only when something it read has changed since the newest completed one: the Curation, a Statement review, the Model Choice, a prompt version, or the ATS rule set version.

The detailed drawing, `arch/job-analysis-pipeline.drawio`, shows the same run with every start refusal, the Layer execution cycle, the states, and the tables:

![The Job Analysis pipeline: frontend, API start gates, the queue and reconciliation, the worker, the three Layers, their execution cycle, and the data](design/system/05-job-analysis-pipeline.png)

## The AI pipeline

The first two services below, Resume ATS Level and Resume Builder, are drawn in detail by the Job Description lane in [The Job Analysis](#the-job-analysis). Where this overview and the lane differ, the lane is what the ADR of #195 settles.

![AI pipeline: from a Job Description through RAG, LangChain, and the LLM to the five services](design/system/03-ai-pipeline.png)

This diagram is one run of the analysis for one Job Description, read from the top right down the centre. The left column is what each service is asked to do, in the maintainer's words.

### From the Job Description to the LLM

| Box | What it does |
| --- | --- |
| Authorization | The run belongs to a signed-in Candidate. Every request carries the Session, and a Candidate can only read and write their own entities. Retrieval is scoped by Account, so nothing crosses from one Candidate to another. |
| Job Descriptions (User provides) | The Candidate pastes the Job Description (FR-05). It is the Core input of the run. |
| Saving in DB | The Job Description is stored and embedded in pgvector (ADR-0005). The arrows returning to this box from the left column are each service writing its output back before the next one starts (TC-06). |
| RAG | Before any analysis, the relevant Statements, Job Description, and previous applications are retrieved from pgvector (TC-07). Only what is retrieved reaches the LLM. No layer here reopens the Profile or the extracted text: they read the Curation. |
| Langchain | Orchestrates the run (ADR-0004). It holds the tools, calls the LLM with the retrieved context, and calls the tools the LLM chooses. |
| LLM | The language model behind LangChain. Services never reference the provider directly. The Candidate chooses the provider and the pinned model for their Account and supplies their own key. The local stack and CI select a deterministic fake by platform configuration, which is what lets them run with no credentials. |
| Call Tools | Each tool wraps one business service. The LLM asks for the tool; the tool runs the service. |
| Call Services (BL) | The five services of the Business Logic, in the order drawn. |

### The five services

They run top to bottom, one after the other, and each persists its result before the next starts:

| Service | Rule | Requirement |
| --- | --- | --- |
| Resume ATS Level | Based on ATS rules, check the Candidate's Resume against that specific Job Description and score it from 0 to 10. Which rule set, and whether it is versioned, is an open question. | FR-07 |
| Resume Builder | If the ATS score is below 8, help the Candidate create an updated Resume for that Job Description from their Experiences, Projects, and Basic Profile. A score of 8 or more skips this step. | FR-07 |
| Learning with job applications | Based on the Candidate's previous job applications, define what they should learn to improve their chances of getting hired. The result is stored as Learnings. | FR-08 |
| Learn with A.I | Based on the list of Learnings, create a fully structured study plan with content to learn. | FR-08 |
| Apply Helper | Send the Candidate a cover letter for that specific Job Description, together with the Resume and the study plan. | FR-10 |

After the pipeline come the two steps the journey adds on top of it: the mock interview (FR-09) and the preparation summary with success rates (FR-11). What "success rate" means numerically is an open question in the requirements.

## How the diagrams are kept current

The diagrams are drawn by the maintainer in draw.io. The source is `arch/hgh.drawio` in the repository, with the Job Analysis drawn in detail in `arch/job-analysis-pipeline.drawio`; this wiki holds the exports under `design/system/` and, for a single step's lane, next to that step's design page:

| Export | Draws |
| --- | --- |
| `design/system/01-system-overview.png` | Backend entities, Core, Business Logic, and the frontend moves |
| `design/system/02-application-flow.png` | The application flow, the functional requirements, the technical details, and the sign up and sign in lanes |
| `design/system/03-ai-pipeline.png` | One run of the AI pipeline for a Job Description |
| `design/system/04-job-description-lane.png` | The Job Description lane: the queue, the Job Analysis runner, the three Layers, the checks, and reconciliation |
| `design/system/05-job-analysis-pipeline.png` | The whole of `arch/job-analysis-pipeline.drawio`: the start gates, the Layer execution cycle, the states, and the tables |
| `design/resume/system-design.png` | The Upload Resume PDF lane: the browser, the API, Redis, the worker, RustFS, PostgreSQL, and the Profile data; embedded on [Design: Resume Upload](Design-Resume-Upload) |
| `design/ai/system-design.png` | The AI Profile Analysis lane: the Curation Units, the queue, the CurationRunner, schema validation, reconciliation, and the pgvector embedding; embedded above and on [Design: AI Analysis](Design-AI-Analysis) |

The design changes every time the product does. A change follows the same path as any other change:

1. An issue in the GitHub Project drives it and names what changes in the design and why.
2. The `.drawio` source is updated in the repository through a pull request, together with the document the change touches: `docs/product/requirements.md` for a flow or a rule, `docs/architecture.md` for how it is built, a new ADR for a decision that supersedes an old one.
3. The changed diagrams are exported as PNG, pushed to this wiki under `design/system/` with a Conventional Commit that references the issue, and the walkthrough on this page is updated so every new box is explained.
4. Tasks that depend on the changed part are updated in the same move.

| Diagram version | Issue | What changed |
| --- | --- | --- |
| September 2026 | #38 | First publication of the three diagrams with the walkthrough |
| September 2026 | #125 | The AI Profile Analysis lane added, the drawio source renamed to `arch/hgh.drawio`, and the AI pipeline walkthrough rewritten to start from Statements |
| September 2026 | #125 | `02-application-flow.png` and `03-ai-pipeline.png` re-exported from `arch/hgh.drawio`: the journey without LinkedIn, with the Model Key, Profile Curation, and the Statements, and the functional requirements and technical details panels that follow them |
| September 2026 | #192 | `02-application-flow.png` re-exported with the Model Key before the upload and the A.I ATS step; the Job Description lane (`04`) and the Job Analysis pipeline (`05`) added, both drawn to the ADR of #195 |

## Pages

| Page | What it holds |
| --- | --- |
| [Design: Account](Design-Account) | Sign in and sign up: screens, copy, tokens, components by stage, open points |
| [Design: Resume Upload](Design-Resume-Upload) | The upload step: states, copy, the pipeline the Candidate sees, tokens, components by stage, open points |
| [Design: Profile](Design-Profile) | The Profile review page: cards, copy, tokens, components by stage, open points |
| [Design: Choose your AI](Design-Choose-your-AI) | The provider and key step: providers, the pinned model, the index, the key, what is deliberately absent, open points |
| [Design: AI Analysis](Design-AI-Analysis) | The Curation as the Candidate sees it: the gate, running, failed and completed states, the Statements with their Evidence, open points |
| [Design: Job Analysis](Design-Job-Analysis) | How a Job Analysis works for the Candidate: the Layers, what the score measures, the start refusals, the states, and the system design; the screens follow in #207 |
| [Guide: Walk the upload API](Guide-Walk-the-upload-API) | Take a PDF to a confirmed Profile by hand in Swagger UI, one screenshot per step; the Playwright API scenario is its automated twin |

Design pages are named `Design-<Feature>` with their screenshots under `design/<feature>/`; guides are named `Guide-<Topic>` with theirs under `guides/<topic>/`. The system design exports live under `design/system/`.

## What never goes here

This wiki is public. It holds no secrets, credentials, non-public URLs or hostnames, Candidate data, or details of infrastructure, security, or performance. Those belong in the repository, or nowhere.

## How to change a page

Every change is driven by an issue in the GitHub Project, like a code change. Announce the change on the issue, clone `git@github.com:braydevkin/helpmegethired.wiki.git`, edit the page, and push with a Conventional Commit message that references the issue, for example `docs(design): update the done screen copy (#34)`. Editing is restricted to collaborators.
