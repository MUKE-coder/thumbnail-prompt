# thumbnail-prompt: a Claude Code skill

Generate a ready-to-paste **image-model prompt** for a social card: a blog OG
image, newsletter card, launch banner or YouTube thumbnail. You get a direct,
informative headline, one named hero at a stated size, a flat background, your
logo from the attached file, and a ban list that keeps the result from reading
as AI. Brand-agnostic; defaults to the Grit framework.

The quality bar comes from
[pro-design-prompts](https://github.com/MUKE-coder/pro-design-prompts), which is
the source of truth for the rules in `reference.md`.

Built for [Grit](https://gritframework.dev). **Free to use and share.**

## Use it

Inside Claude Code, just ask:

- `/thumbnail-prompt a card for my post "How to use the Grit Billing plugin"`
- "make me a thumbnail prompt for a Grit vs Laravel article, amber"
- Paste an article and say "generate the thumbnail prompt for this."

You get one copy-paste prompt, an upload line, and three checks to run on the
result. Paste the prompt into Gemini, GPT Image, Midjourney or Ideogram **and
attach your logo PNG**, which is the only file it ever asks for.

**Your logo PNG is the only upload.** Everything else on the card is generated:
the background texture, the hero scene, the headline blocks and the annotations.

The composition follows the Neon blog-card system, which is what stops a card
looking empty: a full-bleed textured background, a layered hero scene in the
right half cropped by an edge, the headline on solid colour blocks that bleed
off the left, a second block anchoring the bottom, and two or three monospace
labels naming real parts of the system.

## Three things it will not do

- **It will not write a teaser headline.** The headline names the subject in the
  words somebody would search for. "How to use the Grit Billing plugin", not
  "Credits that cannot be overspent". A card has one job, and a clever line that
  withholds the subject fails at it.
- **It will not default to the dev-tool gradient.** Accent fading into deep navy
  under a bright even dot grid is what every competitor's card already looks
  like. Backgrounds carry a texture, and it is a diagonal hatch, a halftone
  field, a wave or a single-hue gradient instead.
- **It will not invent a fact.** A drawn panel is allowed, and it must carry real
  function names, real columns and real commands. No balance, percentage, user
  count or uptime figure that you did not supply, because a number on a brand
  asset is a claim you have to stand behind.

## Install it

Clone it and drop the folder into your skills directory:

```bash
git clone https://github.com/MUKE-coder/thumbnail-prompt.git

# global, available in every project
mkdir -p ~/.claude/skills && cp -r thumbnail-prompt ~/.claude/skills/

# or per-project, checked into your repo
mkdir -p .claude/skills && cp -r thumbnail-prompt .claude/skills/
```

Then restart Claude Code (or open a new session) and it shows up as
`/thumbnail-prompt`.

## Make it your brand

Edit `SKILL.md` and `reference.md`:

- Change the default **brand name and logo** lockup line.
- Swap the **colour table** for your brand colours, keeping the "text on it"
  column honest: the contrast matters more than the hue.
- Adjust the **hero elements** and the topic map to your product.

Leave the headline rules, the invariants and the ban list alone. They are the
part that is not a matter of taste.

## Files

| File | What it is |
|------|-----------|
| `SKILL.md` | The skill: when to use it, the headline rules, the invariants, the output template. |
| `reference.md` | Colour, hero elements, topic map, the ban list, two worked examples. |
| `README.md` | This file: how to use, install and rebrand. |

## License

MIT. Do whatever you want with it. A credit to Grit is appreciated but not
required.
