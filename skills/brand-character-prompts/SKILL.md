---
name: brand-character-prompts
description: Convert a scene description into an image-generation prompt that keeps a brand character visually consistent across contexts. Encodes the character's non-negotiable traits as guardrails so generation models cannot drift on material, proportion or expression. Reads character DNA from a BRAND.md profile.
---

# Brand Character Prompts

Put a brand character into any scene without it turning into a different character.

Read the character rules in `brand/BRAND.md` first. If the profile has no character section, this skill does not apply.

## Why this exists

Generation models drift on brand characters in a predictable order:

1. **Material first.** Translucent becomes opaque, matte becomes glossy, soft becomes rigid.
2. **Then proportion.** Chunky becomes slender, oversized heads normalise.
3. **Then expression.** Specific becomes generically cute.
4. **Colour last**, which is why colour-only brand guidance fails to hold a character together.

So the prompt must state the material and proportion constraints **first and negatively** — what the model must not do — before describing the scene at all.

## Prompt architecture

Write one continuous prompt in this order. The order matters; models weight early tokens more heavily.

1. **Identity guardrail** — material, translucency, internal structure, and the explicit negative ("do not render the body as opaque")
2. **Camera and lighting treatment** — the photographic or illustrative register that makes the brand's images recognisable
3. **The scene** — action, pose, expression, props, as a concrete composition
4. **Environment** — the world the character lives in
5. **Model parameters** — only those the target model actually supports

## Workflow

1. Identify the action, emotion, prop, environment interaction and comic or emotional reveal.
2. Write concrete pose and facial detail. "Funny" is not a specification; "shoulders hunched, eyes darting left" is.
3. Preserve every guardrail from the profile even when the location and props change completely.
4. Attach the character turnaround reference from the profile's assets when the target generator supports image references.
5. Use reference-weight syntax only for models where you know it exists, and only when a reference image is actually attached.
6. Output the prompt plus a faithful review translation, including negative constraints and parameters.

## Consistency checks

- [ ] Material and internal structure survive the scene change
- [ ] Proportions match the turnaround, not the model's default cuteness
- [ ] The action reads in a single frame without a caption
- [ ] The lighting register matches the brand's other images
- [ ] No generated text in the image unless explicitly requested
- [ ] Negative constraints carried into the translation, not dropped

## Building the anchor

Keep a fixed anchor string in `brand/BRAND.md` containing the identity guardrail, the camera treatment, and the environment, with one slot for the scene. Adapt the slot per request; **do not edit the safeguards around it.** Every time someone "cleans up" the anchor, the character drifts.
