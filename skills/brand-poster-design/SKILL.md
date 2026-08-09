---
name: brand-poster-design
description: Design on-brand social posters and report cards using a project's own brand profile. Handles campaign visuals, metric overviews, leaderboards, launch announcements, countdowns, warnings, and concept comparisons. Reads brand rules from a BRAND.md profile instead of hardcoding any single brand.
---

# Brand Poster Design

Produce consistent social graphics from verified copy and a project's own brand profile.

This skill is **model-agnostic and brand-agnostic**. It carries the workflow, the layout library and the quality gate. The brand specifics live in a separate profile you supply, so the same skill serves any project.

## Before you start

1. Read the brand profile at `brand/BRAND.md` in the host project. If it does not exist, copy `brand/BRAND.example.md`, fill it in, and stop until it is filled.
2. Load whatever assets that profile points to: logo files, mascot or character reference, licensed fonts.
3. Confirm the **single primary message** of this poster, and verify every piece of copy, name, date, link and number against a source. This skill never invents data.

## Choose a layout

Read `references/poster-templates.md` and pick one. The library covers:

`metric overview` · `leaderboard` · `vertical combined` · `evolution comparison` · `spotlight reveal` · `side-by-side contrast` · `quote statement` · `countdown / warning / address notice`

If none fits, compose one, but keep the hierarchy rule below.

## Hierarchy rule

Every poster gets **at most**:

- one dominant title
- one supporting statement
- one CTA or one data group

Anything beyond this competes with itself. When a brief demands more, split it into a series.

## Workflow

1. Confirm message and verify all copy against source.
2. Select the layout.
3. Pass the brand assets to the image or design tool as explicit references, not as a text description of the logo.
4. **Generate the visual background first, then composite text and logos in a layout tool.** Image models still misspell, drop characters and warp logotypes. If typography accuracy matters at all, do not let the model render final text.
5. For a series, lock the approved first output and pass it as a style reference for the rest.
6. Inspect at full resolution before delivery.

## Quality gate

Check every item before shipping:

- [ ] Correct aspect ratio, safe margins respected
- [ ] Logo undistorted, correct lockup, adequate clear space
- [ ] Typeface matches the brand profile, or a close substitute in the same classification
- [ ] The brand's primary accent leads; secondary colours stay secondary
- [ ] Character or mascot identity matches the bundled reference, not the model's invention
- [ ] Every character of text is legible and factually exact
- [ ] No crowding, no fabricated icons, no extra logos, no unapproved claims
- [ ] Resolution meets the profile's minimum

## Hard rules

- **Never render an address, contract hash, wallet, phone number or legal entity name from memory.** Require approved source text and verify character by character. A single wrong character in a payment address is a real financial incident.
- Use a warning colour only for a genuine warning. Warning colours used decoratively destroy their signal value.
- Never substitute a different rendering style of the brand character unless the request explicitly asks for it.

## Related skills

- Run a news or announcement skill first when the source is an external item.
- Run a partnership skill for co-branded work, where two logo systems must coexist.
- Run a social copy skill afterwards for the accompanying post text.
