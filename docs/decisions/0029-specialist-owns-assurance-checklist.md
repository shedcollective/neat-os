# 0029 — A specialist role may own a checklist the assurance agent runs

**Status:** Proposed
**Date:** 2026-12-11

## Context

The assurance agent is the one independent reviewer of a code agent pull request, and the only agent that posts the evidence pack. Search work needed a checklist on that pack. If the search agent both owned and ran the checklist, two agents would review one pull request, or the search method would sit inside assurance and drift from the role that holds the data. [Issue #46](https://github.com/shedcollective/neat-os/issues/46) proposed a specialist-owned checklist. [Issue #50](https://github.com/shedcollective/neat-os/issues/50) keeps the pack in assurance.

## Decision

A specialist role may own a checklist playbook that the assurance agent runs. The owner changes the checklist by pull request. Assurance stays the one independent reviewer of a pull request and the only agent that posts the pack. The search agent owns `seo-geo-review`. The rule lives in [conventions/search-agent.md](../../conventions/search-agent.md).

## Consequences

The search method can change without the assurance agent editing it. Assurance still posts one pack, with a Search row that links the detail comment. A second pack from the search agent is not allowed. Accessibility remains a planned assurance-run checklist ([issue #47](https://github.com/shedcollective/neat-os/issues/47)). This record is Proposed. New records stay paused until v1 ([README.md](README.md), [issue #85](https://github.com/shedcollective/neat-os/issues/85)). A director can drop this step.
