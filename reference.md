# Thumbnail prompt: reference

Everything here is distilled from
[pro-design-prompts](https://github.com/MUKE-coder/pro-design-prompts). When a
case is not covered, read the source rather than guessing:

| Question | Read |
|---|---|
| Hierarchy, contrast, type, spacing, variation, visuals | `docs/01-six-principles.md` |
| Why a result reads as AI, and the ban lists | `docs/02-ai-slop-tells.md` |
| Writing the words before the layout | `docs/06-copy-and-text.md` |
| YouTube thumbnails with a face in them | `docs/10-thumbnails.md` |
| A worked Grit diagnosis, before and after | `examples/slop-vs-pro.md` |
| Per-model quirks (Gemini, GPT Image, Midjourney, Flux) | `models/` |

## Colour

**Three roles per card, decided before you write the prompt.**

| Role | What it is |
|---|---|
| Base | The background, edge to edge, carrying the texture |
| Block | The solid rectangles the headline sits on, and the bottom anchor |
| Scene | The hero's fills, usually two values of one hue plus one accent |

Base and Block must be opposites: a pale base takes a saturated block, a dark
base takes a bright one. That pairing is the card's whole contrast budget.

| Name | Hex | Text on it | Feels like |
|---|---|---|---|
| Sky blue *(Grit primary)* | `#0EA5E9` | near-black `#111111` | product, announcements |
| Deep navy | `#0B1120` | white | serious, reference, security |
| Near-black | `#0A0A0A` | white | line-art scenes, AI |
| Off-white | `#F2EEE6` | near-black `#111111` | standing out in a dark feed |
| Indigo | `#4F46E5` | white | code, generation, deep dives |
| Violet | `#7C3AED` | white | AI, advanced |
| Amber | `#F59E0B` | near-black `#111111` | performance, comparisons |
| Emerald | `#10B981` | near-black `#111111` | security, reliability, "it works" |
| Teal | `#0F766E` | white | data, storage |
| Rose | `#E11D48` | white | breaking changes, warnings |
| Salmon | `#F8C9C4` | near-black `#111111` | a warm pale base for a dark scene |
| Go teal | `#00ADD8` | near-black `#111111` | anything Go-specific |

Two rules that beat the table:

- **Stand out from the feed.** Look at what the competition for this topic posts.
  Developer-tool cards are overwhelmingly dark blue, so a pale warm base or a
  saturated one is often the strongest choice available.
- **Vary across a series.** Check the user's last few cards. Do not ship three
  violet cards in a row.

### Background patterns

**The background is always a pattern.** A bare field is what makes a card read
as empty, and it is the single most common failure.

**System A, the grid.** Four layers, all of them quiet:

| Layer | Spec |
|---|---|
| Base | `#FAFAFA` |
| Grid | 1px `#E9EBEF` lines, square cells about a fifth of the canvas height, full bleed |
| Crosshairs | Small thin `#DFE2E7` plus-marks at four or five intersections |
| Washes | Soft blurred pastel bleeds from the corners, low opacity, each off its own edge |
| Dot patch | One grid cell filled with a fine halftone dot pattern in `#E4E7EC` |

Wash colours, pick two or three and send them off different corners:

| Wash | Hex |
|---|---|
| Mint | `#DFF3E8` |
| Lilac | `#E9E3F7` |
| Pale blue | `#DEE9FB` |
| Warm pink | `#F9E7EE` |
| Pale amber | `#FBEFD9` |

**System B, the halftone field.** A dot field on `#0A0A0A`, dots varying in
size, massing into soft cloud shapes that glow out from behind the subject and
disperse towards the edges. It replaces both the background and the lighting. A
brand mark rendered entirely in these dots, with a soft glow, is the signature
move of the system.

**Still banned:** a bright even dot grid over an accent-into-navy gradient. That
is the dev-tool default, it is flat, and every competitor's card already has it.

## Hero scenes

The logo is the only upload, so every hero is generated. Pick one, name its share
of the canvas, and name the edge it is cropped by.

### System A heroes, white panels

- **Two or three layered panels.** Rear one offset up and left and partly
  hidden, front one offset down and right, group cropped by the right edge.
  14px radius, 1px `#EDEFF2` border, wide soft shadow straight down. The front
  panel carries the thing the post is about.
- **A panel plus a floating card.** One large panel with a smaller rounded card
  overlapping its lower corner, carrying a short list or a figure.
- **A panel plus a node column.** A column of small rounded chips on the left,
  each with one glyph and one word, joined by thin lines to a large panel on the
  right. This is how to show "many things feed one thing".

What goes inside a panel: a title, three or four rows, one figure, one chart or
one bar. Real labels, sample figures. **A panel with no content reads as a
wireframe**, and a panel with invented business claims is worse. See "Numbers
inside a depicted product screen" in `SKILL.md`.

### System B heroes, line art on black

- **A node chain.** Three to five rounded-rectangle nodes in 1px light stroke,
  joined left to right by dotted connector paths of evenly spaced round dots.
  One node carries real code, one carries a glyph, the last is accent-filled.
- **A node chain into a halftone mark.** The same chain ending in the brand
  initial or a key shape rendered entirely in halftone dots with a soft glow.
  The strongest version of this system.
- **A fan in and fan out.** Several small nodes on the left converging on one
  central node, then diverging into several on the right. For anything that
  describes a hub.

### Banned heroes

Photorealistic screenshots. Four stacked glass cards. Feature lists with stock
icons. Status pills reading "Ready" or "Built-in". A decorative symbol standing
in for a terminal prompt. Arrows pointing at nothing. Hard black outlines on
everything, which is what a wireframe looks like rather than a product.

## Topic to hero

| Post type | System | Hero |
|---|---|---|
| How-to for a plugin or feature | A | Two layered panels, the front one showing the screen it produces |
| How-to for a command or CLI | A | Panel plus a floating card, chips naming the real flags |
| Comparison, "X vs Y" | A | Two panel groups either side of the grid's centre line, different densities |
| Performance, benchmarks | A | One panel with a chart, the real figure large beside it |
| Security, auth | B | Node chain ending in a solid node, one accent |
| Architecture, "how it works" | B | Node chain, or fan in and fan out, into a halftone mark |
| AI, agents, models | B | Node chain into a halftone mark, dotted connectors |
| Announcement, release | A | Layered panels, the version number as a chip |
| Data, migrations, storage | A | Panel with a table, real column names, sample rows |

## The ban list

Paste this into every prompt. Shortened from `docs/02-ai-slop-tells.md`, which
carries the full lists and the reasoning.

```text
no photorealism, no frosted glass, no glassmorphism, no neon glow, no lens
flare, no sparkles, no particles, no bokeh, no smoke, no 3D plastic render, no
chrome blobs, no generic stock icons, no feature list, no status labels, no
arrows, no decorative swooshes, no drop shadow on text, no 3D text, no bevel, no
outline text, no gradient text, no script font, no second display typeface, no
gibberish text, no extra text, no fake logo, no fake URL, no invented numbers,
no mockup, no frame, no border, no wall, no hands, no people
```

Three bans that used to be here and are now wrong, because the composition needs
them:

- **Not "no gradient background".** A soft two-stop gradient of one hue is one of
  the five permitted textures. What is banned is the accent-into-navy dev-tool
  default.
- **Not "no dot grid".** A halftone dot field or a very faint grid is a permitted
  texture on a dark base. What is banned is a bright even grid used as the whole
  background idea.
- **Not "no second typeface".** The monospace annotations are a second family and
  they are what make the hero read as a system. The ban is on a second *display*
  typeface competing with the headline.

**Where the model has a negative-prompt field, put the ban list in the field**
rather than in the prompt body. Ideogram and Leonardo have one.

**Flux does not, and "no X" can make Flux add X.** For Flux, rewrite every ban as
a positive instruction: "no clutter" becomes "three shapes on a plain ground
grid", "no extra text" becomes "exactly these words and nothing else". See
`models/ideogram-flux-others.md`.

## Worked example 1: System A, a how-to for a plugin

**This one shipped.** It is the card on
`gritframework.dev/blog/how-to-use-grit-billing`, approved on 2026-12-19 and
living at `docs/public/blog/how-to-use-grit-billing.webp`. **Start a System A
card by copying this prompt and changing the content**, not by assembling a new
one from the rules: four rounds of revision are in it, and the three that failed
were a flat background, square corners with hard black outlines, and panels with
no figures in them.

**Input:** the post "How to use Grit Billing: credits, metering and a ledger that
always explains the balance". Brand: Grit Framework.

````text
ATTACHED: the Grit logo PNG. It is the only image supplied. Generate everything
else.

Create a 1200x630 landscape graphic for a software company's blog, in the visual
language of a modern developer-platform marketing site. Vector-grade and clean,
with soft realistic shadows. Not a photograph, not a mockup on a wall, no frame,
no border.

BACKGROUND, covering the whole canvas edge to edge:
- Base near-white #FAFAFA.
- A faint engineering grid of large squares, 1px #E9EBEF lines, cells about a
  fifth of the canvas height, running the full width and height.
- Small thin crosshair marks in #DFE2E7 where five of the grid lines intersect.
- Soft pastel washes bleeding in from the corners, heavily blurred, low opacity,
  each running off its own edge: lilac #E9E3F7 from the bottom-left, pale blue
  #DEE9FB from the top-right, mint #DFF3E8 from the bottom-right.
- One single grid cell in the upper-left quadrant filled with a fine halftone
  dot pattern in #E4E7EC.
The pattern is quiet. Nothing in the background competes with the panels.

HERO, the right 52% of the canvas: three white panels layered in front of each
other, each with a 14px corner radius, a 1px #EDEFF2 border and a wide soft
shadow (0 24px 48px rgba(16,24,40,0.10)) falling straight down. The rearmost
panel is offset up and left and mostly hidden behind the others. The group is
cropped by the right edge of the canvas.

The middle panel is the largest and carries, in small clean sans-serif: the
title "Credits" in near-black at the top left; beneath it the figure "4,850" set
large in near-black with the word "Available" under it in grey #667085; to its
right a second smaller figure "150" with "Held" under it in grey; below them a
thin full-width progress bar, filled 70% in indigo #4F46E5 on a #EEF0F4 track.

The front panel is smaller, offset down and to the right, overlapping the middle
panel's lower-left corner, and carries a four-row table with two columns headed
"Kind" and "Delta": the rows read "grant" and "+5,000", "reserve" and "-200",
"settle" and "+50", "expire" and "-400". The positive deltas are emerald
#059669, the negative ones near-black, the row labels grey #667085, all in a
small monospace face with thin #F2F4F7 separators between rows.

ANNOTATIONS: two small monospace chips, each a rounded rectangle with a 6px
radius, a white fill, a 1px #E4E7EC border and a soft shadow, each touching the
panel it names. These exact words and no others: "credits.Hold",
"ai_rate_cards".

HEADLINE: these exact words on two lines, sitting directly on the grid with no
block behind them:
"How to use the"
"Grit Billing plugin"
One heavy geometric sans-serif, near-black #111111, sentence case, line-height
1.05, tight letter spacing, left aligned starting 7% from the left edge,
vertically centred in the left 45% of the canvas, filling about 30% of the
canvas height.

LOGO: place the attached Grit logo mark with the wordmark "Grit Framework"
beside it, small, in the lower left on a 6% margin, in near-black #111111.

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

> Attach your Grit logo PNG. It is the only upload: everything else is generated.

Why it works: the grid and the corner washes give the card something to sit on,
the two overlapping panels give depth, and the content is real. "Kind" and
"Delta" are the ledger's own column names and grant, reserve, settle and expire
are four of its six real kinds, so a developer reading closely finds the product
rather than a guess at it. The figures are sample data inside a depicted screen,
not a claim about the business.

## Worked example 2: System B, an architecture post

**Input:** the post "Transactional outbox pattern in Go". Brand: Grit Framework.

````text
ATTACHED: the Grit logo PNG. It is the only image supplied. Generate everything
else.

Create a 1200x630 landscape graphic for a software company's blog, in the visual
language of a modern developer-platform marketing site. Precise 1px line art on
black. Not a photograph, not a mockup, no frame, no border.

BACKGROUND: pure near-black #0A0A0A edge to edge, carrying a halftone dot field
in white at low opacity: dots of varying size massing into soft cloud-like
shapes that glow out from behind the diagram and disperse towards the corners.
The dots are the only light in the image.

HERO, filling the middle 80% of the canvas: a left-to-right chain of four nodes
drawn as rounded rectangles with a 12px radius in 1px #D0D5DD stroke on the
black field, joined by dotted connector paths of evenly spaced round white dots.

The first node carries three short horizontal #667085 lines standing in for a
request body. The second node carries the word "INSERT" in small white
monospace. The third node is a wider panel carrying two stacked rounded bars in
#1A1A1A. The fourth and last node is filled solid emerald #10B981 with a small
white paper-plane glyph in it.

To the right of the chain, the letter "G" rendered entirely in halftone dots of
varying size in emerald #10B981 and white, about 45% of the canvas height, with
a soft glow dispersing into the background dot field.

ANNOTATIONS: two small monospace labels in white, each in a rounded rectangle
with a 6px radius, a 1px #344054 border and a #101010 fill, each touching the
node it names. These exact words and no others: "outbox_messages", "relay".

HEADLINE: these exact words on two lines, in white, sitting directly on the
field with no block behind them:
"Transactional outbox"
"pattern in Go"
One heavy geometric sans-serif, sentence case, line-height 1.05, tight letter
spacing, left aligned starting 7% from the left edge, in the lower left,
filling about 24% of the canvas height.

LOGO: place the attached Grit logo mark with the wordmark "Grit Framework"
beside it, small, top-left, on a 6% margin, in white.

FINISH: 1px line art only, no fills except the last node and the halftone mark.
Subtle grain. One accent colour.

Render every word exactly as written above. No other text anywhere: no captions,
no extra labels, no status pills, no watermark, no made-up brand names, no URLs,
no numbers.

Do not include: no photorealism, no frosted glass, no glassmorphism, no lens
flare, no sparkles, no 3D plastic render, no chrome, no generic stock icons, no
feature list, no arrows, no drop shadow on text, no 3D text, no bevel, no
outline text, no gradient text, no second display typeface, no gibberish text,
no extra text, no mockup, no hands, no people.
````

> Attach your Grit logo PNG. It is the only upload: everything else is generated.

Why it works: the halftone field does the lighting, the background and the brand
mark in one move, which is why this system reads as expensive. The two real
table names do all the explaining, and the single emerald node at the end of the
chain is the only filled shape, so the eye lands where the story ends.
