# Design: Account

Sign in and sign up.

The visual definition of FR-01. It records the design the way it was made, so a contributor can implement, review, and test the Account pages from this page alone. The frontend tasks of the Account and Profile milestone (#32, #33, #34) build against it; the authentication task (#30) and the email delivery task (#31) follow the system design it records.

## Sources

| Source | Where | Role |
| --- | --- | --- |
| Published design | https://claude.ai/code/artifact/3c2ed389-2d32-4848-a286-fc89eea2fca3 | The design as reviewed: `Auth.dc.html`, a single screen with every state. The editable project stays with the maintainer; only published artifacts are linked here. |
| System design | `design/account/system-design.png` | The flow, the Account data, and the technical decision, drawn by the maintainer. |
| This page and `design/account/` | GitHub Wiki | The definition the code is held to. |

When the design changes in the tool, the change is announced on the issue that drives it, this page changes with it, and the tasks that depend on the changed part are updated. The screenshots were rendered from `Auth.dc.html` with Playwright at 1440 x 900 (desktop) and 390 x 844 (mobile, brand panel off), at device scale 2.

## What the design decides

- **No passwords.** A Candidate signs in and signs up with an email and a 6-digit one-time code that expires in 10 minutes. The brand panel says it in its footer: "No passwords. We send a one-time code every time." This supersedes ADR-0013; the decision is written as ADR-0016 in #30 (see System design below).
- **Sign in is two screens**: email, then code. Success goes to the journey.
- **Sign up is three steps plus a done screen**: email, code, identity (name, last name, verified email, phone, optional address), then "You're in".
- **One layout for every screen**: a dark green brand panel on the left with the tagline and three claims, and a centred 440px form column on the right that rises into view.

## System design

![System design: sign up and sign in flows, Account data, technical decision](design/account/system-design.png)

The maintainer's system design fixes what the screens leave open:

| Decision | Value | Where it lands |
| --- | --- | --- |
| Sign up | Email → send code by email → create account information → sign in → keep the Session | #34 pages, #30 authentication |
| Sign in | Email → send code by email → save the Session → go to the app | #33 pages, #30 authentication |
| Account data | Name, Last name, E-mail, Phone (with country code), Address (optional) | `AccountSchema` in `packages/shared`, `accounts` table (#30) |
| Session length | 12 hours | Auth.js session `maxAge` (#30); replaces the 30 days of ADR-0013 |
| Technical decision | Auth.js (NextAuth) in `apps/web` for the one-time code flow and the Session; Resend delivers the email | ADR-0016 (#30), Resend adapter and local fallback (#31) |

How the decision maps onto the stack:

- **Auth.js owns the code and the Session.** The email provider generates a 6-digit code instead of a magic link (`generateVerificationToken`), stores its hash with a 10 minute expiry, and sends it through Resend (`sendVerificationRequest`). Verifying the code opens a database Session that expires 12 hours after sign in. Auth.js keeps its rows in our PostgreSQL through a Kysely adapter over our own tables, so the vocabulary stays ours: `accounts` is the Candidate identity, not a provider link.
- **The API keeps the Session guard.** `apps/web` still calls the API from the server and forwards the Session token as `Authorization: Bearer`. `SessionGuard` validates the token against the same `sessions` table Auth.js writes, so every protected route keeps working and nothing is issued twice. The password endpoints, `PasswordHasher`, and `CredentialsSchema` go away.
- **Account information is a step after the code.** Verifying the code is the sign in; the "create account information" step runs with that Session, and the app opens once the data is saved. A signed-in Account without a name is sent to that step from any authenticated path.
- **Local stack and CI need no Resend key.** Without `AUTH_RESEND_KEY`, the sender logs the code and keeps the last one per email readable through a development-only route so Playwright can finish the flow. With the key, Resend sends it.

## Flow

```
/sign-in
┌──────────────┐  Send code    ┌──────────────┐  Verify
│ Welcome back │ ────────────▶ │ Check inbox  │ ────────▶ /journey
│ email        │               │ 6 digits     │
└──────────────┘               └──────────────┘
       │ Create an account            ▲ Change email
       ▼                              │
/sign-up
┌──────────────┐  Send my code ┌──────────────┐  Verify   ┌──────────────┐  Create   ┌──────────┐
│ Step 1 of 3  │ ────────────▶ │ Step 2 of 3  │ ────────▶ │ Step 3 of 3  │ ────────▶ │  Done    │ ──▶ /journey
│ email        │               │ 6 digits     │           │ identity     │           │          │
└──────────────┘               └──────────────┘           └──────────────┘           └──────────┘
       │ Sign in
       ▼
    /sign-in
```

Sign in and sign up share the email and code screens; only the copy and the progress bar differ. Behind both is the same Auth.js pair: send the code, verify the code. Step 3 is the only screen that needs a Session.

## Screens

Copy is quoted verbatim. Implementation and end-to-end tests use these strings.

### 1. Sign in

![Sign in](design/account/01-sign-in.png)

| Element | Value |
| --- | --- |
| Eyebrow | `WELCOME BACK` |
| Title | `Sign in to keep going` |
| Lead | `Enter the email you signed up with and we'll get you straight back in.` |
| Field | `Email address`, placeholder `you@email.com`, `type="email"`, `autocomplete="email"` |
| Primary button | `JOIN` (see open point 1) |
| Divider | `NEW HERE?` |
| Secondary button | `Create an account` → sign up step 1 |
| Enter key | Submits the form |
| Validation | Email format checked before sending; error `Enter a valid email address.` under the field |

![Sign in with an invalid email](design/account/06-sign-in-error.png)

Submitting goes to the code screen (screen 3) with the sign in copy, and a valid code goes to `/journey`.

### 2. Sign up, step 1 of 3: email

![Sign up step 1](design/account/02-sign-up-email.png)

| Element | Value |
| --- | --- |
| Progress | 3 bars, 1 filled |
| Eyebrow | `Step 1 of 3` |
| Title | `Let's get you hired` |
| Lead | `We'll send a 6-digit code to confirm it's really you. No password to remember.` |
| Field | `Email address`, placeholder `you@email.com` |
| Primary button | `Send my code` |
| Footer | `Already have an account? Sign in` → `/sign-in` |
| Validation | As on sign in |

### 3. Step 2 of 3: code

![Sign up step 2](design/account/03-sign-up-code.png)

| Element | Value |
| --- | --- |
| Progress | 3 bars, 2 filled (sign in shows no progress bar) |
| Eyebrow | `Step 2 of 3` |
| Title | `Check your inbox` |
| Lead | `We sent a 6-digit code to **{email}**. It expires in 10 minutes.` |
| Input | 6 boxes, `inputmode="numeric"`, `maxlength="1"`, `aria-label="Verification digit"`, first box focused on arrival |
| Primary button | `Verify and continue` |
| Back | `← Change email` returns to the email screen |
| Resend | `Resend in 0:42` (countdown, see open point 9) |
| Validation | All six digits required; error `Enter all 6 digits of your code.` |

Code input behaviour from the design source:

- Typing a digit fills the box and moves focus to the next one.
- Pasting several digits fills the boxes from the current one onwards and focuses the box after the last filled one.
- Backspace in an empty box clears the previous box and moves focus back.
- Left and right arrows move focus without changing values.
- Enter submits.

### 4. Step 3 of 3: identity

![Sign up step 3](design/account/04-sign-up-profile.png)

![Sign up step 3, filled](design/account/04b-sign-up-profile-filled.png)

| Element | Value |
| --- | --- |
| Progress | 3 bars, 3 filled |
| Eyebrow | `Step 3 of 3` |
| Title | `Tell us who you are` |
| Lead | `This is what recruiters see first, so keep it as it appears on your résumé.` |
| Column width | 480px on this screen (440px elsewhere) |
| `Name` | Text, `autocomplete="given-name"`, placeholder `Ana` |
| `Last name` | Text, `autocomplete="family-name"`, placeholder `Ferreira`, side by side with Name |
| `Email` | Read-only value from step 2 on a tinted background with the `VERIFIED` badge inside the field |
| `Phone` | Dial code select (132px) beside a `type="tel"` input, `autocomplete="tel-national"`, placeholder `912 345 678` |
| `Address` `Optional` | Text, `autocomplete="street-address"`, placeholder `City, country`, hint `Helps us surface roles near you and flag relocation offers.` |
| Primary button | `Create my account` |
| Footer | `By continuing you agree to our Terms and Privacy Policy.` with both as links |
| Validation | `Name and last name are required.`; `Enter a phone number we can reach you on.` when fewer than 6 digits |

Dial codes in the design, in order, default `+351`: `+351`, `+55`, `+1`, `+44`, `+34`, `+49`, `+33`, `+91`. Each option shows a flag emoji before the code (see open point 6).

### 5. Done

![Done](design/account/05-done.png)

| Element | Value |
| --- | --- |
| Mark | 72px rounded square, tinted, with a check |
| Title | `You're in, {name}` |
| Lead | `Your profile is live. Next up: pick a target role and we'll build your first practice interview.` (see open point 3) |
| Primary button | `Go to my dashboard` → `/journey` |

### Mobile

The design has no responsive rules. At 390px the brand panel, sized at 42% of the width, breaks the tagline one word per line. The proposed default (open point 10) hides the panel below 900px and gives the form column the full width:

| Sign in | Code | Identity |
| --- | --- | --- |
| ![Sign in on mobile](design/account/01-sign-in-mobile.png) | ![Code on mobile](design/account/03-sign-up-code-mobile.png) | ![Identity on mobile](design/account/04-sign-up-profile-mobile.png) |

## Layout and brand panel

- Page: `display: flex; min-height: 100vh; background: #FFFFFF`.
- Brand panel: `flex: 0 0 42%; max-width: 620px; background: #06301F; color: #EAF6EF; padding: 56px 56px 48px`, a column with the logo at the top, the message in the middle, and the footer line at the bottom. A radial glow (`radial-gradient(circle at 30% 30%, rgba(46,204,113,0.28), rgba(6,48,31,0) 70%)`, 520px circle) sits in the bottom right corner, clipped by `overflow: hidden`.
- Logo: 30px square, radius 9px, `#2ECC71` background, `H` in `#06301F` at 15px/800, followed by the brand name at 16px/700.
- Message: title 44px, lead 17px in `#A9C9B7`, three claims at 15px in `#D6EBE0`, each with a 22px circle (`rgba(46,204,113,0.16)` background, `#2ECC71` check).
- Footer line: 13px in `#7FA894`.
- Form column: `flex: 1 1 auto`, centred, `padding: 48px 32px`; the card is `max-width: 440px` and animates with `riseIn` (opacity 0 → 1, translateY 10px → 0, 380ms, `cubic-bezier(0.22, 0.85, 0.3, 1)`).

Brand panel copy:

| Element | Value |
| --- | --- |
| Brand name | `Help me get hired` |
| Tagline | `Show up to the interview already prepared.` |
| Lead | `Practice the interviews, sharpen the résumé, and track every application in one place.` (see open point 2) |
| Claims | `Mock interviews with instant feedback`, `Role-matched résumé rewrites`, `Application tracker that nudges you` (see open point 2) |
| Footer | `No passwords. We send a one-time code every time.` |

## Tokens

Values are taken from the design source. The implementation declares them once as CSS custom properties (#32) and the review diffs them against this table.

### Colour

| Token | Value | Used for |
| --- | --- | --- |
| `ink` | `#0F1A14` | Body text, titles, secondary button text |
| `text-muted` | `#5F7268` | Leads, helper text, "Change email" |
| `text-label` | `#33473C` | Field labels, read-only field text |
| `text-placeholder` | `#9AAFA3` | Placeholders, "Optional", divider label, hints, footer note |
| `brand` | `#0E7C4A` | Primary button, eyebrow, links, focus border, filled progress |
| `brand-hover` | `#0A6239` | Primary button hover |
| `brand-deep` | `#06301F` | Brand panel background, logo letter, link hover |
| `accent` | `#2ECC71` | Logo mark, claim checks |
| `brand-tint` | `#E4F4EB` | VERIFIED badge background, done mark |
| `surface-tint` | `#F3FAF6` | Secondary button hover |
| `field-readonly` | `#F5F8F6` | Read-only email field |
| `border` | `#DDE5E0` | Inputs, secondary button |
| `divider` | `#E7EDE9` | Divider lines, empty progress bars |
| `focus-ring` | `rgba(14, 124, 74, 0.12)` | 4px ring on focus |
| `error` | `#C0392B` | Validation and API messages |
| `panel-text` | `#EAF6EF` | Brand panel default text |
| `panel-lead` | `#A9C9B7` | Brand panel lead |
| `panel-claim` | `#D6EBE0` | Brand panel claims |
| `panel-footer` | `#7FA894` | Brand panel footer |

### Type

Family: `Manrope, ui-sans-serif, system-ui, sans-serif`, weights 400 to 800, antialiased, `text-wrap: pretty`.

| Role | Size | Line height | Weight | Letter spacing |
| --- | --- | --- | --- | --- |
| Brand tagline | 44px | 1.06 | 800 | -0.035em |
| Screen title | 34px | 1.1 | 800 | -0.03em |
| Done title | 32px | 1.12 | 800 | -0.03em |
| Brand lead | 17px | 1.5 | 400 | 0 |
| Lead | 16px | 1.5 | 400 | 0 |
| Input text, primary button | 16px | 1 | 400 / 700 | 0 (sign in button 0.04em) |
| Brand name | 16px | 1 | 700 | -0.01em |
| Secondary button, step 3 inputs | 15.5px | 1 | 700 / 400 | 0 |
| Claims, dial code select | 15px | 1 | 400 / 600 | 0 |
| Footer link line, back link, resend | 14px | 1 | 400 / 700 | 0 |
| Error message | 13.5px | 1 | 600 | 0 |
| Eyebrow | 13px | 1 | 700 | 0.1em, uppercase |
| Label, brand footer | 13px | 1 | 700 / 400 | 0 |
| Hint, "Optional", divider label, terms | 12.5px | 1.55 | 400 / 600 | 0 |
| VERIFIED badge | 11.5px | 1 | 800 | 0.06em |
| Code digit | 24px | 1 | 700 | 0 |

### Controls and spacing

| Element | Value |
| --- | --- |
| Input (email screens) | height 54px, padding 0 16px, border 1.5px `border`, radius 12px, white |
| Input (step 3) | height 52px, padding 0 14px, otherwise the same |
| Code box | height 62px, flex 1, gap 10px, centred text |
| Focus | border `brand`, box shadow `0 0 0 4px focus-ring`, transition 140ms |
| Primary button | height 54px, radius 12px, `brand` background, white 16px/700, hover `brand-hover`, active `scale(0.99)`, transition 140ms |
| Secondary button | height 52px, radius 12px, white, border 1.5px `border`, hover border `brand` and `surface-tint` background |
| Dial code select | width 132px, height 52px, padding 0 10px, 15px/600 |
| Progress bar | 3 bars, height 4px, radius 999px, gap 8px, 26px below |
| Eyebrow to title | 10px; title to lead 10px; lead to first field 30 to 32px |
| Label to input | 8px; field to field 16px; error 10 to 14px below its field |
| Button above | 20 to 24px; divider block margin 28px 0; footer line 16 to 24px above |
| VERIFIED badge | padding 5px 9px, radius 999px, 12px from the right edge |
| Done mark | 72px, radius 22px, 26px below |
| Radii | 12px controls, 9px logo, 22px done mark, 999px pills |

## Components

The implementation follows atomic design (ADR-0015). This is the inventory of the design, by stage, so #32, #33, and #34 build the same pieces and the review can check the component tree against it. A component that turns out to belong to another stage moves there, and this table moves with it.

| Stage | Components |
| --- | --- |
| Atoms | Primary button, secondary button, text input, select, label, eyebrow, hint, error message, progress bar, badge (`VERIFIED`), logo mark, code box (one digit) |
| Molecules | Field (label, input, hint, error), code input (six code boxes with the paste, backspace, and arrow behaviour of screen 3), phone field (dial code select beside the tel input), verified email field (read-only input with the badge inside), labelled divider (`NEW HERE?`), screen heading (eyebrow, title, lead), resend countdown |
| Organisms | Brand panel, email form (screens 1 and 2), code form (screen 3), identity form (screen 4), done card (screen 5) |
| Templates | Account template: brand panel beside the centred form column, panel hidden below 900px, `riseIn` on the column |
| Pages | `/sign-in` (#33), `/sign-up` (#34) |

The email form and the code form are one organism each: sign in and sign up render them with different copy and with or without the progress bar. The done card is rendered by the sign up page after step 3; it has no route of its own.

## Mapping to the product and the stack

| Design | Implementation |
| --- | --- |
| Email then code, for sign in and sign up | Auth.js email provider in `apps/web` with a 6-digit code sent by Resend (#30, #31); the API password endpoints and `PasswordSchema` are removed |
| Step 3 identity | `PATCH /auth/account` in `apps/api` with name, last name, phone (country code and national number), optional address (#30) |
| Session after verify | Auth.js database Session, 12 hours, in the `sessions` table; forwarded to the API as `Authorization: Bearer` and validated by `SessionGuard` against that table (#30) |
| Sign in success, "Go to my dashboard" | `/journey`; there is no dashboard route |
| Field validation before sending | Zod schemas from `packages/shared`, as today |
| Screens, layout, tokens | `apps/web` `(account)` route group, `globals.css` tokens, the atoms, molecules, organisms, and template listed under Components (#32), pages (#33, #34) |
| Vocabulary | The person is a Candidate, the identity is an Account, "profile" in the design copy means the Account identity, not the Profile built by ingestion |

## Open points

Each has a proposed default. The task that resolves it either confirms the default or records the alternative here.

| # | Point | Proposed default | Resolved in |
| --- | --- | --- | --- |
| 1 | The sign in primary button reads `JOIN`, which reads as sign up, and its letter spacing differs from every other button. | Label it `Send my code`, as on sign up, with the standard letter spacing. | #33, default confirmed: the sign in button reads `Send my code` with the standard letter spacing |
| 2 | The brand lead and the third claim promise "track every application in one place" and an "Application tracker that nudges you". No functional requirement covers an application tracker. | Lead: `Practice the interviews, sharpen the résumé, and understand the reasoning behind every step.` Third claim: `A study plan built from your gaps` (FR-08). The first two claims map to FR-09 and FR-07 and stay. | #32, default confirmed: the brand panel organism ships this copy |
| 3 | The done lead says "pick a target role and we'll build your first practice interview". The journey's next step is uploading the Resume PDF (FR-02). | `Your account is ready. Next up: upload your résumé and we'll build your Profile from it.` | #34, default confirmed: the done lead ships as proposed |
| 4 | Where name, last name, phone, and address live. | Settled by the system design: the Account holds name, last name, e-mail, phone with country code, and optional address. Ingestion pre-fills the Basic Profile name from the Account when the Resume does not state it. | #30 |
| 5 | The `Address` field asks for `City, country`. | Settled by the system design: the field is `address`, optional, label and placeholder as designed. | #30, #34, default confirmed: `address`, optional, label and placeholder as designed |
| 6 | Dial codes are a fixed list of eight with flag emoji. Flags depend on the platform emoji font (they render as empty boxes on Linux without one). | Ship the eight codes in `packages/shared` as the allowed values, default `+351`, and show the ISO country code as text (`PT +351`) instead of a flag. | #34, default confirmed: eight codes and the default in `packages/shared`, shown as `PT +351` |
| 7 | `Terms` and `Privacy Policy` have no documents or routes, and the licence is still a pending decision. | Leave the sentence out until the documents exist; open a docs issue with the licence decision. | #34, default confirmed: the sentence is left out until the documents exist |
| 8 | Sign in with an email that has no Account. The design shows no screen for it. | Auth.js creates the Account on the first verified code, so known and unknown emails go through the same screens and an email cannot be probed. An Account without a name after verifying is sent to the account information step instead of the journey. | #30, #33, default confirmed: a nameless Account is sent to step 3 from every path |
| 9 | `Resend in 0:42` is static in the design. | A 60 s countdown from the last send, then a `Resend code` link that sends a new code and restarts the countdown; a new code replaces the previous one. | #30, #33, default confirmed: 60 s countdown, then `Resend code` |
| 10 | No mobile layout. | Below 900px hide the brand panel and give the form column the full width with 24px padding; the card keeps its max width. | #32, default confirmed: the account template hides the panel below 900px |
| 11 | Reloading during step 2 or 3. | Step 2 keeps the pending email in a short-lived cookie set when the code is sent; step 3 needs the Session opened by verify, and the proxy sends a signed-in Account without a name to step 3 from any authenticated path. | #34, default confirmed: `pending-email` cookie for step 2, the Session for step 3, the proxy for the redirect |
| 13 | Session length. The design says nothing; ADR-0013 chose 30 days. | Settled by the system design: 12 hours from sign in, after which the Candidate signs in again with a new code. | #30 |
| 12 | Step 3 shows the email as an editable input with a `VERIFIED` badge. | Render it read-only: the verified email is the Account's identity, changing it means verifying again. | #34, default confirmed: the email is read-only with the badge |
