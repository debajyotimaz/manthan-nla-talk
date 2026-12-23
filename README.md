# Natural Language Autoencoders: Manthan talk

Slides for a department research talk on
[Natural Language Autoencoders](https://transformer-circuits.pub/2026/nla/) (Anthropic, May 2026).
Written for a mixed data science audience; no background in language-model internals is assumed.

## Present

Open `index.html` in a browser. It is one file and works offline.

| Key | Action |
|---|---|
| → / Space / click | Next slide |
| ← | Previous slide |
| F | Full screen |
| S | Speaker notes and timer in a second window (allow pop-ups) |
| R | Replay the animation (slides 2, 4, 6 and 12; each also plays once when you arrive) |
| Home / End | First / last slide |

To make a PDF, print from the browser (Chrome: Save as PDF, background graphics on).

## Outline

| Slides | Topic |
|---|---|
| 2–4 | Why a model's internals are hard to read |
| 5–9 | Sparse autoencoders: idea, example, limits |
| 10–11 | Activation oracles, and the gap NLAs fill |
| 12–15 | How NLAs work and how they are trained |
| 16–18 | Do they work? Rhyme planning and test awareness |
| 19–23 | The auditing task |
| 24–25 | Limitations |
| 26–28 | Beyond language models, summary, links |

## Edit

Each slide is a `<section>` in `index.html`, with its speaker notes in `<aside class="notes">`.
Orange always means SAE, blue means NLA, and grey is the baseline.

## Sources

- [Natural Language Autoencoders](https://transformer-circuits.pub/2026/nla/) (2026): all NLA results
- [Towards Monosemanticity](https://transformer-circuits.pub/2023/monosemantic-features) (2023): neurons with mixed meanings, SAEs
- [Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/) (2024): the Golden Gate Bridge feature

Diagrams are redrawn, and charts use the numbers printed in the paper's figures. Examples marked
"illustrative" or "schematic" on a slide or in its notes are not real model outputs. Slide 26 is the presenter's own question.

The embedded maths font is a subset of [Latin Modern](https://www.gust.org.pl/projects/e-foundry/latin-modern) (GUST Font License).
