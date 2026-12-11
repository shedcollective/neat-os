---
name: seo-snapshot
description: >-
  On-demand search report for one website. The search agent runs it when a
  director asks. Never invent a figure. Search only: never site health.
---

# seo-snapshot

Write a short, sourced search report for one website. The **search agent** runs this playbook when a director asks. Connectors, routines, and who may ask live in that agent's passport. This file is the method only.

Do not call the report site health. Uptime, hosting, performance, and Core Web Vitals belong to the devops agent. A later `search-monitor` run may use this report as a baseline. That playbook is proposed in [issue #48](https://github.com/shedcollective/neat-os/issues/48).

A team bot does not run this without a filled bot passport ([docs/team-setup.md](../../docs/team-setup.md#team-bots)).

## When to use

- A director asks for a sourced read on one website's search performance, such as before a pitch or a client call, or after a traffic change.

## When not to use

- Checking a pull request against a search plan. That is `seo-geo-review`, proposed in [issue #46](https://github.com/shedcollective/neat-os/issues/46).
- Scheduled monitoring that compares this run with the last. That is `search-monitor`, proposed in [issue #48](https://github.com/shedcollective/neat-os/issues/48).
- Uptime, hosting, certificates, response times, performance, or Core Web Vitals. Those belong to the devops agent.

## Settings

The routine or passport supplies the shared names in [conventions/routine-settings.md](../../conventions/routine-settings.md): `<connectors>`, `<destination>`, and `<timezone>`. If a required setting is missing, ask once and stop ([never-invent-facts](../../principles/never-invent-facts.md)).

These settings belong to this playbook. The asker may give them on the request. Prefer the request over the passport. Do not invent a domain, a competitor, or a focus.

| Setting | Required | Meaning |
| --- | --- | --- |
| `<domain>` | yes | The website to report on, for example `example.com`. |
| `<period>` | no | The comparison window. Default: the last 28 days against the 28 days before, in `<timezone>`. |
| `<competitors>` | no | Competitor domains the asker named, for example `example.net`. Leave empty when none were named. |
| `<focus>` | no | One of `technical`, `content`, or `rankings`. When set, lead the summary and the top 5 with that focus. Do not drop a step. |

## Hard rules

- **Search only.** Do not report uptime, hosting, certificates, response times, performance, or Core Web Vitals. Do not title the report site health, and do not add a Health section.
- **Never invent a figure** ([never-invent-facts](../../principles/never-invent-facts.md)). Every number names its source and date range. When there is no figure, write `no data`. Flag sampled, estimated, or partial data as low confidence.
- **Do not pick competitors** the asker did not name.
- **The asker's connectors only** (`<connectors>`). Name no product. Use whatever search data source and analytics the runner has. A missing source goes under Sources unavailable.
- **Do not send the report to a client.** Deliver to `<destination>` (default: the asker's chat) ([keep-human-gates](../../principles/keep-human-gates.md)).
- **Do not fix the site**, edit a CMS, submit URLs, or change a crawler policy. Do not promise rankings.
- **Do not include revenue, rates, or billing amounts.**
- **Do not create a ticket** unless the asker said to. Recommended actions are listed as outcomes. When the asker asks for tickets, follow [`ticket`](../ticket/SKILL.md) and [conventions/ticket-content.md](../../conventions/ticket-content.md).

## Steps

Copy this list into the todo list. A skipped step stays, with a `skip:` reason.

1. **Take the request.** Confirm a director asked, or that the passport allows this asker. Read `<domain>`, `<period>`, `<competitors>`, and `<focus>`. If `<domain>` is missing, ask once and stop. Resolve dates in `<timezone>`.
2. **Technical and crawl issues.** From the search and crawl data on `<connectors>`: indexing, crawl errors, redirects, canonicals, `noindex`, structured data, and sitemap. Pass a security issue the source reports to the devops agent. Do not handle it here. Skip performance reports.
3. **Organic traffic and keyword trends.** Clicks, impressions, and position for the period against the comparison period. Cite source and date range on every figure.
4. **Top pages won and lost.** The pages whose organic traffic or position moved the most in the period.
5. **Backlinks.** Referring domains gained and lost, and notable links, for the period. Cite source and date range.
6. **Competitor gap.** Only when `<competitors>` is set. Topics, terms, or pages the named competitors cover and `<domain>` does not. Cite source and date. When `<competitors>` is empty, skip this step and write `skip: no competitors named`.
7. **Write the report** in [Report](#report) and deliver it to `<destination>`.

When `<focus>` is set, still run every step. Put that focus first in the summary and in the top 5.

## Report

A short report. Headings in this order. Do not add a Health section.

### Summary

One short paragraph: the domain, the period, and the main search change. Name the focus when one was set.

### What changed

What moved in the period against the comparison period. Traffic, keywords, pages, backlinks, and crawl issues. Each figure has a source and a date range.

### Top 5 issues

At most five issues, ranked by impact on search. Each issue has:

- Rank and a one-line claim
- Evidence: URL or report, source, and date range
- Confidence: full, sampled, estimated, or partial
- A proposed owner: the code agent, the UX agent, or the client lead

Do not include uptime, hosting, or performance as an issue.

### Recommended actions

Outcomes that could become tickets, in the shape [conventions/ticket-content.md](../../conventions/ticket-content.md) locks: a title that names the capability or the breakage, Why, What, and Done-when criteria. Do not describe how to build it. Do not run [`ticket`](../ticket/SKILL.md) unless the asker said to.

### Sources unavailable

One line, or a short list, naming each search or analytics source that was missing or failed. If every source responded, write `none`.

## Stop

Complete when the report is delivered to `<destination>`, or when a required setting or connector was missing and that was stated. Not complete if a figure was invented, the report was called site health, uptime or performance was reported as search, a competitor was invented, the report was sent to a client, or a ticket was created without the asker asking.
