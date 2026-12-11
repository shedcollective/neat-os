---
name: seo-snapshot
description: >-
  On-demand search report for one website. The search agent runs it when a
  director asks. Never invent a figure. Search only: never site health.
---

# seo-snapshot

Write a short, sourced search report for one website. The **search agent** runs this playbook when a director asks. Follow [conventions/search-agent.md](../../conventions/search-agent.md). Evidence, shared settings, source classes, SERP features, and answer-engine visibility are defined there. Do not restate them.

This playbook covers **current visibility**: rankings, traffic, SERP features the site holds or loses now, whether answer engines cite it now, crawl and index issues, backlinks, and a competitor gap when named. It does not plan targets or report scheduled deltas. The split is [Playbook split](../../conventions/search-agent.md#playbook-split).

Connectors, routines, and who may ask live in that agent's passport. This file is the method only. A later [`search-monitor`](../search-monitor/SKILL.md) run may use this report as a baseline.

A team bot does not run this without a filled bot passport ([docs/team-setup.md](../../docs/team-setup.md#team-bots)).

## When to use

- A director asks for a sourced read on one website's search performance, such as before a pitch or a client call, or after a traffic change.

## When not to use

- Keyword research, intent, or target SERP features. That is [`search-brief`](../search-brief/SKILL.md).
- Checking a pull request. That is [`seo-geo-review`](../seo-geo-review/SKILL.md).
- Scheduled monitoring that compares this run with the last. That is [`search-monitor`](../search-monitor/SKILL.md).
- Uptime, hosting, certificates, response times, performance, or Core Web Vitals. Those belong to the devops agent.

## Settings

Shared names are in [conventions/search-agent.md](../../conventions/search-agent.md#settings) and [conventions/routine-settings.md](../../conventions/routine-settings.md). This playbook uses `<domain>`, `<period>`, `<competitors>`, `<connectors>`, `<destination>`, and `<timezone>`. Optional `<locale>` and `<region>` come from that shared table; this playbook does not add them. If a required setting is missing, ask once and stop ([never-invent-facts](../../principles/never-invent-facts.md)).

This setting belongs to this playbook. Prefer the request over the passport. Do not invent a domain, a competitor, or a focus.

| Setting | Required | Meaning |
| --- | --- | --- |
| `<focus>` | no | One of `technical`, `content`, or `rankings`. When set, lead the summary and the top 5 with that focus. Do not drop a step. |

## Source classes

The three optional classes are in [conventions/search-agent.md](../../conventions/search-agent.md#source-classes). This playbook reads all three for current visibility. A missing class goes under `Sources unavailable`. Do not invent a figure a missing class would have supplied.

## Hard rules

Shared evidence is in [conventions/search-agent.md](../../conventions/search-agent.md#evidence). This playbook also:

- **Does not send the report to a client.** Deliver to `<destination>` (default: the asker's chat) ([keep-human-gates](../../principles/keep-human-gates.md)).
- **Does not fix the site**, edit a CMS, submit URLs, or change a crawler policy. Do not promise rankings.
- **Does not include revenue, rates, or billing amounts.**
- **Does not create a ticket** unless the asker said to. Recommended actions are listed as outcomes. When the asker asks for tickets, follow [`ticket`](../ticket/SKILL.md) and [conventions/ticket-content.md](../../conventions/ticket-content.md).

## Steps

Copy this list into the todo list. A skipped step stays, with a `skip:` reason.

1. **Take the request.** Confirm a director asked, or that the passport allows this asker. Read `<domain>`, `<period>`, `<competitors>`, and `<focus>`. If `<domain>` is missing, ask once and stop. Resolve dates in `<timezone>`.
2. **Technical and crawl issues.** From the SEO data source when present: indexing, crawl errors, redirects, canonicals, `noindex`, structured data, and sitemap. Pass a security issue the source reports to the devops agent. Do not handle it here. Skip performance reports. When the class is missing, write it under `Sources unavailable` and `skip: no SEO data source`.
3. **Organic traffic and keyword trends.** From first-party search and analytics when present: clicks, impressions, and position for the period against the comparison period. When that class is missing, write it under `Sources unavailable`, take estimated traffic from the SEO data source when that class responded, and flag every traffic figure as estimated with low confidence. When both classes are missing, write `no data` with low confidence. Do not skip this step.
4. **Top pages won and lost.** The pages whose organic traffic or position moved the most in the period. When first-party search and analytics is missing, use estimated figures from step 3 and keep the low-confidence flag. When there is no figure, write `no data`.
5. **Backlinks.** From the SEO data source when present: referring domains gained and lost, and notable links, for the period. When the class is missing, skip with the same reason as step 2.
6. **SERP features.** Current occupancy: which [SERP features](../../conventions/search-agent.md#serp-features) the site holds or loses now, for which queries, against named competitors. From the SERP and AI-visibility data source. Name the feature. Do not invent a type the source does not report. When the class is missing, write it under `Sources unavailable` and `skip: no SERP and AI-visibility data source`.
7. **Answer-engine visibility.** Current citations: whether the site is cited now in AI overviews and in LLM assistants, for which questions, against named competitors ([Answer-engine visibility](../../conventions/search-agent.md#answer-engine-visibility)). Same source class as step 6. When that class is missing, skip with the same reason. When `<competitors>` is empty, skip competitor comparison and write `skip: no competitors named`.
8. **Competitor gap.** Only when `<competitors>` is set. Topics, terms, pages, SERP features, or citations the named competitors cover and `<domain>` does not. Cite source and date. When `<competitors>` is empty, skip this step and write `skip: no competitors named`.
9. **Write the report** in [Report](#report) and deliver it to `<destination>`.

When `<focus>` is set, still run every step. Put that focus first in the summary and in the top 5.

## Report

A short report. Headings in this order. Do not add a Health section.

### Summary

One short paragraph: the domain, the period, and the main search change. Name the focus when one was set. When first-party search and analytics was missing, say that traffic figures are estimates and low confidence.

### What changed

What moved in the period against the comparison period. Traffic, keywords, pages, backlinks, crawl issues, SERP features, and answer-engine citations. Each figure has a source and a date range.

### SERP features

Current occupancy: feature, query, holder (`<domain>`, a named competitor, or `none`), source, date range, and confidence. Or the skip reason from step 6.

### Answer-engine visibility

Current citations: question, AI overview (`cited`, `not-cited`, or `no data`), LLM answers (`cited`, `not-cited`, or `no data`), competitors cited, source, date range, and confidence. Or the skip reason from step 7.

### Top 5 issues

At most five issues, ranked by impact on search. Each issue has:

- Rank and a one-line claim
- Evidence: URL or report, source, and date range
- Confidence: full, sampled, estimated, or partial
- A proposed owner: the code agent, the UX agent, the devops agent (security findings), or the client lead

Do not include uptime, hosting, or performance as an issue.

### Recommended actions

Outcomes that could become tickets, in the shape [conventions/ticket-content.md](../../conventions/ticket-content.md) locks: a title that names the capability or the breakage, Why, What, and Done-when criteria. Do not describe how to build it. Do not run [`ticket`](../ticket/SKILL.md) unless the asker said to.

### Sources unavailable

Each [source class](../../conventions/search-agent.md#source-classes) that was missing or failed. If every connected class responded, write `none`.

## Stop

Complete when the report is delivered to `<destination>`, or when a required setting was missing and that was stated. Not complete if a figure was invented, the report was called site health, uptime or performance was reported as search, a competitor was invented, the report was sent to a client, current visibility was written as a target, or a ticket was created without the asker asking.
