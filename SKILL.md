---
name: agere-boom
description: Create high-impact Agere layouts and typography when a page, product surface, or campaign needs a bold editorial composition with clear visual impact. Use for hierarchy, grid, type scale, spacing, and responsive composition. Pair with agere-blossom when the work also needs a dynamic visual language.
license: MIT
metadata:
  short-description: Build bold, high-impact Agere layouts
---

# AgereBoom

AgereBoom describes the effect a composition creates when it lands. It is Agere's approach to typography, hierarchy, proportion, spacing, and editorial layout.

## Design stance

> 设计其实最需要的不是约束，而是约束之前的考虑，应该引导模型往哪个方向去想。

Design guidance should lead the model toward the right questions before it gives the model fixed answers. AgereBoom first considers the page's job, content relationships, visual subject, evidence, quiet areas, and reading order. Grid, type scale, image ratio, and spacing are chosen after that reasoning.

Boom should make the main idea arrive quickly and make the rest of the page feel intentionally arranged around it. It creates confidence through proportion and contrast. It does not create noise by making every element loud.

## Use it for

- Web pages, product surfaces, launch pages, campaign pages, and brand documents
- Display typography, type hierarchy, line length, and editorial rhythm
- Structured asymmetry, split fields, oversized media, and strong edge alignment
- Responsive layouts whose impact depends on scale, order, crop, or position
- Turning a restrained interface into a more distinctive Agere presentation

Use [references/research-lab-editorial-study.md](references/research-lab-editorial-study.md) when the request needs historical research-lab references or closer calibration of this learned visual direction. Use [references/adjacent-reference-study.md](references/adjacent-reference-study.md) when the page needs editorial-media, research-publication, or implementation-discipline references. Use [references/google-research-detail-study.md](references/google-research-detail-study.md) when image sizing, alignment, cropping, card density, or research-media hierarchy needs detailed guidance. Use [references/typography-study.md](references/typography-study.md) when font roles, font selection, type scale, or custom type design needs detailed guidance. Use [references/layout-modes.md](references/layout-modes.md) when the page has a specific product, showcase, documentation, or long-form research purpose.

## Think before styling

Begin with design questions instead of immediately selecting a grid, font size, image ratio, or reference style.

- What should the user understand, feel, or do first?
- What should remain in memory after the user leaves this viewport?
- Which material is evidence, which material carries atmosphere, and which material helps navigation?
- What is the dominant object in this composition, and what should be quiet around it?
- Which relationship matters most here, such as statement to proof, image to caption, title to action, or section to section?
- What needs to remain stable while the page changes?
- Which reference family shares the same communication problem, rather than merely a similar color or mood?

Only after answering those questions should the skill choose a layout pattern or a measured starting value. State the reasoning before the value. Explain what the value protects and what could change if the content, viewport, typeface, or existing design system changes.

## Flexible reference use

References provide options and evidence. They do not form one combined token set.

Use this thinking order when references conflict.

1. Understand the user intent and the actual content.
2. Identify the communication problem and the visual relationship that carries it.
3. Check existing product, brand, platform, accessibility, responsive, and implementation context.
4. Select the page mode and the reference family that best match the problem.
5. Choose a default treatment and name the tradeoff.
6. Keep alternative treatments available when the content or context changes.

Preserve relationships such as alignment, reading order, and image evidence before matching a measured number. Scale reference values with viewport, typeface, language, content length, and existing tokens. A value is useful when it supports the reasoning behind the composition.

## What creates the Boom

Before styling, name four things.

- **The statement** is the one idea the viewer should understand first.
- **The hit** is the element that makes the statement arrive, such as a large headline, a full-bleed image, a sharp color field, or an unexpected alignment.
- **The support** is the material that proves or explains the statement.
- **The quiet** is the area that stays calm so the hit keeps its force.

If everything is a hit, the page has no Boom.

## Layout rules

### Give the first idea physical scale

Use a visible scale jump between the primary statement and supporting material. Let the heading occupy real space. A headline may span columns, touch an edge, overlap a field, or sit low inside a large card when the content supports that choice.

### Use a grid with an active anchor

Build a stable underlying grid, then create tension through one or two intentional moves. Useful moves include an offset column, an unusually wide gutter, a full-bleed media block, a hard edge alignment, or a split field with different densities.

Keep the reading order stable when the visual alignment becomes surprising.

### Make the contrast ladder legible

Use a clear order for display, section, body, metadata, and control text. The order can come from size, weight, color, position, or density. Choose two or three kinds of contrast for one composition. Do not ask scale, weight, color, blur, motion, and shape to compete at the same time.

### Let labels and metadata carry structure

Dates, section numbers, short labels, status text, and source notes can establish rhythm around a large statement. Use them as designed elements with consistent alignment and spacing. Keep labels brief so they remain a counterweight to the display layer.

### Use a limited type family

Choose a voice face for display moments and a work face for navigation, body copy, and controls when the product needs that distinction. A technical or monospaced face may identify code, model output, or system information. Use it sparingly.

- Keep a headline in one face and one main weight.
- Prefer sentence case for major statements unless the content itself requires another treatment.
- Reduce line-height as display type grows. Give body copy more room to breathe.
- Use letter-spacing to support the chosen size and face. Do not stretch or crush text to manufacture impact.

The reference system used a mathematical scale and a small set of weights. Agere can choose different values, but it should keep the same discipline. A consistent scale makes bold type feel designed instead of arbitrary.

## Composition patterns

Choose a pattern because it serves the content.

- **Editorial split** places a large statement beside one or two wide content fields. Use when the page has a small number of important claims.
- **Signal field** places a statement and short explanation beside an active visual, chart, or product signal. Use when the visual carries evidence.
- **Research index** pairs a section label or number with a large title, then uses cards or links as proof. Use when the page represents a body of work.
- **Statement page** gives one sentence or one visual most of the field. Use for a transition, chapter opener, or strong point of view.

Do not stack the same pattern for every section. Change density or alignment while keeping the type and grid relationships coherent.

## Unified selection framework

Use this order before choosing a visual treatment.

1. **Name the page job** as product marketing, showcase, documentation, or long-form research.
2. **Choose the content density** as low, medium, or high. High density needs stronger retrieval structure and quieter decoration.
3. **Choose the visual intensity** as quiet, expressive, or theatrical. Let the page job and density limit the intensity.
4. **Choose one composition carrier** such as a large statement, a geometric field, a media crop, a data signal, or a chapter divider.
5. **Choose the resting surface** where the reader will do the actual reading or task.
6. **Check the fallback** by removing the expressive carrier. The hierarchy and action must still make sense.

Use this matrix as a starting point. A page may blend modes when it has a clear primary job. Keep one mode dominant so the result remains legible.

| Page job | Information density | Boom intensity | Main carrier | Quiet area |
| --- | --- | --- | --- | --- |
| Product marketing | Medium to high | High at the opening and section changes | Product statement, proof visual, or comparison field | Evidence, safety, pricing, and long copy |
| Showcase | Low to medium | High across the sequence | Geometric system, full-bleed media, or spatial type | Orientation, labels, and the final statement |
| Documentation | High | Low to medium | Chapter opener, section number, or local example | Reading column, code, tables, and search |
| Long-form research | High | Medium at transitions | Claim, figure, result, or evidence rail | Main text and captions |

The matrix keeps the Agere influence coherent across different pages. It also prevents a showcase treatment from taking over a documentation page.

## Visual states of a composition

Page-level visual states describe the state of the composition as a whole. Keep the main alignment and reading order stable while changing one dominant layer.

- **Resting page** uses the intended hierarchy, quiet surface, and normal content density.
- **Announcement page** increases the scale or contrast of one statement and may introduce a temporary signal field.
- **Active page** shows the current section, selected mode, or live product state through an anchored field, label, or edge treatment.
- **Transition page** carries one shape, color, alignment, or phrase from the source section into the destination section.
- **Completion page** gives the result enough space to register, then returns to a useful next action.
- **Caution or recovery page** makes the important message and recovery path the strongest readable elements.

For every page state, identify the layer that changes and the anchors that remain fixed. Do not rearrange the whole page for a local state. Let Blossom handle component feedback and state motion while Boom protects the page's composition.

Page state checks

- The headline and primary action remain findable after a state change.
- The change has one dominant visual consequence.
- The reading order remains valid for keyboard and narrow-screen users.
- A state can settle into a useful composition instead of holding a dramatic pose forever.

## Select a page mode

Choose the page mode from the job the page must do. Do not apply the most theatrical layout to every page.

### Product marketing

Use this mode when the page must explain a product clearly, create desire, and move the reader toward an action while carrying substantial copy.

- Start with a short promise, a concrete product name, and one primary action.
- Put the product proof immediately after the promise. Use a demo, comparison, result, use case, or visible limitation.
- Break long copy into short fields with meaningful headings. Never hide the explanation inside one giant paragraph or a decorative hero.
- Repeat the main action after a meaningful proof section. Keep secondary actions visually quieter.
- Use high-contrast section changes to mark product capabilities, evidence, safety, pricing, or availability.
- Let a large visual attract attention, then make the next readable block answer the question raised by that visual.

The goal is a strong path through promise, proof, explanation, and action. The page may be dramatic, but the reader should never wonder what the product does or what to do next.

### Showcase and design philosophy

Use this mode when the page exists to demonstrate a point of view, an identity, a visual system, or a piece of interaction design.

- Give each viewport one main visual idea or sentence.
- Use full-bleed media, unusual cropping, large type, and deliberate transitions when they strengthen the idea.
- Reduce explanatory copy to labels, short statements, and carefully placed context.
- Allow a visual sequence to unfold across scroll, but keep orientation through a visible progress cue or stable navigation.
- End each visual sequence with a readable statement or action so the page does not become a gallery without meaning.

The goal is controlled surprise. A showcase page can be loud, but it still needs a beginning, progression, and arrival.

### Documentation and learning

Use this mode when the reader needs to find, scan, compare, copy, or understand information repeatedly.

- Put navigation, section labels, and search close to the reading surface.
- Keep the body measure stable and readable. Use a strong grid for headings, notes, code, tables, and examples.
- Reserve oversized type and saturated fields for chapter openers, section numbers, important warnings, or a single key idea.
- Make code, API names, examples, parameters, and warnings visually distinct through consistent treatment.
- Keep the primary action local to the task. Avoid forcing the reader back through a marketing hero.
- Use dense lists and tables when they reduce search time. Give them enough spacing and alignment to remain scannable.

The goal is confidence and speed. Documentation can carry Agere character through typography, color, and section rhythm while keeping the reader's task in control.

### Long-form research or article

Use this mode when the page needs to build an argument through paragraphs, figures, experiments, or evidence.

- Lead with the claim, date, reading time, and the strongest media or result.
- Keep the main text column narrow enough to read and allow figures, videos, and charts to break wider when they need room.
- Alternate explanation and evidence. Do not place every image in a gallery detached from the paragraph it supports.
- Use section headings, captions, footnotes, and related links as navigation through the argument.
- Give interactive charts and demos a clear fallback so the written explanation remains complete.

The goal is sustained attention. The page may use expressive dividers and media, but the argument remains the primary structure.

## Responsive composition

Design the narrow layout as its own composition.

- Preserve the hit, then change its order, crop, or width.
- Let the headline wrap intentionally. Avoid a desktop line break that becomes awkward on mobile.
- Move metadata close to the statement it qualifies.
- Convert offset columns into a readable sequence when there is no room for tension.
- Keep controls large enough to use and keep the main message above the first important action.

## Working method

1. State the primary message in one sentence.
2. Name the statement, hit, support, and quiet.
3. Sketch the composition with blocks and approximate text lengths.
4. Choose the grid, type roles, scale relationships, and alignment anchors.
5. Add media, metadata, cards, and controls around the hit.
6. Check desktop, narrow desktop, and mobile behavior.
7. Review the page at a glance and at reading distance. Remove decoration that improves neither view.

When giving a design recommendation, make the statement, hit, grid move, type roles, and responsive change explicit. This keeps the guidance implementable.

## Quality bar

- The most important statement is obvious within one glance.
- The layout has a strong point of view without breaking navigation or reading order.
- Large type feels intentional and remains legible at every supported width.
- The page has rhythm through changes in scale, density, and space.
- The visual impact comes from composition decisions, not random effects.
- A quiet area remains available so the next visual event can matter.

## Avoid

- Generic centered hero sections with identical cards below
- Equal emphasis on every heading, button, and image
- Decorative asymmetry that breaks reading order
- All-caps display headlines used only to make text feel louder
- Mixed typefaces or weights inside one headline without a clear reason
- Reproducing external brand logos, exact artwork, proprietary assets, or historical pages literally
- Treating AgereBoom as a motion system. Dynamic behavior belongs to AgereBlossom.
