---
name: search-brief
description: >-
  Keyword, intent, SERP-feature, and answer-engine question brief for the UX
  agent before it plans content. The search agent runs it. Never invent a
  figure. Never decide labels.
---

# search-brief

Write the keyword and question brief the UX agent uses when it plans IA or content. The **search agent** runs this playbook on request from the UX agent or a person. Follow [conventions/search-agent.md](../../conventions/search-agent.md). Evidence, shared settings, source classes, SERP features, and answer-engine visibility are defined there. Do not restate them.

This playbook covers **target** terms, features, and questions. It does not report current live visibility. That is `seo-snapshot` ([pull request #120](https://github.com/shedcollective/neat-os/pull/120)).

A team bot does not run this without a filled bot passport ([docs/team-setup.md](../../docs/team-setup.md#team-bots)).

## When to use

- The UX agent is planning IA or content for a site, section, or page and needs search input.
- A person asks for target terms, intent, SERP features to aim for, or questions answer engines should cite the site for, before work starts.

## When not to use

- Deciding navigation or labels. That is the UX agent, using this brief.
- Checking a pull request. That is [`seo-geo-review`](../seo-geo-review/SKILL.md).
- An on-demand read of current visibility. That is `seo-snapshot` ([pull request #120](https://github.com/shedcollective/neat-os/pull/120)).
- Scheduled monitoring of what changed. That is `search-monitor` ([issue #48](https://github.com/shedcollective/neat-os/issues/48)).
- Uptime, hosting, performance, or Core Web Vitals. Those belong to the devops agent.

## Settings

Shared names are in [conventions/search-agent.md](../../conventions/search-agent.md#settings) and [conventions/routine-settings.md](../../conventions/routine-settings.md). This playbook uses `<domain>`, `<locale>`, `<region>`, `<competitors>`, `<connectors>`, `<destination>`, and `<timezone>`. If a required setting is missing, ask once and stop ([never-invent-facts](../../principles/never-invent-facts.md)).

These settings belong to this playbook.

| Setting | Required | Meaning |
| --- | --- | --- |
| `<scope>` | yes | The pages or topics in scope. |
| `<seed-terms>` | no | Seed terms the asker supplied. Leave empty when none were named. |

Do not invent a domain, a locale, a region, a competitor, or a seed term.

## Steps

Copy this list into the todo list. A skipped step stays, with a `skip:` reason.

1. **Take the request.** Read `<domain>`, `<scope>`, `<locale>`, `<region>`, `<competitors>`, and `<seed-terms>`. Missing locale or scope: ask once and stop. Do not pick competitors the asker did not name. Prefer the request over the passport.
2. **Target terms.** Per page or topic in `<scope>`: terms, monthly volume, difficulty, intent, and the current ranking page if the source reports one. Cite source, region, and date on every figure. No figure: write `no data`. Flag sampled or estimated volumes as low confidence. Do not report SERP-feature occupancy or answer-engine citations here. Those are snapshot work.
3. **Questions.** The questions searchers and answer engines answer on each topic. Use the SEO data source's question data and, when present, the SERP and AI-visibility source. Say which source class each question came from. These are **targets**: questions the site should be cited for. Do not report whether the site is cited today.
4. **SERP features to aim for.** Per topic, which [SERP features](../../conventions/search-agent.md#serp-features) the pages should aim to win, and for which queries. Name the feature. Skip a feature the source classes do not describe, and list that class under `Sources unavailable`.
5. **Competitor gaps.** Topics, questions, and SERP features the named competitors cover and the site does not. Cite source and date. When `<competitors>` is empty, skip this step and write `skip: no competitors named`.
6. **Recommendations for the UX agent.** Candidate terms for headings, slugs, and page titles, questions a page should answer, and SERP features a page should be structured to win. These are inputs. The UX agent decides labels and IA. A client rename still waits for the client lead.
7. **Deliver** the brief in [Brief](#brief) to `<destination>` (default: the asker's chat). The UX agent registers it as a lettered source.

## Brief

A new draft document. Headings in this order.

### Scope

The domain, pages or topics, locale, region, named competitors, and seed terms.

### Target terms

One block per page or topic. Each term has volume, difficulty, intent, the current ranking page if any, source, region, date, and confidence (full, sampled, estimated, or `no data`).

### SERP features

Target features and queries, not current occupancy.

### Questions

Questions searchers and answer engines answer, each with its source class. Mark which ones the site should be cited for.

### Competitor gaps

Topics, questions, and features the named competitors cover and the site does not. Or `skip: no competitors named`.

### Recommendations

Candidate headings, slugs, titles, questions to answer, and features to structure for. Inputs only.

### Sources and dates

Each source class used, with the date range of the pull.

### Sources unavailable

Each [source class](../../conventions/search-agent.md#source-classes) that was missing or failed. If every connected class responded, write `none`.

### Open items

Anything still unknown, including a rename that waits for the client lead.

## Stop

Complete when the brief is delivered with every figure sourced and dated. Not complete if a figure was invented, a label was decided for the UX agent, current live visibility was reported as a target, the brief was sent to a client, or a competitor was invented.
