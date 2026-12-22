# Project knowledge

Filled by **gather** (repo evidence + interview) after **init** scaffolds these slots, or by humans from known project truth. Agents must not invent answers.

**Gather is not complete** until interview fields (especially Client and Product) are filled. A scan-only passport is a start, not a finish.

Operational Agent Guide: [README.md](README.md). Canonical cross-IDE rules: [../AGENTS.md](../AGENTS.md). Platform leaves (when split): [platforms/](platforms/).

## Client & product

**Awaiting interview.** The evidence scan cannot name the client or product. `gather` is **not complete** until these are answered. Do not invent them. Docker/Make evidence belongs under Layout & start, not here.

- Client: awaiting interview
- Product (one paragraph): awaiting interview
- In scope / out of scope: awaiting interview
- Names or data that must not be renamed or exposed: awaiting interview

## Stack

- Languages / frameworks / versions:
- Package manager / lockfiles:
- Hosting / CI / deploy:

## Layout & start (repo evidence)

- App root(s): {{to confirm}}
- Containers / Compose: {{to confirm}}
- Makefile / task runner: {{to confirm}}
- How to start (from evidence): {{to confirm}}

## Existing notes

- Cited notes: {{to confirm}}

## Environment & workflow

- Git workflow: git-flow (company default — not a gather question)
- Integration branch (usually `develop`):
- Ticket prefix:
- Environments (local / staging / production): awaiting interview
- OS notes (macOS / WSL2): awaiting interview

## Tickets

Read by the `ticket` playbook when it creates or enhances a ticket. The shape and tone are company rules ([neat-os conventions/ticket-content.md](https://github.com/shedcollective/neat-os/blob/develop/conventions/ticket-content.md)); these bullets are what differs per project. Empty means none.

- Ticket site URL (Jira site, or the GitHub repo for an OS repo): awaiting interview
- Default labels or components on a new ticket: awaiting interview
- Client vocabulary (the client's names for environments, features, roles; e.g. "UAT" not "staging"): awaiting interview
- Standing acceptance criteria (each starting "Done when", applied where relevant, verifiable before handoff): awaiting interview

## Release

Read by the `release` playbook ([neat-os skills/release/SKILL.md](https://github.com/shedcollective/neat-os/blob/develop/skills/release/SKILL.md)). These bullets are what differs per project. Leave a bullet as `awaiting interview` until a person answers. The playbook asks once and does not invent a value. `none` and `empty` are answers, defined in that playbook.

- Version files: awaiting interview
- Lock refresh: awaiting interview
- Tag prefix: awaiting interview
- Production branch: awaiting interview
- Release branch prefix: awaiting interview
- Finish hook: awaiting interview
- Hook install: awaiting interview
- Notes surface: awaiting interview
- Compose service: awaiting interview

## Search

Asked by `gather` on a project with a public web front end. **Links and values only.** The client lead decides robots and AI crawler policy, and the `llms.txt` opt-in. An agent never decides them. Write `none` when the project has no public web front end. Search playbooks read this slot ([neat-os skills/search-shared.md](https://github.com/shedcollective/neat-os/blob/develop/skills/search-shared.md#project-slots)).

- Canonical host: awaiting interview
- Locales and regions: awaiting interview
- Sitemap path: awaiting interview
- Robots and AI crawler policy: awaiting interview
- `llms.txt` opt-in (yes or no): awaiting interview
- Current search brief or IA plan: awaiting interview

## Company knowledge

How this project consumes neat-os (resolve and stop at the first hit: `NEAT_OS_ROOT`, then `github:shedcollective/neat-os#vX.Y.Z` or `file:../neat-os` → `node_modules/`, then Composer `shedcollective/neat-os` → `vendor/` which is PHP metadata only and does not ship skills/templates, then sibling `../neat-os`). Do not search the public web for neat-os. Do not copy skills into this repo. {{to confirm}}

## Gather next

`gather` is **not complete**. After the evidence scan, interview these; do not invent.

-
