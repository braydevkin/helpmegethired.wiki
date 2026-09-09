# Design: Choose your AI

Pick the model that reads your career, with your own key.

The visual definition of the step that must be done before any analysis runs: the Candidate chooses a provider and a pinned model and supplies their own API key. It records the design the way it was made, so a contributor can implement, review, and test the page from this page alone. The provider page task (#120) builds against it, the key is stored by #110, and the analysis it unlocks is [Design: AI Analysis](Design-AI-Analysis). The decision behind it is #102.

## Sources

| Source | Where | Role |
| --- | --- | --- |
| Published design | https://claude.ai/code/artifact/b2c21c89-f831-4585-9e9d-f276a49d2b0b | The design as reviewed: provider, model, index, key, and the summary. The editable project stays with the maintainer; only published artifacts are linked here. |
| System design | `design/ai/system-design.png` on [Design: AI Analysis](Design-AI-Analysis) | The lane this setup feeds. |
| This page and `design/ai/` | GitHub Wiki | The definition the code is held to. |

The screenshots were rendered from the published design with Playwright at 1440 x 1000 (desktop) and 390 x 844 (mobile), device scale 1.

## What the design decides

- **The Candidate pays their provider, not us.** The key is theirs, the bill is theirs, and the page says so plainly. This is what makes AI analysis affordable for a community project at all.
- **The model is pinned.** A named version, so a Candidate's results are attributable to the version that produced them and a newer version never arrives unannounced.
- **The choice is per Account and applies to everything after it.** Changing it later means running the analysis again.
- **The key is never shown again.** It is stored encrypted, used for one Account, and revocable at the provider at any time.
- **Nothing is claimed that has not been measured.** No cost, no speed, no quality rating.

## Flow

```
Profile confirmed ──▶ /journey/ai ── save key ──▶ /journey/analysis (the analysis starts)
                            │
                            └── no key ──▶ the primary action stays disabled, with the reason shown
```

## Screen

![Choose your AI: provider, pinned model, search index, and the API key](design/ai/01-provider.png)

Copy is quoted verbatim.

| Element | Value |
| --- | --- |
| Header right | `Step 2 · Choose your AI` and the initials avatar |
| Eyebrow | `BEFORE WE ANALYSE` |
| Title | `Which AI should read your profile?` |
| Body | `This choice applies to your whole account — the analysis of your profile and every job you match afterwards. You can change it later, but changing it means running the analysis again.` |
| `Provider` | `Where your profile text is sent for analysis.` One card per provider, with a name, a one-line description and a tag |
| `Model` | `{n} available from {provider}`, with the note `We pin the exact version so your results stay reproducible. When a newer version arrives you decide whether to move.` |
| `Search index` | `How your analysed profile is stored so job matching can find the right parts of it in seconds.` |
| Index warning | `This one is harder to change than the model. Switching it later rebuilds your whole index, which means running the full analysis again.` |
| `Your API key` | `You use your own key and pay the provider directly — we never resell tokens or hold a balance for you.` |
| Key note | `Stored encrypted, used only for your account, and never shown again after saving. Revoke it at the provider any time.` |
| Key link | `Where do I find this?` → the provider's key console |
| `Your setup` | Provider, Model, Search index, API key (`Provided · billed by {provider}` or `Not added yet`), and `Applies to` |
| Primary | `Start the analysis`, disabled until a key is stored |
| CTA hint | `You can close the tab.` |
| Fallback | `Not sure?` with `The recommended pairing is the one we test against. Pick it and move on — you can change the model any time from account settings.` and `Use the recommended setup` |

![Choose your AI on mobile](design/ai/01-provider-mobile.png)

## Phase one scope

The published design offers three providers, several models, and two index sizes. The first release ships **one pairing**: Anthropic with a pinned Claude Sonnet model, and the standard 1536-dimension index. The reason is the database: the embedding dimension is written into the `vector` column, and shipping two of them before either is exercised buys a migration nobody has needed yet.

| In the design | In the first release |
| --- | --- |
| Anthropic, OpenAI, your own server | Anthropic only; the others are marked as not yet available rather than offered and refused |
| Three Claude models, two GPT models, two self-hosted | The pinned Claude Sonnet model only |
| Standard index 1536, High-detail index 3072 | Standard index only, so the selector is not built |
| `Costs you about {amount}`, `Depth`, `Speed`, `Cost` per model | Not built. See below |

## What is deliberately absent

The cost panel and the per-model depth, speed and cost figures are not built, and neither is the sentence `None of them train on your data on our plan`. The project has measured no cost and no latency; a Candidate who pays on their own card must not be quoted a number we invented, and we cannot describe the retention terms of a contract between the Candidate and their provider. In their place the page says what is true: the Profile text goes only to the provider the Candidate chose, using their key, and what that provider does with it is governed by the Candidate's own agreement with them, with a link to it. Decided in #102, built in #120.

## Mapping to the product and the stack

| On screen | In the system |
| --- | --- |
| Provider and model | the Account's model choice (#110) |
| The API key | stored encrypted, never returned by any endpoint, revocable (#110) |
| `Search index` | the pgvector column, fixed at 1536 in the first migration (#109) |
| `Start the analysis` | confirms and creates the Curation (#112) |
| The model catalogue | one versioned module in `packages/shared` (#107) |

## Open points

1. The route is `/journey/ai` in this definition; the journey step naming is settled by #104.
2. Whether a Candidate can change provider and model from account settings after the first Curation, and what that offers them, is only sketched.
3. The wording of the provider terms link per provider is not fixed.
4. Whether an invalid key blocks the step or warns and allows a retry later is settled by #110's validation behaviour.
