# Decisions

New architecture decision records are paused until v1. The records in the index stay as history. Until then, the pull request body records why a rule changed, and the rule itself carries a short Why.

The records below are architecture decision records for neat-os. One file per decision, numbered, never edited after acceptance except to change **Status** (superseded by / partially superseded by / deprecated). A record that reversed an earlier one took the next number and linked back. A record that reversed only part of an earlier one set that record's status to `Partially superseded by NNNN` and said which part it replaced. The rest of the earlier record still holds.

Decisions below keep the product name that was true when they were accepted. From 0.4.0 that name is neat-os. Current package names, the git pin, and the resolve order, including the deprecated `SHED_OS_ROOT` fallback, are in [consume.md](../consume.md). The filename `0013-stack-packs-in-shed-os.md` is unchanged.

GitHub Issues hold the discussion, and pull requests hold the change. This folder holds the reasons already recorded. Nothing here links to notes kept outside the repository ([0008](0008-repo-is-source-of-truth.md)).

Format: [0000-template.md](0000-template.md). `scripts/check-structure.js` asserts this index matches the files present.

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-consume-via-git-not-packages.md) | Consume shed-os via git (sibling / `github:` / Composer VCS), not a Packages registry | Superseded by 0017 |
| [0002](0002-launch-skill-split.md) | Three launch playbooks: `init` scaffolds, `gather` fills and interviews, `learn` proposes | Accepted |
| [0003](0003-resolve-order.md) | Locked resolve order: `SHED_OS_ROOT` → `node_modules` → `vendor` → sibling; stop at first hit; no web search | Accepted |
| [0004](0004-ide-spread-no-skill-copy.md) | Keep the IDE spread in product repos; never copy company skills into a client | Accepted |
| [0005](0005-merge-commits-not-squash.md) | Merge commits, not squash | Accepted |
| [0006](0006-three-goals.md) | Kaizen, Determinism, Parallelism are the goals; principles sit beneath them | Accepted |
| [0007](0007-github-issues-for-os-repos.md) | GitHub Issues for shed-os and OS leaves; Jira stays for client repos | Accepted |
| [0008](0008-repo-is-source-of-truth.md) | The repository is the source of truth for docs, decisions and releases; Notion is a scratchpad | Accepted |
| [0009](0009-writing-convention.md) | Reader-facing pages are written for a developer who has only the repository; the subset software can see is checked | Accepted |
| [0010](0010-first-installable-tag.md) | `v0.1.0` is the first installable tag; `v0.0.1` is not | Accepted |
| [0011](0011-principle-set-cap-twelve.md) | Principle set cap is twelve | Superseded by 0018 |
| [0012](0012-ticket-playbook-writes-jira-not-the-repo.md) | The `ticket` playbook creates or enhances a Jira Task and writes nothing to the repository | Accepted |
| [0013](0013-stack-packs-in-shed-os.md) | Stack packs live in shed-os; init and gather point at them | Accepted |
| [0014](0014-commit-shape-for-review.md) | Commits are one concern, explained, and ordered for review | Accepted |
| [0015](0015-ticket-titles-name-a-capability-or-a-breakage.md) | Ticket titles name a new capability or a breakage | Accepted |
| [0016](0016-neutral-reference.md) | The public tree is a neutral reference | Partially superseded by 0023 |
| [0017](0017-consume-via-github-packages.md) | Client repositories consume shed-os from GitHub Packages | Partially superseded by 0019 |
| [0018](0018-no-numeric-principle-cap.md) | The principle set has no numeric cap | Accepted |
| [0019](0019-publish-github-packages.md) | Publish neat-os to GitHub Packages on a release | Accepted |
| [0020](0020-ticket-records-the-decided-outcome.md) | A ticket records only the decided outcome | Accepted |
| [0021](0021-wrapper-release-tag-pins.md) | Bot wrappers pin a release tag | Accepted |
| [0022](0022-wrapper-shared-path.md) | Wrappers read neat-os from a shared path at the pin | Accepted |
| [0023](0023-neutral-rule-guards-what-is-published.md) | The neutral rule guards what is published, not who is credited | Accepted |
| [0024](0024-red-stops-a-stack.md) | Red stops the steps above it | Accepted |
| [0025](0025-pull-request-body-for-the-reviewer.md) | A pull request body states the change a reviewer accepts | Accepted |
| [0026](0026-capture-operations-events-as-they-happen.md) | Operations events are captured as they happen, and a stated decision is recorded as Proposed | Accepted |
| [0027](0027-ux-findings-name-their-principle-and-evidence.md) | A UX finding names its principle and its evidence | Accepted |
| [0028](0028-design-options-come-from-supplied-references.md) | Design options come from supplied references, and a new design playbook proves its difference | Accepted |
| [0029](0029-specialist-owns-assurance-checklist.md) | A specialist role may own a checklist the assurance agent runs | Proposed |
