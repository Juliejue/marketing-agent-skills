# Marketing Agent Skills

Portable Agent Skills for marketing work that has to stay on-brand.

## Publishing approved social content

After the brand profile, content workflow, and quality gate are complete, use
[BulkPublish](https://github.com/azeemkafridi/bulkpublish-api) to adapt,
schedule, and publish approved social content. See the [BulkPublish social
media content skills](https://github.com/azeemkafridi/bulkpublish-api/tree/main/skills/social-media-content-skills)
and [API docs](https://app.bulkpublish.com/docs) for the handoff.

Each skill carries the **workflow, the layout library and the quality gate**. Your brand specifics live in one profile file. Fill that in once and every skill in the repo follows it.

```
brand/BRAND.md          ← you fill this in once
skills/*/SKILL.md       ← these read from it
```

---

## Why this exists

I ran marketing for an AI product across four platforms. The recurring work — weekly report posters, launch graphics, partnership announcements, campaign copy — kept coming back, and every time it came back it drifted a little: wrong accent colour, wrong logo lockup, a number that nobody re-checked against source.

The usual fix is a brand style guide. Style guides fail for a specific reason: **they are documents people read, and the output is produced by whoever is in a hurry that day.** The rules and the production are in different places.

So I moved the rules into the production step. Each skill encodes the constraint set an agent needs to produce output that does not drift, including the parts that are easy to forget when you are shipping fast.

Two people across two functions used these in production. That is a small number and I am not going to inflate it.

---

## Design principles

**Brand-agnostic by construction.** Nothing in `skills/` names a specific company. All brand data lives in `brand/BRAND.md`, referenced by role name (`accent-primary`, never a raw hex). This is why the repo is publishable at all, and it is also what makes it reusable.

**The quality gate is the product.** The workflow tells an agent what to do. The gate tells it what to check before claiming it is done. In practice the gate catches more than the workflow prevents.

**Encode what you learned the hard way.** Example: image models still misspell and warp logotypes, so the poster skill instructs generating the background first and compositing text separately. That single rule prevents most of the failures.

**Refuse rather than guess.** Addresses, hashes, legal names, prices and dates are never generated from memory. A wrong character in a payment address is a real incident, not a typo.

**Blank beats wrong.** The brand profile tells you to leave fields empty rather than guess. An empty field makes the skill ask. A guessed field makes it confidently wrong.

---

## Skills

| Skill | What it does | The one idea in it |
|---|---|---|
| [`brand-poster-design`](skills/brand-poster-design/) | Campaign visuals, metric overviews, leaderboards, launches, countdowns, warnings | Eight layouts plus a pre-delivery gate. Generate the background, composite the text separately. |
| [`brand-social-copy`](skills/brand-social-copy/) | One source message into platform-differentiated post copy | Publishable copy and review translation stay physically separated, so the wrong half never ships. |
| [`brand-news-brief`](skills/brand-news-brief/) | An external news item into a branded content kit | Write the fact list and the interpretation list before writing any copy. |
| [`brand-partnership-pr`](skills/brand-partnership-pr/) | Co-branded announcements where two logo systems must coexist | Never upgrade the relationship. A conversation is not a partnership. |
| [`brand-character-prompts`](skills/brand-character-prompts/) | A scene into a prompt that keeps a brand character consistent | Models drift on material first, proportion second. State the negatives before the scene. |

All five are ported from a private production version. Each was de-branded, generalised and rewritten so it stands on its own, and each carries the specific lesson that made it necessary.

---

## Use it

1. Copy `brand/BRAND.example.md` to `brand/BRAND.md` and fill it in.
2. Put logo and character files in `brand/assets/`.
3. Copy the skill folder you want into your agent's skills directory, or point your agent at the folder and tell it to read `SKILL.md` first.
4. Invoke it with your source material attached. The skills expect verified copy, not a topic.

Clients that follow the common Agent Skills folder convention can use these directly. For custom GPTs, paste the `SKILL.md` body into the instructions field and upload the references as knowledge.

---

## Honest limitations

- **Two production users.** Real, but small. This has not been stress-tested across many teams.
- **No automated evaluation.** Output quality is checked by the human gate, not by a test suite. Building that is the obvious next step.
- **The layout library reflects one product's needs.** Report cards and leaderboards are over-represented because that is what I shipped weekly. Consumer-brand or e-commerce work would need different templates.
- **Portability is claimed, not proven.** These ran in Claude Code and Codex. Other clients follow the same folder convention but I have not verified each one.

---

## Licence

MIT. The skills are yours to fork and rebrand. No brand assets from the original production version are included in this repository.
