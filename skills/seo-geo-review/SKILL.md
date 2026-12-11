---
name: seo-geo-review
description: >-
  Search checklist for a pull request that touches a public web page. The
  search agent owns and runs it. On-page readiness only. Never invent a
  figure. Never rewrite client copy.
---

# seo-geo-review

Check a product pull request against search and answer-engine on-page readiness. The **search agent** owns and runs this checklist. Follow [search-shared.md](../search-shared.md). Evidence, source classes, SERP features, and answer-engine visibility are defined there. Do not restate them. Who may ask and sources live in the filled bot passport ([templates/agent/passport.md](../../templates/agent/passport.md)).

This playbook covers **on-page readiness**: whether the changed pages can be indexed, can win the SERP features the brief named, and can be cited. It does not report current live visibility or target terms. Those are [`seo-snapshot`](../seo-snapshot/SKILL.md) and [`search-brief`](../search-brief/SKILL.md).

It runs on demand, or from a search agent listener on the product repository, before release. It posts one comment.

## When to use

- A product pull request's diff touches a public web page, a shared head, `robots.txt`, a sitemap, or a redirect, and a person or a search agent listener asked for this checklist before release.

## When not to use

- Keyword research, intent, or target SERP features (that is [`search-brief`](../search-brief/SKILL.md)).
- An on-demand read of current visibility (that is [`seo-snapshot`](../seo-snapshot/SKILL.md)).
- Scheduled monitoring of what changed (that is [`search-monitor`](../search-monitor/SKILL.md)).
- Accessibility (that is `a11y-review` when it exists).
- Performance, Core Web Vitals, uptime, or hosting (devops agent).

## Settings

This playbook takes a product pull request: URL, head SHA, linked ticket, and a preview URL when one exists. It reads the Search slot in `.agents/project.md`. Shared names are in [search-shared.md](../search-shared.md#settings). It does not take `<domain>` or `<period>`. Shared evidence rules are in [search-shared.md](../search-shared.md#evidence).

## Steps

Copy this list into the todo list. A skipped step stays, with a `skip:` reason.

1. **Scope and plan.** List the routes, templates, and components the diff touches, plus shared head, robots, sitemap, and redirect files when touched. Read the project Search slot and the linked search brief or IA plan. Empty slot: note it under Not checked. Do not invent a host, a policy, or a brief line.
2. **Indexability.** Status codes, `robots` meta and `X-Robots-Tag`, `robots.txt`, canonical (host, protocol, trailing slash, self-reference), `hreflang` when there is more than one locale, permanent one-hop redirects for renamed or removed slugs, new routes in the sitemap, preview builds `noindex`, production builds not `noindex`.
3. **Head and metadata.** One unique `<title>` and meta description per page, `lang` on `<html>`, Open Graph and social card tags.
4. **Structure and content.** One `h1`, headings in order and matching the brief. Primary content in the server HTML, not only after client script. No accordion or tab that removes content from the HTML. Real `<a href>` links with descriptive text. Each new page has an internal link in. This is on-page readiness for [SERP features](../search-shared.md#serp-features), not a live occupancy report.
5. **Structured data.** JSON-LD with schema.org types that match visible content. No markup for content that is not on the page. Name the validator, or write `needs validation`.
6. **Answer-engine readiness.** AI crawler rules match the project's stated policy. `llms.txt` only when the project opted in. Content clarity for citation: the answer near the top, entities named in full, dates and authorship where the page type needs them. Advise only. Never rewrite client copy. Do not report whether an engine cites the site today. That is [`seo-snapshot`](../seo-snapshot/SKILL.md).
7. **Brief alignment.** Title, `h1`, and slug against the brief. No new figures here. Cite the brief. No brief: note it under Not checked.
8. **Findings.** Each finding has a severity, a rule reference (the search engine's published guidance, the schema.org type, the `llms.txt` proposal, or the brief line), where, evidence, and a suggested patch as a `suggestion` or `diff` block.
9. **Post or replace one comment** whose body starts `## SEO and GEO review`, edited in place for each head SHA. Review event `COMMENT` only. Never approve or request changes.

## Severity

- `blocker` can remove pages from the index or answer engines, or breaks the brief: production `noindex`, wrong canonical host, content gone from the HTML, removed slug with no redirect.
- `should-fix` degrades search or citation.
- `nit` is advisory.

## Comment

The first heading stays exactly `## SEO and GEO review`.

```
## SEO and GEO review
Head: <sha>

### Scope
- <route, template, or file>

### Findings
- **<blocker|should-fix|nit>.** <claim>
  - Rule: <reference>
  - Where: <file, line, or URL>
  - Evidence: <what the diff or preview shows>
  - Patch: <suggestion or diff, or none>

### Not checked
- <empty slot, missing preview, or skipped check>

### Sources unavailable
- <source class, or none>
```

## Contract with the code agent

- In: the product pull request (URL, head SHA, linked ticket, and a preview URL when one exists), and the ticket linking the search brief. The code agent adds nothing new.
- Out: the `## SEO and GEO review` comment with patches. The code agent applies or declines each finding with a reason. A person settles a disagreement and merges. No agent here commits to the product repository, approves, or merges.

## Stop

Complete when the comment is current for the head SHA. Not complete if the agent committed, pushed, approved, merged, claimed a ranking, rewrote client copy, reported live visibility as a review finding, or edited this checklist.
