---
name: search-monitor
description: >-
  Scheduled search and answer-engine monitor for one public website. The
  search agent compares this run with the last. Never invent a figure. Search
  only: never site health.
---

# search-monitor

Watch one public website for search-engine and answer-engine problems. The **search agent** runs this playbook from a routine. Each run compares this run with the last and reports only what changed or still needs action. Follow [conventions/search-agent.md](../../conventions/search-agent.md). Evidence, shared settings, source classes, SERP features, and answer-engine visibility are defined there. Do not restate them.

This playbook covers **changes**: findings newly won, still open, or fixed since the last run, including SERP features and answer-engine citations. It does not restate a full snapshot or plan targets. The split is [Playbook split](../../conventions/search-agent.md#playbook-split).

Connectors, sites, schedules, and who may ask live in that agent's passport. This file is the method only. An [`seo-snapshot`](../seo-snapshot/SKILL.md) report may seed the first baseline.

A team bot does not run this without a filled bot passport ([docs/team-setup.md](../../docs/team-setup.md#team-bots)).

## When to use

- A scheduled routine watches one public website for search-engine and answer-engine problems.
- The search agent, or a person the passport allows, asks for this site's monitor run now.

## When not to use

- One-off, on demand. That is [`seo-snapshot`](../seo-snapshot/SKILL.md).
- Keyword planning. That is [`search-brief`](../search-brief/SKILL.md).
- A pre-release checklist on a pull request. That is [`seo-geo-review`](../seo-geo-review/SKILL.md).
- Uptime, hosting, certificates, response times, performance, or Core Web Vitals. Those belong to the devops agent.
- Rank tracking as a product. Positions appear only as first-party search data.

## Settings

Shared names are in [conventions/search-agent.md](../../conventions/search-agent.md#settings) and [conventions/routine-settings.md](../../conventions/routine-settings.md). This playbook uses `<domain>`, `<period>`, `<competitors>`, `<ops-record>`, `<timezone>`, `<destination>`, `<connectors>`, `<write-rule>`, and `<quiet-when-empty>`. Optional `<locale>` and `<region>` follow that table: required only for `search-brief`. First-party search and analytics is optional. When it is missing, mark the run low confidence and continue. If a required setting is missing, ask once and stop ([never-invent-facts](../../principles/never-invent-facts.md)).

These settings belong to this playbook. Prefer the request over the passport. Do not invent a domain or a competitor.

| Setting | Required | Meaning |
| --- | --- | --- |
| `<search-property>` | no | The first-party search property for this site. Default: `<domain>`. |
| `<ai-crawler-policy>` | no | The client's stated allow or block rules for AI crawlers. Default: the Robots and AI crawler policy line in the product repository's `.agents/project.md` Search slot. The client lead decides this. Never change it. If the request, the passport, and the slot are all empty, ask once and stop. |
| `<llms-txt-opt-in>` | no | `yes` or `no`. Whether the site opted in to `llms.txt`. Default: the `llms.txt` opt-in line in that Search slot. The client lead decides this. Never change it. If the request, the passport, and the slot are all empty, ask once and stop. |
| `<page-cap>` | yes | Maximum pages when this run does a polite crawl of `<domain>`. |
| `<run-record>` | yes | Path in `<ops-record>` of the latest run file. The passport names it, for example `search-monitor/example.com.md`. |
| `<snapshot>` | no | Path in `<ops-record>` of an `seo-snapshot` report for the same `<domain>`. Used only when `<run-record>` is missing or unreadable. |
| `<search-brief>` | no | Path of the current search brief, for the questions to watch in [SERP features and answer-engine visibility](#steps). Leave empty when there is no brief. Do not plan keywords here. |

## Source classes

The three optional classes are in [conventions/search-agent.md](../../conventions/search-agent.md#source-classes). Each missing class goes under `Sources unavailable` and the run continues. When first-party search and analytics is missing, mark traffic, indexing, and position figures `no data` with low confidence, and say so in Summary. Do not invent a figure a missing class would have supplied.

## Hard rules

Shared evidence is in [conventions/search-agent.md](../../conventions/search-agent.md#evidence). This playbook also:

- **Passes security issues** that first-party search reports to the devops agent. Do not handle them here. Record them in the run record with owner devops agent so the next run can mark them still open or fixed.
- **Does not send the report to a client.** Deliver to `<destination>` (default: the asker's chat) ([keep-human-gates](../../principles/keep-human-gates.md)). A client-ready draft is for the client lead only, and only when the passport or the asker asked for one. The client lead sends it.
- **Does not fix the site**, edit a CMS, submit URLs, or change a crawler policy. Do not promise rankings.
- **Does not include revenue, rates, or billing amounts.**
- **Does not create a ticket** unless the asker said to. Recommended actions are listed as outcomes. When the asker asks for tickets, follow [`ticket`](../ticket/SKILL.md) and [conventions/ticket-content.md](../../conventions/ticket-content.md).

## Steps

Copy this list into the todo list. A skipped step stays, with a `skip:` reason. Do not write an `seo-snapshot` report, a `search-brief`, or an `seo-geo-review`. Collect readings only so this run can diff against the last.

1. **Load the last run.** Confirm `<ops-record>` and read `<run-record>`. Follow [Run record](#run-record) for a missing file, an unreadable file, a first run, and an `seo-snapshot` seed. Resolve `<period>` in `<timezone>`. If `<ai-crawler-policy>` or `<llms-txt-opt-in>` is empty, read the Search slot defaults. If `<domain>`, `<ai-crawler-policy>`, `<llms-txt-opt-in>`, `<page-cap>`, or `<run-record>` is still missing, ask once and stop.
2. **First-party search and analytics.** This class is optional. When it is on `<connectors>`: indexing status and the reasons pages are not indexed, sitemap status, manual actions, and clicks, impressions, and position for top pages and queries for the period against the comparison period. Positions are first-party search data, not a rank-tracking product. Pass a security issue to the devops agent. Skip performance and Core Web Vitals reports. When the class is missing, list it under `Sources unavailable`, write `skip: no first-party search and analytics`, mark those figures `no data` with low confidence, mark the run low confidence, and continue.
3. **SEO data source.** When this class is on `<connectors>`: rankings, backlinks, and a site audit or polite crawl within `<page-cap>` (indexability status codes only: 404, 410, 3xx, `noindex`; broken internal links, redirect chains, canonicals, titles and descriptions, `h1`, structured data errors, orphan pages, `hreflang`, sitemap against the crawl). Do not treat uptime, response time, or performance as search findings; those belong to the devops agent. When the class is missing, write it under `Sources unavailable` and `skip: no SEO data source`.
4. **SERP features and answer-engine visibility.** This step is not only on-page GEO hygiene. When the SERP and AI-visibility class is on `<connectors>`: whether `<domain>` is cited in AI overviews and in LLM answers, for which questions, and whether citations were [gained, still held, or lost](../../conventions/search-agent.md#answer-engine-visibility) against `<competitors>`; and [SERP feature](../../conventions/search-agent.md#serp-features) changes for those questions. Date each observation. Questions come from `<search-brief>` when it is set, otherwise from the questions the source already tracks for `<domain>`. Do not invent a question. When `<competitors>` is empty, skip competitor gain or loss and write `skip: no competitors named`. When the class is missing, write it under `Sources unavailable` and `skip: no SERP and AI-visibility data source`. Also compare `robots.txt` AI crawler rules with `<ai-crawler-policy>`, and `llms.txt` with `<llms-txt-opt-in>` (`yes` means the file should be present and useful; `no` means the run only notes whether a file exists, and never adds one). Never change a policy. On-page hygiene is not a substitute for citation and SERP-feature readings.
5. **Compare.** Mark each finding `new`, `still-open`, or `fixed` against the previous run, using the id rules in [Run record](#run-record). On a baseline run, mark every current finding `baseline` instead. Citation and SERP-feature rows diff the same way as crawl and first-party rows.
6. **Make it actionable.** Each finding has a severity (`blocker`, `should-fix`, or `nit`), evidence (URL or report, source, and date range), confidence, a rule reference, and a proposed owner: the code agent (a ticket draft), the UX agent (an IA or label note), the client lead (a content or policy question), or the devops agent (a security issue from first-party search). Draft tickets through [`ticket`](../ticket/SKILL.md) only when the asker has said to. Otherwise list them under Recommended actions.
7. **Write the run record and deliver.** Write the run file to `<run-record>` in `<ops-record>` under `<write-rule>`. Deliver the [Report](#report) to `<destination>`: new blockers first, then still open, then fixed. When first-party search and analytics was missing, always deliver, with the low-confidence note. When nothing changed, no finding still needs action, first-party search and analytics was present, this is not a baseline run, and `<quiet-when-empty>` is `yes`, stay silent. A client-ready version is a new draft for the client lead, only when the passport or the asker asked for one.

## Run record

The previous-run baseline is a markdown file in `<ops-record>` at `<run-record>`. The passport names that path. This repository does not name the operations repository.

Each successful run **replaces** the file at `<run-record>` with this run. The next run diffs against that file. The playbook does not keep a dated archive. A passport local rule may copy the previous file aside before the replace.

### Shape

Use these headings, in this order. Do not add a Health section. Example.com is a placeholder.

```text
# search-monitor run
- domain: example.com
- search-property: example.com
- locale: en-GB
- region: GB
- run-at: 11 Dec 2026 12:00 Europe/London
- period: the last 28 days against the 28 days before
- this-period: 13 Nov 2026 to 10 Dec 2026
- comparison-period: 16 Oct 2026 to 12 Nov 2026
- competitors: none | example.net
- baseline: yes or no
- baseline-reason: none | first run | record missing | record unreadable | snapshot
- previous-run-at: none | 4 Dec 2026 12:00 Europe/London
- previous-source: none | run-record | snapshot
- page-cap: 200
- pages-crawled: 180 | no data
- llms-txt-opt-in: yes or no
- ai-crawler-policy: <short restatement of the stated policy>
- source-classes:
  - seo-data: present | missing
  - serp-ai-visibility: present | missing
  - first-party: present | missing
- sources-unavailable: none | <list>

## Organic traffic and keyword trends
| name | this-period | comparison-period | source | date-range | confidence |
| clicks |  |  | first-party |  |  |
| impressions |  |  |  |  |  |
| average position |  |  |  |  |  |

## Top pages
| url | clicks | impressions | position | source | date-range | confidence |

## Top queries
| query | clicks | impressions | position | source | date-range | confidence |

## Answer-engine visibility
| question | ai-overview | llm-answers | competitors-cited | source | date-range | confidence |

## SERP features
| query | feature | holder | source | date-range | confidence |

## Answer engines
- robots-ai: match | mismatch | no data
- llms-txt: present | absent | no data

## Findings
| id | kind | url | claim | severity | status | evidence | rule | owner | confidence |
```

`id` is stable across runs: `kind|url` for a page, `kind|query:<query>` for a query or question, or `kind|site` for a site-wide finding. `kind` is one of `indexing`, `sitemap`, `manual-action`, `security`, `status`, `broken-link`, `redirect-chain`, `canonical`, `noindex`, `title`, `description`, `h1`, `structured-data`, `orphan`, `hreflang`, `sitemap-mismatch`, `backlink`, `ranking`, `robots-ai`, `llms-txt`, `ai-overview`, `llm-citation`, `serp-feature`. `status` is `new`, `still-open`, `fixed`, or `baseline`. `owner` is `code agent`, `UX agent`, `client lead`, or `devops agent`.

`ai-overview` and `llm-answers` are `cited`, `not-cited`, or `no data`. `feature` is `featured-snippet`, `people-also-ask`, or the feature name the source uses. `holder` is `<domain>`, a named competitor, or `none`.

Every figure names its source and date range. A missing figure is `no data`, not a blank that looks like zero. Confidence is one of `full`, `sampled`, `estimated`, or `partial`.

### How the next run diffs

1. Read `<run-record>`. Treat every finding whose `status` is `new`, `still-open`, or `baseline` as the **open set**. Ignore rows whose `status` is `fixed`.
2. Collect this run's **current set**: problems that are true now, including a lost AI-overview citation, a lost LLM citation, a SERP feature lost or gained, and a competitor citation that moved. Do not copy a previous row unless the problem is still true.
3. Match on `id`:
   - in the current set and in the open set: `still-open`
   - in the current set and not in the open set: `new`
   - in the open set and not in the current set: `fixed`
4. If the same `id` is still open but severity changed, keep `still-open` and say the severity change in the claim.
5. Put this run's Organic traffic and keyword trends, Top pages, Top queries, Answer-engine visibility, and SERP features in What changed: the period against the comparison period, and against the previous run's figures when `previous-source` is `run-record` or `snapshot`. Do not invent a movement threshold. A figure that matches the previous file did not change.

### First run, missing, or unreadable

- **No file at `<run-record>`.** This run is the baseline. Set `baseline: yes` and `baseline-reason: first run` or `record missing`. Mark every current finding `baseline`. The report says this run is the baseline. Do not use New, Still open, or Fixed. Do not stay silent.
- **File exists but is unreadable** (not this shape, Findings table missing, or the file cannot be parsed). Do not guess previous findings. Set `baseline: yes` and `baseline-reason: record unreadable`. Say so in Summary and Sources unavailable. Then treat it as a first run.
- **`seo-snapshot` seed.** When `<run-record>` is missing or unreadable, and `<snapshot>` is set and readable for the same `<domain>`, use that report as the previous run. Set `previous-source: snapshot` and `baseline: no`. Map its Technical and crawl issues and Top 5 issues into the open set, building `id` values with the same `kind|url` rule. Map its Organic traffic and keyword trends, Top pages, SERP features, and Answer-engine visibility into the previous metrics. An issue that cannot be mapped stays unmatched previous; do not invent a match. Then diff as a normal run. If `<snapshot>` is set but unreadable or is for another domain, ignore it, say so, and fall back to a first run.

## Report

A short report. Headings in this order. Omit an empty New, Still open, or Fixed section. On a baseline run, write Baseline instead of those three. Do not add a Health section. Do not add Top 5 issues; ranked issues sit under New and Still open, blockers first.

### Summary

One short paragraph: the domain, the period, whether this run is the baseline, and the main search or answer-engine change, or the count of new, still-open, and fixed findings. When first-party search and analytics was missing, say that traffic and indexing figures are low confidence.

### What changed

What moved in the period against the comparison period, and against the previous run when one exists. Traffic, keywords, pages, crawl issues, AI-overview and LLM citations (gained or lost, including against named competitors), and SERP features. Each figure has a source and a date range.

### New

Findings with `status` `new`, blockers first. Each finding has:

- Severity and a one-line claim
- Evidence: URL or report, source, and date range
- Confidence: full, sampled, estimated, or partial
- A rule reference
- A proposed owner: the code agent, the UX agent, the client lead, or the devops agent

Do not include uptime, response time, hosting, or performance as a finding. Those belong to the devops agent.

### Still open

Findings with `status` `still-open`, blockers first. Same fields as New.

### Fixed

Findings with `status` `fixed`. One line each: id, claim, and the evidence that it is gone.

### Baseline

Only on a baseline run. The opening findings, blockers first, same fields as New. Say that the next run will mark these new, still open, or fixed.

### Recommended actions

Outcomes that could become tickets for new and still-open findings, in the shape [conventions/ticket-content.md](../../conventions/ticket-content.md) locks: a title that names the capability or the breakage, Why, What, and Done-when criteria. Do not describe how to build it. Do not run [`ticket`](../ticket/SKILL.md) unless the asker said to.

### Sources unavailable

Each [source class](../../conventions/search-agent.md#source-classes) that was missing or failed. If every connected class responded, write `none`.

## Stop

Complete when the run record is written to `<run-record>` and the summary is delivered to `<destination>`, or the run stayed silent by rule, or a required setting was missing and that was stated. Not complete if a figure was invented, a policy was changed, the report was called site health, uptime or performance was reported as search, a competitor was invented, the report was sent to a client, or a ticket was created without the asker asking.
