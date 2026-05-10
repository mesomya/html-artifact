# Visual Systems for HTML Artifacts

Use this reference to make HTML artifacts feel intentionally designed, readable, and premium without turning them into websites.

## What an Artifact Is

An HTML artifact is a self-contained surface for understanding or manipulating information:

- implementation plans
- specs and PRDs
- code reviews and annotated diffs
- research reports
- feature explainers
- architecture maps
- comparison grids
- timelines and workflows
- triage boards
- prompt/config editors
- design explorations
- data summaries

It is not a landing page, SaaS homepage, portfolio, or marketing site unless the user explicitly asks for that.

## Pick a Visual System

Before coding, choose one coherent visual system and apply it consistently.

Define:

- **Tone**: editorial, technical, premium, playful, quiet, bold, archival, studio-like, research-heavy, operational, etc.
- **Density**: airy for conceptual reading, medium for plans/reports, dense for reviews/data/specs.
- **Palette**: one background family, one text system, one or two accents, semantic colors only where useful.
- **Typography**: one display face/style, one body face/style, optional mono for code/data.
- **Layout rhythm**: grid, sidebar, timeline, split pane, document rail, canvas map, table-first, or board.
- **Graphic vocabulary**: borders, rules, labels, callouts, arrows, chips, SVG diagrams, annotations, or subtle texture.

Once chosen, do not mix unrelated visual languages. Extend the same system for every section.

Design with more taste, not less. Do not retreat to plain document styling to avoid mistakes. Strong editorial typography, decisive color fields, visual rhythm, diagrams, and tasteful ornament are encouraged when they help the artifact feel authored and easier to read.

## Artifact Structures

Choose structure based on content, not decoration:

- **Plan**: phases, dependencies, risks, validation, milestones, sequence diagram.
- **Spec**: goals, non-goals, requirements, flows, decisions, open questions.
- **Review**: findings by severity, annotated diff/code panes, risk map, test gaps.
- **Explainer**: concept map, flow diagram, glossary, key snippets, gotchas.
- **Report**: executive summary, evidence, charts/tables, implications, recommendations.
- **Comparison**: decision matrix, tradeoff cards, score rows, "best when" guidance.
- **Editor**: editable fields, live preview, validation states, export/copy action.
- **Triage**: draggable or grouped columns, filters, priority markers, export summary.
- **Prototype**: make the whole artifact a prototype surface: app frame, storyboard states, interaction controls, callout overlays, state rail, and live simulated behavior.

Do not dashboardify content unless the source is actually metric-heavy.

## Composition Before Boxes

Avoid making every idea a bordered rounded rectangle. Boxes are allowed, but a box must earn its place as a meaningful container, state, surface, or object.

Use these alternatives before adding another card:

- **Editorial spread**: large headline, deck, columns, pull quotes, sidenotes, section rules.
- **Left rail / right canvas**: navigation or metadata rail beside a large reading/prototype surface.
- **Timeline / stepper**: connected vertical or horizontal sequence with ticks, labels, and state.
- **Swimlanes**: actors, systems, phases, or states arranged in rows/columns with connectors.
- **Annotated canvas**: screenshot/app frame/code block with numbered callouts and leader lines.
- **Color bands**: full-width sections with purposeful palette shifts.
- **Matrix/table**: dense comparison with aligned rows instead of repeated cards.
- **Map/network**: nodes, edges, dependency arrows, ownership lines, or risk paths.
- **Storyboard**: multiple states shown as frames with captions and arrows.
- **Spec sheet**: structured labels, measurements, constraints, and acceptance criteria.
- **Document rail**: sticky outline, status markers, and anchors paired with flowing content.

If a section has more than three similar cards, consider a table, timeline, rail, list with dividers, or connected diagram. If everything is boxed, the artifact has no hierarchy.

## Prototype Artifacts

When asked to show or prototype an app, do not build a beige explanatory page with a small app mockup inside it. Make the artifact itself feel like a designed prototype environment.

- Put the product surface at the center and let explanations orbit it as callouts, rails, overlays, or state panels.
- Show actual states: empty, focused, active, success, error, loading, paused, selected, or blocked.
- Use storyboard frames or toggles when one screen cannot communicate the interaction.
- Make control buttons feel like part of the prototype, not generic page chrome.
- Use overlays, scrims, spotlight rings, arrows, magnified details, and leader lines to explain interactions visually.
- Avoid calling the work "rough preview", "quick mockup", "simple demo", or "basic sketch" unless the user asked for roughness.
- If the artifact is clickable, make the clicks visibly change state and update explanatory text.
- Prefer one highly composed prototype surface over many small boxed explanations.

## Taste Rules

- Make it look premium, deliberate, and human-made. Use color, spacing, type contrast, diagrams, and tasteful ornament to improve comprehension.
- Prefer strong information design over generic UI components.
- Use asymmetry, editorial sectioning, split panes, side rails, sticky summaries, or spatial diagrams when they clarify the reading path.
- Use cards only for meaningful grouping. Do not put every paragraph in a card. Do not let cards become the default answer to layout.
- Use tables for real comparison or dense data. Style them carefully: sticky headers when useful, aligned numbers, clear row grouping, and restrained zebra or divider treatment.
- Use SVG for diagrams when it makes relationships clearer than prose.
- Use visual contrast confidently: oversized display type, small mono labels, accent rails, color-backed sections, numbered markers, diagram strokes, and pull quotes.
- Prefer a few strong visual moves over many timid bordered boxes.
- Use motion sparingly for orientation: reveal, highlight, filtering, tab changes, copy feedback. Motion must not distract from reading.
- Animate only `transform` and `opacity`; avoid animating layout properties such as `top`, `left`, `width`, or `height`.
- Make mobile layouts intentionally collapse to one column or scrollable panes. Avoid horizontal overflow except for deliberate wide tables/code panes.

## Typography and Color

- Do not default to `Inter`, `Roboto`, `Arial`, `Open Sans`, or plain system font stacks as the artifact's personality.
- Choose type intentionally. Editorial artifacts can use serif/sans contrast; technical artifacts can use crisp grotesk plus mono; operational artifacts can use compact sans plus tabular numbers.
- Keep body text readable: comfortable line height, controlled line length, strong contrast.
- Avoid low-contrast gray-on-gray body text.
- Avoid pure black on pure white when a softer ink/paper pairing would read better.
- Use accent colors as structure: severity, ownership, status, phase, dependency, or emphasis.
- Avoid generic purple/blue AI gradients, neon glows, blurry blobs, default glassmorphism, and random mesh backgrounds.
- Do not make every artifact beige, gray, or slate. Choose palettes that fit the artifact's tone: dark editorial, high-contrast studio, crisp technical, warm paper, sharp monochrome with one accent, tri-tone editorial, etc.

## Artifact-Specific Anti-Slop

Hard failures:

- Treating the artifact like a website or landing page.
- Adding fake website chrome: navbars, login/signup buttons, pricing sections, testimonials, app-store badges, "Book a demo", or marketing CTAs.
- Opening with a generic centered hero instead of the artifact's actual purpose.
- Wrapping Markdown in styled HTML without restructuring it.
- Creating walls of prose.
- Hiding important content behind excessive accordions or interactions.
- Inventing fake metrics, people, tickets, companies, citations, screenshots, or examples.
- Using placeholder content: `Lorem ipsum`, `John Doe`, `Jane Smith`, `Acme`, `FooCorp`, `99%`, `10x`, `$1M`, unless supplied by the user.
- Using AI filler copy: "Elevate", "Unlock", "Seamless", "Transform", "Supercharge", "Next-gen", "Game-changing", "Delve".
- Dashboardifying everything with KPI cards, progress rings, charts, and stat tiles when the source has no such data.
- Card spam or default three-equal-card rows.
- Box-first composition where every section, step, or paragraph is placed in the same rounded rectangle.
- Timid styling that looks like a default wireframe with nicer colors.
- Self-deprecating labels such as "rough preview", "quick mockup", "simple demo", or "basic version" unless the user supplied that wording.
- Emoji as structural icons, bullets, or status markers.
- Generic icon clutter that does not aid comprehension.
- Heavy generic shadows, harsh borders, Bootstrap-looking components, or unmodified template aesthetics.
- Decorative elements that compete with the content.
- Fake controls that do not work.
- Omitting decision-critical content to make the artifact prettier.
- Leaving placeholders, TODOs, ellipses, skipped sections, or comments like `<!-- add more here -->`.

## Quality Check

Before delivery, inspect the code mentally against these checks:

- Does the first screen communicate what this artifact is and why it exists?
- Is the source content transformed into a more readable visual structure?
- Are important details preserved somewhere discoverable?
- Is there one coherent visual system?
- Did you choose a composition model before adding cards?
- Are boxes/cards used sparingly and purposefully?
- Does the artifact use enough typography, color, diagramming, and spatial structure to feel designed?
- Are color, typography, spacing, and diagrams serving comprehension?
- Are there any website/landing-page tropes that should be removed?
- Are all interactive controls functional?
- Is the HTML complete, portable, and free of placeholders?
