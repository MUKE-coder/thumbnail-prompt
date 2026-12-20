---
name: thumbnail-prompt
description: Generate a ready-to-paste image-model prompt (Gemini, GPT Image, Midjourney, Ideogram) for a social card: a blog OG image, newsletter card, launch banner or YouTube thumbnail. Use whenever the user asks for a "thumbnail", "social card", "cover image", "OG image", or "banner" prompt. Produces a direct, informative headline on bleeding colour blocks, a layered hero scene with monospace annotations, a textured full-bleed background, and a ban list that keeps the result from reading as AI. Works for any brand; defaults to the Grit framework.
---

# Thumbnail and social card prompt generator

Produce a single, copy-paste-ready prompt for an image model. The user attaches
their logo PNG. Everything else is generated.

Two sources, and they answer different questions:

- **The composition** comes from the Neon blog-card system, described below. It
  is the reference the user picked, and it is what makes a card look like a
  product company made it rather than a model.
- **The finish** comes from
  [pro-design-prompts](https://github.com/MUKE-coder/pro-design-prompts): the
  headline rules, the ban list, and why a result reads as AI. Read
  `docs/01-six-principles.md` and `docs/02-ai-slop-tells.md` there when a request
  is unusual enough that the rules here do not settle it.

Where the two disagree, the composition wins on layout and the ban list wins on
finish. The note under "Drawn panels" explains the one real conflict.

## When to use

The user wants a thumbnail, social card, cover, OG image or banner and gives you
a topic, a headline, or a whole article. Turn it into one prompt.

If the surface is a **YouTube thumbnail with the presenter's face in it**, read
`docs/10-thumbnails.md` in pro-design-prompts first. The face rules, the squint
test at 168x94 and the duration-stamp dead zone apply there and are not repeated
here.

## Inputs (ask only if something essential is missing)

- **Headline or topic** (required). The article title, or the point of the image.
- **Brand** (default: `Grit Framework`, logo = the Grit "G" mark). The logo file
  is the only upload.
- **Colour** (optional). Pick from `reference.md`.
- **Ratio** (default `1200x630` for OG and blog; `1080x1080` square;
  `1280x720` for YouTube).

If the user gives a full article, read it and write the headline yourself.

## Two systems. Pick one, then stay inside it

Every card is built from one of these. Mixing them produces the muddle that
looks generated.

### System A: grid and panels (light)

The one to reach for by default, and the one to use when the post is about
something a person opens and looks at.

- **Base** near-white, `#FAFAFA`.
- **Pattern**: a faint engineering grid of large squares, 1px `#E9EBEF` lines,
  cells roughly a fifth of the canvas height, covering the whole canvas. Small
  crosshair marks where some lines cross. One grid cell filled with a halftone
  dot patch.
- **Colour** comes from **soft pastel washes bleeding in from the corners**:
  mint, lilac, pale blue, warm pink, heavily blurred, low opacity, each running
  off its own edge. This is what stops a white card being a blank one.
- **Hero**: two or three white panels, 14px corner radius, 1px `#EDEFF2` border,
  a deep soft shadow, overlapping with the front one offset down and right, the
  group cropped by the right edge.
- **Headline** sits **bare on the grid**, near-black, left, inside the grid's own
  margin. No colour block behind it.
- **Logo** small, bottom-left or top-left.

### System B: halftone line art (dark)

For architecture, AI and anything with no screen to show.

- **Base** pure near-black, `#0A0A0A`.
- **Pattern**: a **halftone dot field**, dots varying in size, forming soft
  cloud-like shapes that glow out from behind the subject. It is the hero's light
  source and the background at once.
- **Hero**: 1px line-art nodes, rounded rectangles, joined by **dotted connector
  paths** with evenly spaced round dots. One or two nodes carry a small glyph or
  real code. One node at the end is solid or accent-filled, and that is where the
  eye lands.
- **A mark rendered in halftone dots** at one end, with a soft glow, is the
  signature move of this system. Use the brand initial or a key shape.
- **Accent**: exactly one, used on the end node and the labels.
- **Headline** either bare in white, or on solid accent blocks bleeding off the
  left edge.

### What both systems have

1. **Depth through layering and crop.** Panels overlapping, nodes at different
   depths, the group running off an edge. A single object centred in a field is
   what makes a card look empty.
2. **Annotations.** Two or three small monospace labels in their own rounded
   chips, a **1px light border and a soft fill**, never a heavy black outline,
   touching the part they name. Real words only.
3. **Soft shadows, not hard ones.** A panel shadow is wide, low opacity and
   straight down. Nothing has a drop shadow on text.
4. **Rounded corners everywhere.** 12 to 16px on panels, 6 to 8px on chips.
   Square corners are what made the last attempt look like a wireframe.
5. **The logo, from the attached file**, on a 6% margin.

## Numbers inside a depicted product screen

A panel in System A usually needs figures in it, and a panel with no numbers
reads as a wireframe rather than a product.

The line, and it is not the same one as everywhere else:

- **Sample data inside a depicted screen is fine.** A balance, a row count, a
  short ledger. Choose values that obviously read as an example.
- **A claim about the business is never fine.** Customer counts, revenue,
  uptime, "2x faster", star ratings, testimonials, logos of companies. Those are
  claims somebody has to stand behind, and a card is not where you make one.

Everything a panel is labelled with (column names, function names, screen
titles) must be real and taken from the product.

## The headline is direct and informative

**Say what the thing is. Do not tease it.**

The headline names the subject in the words somebody would use to look for it. A
reader scrolling a feed has to know what the post is about from the card alone,
and a clever line that withholds the subject fails at the only job the card has.

| Write this | Not this |
|---|---|
| "How to use the Grit Billing plugin" | "Credits that cannot be overspent" |
| "File upload security in Go" | "The file that was not a photograph" |
| "Grit vs Laravel Breeze" | "Pick a side" |
| "You can now set spending limits" | "Spend with confidence" |

Rules:

- **Name the subject and the technology.** "in Go", "with Grit", "the X plugin".
- **Up to 8 words, up to 3 lines.** One line per colour block.
- **Lead with the task** where there is one: "How to", "Build", "Deploy", "Debug".
- **No hype words.** Banned: elevate, unlock, unleash, revolutionise, seamless,
  cutting-edge, next-level, game-changer, effortless.
- **No invented facts in the headline.** No number, price, date, version or
  benchmark the user has not given you. If a figure would strengthen it and you
  do not have it, write `[FIGURE]` and say so. Sample figures inside a depicted
  panel are a different question, answered below.

## One upload: the logo

**The brand logo PNG is the only file the user attaches.** Never write a prompt
that asks for a second image. Every other element is generated.

### Drawn panels, and the one conflict worth understanding

`docs/02-ai-slop-tells.md` lists fake UI among the tells. The Neon references
include drawn UI panels and read as premium, so the rule is not "never draw a
panel". The rule is what separates the two:

A drawn panel is allowed when **all three** hold:

1. **Vector-grade, not a photograph of a screen.** Crisp shapes, rounded
   corners, one soft shadow. No photorealism, no gloss, no frosted glass, no
   glow around the box.
2. **Every label in it is real.** Real function names, real column names, real
   screen titles from the actual product. Figures inside it are sample data and
   are fine; a claim about the business never is. See the next section.
3. **It is part of a layered scene**, annotated and cropped by an edge, not a
   single panel floating in the middle of a field.

Still banned outright, because these are the lazy version and always read as
generated: feature lists with stock icons, status pills reading "Ready" or
"Built-in", a decorative symbol standing in for a terminal prompt, arrows
pointing at nothing, four stacked glass cards, and hard black outlines on
everything, which is a wireframe rather than a product.

When a post has no screen to show, use System B: a line-art node chain on the
halftone field. See `reference.md`.

## The invariants

1. **One hero scene, named, with its share of the canvas.** "the right 55%".
2. **Vector-grade, edge to edge, with soft shadows.** Say "not a photograph,
   not a mockup, no frame, no border". Ask for "a poster" and the model returns a
   photo of a poster on a wall. Rounded corners throughout: 14px on panels, 6px
   on chips.
3. **One typeface family** for the headline, plus one monospace for annotations.
   Hierarchy from weight, case and size. Maximum three sizes.
4. **Every word quoted, and "no other text anywhere".** Unquoted text gets
   paraphrased or invented.
5. **Say what the background carries**, explicitly. A generator fills a silence it
   was not told about with sparkles and props.
6. **The logo comes from the attached file, and it is the only attachment.** A
   described logo is a fabricated brand asset. Top-left in System B, lower-left or
   top-left in System A.
7. **The ban list goes in the prompt.** A short ban list at the top does more than
   paragraphs of positive description, because a model does not avoid its defaults
   unless told to.

## How to build it

1. **Headline** from the rules above. The layout follows the copy, so write it
   first.
2. **Colour**: pick from `reference.md`. Check the user's recent cards and vary
   it, and check what the competition for this topic looks like. If every card in
   that feed is dark blue, do not be dark blue.
3. **System**: A if the post is about something a person opens and looks at, B
   if it is architecture, AI or has no screen. Then the hero from the topic map in
   `reference.md`, and which edge it is cropped by.
4. **Annotations**: two or three, real words, taken from the post.
5. **Assemble** with the template, filling every `{...}`.

## Output template, System A

Fill every `{...}`. For System B, swap the BACKGROUND and HERO blocks for the
dark halftone wording in `reference.md`.

````
ATTACHED: the {BRAND} logo PNG. It is the only image supplied. Generate
everything else.

Create a {RATIO} landscape graphic for a software company's blog, in the visual
language of a modern developer-platform marketing site. Vector-grade and clean,
with soft realistic shadows. Not a photograph, not a mockup on a wall, no frame,
no border.

BACKGROUND, covering the whole canvas edge to edge:
- Base near-white #FAFAFA.
- A faint engineering grid of large squares, 1px #E9EBEF lines, cells about a
  fifth of the canvas height, running the full width and height.
- Small thin crosshair marks in #DFE2E7 where four or five of the grid lines
  intersect.
- Soft pastel washes bleeding in from the corners, heavily blurred, low opacity,
  each running off its own edge: {WASH 1} from the {CORNER}, {WASH 2} from the
  {CORNER}, {WASH 3} from the {CORNER}.
- One single grid cell near the {POSITION} filled with a fine halftone dot
  pattern in #E4E7EC.
The pattern is quiet. Nothing in the background competes with the panels.

HERO, the right {N}% of the canvas: {N} white panels layered in front of each
other, each with a 14px corner radius, a 1px #EDEFF2 border and a wide soft
shadow (0 24px 48px rgba(16,24,40,0.10)) falling straight down. The rear panel
is offset up and left and partly hidden. The front panel is offset down and
right. The group is cropped by the right edge of the canvas.

{DESCRIBE WHAT IS IN EACH PANEL: titles, rows, figures, one chart or bar, in
small clean sans-serif, with one accent colour}

ANNOTATIONS: {N} small monospace chips, each a rounded rectangle with a 6px
radius, a white fill, a 1px #E4E7EC border and a soft shadow, each touching the
panel it names. These exact words and no others: "{LABEL 1}", "{LABEL 2}".

HEADLINE: these exact words on {N} lines, sitting directly on the grid with no
block behind them:
"{LINE 1}"
"{LINE 2}"
One heavy geometric sans-serif, near-black #111111, sentence case, line-height
1.05, tight letter spacing, left aligned starting 7% from the left edge,
vertically {POSITION}, filling about {N}% of the canvas height.

LOGO: place the attached {BRAND} logo mark with the wordmark "{BRAND_NAME}"
beside it, small, {POSITION}, on a 6% margin, in near-black #111111.

FINISH: crisp vector shapes, soft realistic shadows, rounded corners throughout,
subtle grain over the whole canvas. Nothing glows. One light direction.

Render every word exactly as written above. No other text anywhere: no captions,
no extra labels, no status pills, no watermark, no made-up brand names, no URLs,
and no numbers other than the ones written above.

Do not include: no photorealism, no frosted glass, no glassmorphism, no neon
glow, no lens flare, no sparkles, no particles, no bokeh, no 3D plastic render,
no chrome blobs, no generic stock icons, no feature list, no arrows, no drop
shadow on text, no 3D text, no bevel, no outline text, no gradient text, no
second display typeface, no gibberish text, no extra text, no mockup, no hands,
no people, no company logos other than the attached one.
````

> Then add: **"Attach your {BRAND} logo PNG. It is the only upload: everything
> else is generated."**

Then the three checks, one line each:

- **Read every character.** Verify each letter, number, name and version twice. A
  model will quietly respell a product name.
- **Deletion pass.** Name the three things that most say "AI made this", remove
  them, and replace them with background rather than with something else.
- **Squint test.** Shrink to about 200px wide. The headline must still read, and
  the hero must still have a shape.

If the user asks for a series, output one prompt per topic, vary the background
colour, and keep the logo lockup, the typeface and the block system identical.

See `reference.md` for colour, hero scenes, the topic map, the ban list and two
worked examples.
