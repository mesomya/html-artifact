# HTML Artifact

A skill for turning dense agent output into polished, human-readable HTML artifacts.

Markdown is still useful for terse notes and files that people edit directly. But for plans, specs, code reviews, explainers, research reports, prototypes, and interactive thinking surfaces, HTML can carry more structure: typography, spatial layout, diagrams, annotations, tables, controls, and visual hierarchy.

`html-artifact` teaches an agent to produce those artifacts as designed single-file HTML documents, not as styled Markdown and not as fake landing pages.

## What It Is For

- Implementation plans that people will actually read
- Specs, PRDs, and decision documents
- Code review explainers and annotated diffs
- Research reports and technical explainers
- Architecture maps, flows, timelines, and matrices
- Prototype surfaces for app ideas and interaction demos
- Throwaway editors for prompts, configs, ticket triage, or structured data

## What It Optimizes For

- Human comprehension over agent readability
- Strong visual hierarchy over walls of text
- Editorial composition over box-heavy dashboards
- Diagrams, rails, timelines, tables, callouts, and annotations where they clarify the material
- Coherent visual systems: typography, palette, density, layout rhythm, and graphic vocabulary
- Complete, portable, single-file HTML unless a user asks otherwise

## What It Avoids

The skill explicitly pushes agents away from common AI HTML failure modes:

- generic landing pages, SaaS homepages, navbars, pricing sections, and fake CTAs
- Markdown wrapped in nicer colors
- card spam and default three-box layouts
- timid beige wireframes
- dashboards with fake KPIs when the source has no data
- generic purple/blue gradients, neon glows, and default glassmorphism
- `Inter`, `Roboto`, `Arial`, `Open Sans`, or plain system fonts as the default personality
- fake controls that do not work
- placeholder data, fake names, fake metrics, and AI filler copy

## Design Philosophy

Good HTML artifacts feel authored. They choose a point of view and carry it through the whole file.

The artifact should open with the thing the reader needs: the decision, the explanation, the map, the plan, the prototype, or the review. It should use visual structure to make the content easier to understand: not less design, but better design.

The skill includes extra guidance for avoiding box-first layouts. Agents are encouraged to reach for editorial spreads, side rails, annotated canvases, timelines, swimlanes, matrices, storyboards, connected maps, and color-backed sections before adding another rounded card.

## Installation

Install with a skills-compatible agent:

```bash
npx skills add https://github.com/mesomya/html-artifact --skill html-artifact
```

Then invoke it explicitly:

```text
Use $html-artifact to turn this plan into a polished HTML artifact.
```

Or:

```text
Use $html-artifact to prototype this app flow as a single interactive HTML file.
```

## Contents

```text
html-artifact/
  SKILL.md
  references/
    visual-systems.md
```

`SKILL.md` contains the short operating protocol. `references/visual-systems.md` carries the visual-system guidance, composition alternatives, prototype rules, and anti-slop checklist.

## License

MIT
