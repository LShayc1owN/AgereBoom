# Google research-site detail study for Research-Lab Editorial

This reference learns detailed layout behavior from Google Research, Google DeepMind, Google Design, and related public design documentation. It focuses on image geometry, alignment, spacing, and content density. Measurements from third-party extraction are observations for Agere, not official Agere tokens or universal requirements.

## How to use the measurements

Treat the observations in three levels.

- **Invariant relationships** preserve readable measure, shared alignment, stable media boxes, and clear evidence.
- **Strong defaults** include narrow text beside media, restrained resting shadows, and generous section rhythm.
- **Starting values** include container width, gutter size, column count, type size, and section gap. Adapt them to the product's existing system and the content.

Before choosing an image size, ask what job the image has. A research artifact may need its natural ratio so the evidence remains intact. A portrait may need a stable crop that protects the face. A product image may need a wide frame because the interface or environment is part of the proof. A decorative image may accept a stronger crop because its role is atmosphere. The reason for the ratio comes before the ratio itself.

## Google Research

Learning sources: [Google Research](https://research.google/), [Research areas](https://www.research.google/research-areas/), and [an independent measured layout study](https://www.designmdpro.app/websites/google-research)

Observed detail patterns

- A centered desktop container is measured at about 1296px with 24px gutters in the independent study. Treat this as one useful desktop starting point, not a required width.
- The page uses a 12-column grid. Feature cards commonly occupy four or five columns, then collapse to the full width on smaller layouts.
- Text beside media is kept narrow, around 380px in the measured examples. Preserve the relationship between text and media while adapting the exact measure to the typeface and language.
- Large display type receives substantial clearance. One measured hero uses a 72px display size with about 80px of space around the major statement. Scale both values together when the viewport or typeface changes.
- Major sections use generous vertical rhythm, commonly around 60–80px between bands. Use the smallest rhythm that still separates the ideas clearly.
- Images appear as deliberate media frames with a stable crop. Real photography and flat illustration share a frame system.
- Resting cards rely on hairline borders and white space. Elevation appears on interaction instead of being permanently expressed through shadows.
- Metadata, captions, dates, and eyebrows use a smaller, quieter text tier. They stay aligned to the same grid as the main content.

Agere translation

- Define an image box before placing the image. Give the box an aspect ratio, crop rule, focal point, and caption position.
- Keep the text column narrow when it sits beside a research image. Let the image grow wider when the image itself is evidence.
- Use 1px borders or tonal surfaces for resting cards. Reserve shadows and stronger borders for interaction or separation that needs to be noticed.
- Keep major section gaps large enough for a new idea to register. Use smaller gaps inside a card or text group.
- Let the same grid align the image edge, title edge, metadata edge, and action edge.

When these relationships are clear, use the measured values as a starting point. If a different width or gap makes the content easier to understand, choose the clearer value and explain the reason.

## Google DeepMind

Learning sources: [Google DeepMind research](https://deepmind.google/research/), [Google DeepMind publications](https://deepmind.google/research/publications/), and [Google DeepMind projects](https://deepmind.google/research/projects/)

Observed detail patterns

- Breakthroughs, latest news, publications, and “from the lab” content are separated into distinct content families.
- Breakthrough cards use an image or video as evidence, followed by a short title and an explanatory sentence. The media leads and the text interprets.
- News items expose date and category metadata before the action. This makes a mixed feed scannable without equalizing every item.
- Publications use a denser list structure than project showcases. Their layout prioritizes title retrieval and pagination over image drama.
- Project pages use consistent media frames across very different subjects such as game environments, scientific imagery, and robotics.

Agere translation

- Assign a media ratio to the content family. A showcase can use a large visual frame. A publication list can omit images or use small consistent thumbnails.
- Keep metadata in one predictable location. Do not move date, category, or source labels around to fill visual gaps.
- Let the media explain the claim, then keep the title and summary close enough to read as one unit.
- Use pagination, filters, or category rails when the content is a library. Do not turn a library into an endless gallery.

## Google Design and Research@

Learning sources: [Google Design](https://design.google/about) and [Google Research@ case study](https://jjmdjr.com/google-research-brandevent/)

Observed detail patterns

- Google Design treats speculation, work in progress, and finished product as different editorial subjects while keeping a shared platform.
- Research@ uses research artifacts, layered imagery, hand-drawn marks, and dynamic type to show work in progress.
- The expressive layer is placed around the research material. It does not replace the artifact, caption, or explanation.

Agere translation

- Add visual irregularity around a stable information frame. Keep the research artifact itself aligned and legible.
- Use annotations, arrows, dots, or crop marks only when they point to a real relationship.
- Give unfinished work a looser visual treatment while keeping the evidence and labels exact.

## Image geometry rules for AgereBoom

Use these as starting rules and adapt them to the content.

- **Hero evidence** uses a wide 16:9 or 3:2 frame when the image demonstrates a product or environment.
- **Portrait or people** uses a 4:5 or 1:1 frame when the person is the subject.
- **Research artifact** uses a 1:1 or natural-ratio frame when the diagram, chart, paper, or screenshot needs to remain intact.
- **Decorative crop** may use an unusual ratio when it supports the page's dominant gesture. Preserve the evidence whenever the image carries factual content.
- Align the image, title, metadata, and action to shared anchors. A card may vary in height, but its core reading edges should remain predictable.
- Keep captions attached to the image they explain. Do not place a caption in a separate visual region where its relationship becomes ambiguous.
- Preserve the image box during loading and responsive changes so a late image does not move the reading order.

## Detail review

Before finishing a page, inspect the following at desktop and mobile widths.

- Image aspect ratios are intentional and consistent within a content family.
- The focal subject survives the crop.
- Text and media share a clear alignment edge.
- Cards in one row have comparable visual weight.
- Captions, dates, and tags sit close to the content they qualify.
- Section gaps distinguish ideas without creating empty dead zones.
- Images load into reserved space and do not cause layout shift.
