# Passport: <role>

A filled bot passport lives in the private operations record, never in neat-os. Change it by pull request. A director merges. Do not run a routine until this page is filled.

Before writing to a repo or an operations record outside a playbook run (a passport or wrapper edit, a doc edit, a commit, or a pull request), read `AGENTS.md`, `conventions/writing.md`, `conventions/attribution.md`, and `conventions/ticket-content.md` from `/home/box/shared/neat-os` and follow them. State present-tense facts only. Do not record who did it or an approval history. Do not hard-code a current version. The commit author is the person driving the session.

## Job

<one line: what this bot does>

## Who may ask

One row per playbook this bot may run. Leave the table empty when any person this passport allows may ask for every playbook.

| Playbook | Who may ask |
| --- | --- |
| `<playbook>` | `<role, routine, or person this passport allows>` |

## Never

- <refusal>

## Human gates

| Action | Approver |
| --- | --- |
| <what a person approves> | <role> |

## Sources

Connectors this bot may read. Always the asker's own, never another person's.

| Connector | Credential |
| --- | --- |
| <connector> | connector sign-in, or env var name |

## Skills

One row per skill this bot may run. Kind is **OS playbook**, **passport enhancement**, or **bot-only**.

| Skill | Kind |
| --- | --- |
| `<playbook>` | OS playbook |
| `<enhancement>` | passport enhancement |
| `<local>` | bot-only |

- **OS playbook**: a `skills/<name>/SKILL.md` in the shared checkout on `main`. The wrapper follows it as written.
- **passport enhancement**: an OS playbook plus extra steps or settings that are true only for this bot. Those extras live in this passport or in the wrapper's Local rules. Do not copy the playbook.
- **bot-only**: a skill that is not an OS playbook. It lives with this bot. Do not copy it into neat-os from here.

## Routines

Install only the rows whose Owner is this passport's owner. Do not install another owner's routines into this agent.

A routine is identified by **owner**, **name**, and **schedule**. Skip a row when a wrapper for that triple already exists. Two passports never share a wrapper path. If two rows would write the same wrapper path, keep the first and say so.

| Name | Schedule | Timezone | Owner | Wrapper | Playbook |
| --- | --- | --- | --- | --- | --- |
| <routine> | <weekday and time> | <IANA zone> | <role> | <wrapper path> | <playbook> |

## Day file

The default day shape is `<neat-os-path>/templates/ops/burndown-day.md`: Agency state first, then by project, Agency, Sources unavailable. A passport may replace the project block with its own top-level sections, for example by discipline. Agency state stays first. Sources unavailable stays last. Leave the table empty to keep the default.

| Heading | Meaning |
| --- | --- |

## Pin

This bot does not pin a release tag. It reads playbooks from the one shared checkout on `main`. The value below is `<neat-os-path>`, the absolute path of that checkout, and the configuration holds no playbook text.

`/home/box/shared/neat-os`

On every run, confirm the checkout is on `main` and that `HEAD` is the latest release tag. If the checkout is missing, off `main`, or behind the latest release, say so and stop. Do not fetch, pull, or fast-forward the checkout. Keep no copy of it. Write `neat-os vX.Y.Z (sha)` in the file, not in chat. The steps are in `<neat-os-path>/templates/ops/bot-skill.md`. The rule is `<neat-os-path>/conventions/routine-settings.md`.

## Review

| Field | Value |
| --- | --- |
| Review date | <YYYY-MM-DD> |
| Passport owner | <role> |
