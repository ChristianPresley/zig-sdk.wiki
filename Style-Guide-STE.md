# Style Guide (STE)

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page tells you how this project applies ASD-STE100 Simplified Technical English, Issue 9<sup>[1](#ref-1)</sup>. The standard is copyrighted. This page cites its rules by number and does not copy its text. The repository file `docs/style/ste-profile.md` is the source of this page.

**Applies to:** all prose of the project.

## Surfaces

The profile applies to these texts:

- The README and the other Markdown files in the repository.
- Every page of the wiki.
- Doc comments (`///` and `//!`) in Zig source files.
- User-visible messages in the SDK.

The profile does not apply to identifiers, commit messages, quoted specification text, licenses, fixtures and generated files.

## Rules that the linter checks

`zig build lint-docs` reports an error for these rules:

- STE-5.1: a procedural sentence has 20 words or less.
- STE-6.3: a descriptive sentence has 25 words or less.
- STE-6.6: a paragraph has six sentences or less.
- STE-8.1: no semicolons.
- STE-4.2: no contractions.
- STE-1.1: only approved words. The project word list names words that we do not use.
- STE-GR-6: no Latin abbreviations.
- STE-GR-7: no gendered pronouns.

The linter reports a warning for these rules:

- STE-3.4: no complex verb forms.
- STE-3.5: an `-ing` word is only a technical noun from the approved list.
- STE-3.6: active voice.
- PRJ-1: a sentence starts with an uppercase letter.

## Word count

The linter counts words as the standard tells in rules 8.5 to 8.7. Text in parentheses, numbers, hyphenated words and code spans count as one word.

## Procedural and descriptive text

A section with a heading that starts with "Steps", "Procedure" or "How to" is procedural. Items of a numbered list are procedural. All other text is descriptive.

## RFC 2119 words

The MCP specification uses the words of RFC 2119<sup>[2](#ref-2)</sup>. In our prose we write them like this:

| Specification word | Our prose |
| --- | --- |
| MUST | must |
| MUST NOT | must not |
| SHOULD | We recommend that ... |
| MAY | can |

Use the uppercase words only inside a quotation of the specification.

## Technical nouns and technical verbs

The project declares its technical nouns and technical verbs in the [Dictionary](Dictionary). Use one term for one concept. Do not use a technical noun as a verb.

## Page template

Every wiki page has this shape:

1. A level-one title.
2. An HTML comment with the mode (`descriptive` or `procedural`), the review date and the versions it applies to.
3. A summary of six sentences or less.
4. An **Applies to** line.
5. Sections. A citation is a superscript number that links to the References section.
6. A References section. Each item has an anchor and links to a key of the [Bibliography](Bibliography).

## References

1. <a name="ref-1"></a> [STE100](Bibliography#ste100): ASD-STE100 Simplified Technical English, Issue 9.
2. <a name="ref-2"></a> [RFC2119](Bibliography#rfc2119): Key words for use in RFCs to Indicate Requirement Levels.
