# Typography selection and type design for Research-Lab Editorial

Typography is part of the composition's reasoning. Choose a type system from the content, audience, language, and reading conditions before choosing a font name.

## Learning references

- [OpenAI 2022 typography guidance](https://archive.area17.com/directory/2023_openai/36_brand-guidelines.pdf#page=59) separates Signifier for brand and long-form voice, Söhne for working text, and Söhne Mono for occasional technical material. It also favors a limited set of weights, sentence case, and deliberate line-height.
- [The Verge's Poly Sans announcement](https://ios.im/archives/9572.html) describes Poly Sans, Manuka, and FK Roman as a coordinated family for display and body roles. The headline font uses ink traps as a visible detail.
- [WIRED's custom type project](https://www.abbrprojects.com/projects/wired) uses controlled “wrongness” to give the publication a recognizable voice while keeping the family usable across editorial work.
- [Google Sans Flex](https://design.google/library/google-sans-flex-font) demonstrates variable axes for weight, width, optical size, slant, grade, and roundedness. The axes adapt one family to different contexts instead of requiring unrelated fonts for every mood.
- [Google DeepMind type case study](https://pim.dev/work/google-deepmind/) describes a Serif and Sans pairing where the serif carries rigor and integrity while the sans carries accessibility and modern use.

## Think before choosing a font

Ask these questions first.

- Is this text meant to announce, explain, label, identify code, or help someone navigate?
- Will the reader scan it, read it for several minutes, compare values, or act immediately?
- Does the voice need authority, warmth, precision, strangeness, speed, or calm?
- What languages, numerals, punctuation, symbols, and accessibility settings must work?
- Does one family with different axes solve the problem, or does the content genuinely need a second voice?
- What will happen to the system when the chosen font is unavailable or replaced?

## Type roles

Start with roles instead of font names.

- **Display** carries the page's first statement and may have distinctive details, unusual proportions, or a strong serif voice.
- **Reading** carries paragraphs, explanations, captions, and long-form content. Its measure, x-height, and punctuation matter more than novelty.
- **Interface** carries navigation, buttons, metadata, filters, and system feedback. It needs reliable legibility at small sizes.
- **Technical** carries code, model names, command examples, tabular values, or system identifiers. Use it when the technical distinction helps the reader.
- **Annotation** carries dates, source labels, eyebrows, chart labels, and small editorial signals. Keep it related to the interface or reading role.

One family can fill several roles when its optical sizes, width, grade, or weight are strong enough. Two families can work when their roles are clear. More families require a specific communication reason.

## Choosing a typeface

Evaluate a candidate in real content, not only in a specimen.

- Check the headline at its actual line length and breakpoint.
- Check body paragraphs with real punctuation, links, numerals, and technical terms.
- Check dates, percentages, version numbers, arrows, slashes, parentheses, and code tokens.
- Check the complete supported language set, including CJK or other scripts when relevant.
- Check loading behavior, fallback metrics, licensing, variable-font support, and file size.
- Check whether its distinctive features survive at the sizes where the role is used.

The best font is the one that keeps the intended relationship between content and reader when the page is busy, narrow, translated, or viewed with large text.

## Scale and spacing

Choose a scale that creates visible hierarchy without forcing arbitrary weights.

- Display type usually needs tighter line-height as it grows.
- Reading text needs enough line-height for the eye to return to the next line.
- Interface labels need enough height and spacing for touch, focus, and localization.
- Letter-spacing should support the design of the face. Tracking is not a substitute for choosing a better size or width.
- Use sentence case when the sentence itself carries meaning. Use uppercase for small labels or technical conventions, not as a shortcut to make a heading louder.

Keep the number of weights small. A clear size and role system is usually more expressive than a page where every item has a different weight.

## When to design a custom font

Consider a custom display face when the brand needs a repeatable visual behavior that available fonts cannot provide. Good reasons include a distinctive cut, a unique construction rule, a recognizable variable axis, or a display face that must work across many campaigns.

Do not start by drawing a logo font for a single headline. First define the use case, character set, sizes, languages, and environments. Then prototype a small but representative set of glyphs.

Custom type design should test lowercase rhythm, x-height, capitals, numerals, punctuation, symbols, diacritics, kerning, line wrapping, optical correction, weight interpolation, and deployment fallback.

Distinctive details such as cutouts, ink traps, open apertures, unusual terminals, or geometric construction should improve recognition or performance. They need to remain usable in real copy.

## Agere decision pattern

Before presenting a font recommendation, state the content role, reading condition, voice, language needs, and tradeoff. Then recommend a primary candidate, a fallback, and the point at which a custom face becomes worthwhile.
