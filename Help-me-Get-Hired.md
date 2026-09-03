# Help Me Get Hired wiki

The design definitions, screenshots, and guides of [Help Me Get Hired](https://github.com/braydevkin/helpmegethired). The repository holds everything the code is held to and everything about how it is built: the glossary (`CONTEXT.md`), the product vision and requirements, the architecture, the Architecture Decision Records, the workflow, and the release notes. The boundary is written in [docs/workflow.md](https://github.com/braydevkin/helpmegethired/blob/develop/docs/workflow.md#where-documentation-lives).

## Pages

| Page | What it holds |
| --- | --- |
| [Design: Account](Design-Account) | Sign in and sign up: screens, copy, tokens, components by stage, open points |

Design pages are named `Design-<Feature>` with their screenshots under `design/<feature>/`; guides are named `Guide-<Topic>`.

## What never goes here

This wiki is public. It holds no secrets, credentials, non-public URLs or hostnames, Candidate data, or details of infrastructure, security, or performance. Those belong in the repository, or nowhere.

## How to change a page

Every change is driven by an issue in the GitHub Project, like a code change. Announce the change on the issue, clone `git@github.com:braydevkin/helpmegethired.wiki.git`, edit the page, and push with a Conventional Commit message that references the issue, for example `docs(design): update the done screen copy (#34)`. Editing is restricted to collaborators.
