# Search playbooks

Shared rules for `search-brief`, `seo-snapshot`, `search-monitor`, and `seo-geo-review`. Those playbooks point here. They do not copy these rules.

A **search agent** runs them. It works on search engines (SEO) and answer engines (AEO and GEO) only. It reads only the asker's own connectors, writes only new drafts or comments, and stops for a human before anything reaches a client or a live surface. **Never call the work site health.**

Who may ask, connectors, and credentials live in the filled bot passport. Copy [templates/agent/passport.md](../templates/agent/passport.md) into the private operations record. A team bot does not run a search playbook without that page filled ([docs/team-setup.md](../docs/team-setup.md#team-bots)).

## Playbook split

One job each. If a step appears in more than one row, it is in the wrong playbook.

| Playbook | When | Covers | Does not cover |
| --- | --- | --- | --- |
| `search-brief` | Before UX or content work, on request | Target terms, intent, SERP features to aim for, questions answer engines should cite the site for, competitor gaps, recommendations for labels and slugs | Current live visibility, a pull request, scheduled deltas |
| `seo-snapshot` | On demand for one site | Current visibility: rankings, traffic, SERP features, answer-engine citations, crawl and index issues, backlinks, competitor gap when named | Target planning, a pull request, scheduled deltas |
| `search-monitor` | Scheduled | What changed or is still open since the last run, including SERP features and answer-engine citations | A full restatement of the snapshot, target planning, a pull request |
| `seo-geo-review` | On demand, or a search agent listener on the product repo, before release | On-page readiness: indexability, metadata, structure, structured data, crawler and `llms.txt` policy, brief alignment. One comment on the product pull request, posted by the search agent | Keyword research, live visibility, scheduled monitoring, performance |

The search agent owns and runs `seo-geo-review`. It posts one comment on the product pull request. The assurance agent can adopt the checklist later.

## Scope

Uptime, hosting, performance, and Core Web Vitals belong to the devops agent. Do not report them. Do not title a report site health, and do not add a Health section.

Third-party site-audit tools often mix performance findings and an overall health score into crawl audits. A search report uses only the crawl and indexing findings.

The search agent never decides information architecture, navigation, or page labels. It never fixes code. Do not edit a live site, a CMS, or a search console property. Do not submit URLs. Do not send anything to a client. Do not decide or change a client's AI crawler or `llms.txt` policy. Do not invent a figure, a competitor, a ranking, a SERP feature, or an answer-engine citation.

## Evidence

These rules hold for every search playbook.

- **Search engines and answer engines only.** Do not report uptime, hosting, certificates, response times, performance, or Core Web Vitals.
- **Never invent a figure** ([never-invent-facts](../principles/never-invent-facts.md)). Every number names its source and date range. When there is no figure, write `no data`. Flag sampled, estimated, or partial data as low confidence.
- **A `Sources unavailable` line.** Name each source class that was missing or failed. If every connected class responded, write `none`.
- **The asker's connectors only.** Name no product. The passport maps [Source classes](#source-classes) to tools. A missing class goes under `Sources unavailable`.
- **Do not pick competitors** the asker did not name.

## Settings

Delivery, timezone, connectors, and the operations record use the names in [conventions/routine-settings.md](../conventions/routine-settings.md): `<ops-record>`, `<destination>`, `<timezone>`, `<connectors>`, `<write-rule>`, and `<quiet-when-empty>`. A playbook lists only the extra settings it adds. A missing required setting is asked for once, then the run stops.

| Setting | Required | Meaning |
| --- | --- | --- |
| `<domain>` | yes, except `seo-geo-review` | The website, for example `example.com`. |
| `<period>` | no | The comparison window. Default: the last 28 days against the 28 days before, in `<timezone>`. Used by `seo-snapshot` and `search-monitor`. |
| `<competitors>` | no | Competitor domains the asker named, for example `example.net`. Leave empty when none were named. Do not invent a competitor. |
| `<locale>` | yes for `search-brief`; otherwise no | The language for search data, for example `en-GB`. |
| `<region>` | yes for `search-brief`; otherwise no | The region for volumes, rankings, and SERP features, for example `GB`. |

`seo-geo-review` takes a product pull request: URL, head SHA, linked ticket, and a preview URL when one exists. It does not take `<domain>` or `<period>`. It reads the Search slot in `.agents/project.md` instead.

## Source classes

Three optional classes. The running agent's passport maps each class to a real tool. This repository never names a vendor.

| Class | What it supplies |
| --- | --- |
| SEO data source | Keywords, rankings, backlinks, site audit |
| SERP and AI-visibility data source | SERP features, AI overviews in search results, citations in LLM assistants |
| First-party search and analytics | Search console and site analytics |

Each class is optional. When a class is missing, list it under `Sources unavailable` and continue with the classes that responded. Do not invent a figure a missing class would have supplied. Do not skip a step whose input is a class that is present.

## SERP features

A SERP feature is a result-page unit other than a plain blue link. The set includes featured snippets, people-also-ask, video, local (map pack), images, sitelinks, and AI overviews in the search results. Name the feature. Do not invent a type the source does not report.

| Playbook | SERP features |
| --- | --- |
| `search-brief` | Target features: which features the pages in scope should aim to win, and for which queries |
| `seo-snapshot` | Current visibility: which features the site holds or loses now, for which queries, against named competitors |
| `search-monitor` | Changes: features newly won, still held, or lost since the last run |
| `seo-geo-review` | On-page readiness: whether the changed pages can win the features the brief named (one `h1`, answer near the top, structured data that matches visible content, real links) |

## Answer-engine visibility

Answer-engine visibility (AEO and GEO) is whether the site is cited when an engine answers a question. It has two surfaces:

- **AI overviews in search results.** Whether the site is cited in the overview, for which queries, and against which named competitors.
- **Answers and citations in LLM assistants.** Whether the site is cited, for which questions, and against which named competitors.

It is more than on-page GEO hygiene (crawler rules, `llms.txt`, answer-near-the-top). Hygiene is how a page becomes citable. Visibility is whether an engine actually cites it.

| Playbook | Answer-engine visibility |
| --- | --- |
| `search-brief` | Target questions: the questions searchers and answer engines answer on each topic, and which of those the site should be cited for |
| `seo-snapshot` | Current visibility: whether the site is cited now, for which questions, against named competitors |
| `search-monitor` | Changes: citations newly gained, still held, or lost since the last run |
| `seo-geo-review` | On-page readiness: crawler rules match the stated policy, `llms.txt` only when opted in, the answer near the top, entities named in full, dates and authorship where the page type needs them. Advise only. Never rewrite client copy |

A missing SERP or AI-visibility source does not skip the on-page hygiene in `seo-geo-review`. It does skip live citation counts, which belong in the snapshot and the monitor, and it is listed under `Sources unavailable`.

## Project slots

Project slots for a public web front end live in that product repository's `.agents/project.md` Search slot: canonical host, locales and regions, sitemap path, robots and AI crawler policy, `llms.txt` opt-in, and a link to the current search brief or IA plan. **Links and values only.** The client lead decides the crawler policy and the opt-in. If those slots are empty, ask once and stop, or record them under Not checked ([never-invent-facts](../principles/never-invent-facts.md)).
