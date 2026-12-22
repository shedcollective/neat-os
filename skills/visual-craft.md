# Visual craft

A self-check for visual drafts the design and UX playbooks produce. The items are public UI polish guidance, restated in our own words. This file is **not** a playbook.

## Scope

The list applies to the agent's **own drafts** only. It is not a licence to rework approved client work. When feedback names a change, change only what the feedback asks for.

[`mockup`](mockup/SKILL.md) and [`design-handoff`](design-handoff/SKILL.md) use the whole list. [`wireframes`](wireframes/SKILL.md) are greyscale, so they use only the spacing and alignment items (1 to 5, and 12). They skip colour, type, and shadow.

This list does not replace the PNG checks already in [`mockup`](mockup/SKILL.md): overlaps, clipping, and laptop readability. Connector screenshots cap at 1024px; do not treat those as full-resolution proof. [`design-qa`](design-qa/SKILL.md) compares a built page with its Figma frames and belongs to the assurance role. Do not run this list as that playbook.

## Checklist

1. **Shared left edge.** Text in a group shares one left edge. Centre only a single line, unless the brand says otherwise.
2. **Icons with labels.** An icon matches its label's line height and sits centred on the label's first line. The gap is consistent (8px by default).
3. **Shared guides.** Edges of cards, images, and sections line up on shared guide lines. Nothing sits 1px or 2px off.
4. **Spacing scale.** Every gap and padding comes from the spacing scale. Section gaps are consistent. Use 8px steps. A 4px step for small gaps inside components is an [open decision](#open-decision-4px-step).
5. **Proximity.** Related items sit closer together than unrelated ones.
6. **Squint test.** When the PNG is blurred, the most important item is still the first thing you notice.
7. **One primary action.** Each view has one primary button. Other actions use secondary or text-link styles.
8. **Type scale.** All text uses the file's type scale. Headings are clearly larger or heavier than body text. Body line height is about 1.5.
9. **Accent and contrast.** Keep the accent colour for primary actions and key states. Text meets WCAG AA contrast: 4.5:1 for body text, 3:1 for large text.
10. **Corners, borders, and shadows.** Corner radius, borders, and shadows match across similar components. A nested element uses a smaller radius than its container.
11. **Copy.** No leftover placeholder text. Test long, realistic strings. No heading ends on a single word.
12. **Do not cut to fit.** Never delete content from the source or the brief to make a layout fit. Simplifying means restyling, regrouping, or disclosing it in stages.

## Open decision: 4px step

Whether a 4px step is allowed for small gaps inside components is **not decided**. Until a person decides, prefer 8px. If a draft uses 4px, say so at handoff as an open exception. Do not treat 4px as part of the scale yet.

## Why

Visual playbooks were restating fragments of the same polish rules, so a later step could not point at one list. One file holds them. Playbooks point here ([writing.md](../conventions/writing.md): say it once, then link).

Not chosen: a new playbook, because this is a checklist a step already runs, not a task with its own When to use. Not chosen: a convention, because it binds design and UX drafts, not every Shed repository.

New architecture decision records are paused until v1 ([#85](https://github.com/shedcollective/neat-os/issues/85)).
