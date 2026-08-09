# Brand profile

Copy this file to `brand/BRAND.md` and fill it in. Every skill in this repo reads from that file, so you fill it once and all of them stay consistent.

Leave a field blank rather than guessing. A blank field makes the skill ask you; a wrong field makes it produce wrong output confidently.

---

## Identity

| Field | Value |
|---|---|
| Project name | |
| One-line description | |
| Voice in three adjectives | |
| Never sounds like | |

## Colour roles

Fill in hex values. The role names are what the skills reference — do not rename them.

| Role | Hex | Used for |
|---|---|---|
| `accent-primary` | | Leading accent: key numbers, highlights, active states |
| `accent-secondary` | | Supporting accent: gradients, transitions |
| `bg-deep` | | Primary background |
| `text-primary` | | Titles and body |
| `text-secondary` | | Dates, captions, subtitles |
| `state-inactive` | | Dimmed or "before" states |
| `state-warning` | | Genuine warnings only |

**One accent leads, one supports. If you need a third, you probably need a second poster.**

## Typography

| Field | Value |
|---|---|
| Display typeface | |
| Licence / source | |
| Fallback classification | e.g. "geometric sans, angular, tech-forward" |
| Body typeface | |

The fallback classification matters more than the name. Image tools rarely have your font, so they need to know what family to approximate.

## Assets

Put files in `brand/assets/` and list their paths here.

| Asset | Path | Notes |
|---|---|---|
| Horizontal logo | | Preferred lockup |
| Square logo | | Only when horizontal will not fit |
| Character / mascot reference | | Identity reference, not a style suggestion |
| Icon set | | |

## Character rules

If the brand has a mascot or recurring character, describe what must stay constant. Be specific about material, proportion and expression — these are what generation models drift on first.

- Material and finish:
- Proportions:
- Signature accessory:
- Expression range:
- Never:

## Output standards

| Field | Value |
|---|---|
| Minimum resolution | e.g. 2560 × 1440 for horizontal |
| Default ratios | |
| Platform icon conventions | e.g. which wordmarks are current |

## Factual guardrails

List anything that must never be generated from memory and always come from approved source text.

- Contract addresses, wallet addresses, transaction hashes
- Legal entity names
- Pricing and dates
- (add your own)
